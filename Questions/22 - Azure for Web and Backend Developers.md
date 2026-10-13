# Azure for Web and Backend Developers — Interview Question Bank

**Purpose:** A curated, interview-ready question bank covering Azure fundamentals, identity and governance, compute, data, networking, messaging, observability, security, cost, deployment, and enterprise architecture for software engineers, senior engineers, technical leads, and software architects. Questions progress from fundamentals to architecture and emphasize practical judgment, troubleshooting, trade-offs, and production experience.

**How to use:** Difficulty markers describe expected depth: **[J]** Junior · **[M]** Mid · **[S]** Senior · **[L]** Lead · **[A]** Architect. Scenario questions test application and diagnosis; code questions test whether the candidate can distinguish actual defects from context-dependent risks. Follow-up prompts are bullets beneath the main question. Docker and Kubernetes internals, CI/CD implementation, operating-system fundamentals, and general .NET topics may be covered in separate banks; this guide focuses on Azure-specific implications.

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

### Q1.1 [J] — HTTP, HTTPS, and TLS

**What do HTTP, HTTPS, and TLS each provide, and what does HTTPS protect against?**

- Explain confidentiality, integrity, server authentication, certificate validation, and the limits of transport encryption.
- Distinguish TLS termination at an edge service from encryption on subsequent hops.

### Q1.2 [J] — DNS and IP Addressing

**How do DNS resolution, IP addresses, ports, and CIDR ranges fit together when a client calls a web API hosted on Azure?**

- Trace the path from hostname resolution to a destination IP and listening port.
- Explain why correct DNS resolution does not prove that routing, firewall rules, TLS, or the application are working.

### Q1.3 [M] — Cloud Service Models

**How do infrastructure, platform, and software services differ in operational responsibility, and where do common Azure hosting options fit?**

- Compare virtual machines with App Service, Azure Functions, and managed data services.
- Discuss control, patching, portability, customization, operational effort, and cost rather than treating one model as universally best.

### Q1.4 [M] — Scalability, Elasticity, and Availability

**How do scalability, elasticity, high availability, and fault tolerance differ, and how can a system provide one without fully providing the others?**

- Distinguish scaling capacity from surviving component failure.
- Explain why adding replicas does not help if every replica depends on the same saturated or unavailable database.

### Q1.5 [M] — Managed Services and Consumption Pricing

**What trade-offs come with using an Azure managed service instead of operating the equivalent software yourself?**

- Compare operational burden, service limits, customizability, lock-in, recovery controls, and cost predictability.
- Contrast consumption pricing with provisioned capacity and commitment discounts; include idle capacity, scale behavior, and workload variability.

### Q1.6 [S] — Shared Responsibility Model

**How does the shared responsibility model change across VMs, managed application platforms, and managed databases?**

- Separate Azure's responsibility for the underlying service from the customer's responsibilities for identity, data, application code, configuration, and access.
- How would you turn the boundary into concrete controls, ownership, and evidence rather than rely on a general statement that “Azure handles security”?

### Q1.7 [S] — REST and API Design

**What makes an HTTP API REST-oriented, and which design properties matter most to a backend service even when it is not fully RESTful?**

- Discuss resource modeling, HTTP semantics, idempotency, status codes, caching, versioning, and compatibility.
- Distinguish architectural constraints from common conventions and explain when pragmatic RPC-style endpoints are appropriate.

### Q1.8 [S] — Infrastructure as Code

**Why should Azure infrastructure be defined as code, and what problems does IaC not solve by itself?**

- Cover repeatability, review, drift detection, policy enforcement, state management, secret handling, and safe changes.
- Explain how you would review, test, preview, and recover from an infrastructure change.

### Q1.9 [S] — Observability Fundamentals

**How do logs, metrics, and distributed traces answer different operational questions?**

- Give an example where each telemetry type is useful and explain their correlation.
- Distinguish observability from simply collecting a large volume of telemetry.

### Q1.10 [L] (Scenario) — Managed-Service Adoption

**Scenario:** A team operates a self-managed component that Azure offers as a managed service. The component is expensive to patch and support, but the team relies on several custom features.

**Question:** How would you decide whether to migrate, retain the current approach, or use a hybrid transition?

- What evidence would you gather about feature parity, reliability, support, cost, skills, and migration risk?
- How would you pilot and sequence the change, define rollback criteria, and measure whether the decision improved outcomes?

### Q1.11 [A] (Scenario) — Enterprise Cloud Adoption

**Scenario:** Multiple business units are adopting Azure independently, leading to inconsistent identity, security, network, and cost controls.

**Question:** How would you establish an enterprise operating model that enables teams to deliver independently while enforcing non-negotiable controls?

- Which controls belong centrally, and which should remain with workload teams?
- How would you measure adoption and effectiveness without turning governance into a manual approval queue?

---

## 2. Azure Global Infrastructure

### Q2.1 [J] — Regions and Geographies

**What are an Azure region and a geography, and why do the distinctions matter for latency, availability, and data residency?**

### Q2.2 [J] — Availability Zones

**What is an Availability Zone, and what must an application do to benefit from zonal resilience?**

- Distinguish service-level zone redundancy from application-level redundancy and zonal placement.
- How would you verify that every critical dependency supports the required zone configuration in the target region?

### Q2.3 [M] — Regional and Global Services

**How do regional and global Azure services differ in deployment, control-plane behavior, data location, and failure scope?**

- Why should a “global” service not automatically be assumed to store or replicate every kind of data globally?

### Q2.4 [M] — Region Selection and Region Pairs

**How would you choose primary and recovery regions for a production workload?**

- Evaluate latency, service availability, capacity, data residency, sovereignty, paired-region behavior, operational distance, and cost.
- Explain why a region pair does not by itself configure or guarantee disaster recovery.

### Q2.5 [S] — Quotas and Capacity

**How do service quotas, regional capacity, and subscription limits affect architecture and deployment planning?**

- Explain how to identify hard limits, request increases early, and plan for scale-out or regional failover capacity.
- What would you do when a recovery region lacks sufficient quota or a required SKU?

### Q2.6 [S] (Scenario) — Availability Target

**Scenario:** A business requires 99.99% availability for a public API, but no failure-domain analysis or dependency SLOs exist.

**Question:** How would you determine whether the target is achievable and design a credible availability strategy?

- Define the measurement window, error budget, user-visible success criteria, and dependency contribution.
- Which zonal, regional, data, and operational capabilities are necessary, and how would you test them?

### Q2.7 [A] (Scenario) — Regional Strategy

**Scenario:** An enterprise wants all applications deployed to the same two regions for consistency, but some workloads have residency restrictions or regional feature dependencies.

**Question:** How would you define a regional strategy with supported exceptions?

- What should be standardized and what evidence should justify an exception?
- How would you periodically validate regional availability, recovery readiness, and compliance?

---

## 3. Resource Hierarchy & Governance

### Q3.1 [J] — Tenant, Subscription, Resource Group, and Resource

**How are a Microsoft Entra tenant, an Azure subscription, a resource group, and an Azure resource related?**

- Explain the boundary each provides for identity, billing, policy, access, and lifecycle.
- Why is a resource group not generally a strong security or organizational boundary on its own?

### Q3.2 [M] — Management Groups and Azure Policy

**How do management groups and Azure Policy help govern subscriptions at scale?**

- Explain policy inheritance and the difference between audit, deny, modify, and deploy-if-not-exists effects.
- How would you manage policy exceptions and avoid unintentionally blocking platform operations?

### Q3.3 [M] — Azure RBAC and Scope

**How does Azure RBAC inheritance work across management groups, subscriptions, resource groups, and resources?**

- Explain the relationship between role definitions, assignments, principals, and scope.
- How would you investigate excessive permissions inherited from a parent scope?

### Q3.4 [M] — Tags and Naming Standards

**What should Azure naming and tagging standards accomplish, and how would you enforce them?**

- Cover ownership, environment, application, cost attribution, data classification, and lifecycle metadata.
- Explain the limitations of tags, including that tags do not themselves enforce access control or reliably establish ownership.

### Q3.5 [S] (Scenario) — Subscription Boundaries

**Scenario:** Production, non-production, networking, and shared services are deployed into one subscription used by many teams.

**Question:** How would you decide whether to split subscriptions, and how would you migrate without disrupting shared dependencies?

- Consider blast radius, quotas, billing, policy, environment isolation, networking, delegated ownership, and operational overhead.
- Which resources should be centrally managed, and which should be owned by workload teams?

### Q3.6 [L] (Scenario) — Enterprise Resource Organization

**Scenario:** An enterprise is expanding through acquisitions and has inconsistent tenants, subscriptions, policies, and ownership models.

**Question:** How would you design a target resource hierarchy and a pragmatic transition plan?

- Explain when multiple tenants are justified and why tenants should not be split merely to mirror every business unit.
- How would you handle legacy subscriptions, cross-tenant access, regulatory boundaries, and policy migration?

### Q3.7 [A] — Governance Effectiveness

**How would you measure whether Azure governance is improving security and delivery rather than only increasing policy compliance?**

- Define leading and lagging indicators such as policy drift, exception age, privileged access, deployment lead time, incident rates, and remediation time.
- How would you make exceptions time-bound, owned, risk-assessed, and reviewable?

---

## 4. Identity & Access Fundamentals

### Q4.1 [J] — Microsoft Entra ID

**What is Microsoft Entra ID, and how does it differ from on-premises Active Directory Domain Services?**

- Distinguish cloud identity and access management from domain services such as LDAP, Kerberos, and Group Policy.

### Q4.2 [J] — Users, Groups, Applications, and Service Principals

**How do users, groups, app registrations, service principals, and managed identities differ?**

- Explain which objects represent an application definition, a tenant-local application identity, and an identity used by an Azure workload.

### Q4.3 [M] — Azure RBAC and Least Privilege

**How do Azure RBAC, role assignments, scopes, and least privilege work together?**

- Distinguish Azure resource authorization from application-level authorization and Microsoft Entra directory roles.
- How would you determine whether a workload needs Reader, a service-specific data role, or a broader management role?

### Q4.4 [M] — Managed Identities

**How do system-assigned and user-assigned managed identities differ, and when would you use each?**

- Discuss lifecycle, reuse across resources, permissions, deployment independence, and blast radius.
- Explain why managed identity removes application-managed credentials but does not remove the need to authorize the identity correctly.

### Q4.5 [S] — Workload Federation and Secrets

**When should a workload use managed identity, workload identity federation, or a service principal credential?**

- Compare Azure-hosted workloads, external CI/CD systems, local development, and workloads outside Azure.
- Explain token audience, trust configuration, credential lifetime, rotation, and how to avoid introducing a new long-lived secret during migration.

### Q4.6 [S] — MFA, Conditional Access, and Privileged Access

**How do multifactor authentication, Conditional Access, Privileged Identity Management, and emergency access accounts support workforce identity security?**

- Distinguish human sign-in controls from service-to-service authentication.
- How would you design and test emergency access without making it a routine bypass?

### Q4.7 [S] (Scenario) — Secret-to-Identity Migration

**Scenario:** A web application uses a client secret to access Key Vault and Storage. The secret is stored in deployment variables and must be rotated manually.

**Question:** How would you migrate to managed identity and verify the resulting permissions?

- Include role/data-plane authorization, deployment changes, local-development credentials, audit evidence, and rollback.
- How would you detect and revoke the old credential safely?

### Q4.8 [L] (Scenario) — Workforce, Customer, and Workload Identity

**Scenario:** A SaaS platform serves employees, customers, partner organizations, and background services across multiple tenants.

**Question:** How would you separate and govern workforce identity, customer identity, and workload identity?

- Discuss Microsoft Entra External ID or other fit-for-purpose customer identity options, federation, tenant isolation, token validation, and application authorization.
- How would you support cross-tenant administration without granting broad standing access?

### Q4.9 [A] — Identity Governance

**What identity standards would you establish across an enterprise, and how would you measure whether they reduce risk?**

- Cover privileged access, managed identities, federation, access reviews, service-principal inventory, credential age, and detection of unused identities.
- Where should teams retain choice, and what should be a mandatory control?

---

## 5. Compute Options & Selection

### Q5.1 [J] — Azure Compute Overview

**What are the principal differences between Azure App Service, Azure Functions, Azure Container Apps, Azure Kubernetes Service, and virtual machines?**

- Compare the deployment unit, scaling model, runtime control, networking, operational responsibility, and suitable workload patterns.

### Q5.2 [M] — Selecting a Hosting Model

**How would you select a hosting model for a continuously running ASP.NET Core API, event-driven background worker, scheduled job, and specialized legacy process?**

- Use workload shape, latency, scaling, networking, runtime requirements, operations skills, and total cost rather than a platform preference.
- What evidence would make you reject a seemingly cheaper consumption option?

### Q5.3 [S] — When AKS Is Justified

**Which concrete requirements can justify AKS over App Service or Container Apps, and what operational capabilities must the organization be ready to own?**

- Consider Kubernetes APIs, scheduling control, custom operators, networking, service mesh, workload density, portability, and platform-team maturity.
- How would you distinguish an actual requirement from “Kubernetes is our enterprise standard”?

### Q5.4 [S] (Scenario) — Variable Traffic

**Scenario:** An API receives brief, unpredictable traffic spikes. The team is considering App Service, Container Apps, Functions, and AKS based only on estimated monthly compute cost.

**Question:** How would you compare the options using realistic load and cost measurements?

- Include cold starts, scale-out speed, minimum capacity, request duration, downstream limits, and the cost of idle capacity.
- Define a representative test and identify the latency and error-rate thresholds that matter.

### Q5.5 [L] (Scenario) — Product Compute Strategy

**Scenario:** A product contains a public API, asynchronous workers, scheduled reconciliation, and a long-running specialized service.

**Question:** How would you select and operate multiple compute models without fragmenting the platform unnecessarily?

- Identify common deployment, identity, logging, networking, and policy requirements that can be standardized.
- How would you manage cross-platform skills, cost attribution, and the lifecycle of legacy hosting choices?

### Q5.6 [A] — Enterprise Compute Standards

**How would you define a compute decision framework that allows exceptions while preventing teams from selecting platforms without considering operational ownership?**

- What evidence belongs in an architecture decision record?
- How would standards evolve as Azure capabilities, costs, and team maturity change?

---

## 6. App Service

### Q6.1 [J] — App Service Plan and Web App

**What is an App Service plan, and how does it relate to one or more Web Apps?**

- Explain shared plan capacity and why noisy neighbors can affect applications that share a plan.

### Q6.2 [M] — Scaling and Autoscale

**How do scale-up, scale-out, autoscale, and per-app scaling differ in App Service?**

- Which metrics or workload signals would you use, and how would you account for scale-out delay and downstream capacity?

### Q6.3 [M] — Deployment Slots

**How do deployment slots and slot swaps support safer App Service releases?**

- Explain slot-specific settings, pre-swap warm-up, configuration validation, sticky connection strings, and swap-back limitations.
- Which database and external side effects cannot be undone by swapping code back?

### Q6.4 [S] — Health Checks and Availability

**How should App Service Health Check, application readiness, and platform availability be used together?**

- Distinguish a process being alive from being able to serve useful traffic.
- What failure can occur if a health endpoint depends on every downstream service or reports an unhealthy state too aggressively?

### Q6.5 [S] — Always On and Warm-Up

**What do Always On and application warm-up achieve, and what do they not guarantee?**

- Discuss plan support, idle behavior, initialization, cache priming, readiness probes, and first-request latency.

### Q6.6 [S] (Scenario) — Intermittent 503 Responses

**Scenario:** An ASP.NET Core API on App Service returns intermittent 503 responses during traffic spikes, while average CPU usage looks acceptable.

**Question:** How would you isolate platform capacity, worker restarts, health-check behavior, thread or connection pressure, and downstream saturation?

- Which metrics, logs, dependency traces, and scale history would you correlate?
- What would you change first, and how would you establish that the root cause—not just the symptom—was resolved?

### Q6.7 [S] (Scenario) — Unsafe Slot Swap

**Scenario:** After a slot swap, the staging slot begins using the production database connection string.

**Question:** How would you contain the incident and redesign slot configuration and release validation?

- Identify which settings should remain with a slot and how to test configuration before the swap.
- How would you handle irreversible database changes and unintended writes during rollback?

### Q6.8 [L] — Production App Service Baseline

**What baseline would you define for a production App Service workload, and which settings would remain workload-specific?**

- Cover plan and SKU selection, zonal options where available, private access, identity, slots, autoscale, health checks, diagnostics, and deployment gates.
- How would you handle workloads that need an App Service Environment, unusual networking, or different availability targets?

---

## 7. Azure Functions

### Q7.1 [J] — Triggers, Bindings, and Function Apps

**What are a trigger, an input/output binding, a function, and a Function App?**

- Explain how triggers connect a function to an event source and why binding behavior depends on the extension and hosting model.

### Q7.2 [M] — Hosting Plans and Scaling

**How do the Azure Functions hosting options differ in scale behavior, networking, warm capacity, execution constraints, and pricing?**

- Include Flex Consumption, Premium, Dedicated/App Service, and applicable container-based hosting; verify current regional and runtime support before making a recommendation.
- How would you compare a consumption model with keeping instances warm for latency-sensitive workloads?

### Q7.3 [M] — Stateless Execution and Long-Running Work

**Why should ordinary Functions invocations avoid relying on in-memory state, and how should work that exceeds an HTTP response window be designed?**

- Consider durable state, queue-based offloading, Durable Functions, cancellation, and client-visible operation status.

### Q7.4 [S] — Delivery and Concurrency Semantics

**How do trigger type, concurrency settings, batch size, checkpoints, retries, and host scale-out affect processing guarantees?**

- Avoid describing all Functions triggers as having identical at-least-once, ordering, or retry behavior.
- How would you keep an increased concurrency setting from overwhelming a database or third-party API?

### Q7.5 [S] — Cold Starts and Scale Latency

**What causes cold-start or scale-out latency in Functions, and which mitigations fit different latency and cost requirements?**

- Compare always-ready or prewarmed capacity, plan choice, initialization work, dependency reuse, and queue buffering.

### Q7.6 [S] (Scenario) — Timeout with Fast Computation

**Scenario:** A Function's own computation is quick, but the invocation times out intermittently.

**Question:** How would you isolate time spent in trigger acquisition, extension code, DNS/networking, authentication, downstream calls, and retries?

- Which invocation, dependency, host, and platform telemetry would you correlate?
- How would you validate cancellation propagation, connection reuse, timeout budgets, and trigger-specific behavior?

### Q7.7 [S] (Scenario) — Scale-Out Exhausts SQL Connections

**Scenario:** A queue-triggered Function scales out quickly and exhausts Azure SQL connections, even though each invocation performs only a small query.

**Question:** How would you constrain effective concurrency and protect SQL while preserving acceptable queue-drain time?

- Consider host-level settings, per-instance concurrency, connection pooling, transaction duration, batch size, and maximum scale.
- How would you load-test both normal arrivals and recovery from a backlog?

### Q7.8 [S] — Durable Functions Replay

**What makes a Durable Functions orchestrator deterministic, and how should it handle time, randomness, network calls, and shared mutable state?**

- Explain replay and why nondeterministic work generally belongs in activities or supported orchestration APIs.
- How would you evolve orchestrator code while existing instances remain in progress?

### Q7.9 [L] (Scenario) — Reliable Event-Driven Processing

**Scenario:** Several teams build Functions triggered by queues, timers, and event streams, but retries and duplicate handling differ widely.

**Question:** What production patterns would you standardize, and where must behavior remain trigger-specific?

- Cover idempotency, retries, dead-letter handling, poison messages, checkpointing, observability, cancellation, and replay testing.
- Which failure-injection tests should be part of release readiness?

### Q7.10 [A] — Functions Platform Governance

**How would you govern Functions across an enterprise without imposing one hosting plan or concurrency setting on every workload?**

- Define mandatory security/telemetry defaults and evidence-based exceptions for latency, networking, runtime, and cost.

---

## 8. Containers on Azure

### Q8.1 [J] — ACR and Container Images

**What is Azure Container Registry, and how do image tags, digests, and image versions differ?**

- Why is an immutable digest safer for promotion than relying on a mutable tag such as `latest`?

### Q8.2 [M] — Container Apps Environment and Ingress

**What are a Container Apps environment, ingress, revision, replica, and scale rule?**

- Explain the role of internal/external ingress and how networking and environment configuration affect reachability.

### Q8.3 [M] — Scaling to Zero

**How does scale-to-zero work in Azure Container Apps, and what latency, cost, and reliability trade-offs follow?**

- Discuss minimum replicas, KEDA-backed event scaling, startup cost, concurrency, and downstream protection.

### Q8.4 [S] — Revisions and Traffic Splitting

**How do Container Apps revisions, revision modes, traffic weights, and rollback differ from App Service deployment slots?**

- Explain how to verify that the intended revision receives traffic and how to keep old and new versions compatible with the same data model.

### Q8.5 [S] (Scenario) — Revision Receives No Traffic

**Scenario:** A new Container Apps revision starts, but the application receives no requests.

**Question:** How would you distinguish an ingress or target-port problem from failed probes, traffic weights, authorization, or a startup failure?

- Which console logs, replica status, revision settings, DNS, and request evidence would you inspect?
- What release gate would catch the defect before shifting production traffic?

### Q8.6 [S] — Protecting Downstream Services

**How would you configure Container Apps scaling so that rapid replica growth does not overwhelm a database, API, or message broker?**

- Discuss concurrency, maximum replicas, queue lag, per-replica connection pools, and bounded work in progress.

### Q8.7 [L] — Production Container Apps Baseline

**What would you standardize for Container Apps ingress, identity, secrets, health probes, scaling, telemetry, revision rollout, and rollback?**

- Which settings should be determined by workload SLOs and measured tests rather than a shared default?

### Q8.8 [A] — Container Platform Choice

**How would you decide when Container Apps is sufficient and when an enterprise needs AKS, while keeping the operational burden explicit?**

- Include skills, platform ownership, multi-tenancy, networking, scheduling needs, policy, cost, and the exit/migration strategy.

---

## 9. Azure Kubernetes Service

### Q9.1 [J] — Kubernetes and AKS

**What does AKS manage for you, and which Kubernetes and application operations remain your responsibility?**

- Distinguish the managed control plane from node pools, workload configuration, networking, security, upgrades, and cluster operations.

### Q9.2 [M] — Workload Primitives

**How do pods, Deployments, Services, Ingress, namespaces, and node pools work together in an AKS-hosted application?**

- Explain why a namespace is not by itself a strong security boundary without appropriate policy and network controls.

### Q9.3 [S] — Production Operations

**What makes an AKS workload production-ready beyond having healthy pods?**

- Cover resource requests/limits, probes, disruption budgets, autoscaling, cluster/node upgrades, secret handling, network policy, observability, and recovery.

### Q9.4 [S] (Scenario) — Over-Engineered Kubernetes Proposal

**Scenario:** A small API estate is proposed for AKS, but the team has no cluster operations experience and no Kubernetes-specific requirement.

**Question:** How would you challenge the proposal and compare App Service or Container Apps fairly?

- Which requirements would justify taking on AKS, and what operational ownership must be funded?
- What measured evidence or future threshold would trigger reconsideration?

### Q9.5 [L] — Enterprise Kubernetes Adoption

**How would you govern AKS clusters, tenant isolation, upgrades, add-ons, network policy, workload identity, image policy, and platform ownership across teams?**

- How would you avoid a single cluster becoming either a shared blast-radius risk or a bottleneck for every team?

---

## 10. Storage Services

### Q10.1 [J] — Azure Storage Services

**How do Blob Storage, Azure Files, Queue Storage, Table Storage, and managed disks differ in their data model and access pattern?**

- Match each service to object, shared-file, message, key/attribute, or block-device requirements.

### Q10.2 [M] — Storage Selection

**How would you select a storage service based on access pattern, protocol, latency, throughput, consistency, retention, and recovery requirements?**

- Explain why “all data can be put in Blob Storage” is not a sufficient design argument.

### Q10.3 [M] — Redundancy and Recovery

**How do LRS, ZRS, GRS, and GZRS differ, and what do replication choices mean for recovery?**

- Distinguish redundancy from backup, point-in-time recovery, and application-level consistency.
- How would you determine whether replication meets the workload's RPO and RTO?

### Q10.4 [S] (Scenario) — Shared Files

**Scenario:** Several application instances and VMs need to access the same shared file tree using a filesystem protocol.

**Question:** Would you choose Azure Files, Blob Storage, or managed disks, and what constraints would decide?

- Discuss SMB/NFS support, identity integration, throughput, locking semantics, mount requirements, network reachability, and cost.

### Q10.5 [L] — Storage Architecture

**How would you design storage for user uploads, generated reports, transactional data, application state, and audit records?**

- Explain lifecycle, immutability, encryption, access tiers, data classification, backup/restore, and ownership boundaries.

---

## 11. Blob Storage

### Q11.1 [J] — Containers, Blobs, and Virtual Directories

**What are storage containers and blobs, and why are apparent folders usually virtual prefixes rather than real directories?**

### Q11.2 [M] — Access Tiers and Lifecycle

**How do Blob access tiers, lifecycle-management rules, and rehydration considerations affect cost and latency?**

- How would you prevent a lifecycle rule from moving data that is subject to a retention or retrieval requirement?

### Q11.3 [M] — Versioning, Soft Delete, and Immutability

**How do versioning, soft delete, snapshots, and immutable storage protect different failure modes?**

- Explain what these features do not protect against and how restore procedures should be tested.

### Q11.4 [S] — SAS Design

**How do service SAS, account SAS, and user delegation SAS differ, and what determines whether a SAS is appropriately scoped?**

- Discuss permissions, resource scope, expiry, stored access policies where applicable, revocation limits, and the risk of leaked URLs.

### Q11.5 [S] (Scenario) — Direct Browser Uploads

**Scenario:** Large browser uploads pass through an ASP.NET Core API, consuming application bandwidth and memory.

**Question:** How would you design a secure direct-to-Blob upload flow?

- Cover short-lived scoped authorization, upload size/type validation, untrusted content scanning, completion callbacks, and cleanup of abandoned uploads.
- How would you prevent users from choosing another user's destination blob or treating an uploaded object as trusted before validation?

### Q11.6 [S] (Scenario) — Leaked SAS

**Scenario:** An overly broad SAS URL is leaked and private documents are downloaded.

**Question:** How would you contain the exposure, assess access, and change the authorization design?

- Explain what can and cannot be revoked immediately for the specific SAS mechanism used.
- How would you use least privilege, short expiry, managed identity, logging, and private access to reduce future risk?

### Q11.7 [L] — Blob Production Standards

**What Blob Storage access, network, lifecycle, upload, malware-scanning, retention, and recovery controls would you standardize?**

- Which controls are mandatory for all data, and which depend on classification or business requirements?

---

## 12. Database Options & Selection

### Q12.1 [J] — Azure Database Choices

**What are the main differences among Azure SQL Database, Azure Database for PostgreSQL, Azure Cosmos DB, and Azure Managed Redis?**

- Compare relational transactions, document/key-value access, global distribution, query requirements, and cache use cases.

### Q12.2 [M] — Relational versus Document Data

**How would you decide whether a workload belongs in a relational database or a document database?**

- Discuss transaction boundaries, relationships, constraints, query patterns, schema evolution, partitioning, and consistency.
- Why is “schema-less” not the same as “no data-model design required”?

### Q12.3 [M] — Database versus Cache

**When should data be stored in a system of record, a cache, or both?**

- Explain durability, invalidation, staleness, cache rebuild, and why a cache usually should not silently become the source of truth.

### Q12.4 [S] (Scenario) — Global Low-Latency Workload

**Scenario:** A service needs low-latency reads in several regions and has important transactional writes.

**Question:** Which database options would you evaluate, and how would consistency, write locality, data residency, and conflict handling affect the choice?

- What access-pattern and latency measurements would you need before choosing?
- How would you avoid selecting a globally distributed database solely because the application is deployed globally?

### Q12.5 [L] — Polyglot Data Strategy

**How would you assign data to different stores in a web application without creating unnecessary distributed transactions and operational sprawl?**

- Cover bounded contexts, ownership, cross-store consistency, backup, governance, observability, and team capability.

---

## 13. Azure SQL Database

### Q13.1 [J] — Service and Compute Tiers

**How do Azure SQL Database service tiers and compute models affect performance, scaling, availability, and billing?**

- Distinguish General Purpose, Business Critical, and other applicable offerings at the level needed to explain their architectural trade-offs; verify current SKU capabilities before deployment.

### Q13.2 [M] — High Availability and Recovery

**How do zone redundancy, automated backups, point-in-time restore, geo-replication, and failover groups address different failure and recovery needs?**

- Distinguish HA from regional DR and replication from backup.
- How would you test RPO, RTO, failover, failback, and restoration of accidental data changes?

### Q13.3 [M] — Connection Pooling

**How does client-side SQL connection pooling work, and how can an application exhaust connection capacity even when database CPU is low?**

- Explain pool fragmentation from differing connection strings, long-held connections, transaction lifetime, concurrency, and per-process pools.
- Why is creating and disposing a logical `SqlConnection` per unit of work often compatible with pooling, while leaking open connections is not?

### Q13.4 [S] — Query Performance Diagnostics

**How would you use Query Store, execution plans, wait statistics, query metrics, and resource utilization to diagnose slow SQL requests?**

- Distinguish CPU-bound queries from blocking, I/O, memory grants, connection waits, and application-side queuing.
- How would you establish that an index or query rewrite helps representative production-like workloads?

### Q13.5 [S] (Scenario) — Pool Exhaustion

**Scenario:** Azure SQL CPU is low, but the application reports connection timeouts and pool exhaustion.

**Question:** How would you isolate connection leaks, slow queries, long transactions, excess parallelism, and connection-string pool fragmentation?

- Which application counters, traces, and SQL-side observations would you gather?
- What is the safest way to relieve pressure while preserving evidence for root cause?

### Q13.6 [S] (Scenario) — Stale Reads from a Secondary

**Scenario:** A request writes to a primary database and immediately reads from a geo-replicated secondary, occasionally observing older data.

**Question:** How would you choose read routing and consistency behavior for this workload?

- Explain asynchronous replication lag and read-after-write requirements.
- Which reads may tolerate staleness, and how would you keep correctness-sensitive reads on an appropriate endpoint?

### Q13.7 [S] (Scenario) — Failover with Persistent Errors

**Scenario:** A failover group changes regions, but application errors continue after the new primary is available.

**Question:** How would you examine DNS caching, client pools, retry policy, connection recovery, authentication, and transaction idempotency?

- How would you distinguish a transient reconnect delay from an incorrect connection target or a non-retryable application failure?

### Q13.8 [S] — Schema Evolution

**How would you deploy a backward-compatible database schema change when old and new application versions may run simultaneously?**

- Explain expand-and-contract, dual-read/write risks, backfills, lock duration, deployment ordering, and rollback limits.
- How would you handle a migration that cannot be reversed after new code writes the new format?

### Q13.9 [L] — Production SQL Architecture

**How would you design Azure SQL capacity, availability, monitoring, connection management, migration controls, and recovery testing for a critical workload?**

- How would you balance performance, resilience, and cost using measured workload data?
- Which service limits are SKU-specific and must be verified rather than assumed?

---

## 14. Azure Database for PostgreSQL

### Q14.1 [J] — Flexible Server

**What is Azure Database for PostgreSQL Flexible Server, and what responsibilities remain with the application and database teams?**

- Cover managed infrastructure and patching alongside schema, query design, access, backups, performance, and compatibility responsibilities.
- If migrating a legacy Single Server deployment, what service differences and migration risks would you assess?

### Q14.2 [M] — High Availability and Replicas

**How do Flexible Server high availability, read replicas, backups, and point-in-time restore differ?**

- Distinguish same-zone and zone-redundant HA from read scaling and regional DR.
- Explain what synchronous or asynchronous replication means for latency, consistency, and recovery.

### Q14.3 [S] — Connection Pooling

**When is PgBouncer useful with Azure Database for PostgreSQL, and what application/database behavior must be checked before enabling transaction pooling?**

- Discuss connection count, transaction scope, prepared statements, session state, timeouts, and pool sizing.

### Q14.4 [S] (Scenario) — Read-Heavy PostgreSQL Workload

**Scenario:** A PostgreSQL service has high read traffic and the primary is experiencing elevated latency.

**Question:** How would you decide among query/index tuning, cache use, read replicas, and vertical scaling?

- What consistency lag and routing behavior would be acceptable?
- How would you ensure that added replicas actually remove the bottleneck rather than move it?

### Q14.5 [S] (Scenario) — On-Premises Migration

**Scenario:** An on-premises PostgreSQL database is being migrated to Flexible Server with a strict outage limit.

**Question:** How would you assess compatibility, extensions, authentication, networking, data transfer, replication, and cutover risk?

- How would you rehearse the migration and measure replication lag and cutover readiness?
- What is the rollback plan if writes have already started on the target?

### Q14.6 [L] — Production PostgreSQL Baseline

**What would you standardize for PostgreSQL HA, backup and restore, connection pooling, monitoring, upgrades, security, and schema deployment?**

- Which choices depend on region, compute tier, extensions, workload profile, and required availability?

---

## 15. Azure Cosmos DB

### Q15.1 [J] — Containers, Items, and Partition Keys

**What are a Cosmos DB database, container, item, logical partition, and physical partition, and how does the partition key affect data distribution?**

- Explain why a partition key is difficult to change later and how cardinality, access patterns, item size, and hot keys influence the design.

### Q15.2 [M] — Request Units and Throughput

**What is a Request Unit (RU), how is consumption affected by reads, writes, indexing, and queries, and how is throughput provisioned or autoscaled?**

- How would you establish a per-operation cost budget from representative measurements?

### Q15.3 [M] — Consistency Levels

**How do Cosmos DB consistency levels differ, and how would you select one for a user-facing application?**

- Discuss consistency, latency, availability, session tokens, multi-region replication, and business-level read-after-write requirements.

### Q15.4 [S] — Point Reads, Queries, and Indexes

**Why is a point read usually more efficient than a query, and how do indexing policies and partition scope affect RU consumption?**

- Explain when cross-partition fan-out is acceptable and how to measure the cost of the actual query shape.

### Q15.5 [S] — Optimistic Concurrency

**How do ETags and conditional writes prevent lost updates in Cosmos DB?**

- Explain conflict detection and retry/re-read logic; distinguish optimistic concurrency from multi-region conflict resolution.

### Q15.6 [S] (Scenario) — 429 Responses and Hot Partitions

**Scenario:** Cosmos DB returns frequent 429 throttling responses even though total account throughput seems sufficient on average.

**Question:** How would you distinguish insufficient provisioned throughput from hot logical partitions, bursty traffic, query fan-out, and uneven request distribution?

- Which per-partition, normalized RU, retry-after, and operation-level metrics would you inspect?
- When would you tune partitioning or queries instead of simply buying more throughput?

### Q15.7 [S] (Scenario) — Lost Updates

**Scenario:** Two services read the same item, modify different fields, and overwrite each other's changes.

**Question:** How would you redesign the update flow to prevent silent lost updates?

- Discuss ETag conditional writes, patch operations, server-side operations, retry semantics, and domain-level conflict resolution.

### Q15.8 [S] — Change Feed and Global Distribution

**How does the change feed support downstream processing, and how do multi-region writes introduce conflict and ordering considerations?**

- Discuss checkpointing, idempotent consumers, partition-bound ordering, conflict-resolution policy, and replay/reprocessing.
- When could separate read models or a global secondary-index design alternative be preferable to cross-partition queries?

### Q15.9 [L] — Production Cosmos DB Design

**How would you design and validate partitioning, throughput, consistency, indexing, multi-region behavior, backup, and cost for a high-scale workload?**

- Which workload tests would expose hot partitions and unexpected RU costs before launch?
- How would you make data-model changes when the original partition key becomes unsuitable?

---

## 16. Azure Managed Redis & Caching

### Q16.1 [J] — Cache Fundamentals

**What problems does a cache solve, and what new failure modes does it introduce?**

- Discuss latency, database load, staleness, eviction, data loss, stampedes, and cache dependency outages.

### Q16.2 [M] — Cache-Aside and Invalidation

**How does cache-aside work, and how would you manage expiration and invalidation after a write?**

- Explain stale data, race conditions, TTL jitter, versioned keys, and why invalidation often becomes harder than retrieval.

### Q16.3 [S] — Stampede and Failure Behavior

**What is a cache stampede, and how would you limit the impact of a cold cache or Redis outage?**

- Compare request coalescing, early refresh, jitter, bounded fallback to the source, and circuit breaking.
- How would you avoid causing a database stampede when the cache is unavailable?

### Q16.4 [S] — Session State

**What trade-offs arise when session state is stored in Redis rather than in-process memory or a durable database?**

- Discuss scale-out, serialization, expiry, failover, session affinity, consistency, and whether losing the cache is acceptable.

### Q16.5 [S] — Azure Managed Redis Selection and Migration

**How would you assess Azure Managed Redis for a workload, including compatibility and migration from an existing Azure Cache for Redis deployment?**

- Compare latency, throughput, memory and eviction behavior, clustering, availability, networking, SKU/region availability, and cost.
- How would you test client compatibility, data transition, cutover, rollback, and cache warm-up?

### Q16.6 [L] — Caching Strategy

**What should a web platform cache, what should it avoid caching, and how should teams define freshness and failure expectations?**

- Include data classification, tenant isolation, invalidation ownership, stampede protection, metrics, and unit economics.

---

## 17. Networking Fundamentals

### Q17.1 [J] — VNets, Subnets, NSGs, and Routes

**How do VNets, subnets, Network Security Groups, route tables, and effective routes work together?**

- Explain why a permitted NSG rule does not guarantee connectivity if the route or destination service is wrong.

### Q17.2 [M] — Public IP, NAT Gateway, and Outbound Access

**How do public IP addresses and NAT Gateway affect inbound and outbound connectivity?**

- Explain SNAT and why outbound connectivity assumptions should be explicit for App Service, Functions, containers, and VMs.

### Q17.3 [M] — Private Endpoint versus Service Endpoint

**How do Private Link private endpoints and service endpoints differ in addressing, routing, security boundaries, and DNS behavior?**

- Explain that a private endpoint does not necessarily disable the service's public endpoint; public network access must be controlled separately.

### Q17.4 [S] — VNet Integration versus Private Endpoint

**How does App Service VNet Integration differ from an inbound Private Endpoint, and when might an application need both?**

- Trace outbound access from the app to private resources and inbound access from a VNet/client to the app.

### Q17.5 [S] — Private DNS

**How should private DNS zones and links be designed so that applications resolve Private Link endpoints correctly across VNets and hybrid networks?**

- Include private DNS zone groups where applicable, custom DNS forwarders, peering, on-premises resolution, and split-horizon behavior.

### Q17.6 [S] (Scenario) — Incorrect Private Endpoint Resolution

**Scenario:** A service resolves a storage or database hostname to its public address from a workload that should use a Private Endpoint.

**Question:** How would you trace the lookup path and determine whether the problem is the client resolver, zone link, record, forwarding configuration, or endpoint setup?

- How would you verify connectivity and confirm that the application is using the intended private path?

### Q17.7 [S] (Scenario) — Outbound Connection Exhaustion

**Scenario:** Cloud clients intermittently fail to make outbound connections during bursts.

**Question:** How would you distinguish SNAT port exhaustion, socket churn, DNS problems, ephemeral-port pressure, and downstream throttling?

- Evaluate connection reuse, NAT Gateway, private endpoints, service-specific outbound behavior, and connection lifetime.
- What telemetry or controlled test would validate the suspected cause?

### Q17.8 [L] — Web Application Network Design

**How would you design network segmentation, private access, DNS, egress, and on-premises connectivity for a production web application?**

- How would you balance centralized firewall control against latency, availability, and operational complexity?

---

## 18. Traffic & Edge Services

### Q18.1 [J] — Azure Traffic Services

**What are the different roles of Azure Front Door, Application Gateway, Azure Load Balancer, and Azure DNS?**

- Distinguish global HTTP/S routing and edge capabilities from regional layer-7 routing and layer-4 load balancing.

### Q18.2 [M] — Front Door versus Application Gateway

**How would you choose between Front Door and Application Gateway, and when would a workload use both?**

- Compare global versus regional scope, origin reachability, WAF, TLS, path routing, health probes, private origins, and multi-region failover.

### Q18.3 [S] — WAF and TLS Termination

**Where should TLS terminate, and how should encryption, certificate validation, and WAF controls be applied across the request path?**

- Explain that TLS termination at the edge does not automatically encrypt traffic from the edge to the origin.
- How would you handle host headers, origin authentication, certificate renewal, and direct-origin bypass?

### Q18.4 [S] (Scenario) — Unhealthy Origin or 502

**Scenario:** Front Door marks an origin unhealthy even though direct requests succeed, or Application Gateway returns 502 for apparently healthy instances.

**Question:** How would you investigate probe path, host header, backend protocol, certificate chain, DNS, routing, timeout, and origin firewall settings?

- What evidence would distinguish an application failure from a probe/configuration mismatch?

### Q18.5 [S] — Cache Correctness for Static Assets

**How would you configure edge caching for static assets without serving stale or user-specific content after deployment?**

- Discuss immutable versioned filenames, cache-control headers, purge behavior, and why personalized responses should not be cached indiscriminately.

### Q18.6 [L] — Multi-Region Traffic Architecture

**How would you design global traffic routing and regional failover for a web application?**

- Include origin health, failover conditions, capacity in the surviving region, DNS/caching effects, stateful dependencies, and failback testing.

---

## 19. API Management

### Q19.1 [J] — APIs, Operations, Products, and Subscriptions

**How do APIs, operations, products, and subscriptions relate in Azure API Management?**

- Explain how products package API access and why an APIM subscription key should not be treated as end-user authentication.

### Q19.2 [M] — Policies

**How do API Management policies work, and where can they execute in the request/response pipeline?**

- Discuss policy scope and inheritance, order of execution, transformations, reusable fragments, and debugging policy failures.

### Q19.3 [S] — JWT Validation

**How would you configure APIM to validate access tokens issued by Microsoft Entra ID or another trusted identity provider?**

- Cover issuer, audience, signing keys, token expiry, scopes/roles, and identity-provider metadata updates.
- Explain why token validation at the gateway does not replace authorization checks in the backend.

### Q19.4 [S] — Rate Limits, Quotas, and Caching

**How do rate limits, quotas, and response caching differ in APIM, and what risks arise from applying them at the wrong scope?**

- Consider caller identity, distributed enforcement, retries, burst capacity, cache keys, and personalized data.

### Q19.5 [S] (Scenario) — Subscription Key Used as Authentication

**Scenario:** A backend trusts the presence of an APIM subscription key as proof of the caller's identity and authorization.

**Question:** How would you redesign authentication and authorization across the gateway and backend?

- How would you validate user or client identity, enforce scopes/roles, protect the origin from direct access, and avoid leaking keys?

### Q19.6 [L] — APIM Platform Design

**How would you standardize API onboarding, versioning, policy reuse, security, telemetry, rate limiting, and deprecation across a platform?**

- Which policies belong globally, to a product, or to a specific API?
- How would you handle workload-specific requirements without creating unreviewable policy sprawl?

---

## 20. Messaging & Events

### Q20.1 [J] — Azure Messaging Services

**How do Azure Service Bus, Event Grid, Event Hubs, and Queue Storage differ in their primary purpose and delivery model?**

- Distinguish enterprise messaging, event notification/routing, high-throughput event streaming, and simple storage-backed queues.

### Q20.2 [M] — Queues, Pub/Sub, and Event Streams

**How do point-to-point queues, publish-subscribe messaging, event notifications, and append-oriented event streams differ?**

- Compare consumer independence, retention, replay, ordering, throughput, fan-out, and message settlement.

### Q20.3 [S] — Service Selection

**How would you select an Azure messaging service for commands, domain events, integration events, telemetry streams, and resource-change notifications?**

- State the requirements that determine ordering, filtering, replay, retention, duplicate handling, throughput, and transactional needs.
- What assumptions would you verify against the actual service tier and trigger/SDK behavior?

### Q20.4 [S] (Scenario) — Ordering Requirement

**Scenario:** A business process requires updates for the same order to be processed in sequence, while different orders should be processed concurrently.

**Question:** Which messaging features and partition/session strategy would you choose, and what throughput trade-offs would follow?

- How would you handle poison messages, retries, and a single slow order blocking progress?

### Q20.5 [L] — Messaging Architecture

**How would you design reliable asynchronous communication across services, including ownership of contracts, retry policy, idempotency, schema evolution, and observability?**

- How would you distinguish a command that requests work from an event that records something that already happened?

---

## 21. Service Bus

### Q21.1 [J] — Queues, Topics, and Subscriptions

**How do Service Bus queues, topics, and subscriptions differ, and when would each be appropriate?**

- Explain competing consumers versus independent subscriber workflows and subscription filters.

### Q21.2 [M] — Peek-Lock and Settlement

**How does Peek-Lock receive mode work, and what happens when a message is completed, abandoned, deferred, or its lock expires?**

- Explain why a lock does not guarantee that a message's business operation executes exactly once.

### Q21.3 [M] — Dead-Lettering and Duplicate Detection

**What causes a Service Bus message to enter a dead-letter queue, and how does broker duplicate detection differ from consumer idempotency?**

- Discuss delivery count, dead-letter reasons, duplicate detection window and identifiers, replay safety, and operator ownership.

### Q21.4 [S] — Sessions and Ordering

**How do Service Bus sessions support ordered processing, and what constraints do they introduce?**

- Explain session identifiers, session locks, per-session concurrency, and why global ordering usually limits throughput.

### Q21.5 [S] (Scenario) — Duplicate Payment

**Scenario:** A consumer processes the same payment message twice. The first processing attempt may have committed its database transaction before the acknowledgement was lost.

**Question:** How would you prevent duplicate business effects and distinguish redelivery from a producer sending the same command again?

- Discuss idempotency keys, unique constraints, inbox records, transaction boundaries, lock renewal, settlement, and downstream provider idempotency.

### Q21.6 [S] (Scenario) — Dead-Letter Backlog

**Scenario:** A dead-letter queue grows for hours without an alert, and operators cannot tell whether messages are safe to replay.

**Question:** What telemetry, alerting, inspection, ownership, and replay workflow would you implement?

- How would you avoid blindly replaying poison messages or duplicating irreversible side effects?

### Q21.7 [L] — Production Service Bus Baseline

**What would you standardize for Service Bus entity configuration, identity, sessions, lock renewal, retry, poison-message handling, duplicate detection, and diagnostics?**

- Which limits and behaviors must be verified for the chosen tier and SDK version?

---

## 22. Event Grid & Event Hubs

### Q22.1 [J] — Publishers, Events, and Subscribers

**What are publishers, events, event subscriptions, handlers, and filters in Event Grid?**

- Explain event routing and why consumers should not assume notifications will arrive exactly once or in business order.

### Q22.2 [M] — Partitions and Consumer Groups

**How do partitions, partition keys, offsets, consumer groups, and checkpoints work in Event Hubs?**

- Explain how partition count and key distribution influence parallelism and per-partition ordering.

### Q22.3 [S] — Capture and Replay

**What does Event Hubs Capture provide, and how would you design retention, checkpointing, replay, and downstream recovery?**

- Distinguish event-stream retention from long-term archive/analytics storage.

### Q22.4 [S] (Scenario) — Duplicate or Out-of-Order Events

**Scenario:** An Event Grid handler receives duplicate or out-of-order notifications and sometimes performs an action using stale resource state.

**Question:** How would you redesign the handler to be idempotent and robust to ordering differences?

- What event identifiers, subject/resource keys, version checks, current-state reads, and retry/dead-letter telemetry would you use?

### Q22.5 [S] (Scenario) — Hot Event Hubs Partition

**Scenario:** One Event Hubs partition is overloaded because a single customer produces a disproportionate share of events.

**Question:** How would you diagnose and mitigate the hot partition without violating required ordering semantics?

- Discuss partition-key choices, skew measurement, partition count, per-key ordering, consumer capacity, and whether the domain can be repartitioned.

### Q22.6 [L] — Event Platform Design

**How would you choose between Event Grid and Event Hubs for an event-driven platform, and what standards would you set for schemas, retries, replay, ordering, and consumer ownership?**

- What tests would prove that consumers recover after outages or reprocessing?

---

## 23. Configuration & Secrets

### Q23.1 [J] — Configuration versus Secrets

**How do application configuration, credentials, certificates, and cryptographic keys differ, and where should each be stored?**

- Explain why storing a secret in an application setting is not inherently safe unless the storage, access, and deployment controls are appropriate.

### Q23.2 [M] — Key Vault and App Configuration

**What are Azure Key Vault and Azure App Configuration designed to store, and when would an application use each?**

- Discuss secret/key/certificate management, feature flags, centralized configuration, refresh, access policies/RBAC, and service availability dependencies.

### Q23.3 [M] — Key Vault References and Identity

**How do managed identity and App Service or Functions Key Vault references work together, and what must be true for the workload to retrieve a secret?**

- Cover authorization model, network access, reference refresh behavior, diagnostics, and startup failure handling.

### Q23.4 [S] — Secret Rotation

**How would you rotate a secret or certificate without interrupting clients that still use the previous value?**

- Consider overlapping validity, consumer refresh, revocation, version pinning, monitoring, and rollback.

### Q23.5 [S] (Scenario) — Secret in Source Control

**Scenario:** A credential is discovered in a source repository and may have been copied into build logs and artifacts.

**Question:** How would you contain the incident and prevent recurrence?

- Explain why deleting the line or rewriting Git history does not invalidate the credential.
- Include revocation/rotation, audit review, scanning, identity-based access, and secret-safe diagnostics.

### Q23.6 [S] (Scenario) — Key Vault Network Change

**Scenario:** A Key Vault firewall or private DNS change prevents production from refreshing a secret during deployment.

**Question:** How would you restore service and redesign the dependency so a transient vault failure does not unnecessarily take down the application?

- Balance caching and refresh intervals against rotation latency and revocation requirements.
- How would you test private access, DNS, identity permissions, and failure behavior before rollout?

### Q23.7 [L] — Configuration Governance

**What standards would you define for configuration ownership, secret lifetime, rotation, access auditing, feature flags, and environment-specific settings?**

- Which configuration changes can be made dynamically, and which require deployment validation or coordinated rollout?

---

## 24. Monitoring & Observability

### Q24.1 [J] — Azure Monitor and Application Insights

**How do Azure Monitor, Application Insights, Log Analytics workspaces, and platform metrics fit together?**

- Distinguish application telemetry, Azure resource metrics, control-plane activity, and resource diagnostic logs.

### Q24.2 [M] — Activity and Diagnostic Logs

**What does the Azure Activity Log capture, and how does it differ from resource diagnostic logs and application logs?**

- Which data sources would help investigate an unexpected configuration change versus a failed HTTP request?

### Q24.3 [M] — Distributed Tracing and KQL

**How would you use distributed tracing and Kusto Query Language (KQL) to trace a request across an API, database, and message handler?**

- Explain trace/span correlation, dependency telemetry, and how missing instrumentation can create apparent gaps.

### Q24.4 [S] — Sampling and Cardinality

**How does telemetry sampling reduce cost, and what diagnostic risks arise from sampling and high-cardinality dimensions?**

- Distinguish trace sampling from metrics aggregation and decide which metrics, security events, or critical signals require different retention/collection treatment.
- How would you verify that distributed traces remain useful after sampling?

### Q24.5 [S] — SLI, SLO, and Alert Design

**How would you define service-level indicators, objectives, and alerts for a production API?**

- Use user-visible latency, availability, traffic, errors, and saturation; distinguish symptom alerts from cause-oriented diagnostic alerts.
- How would you reduce alert fatigue and define an actionable runbook for each page-worthy alert?

### Q24.6 [S] (Scenario) — Tail Latency Hidden by Average

**Scenario:** API p50 latency remains stable, but customers report intermittent slow requests and p99 latency increases.

**Question:** How would you identify affected request paths and distinguish queueing, dependency latency, cold starts, and resource saturation?

- Which percentile metrics, traces, dimensions, and representative time windows would you compare?

### Q24.7 [S] (Scenario) — Telemetry Cost Spike

**Scenario:** Log Analytics ingestion cost doubles immediately after a release.

**Question:** How would you isolate the responsible tables, applications, data-collection rules, verbosity, and retention settings before reducing collection?

- How would you protect security/audit requirements while removing low-value or duplicated telemetry?

### Q24.8 [S] (Scenario) — Noisy Deployment Alert

**Scenario:** An alert fires during nearly every deployment and responders have started ignoring it.

**Question:** How would you make the alert more actionable without hiding a real regression?

- Discuss baseline windows, deployment markers, symptom-based thresholds, suppression policy, SLO burn rate, and automated post-deployment checks.

### Q24.9 [L] — Enterprise Observability Design

**How would you standardize telemetry schemas, trace correlation, workspace topology, sampling, retention, alerts, and access across an enterprise?**

- How would you balance cross-team investigation, regulatory boundaries, data minimization, cost attribution, and ownership?

---

## 25. Deployment & Infrastructure as Code

### Q25.1 [J] — Immutable Artifacts

**What is an immutable deployment artifact, and why should the same tested artifact be promoted through environments?**

- Explain traceability, repeatability, mutable tags, artifact digests, provenance, and configuration separation.

### Q25.2 [M] — Bicep, ARM, and Terraform

**How do Bicep, ARM templates, and Terraform differ in authoring, state, ecosystem, and change management?**

- Avoid treating the tools as interchangeable in every operational detail; explain how team skills and existing workflows influence the choice.

### Q25.3 [M] — What-If and Drift

**What does an Azure deployment what-if operation tell you, and what can it fail to reveal?**

- Discuss preview limitations, deployment scope, external changes, resource-provider behavior, and why a successful preview is not proof that a deployment is risk-free.

### Q25.4 [S] — Release Strategies

**How do rolling, blue-green, canary, slot-swap, and traffic-weighted deployments differ?**

- Compare blast radius, rollback speed, compatibility requirements, infrastructure cost, and the quality of health signals.

### Q25.5 [S] — App and Database Compatibility

**How would you release application and schema changes when old and new application versions may run concurrently?**

- Cover expand-and-contract, feature flags, backfills, idempotent migration, and the fact that infrastructure rollback does not automatically reverse data changes.

### Q25.6 [S] — Release Health Gates

**What should a deployment health gate measure, and how should it decide whether to continue, pause, or roll back a release?**

- Discuss readiness, synthetic checks, error-rate and latency regression, telemetry delay, false positives, and irreversible side effects.

### Q25.7 [S] (Scenario) — Incorrect Slot Configuration

**Scenario:** A slot swap activates a production database connection in staging and the staging app begins writing to production.

**Question:** How would you contain the incident and redesign configuration isolation, pre-swap checks, and rollback procedures?

### Q25.8 [L] — Infrastructure Delivery Pipeline

**How would you design an IaC pipeline with validation, policy checks, preview, approval where required, staged rollout, drift detection, and recovery?**

- Explain why an approval gate is not a substitute for automated controls or well-scoped deployment identity.
- How would you protect production role assignments and state backends?

### Q25.9 [A] — Enterprise Deployment Governance

**How would you govern artifact promotion, environment separation, deployment identities, reusable modules, policy enforcement, exception handling, and evidence retention across many teams?**

- Which controls should be preventive, which should be detective, and how would you measure deployment safety and speed?

---

## 26. .NET on Azure

### Q26.1 [J] — Azure SDK and Azure.Identity

**What does the Azure SDK for .NET provide, and what role does `Azure.Identity` play?**

- Explain token-based authentication to Azure services and why application code should not hand-roll OAuth token acquisition when a supported SDK credential is available.

### Q26.2 [M] — DefaultAzureCredential

**How does `DefaultAzureCredential` select credentials, and why can the selected credential differ between developer machines, CI, and Azure hosting?**

- Explain local developer credentials, managed identity, workload federation, environment configuration, and how to make diagnostics explicit without weakening production identity.

### Q26.3 [M] — SDK Client Lifetime

**Which Azure SDK clients should generally be reused in a .NET process, and why?**

- Discuss thread safety, underlying connection/resource reuse, dependency injection, client configuration, and the difference between a client object and a per-operation request.

### Q26.4 [S] — EF Core and SQL Pooling

**How should EF Core `DbContext` lifetime, ADO.NET connection pooling, retries, and database concurrency be coordinated?**

- Explain why a `DbContext` should not be shared concurrently, why a new logical connection does not necessarily create a new physical connection, and how long transactions exhaust capacity.

### Q26.5 [S] — HTTP Resilience

**How would you configure outbound HTTP calls in ASP.NET Core with timeouts, retries, circuit breakers, and connection lifetime management?**

- Explain why retries must be limited to appropriate transient failures and must respect request idempotency and an overall deadline.

### Q26.6 [S] (Scenario) — SDK Client Created Per Request

**Scenario:** An ASP.NET Core API constructs a new `BlobServiceClient` inside every request handler.

**Question:** What is the issue, how should the client be registered, and what evidence would show whether client reuse matters for this workload?

- Avoid claiming that every construction directly opens a new socket; explain the actual client/resource lifetime and configuration concerns.

### Q26.7 [S] (Scenario) — EF Core Retry and Message Publishing

**Scenario:** An EF Core operation is retried after a transient failure, and the same code also publishes a Service Bus message.

**Question:** How could this create duplicate or missing messages, and how would you redesign the transaction boundary?

- Discuss execution-strategy retries, idempotency, the transactional outbox, and consumer deduplication.

### Q26.8 [S] (Scenario) — Container Shutdown

**Scenario:** A Container Apps revision is terminated during rollout while an ASP.NET Core service has active requests and message processing in progress.

**Question:** How should cancellation, readiness, host shutdown, in-flight work, and message settlement coordinate?

- How would you test termination under load and verify that unfinished work can safely be retried?

### Q26.9 [L] — .NET Azure Reference Patterns

**Which .NET patterns would you standardize for Azure identity, SDK lifetimes, configuration, outbound resilience, EF Core, messaging, cancellation, telemetry, and graceful shutdown?**

- Which defaults can be packaged as reusable libraries or templates, and how would you prevent shared abstractions from hiding service-specific behavior?

---

## 27. Resilience & Multi-Region Architecture

### Q27.1 [J] — Retries and Backoff

**When is retry appropriate, and how do exponential backoff, jitter, timeout, and a retry budget reduce failure amplification?**

- Identify non-retryable errors and operations that are unsafe to repeat without idempotency.

### Q27.2 [M] — Circuit Breakers and Bulkheads

**How do circuit breakers, bulkhead isolation, rate limiting, and load shedding protect a distributed application, and when can each make behavior worse?**

- Explain how bulkheads should isolate resource pools or work classes, not merely add another middleware layer.

### Q27.3 [S] — Timeout Budgets

**How would you set an end-to-end timeout budget across an API that calls several downstream services?**

- Consider queueing, nested deadlines, cancellation propagation, retry time, and the latency target visible to the caller.

### Q27.4 [S] (Scenario) — Retries Amplify an Outage

**Scenario:** A slow downstream API triggers retries in several layers, increasing traffic and making the outage worse.

**Question:** How would you identify retry multiplication and redesign the failure response?

- Include bounded retries, jitter, circuit breaking, load shedding, concurrency limits, idempotency, and graceful degradation.

### Q27.5 [S] — Queue-Based Load Leveling

**How can asynchronous queues smooth bursts, and why can a queue merely postpone an availability problem?**

- Design backlog age and depth SLOs, consumer scaling, poison-message handling, downstream protection, and recovery capacity.

### Q27.6 [S] (Scenario) — Backlog Recovery

**Scenario:** A queue buffers several hours of work during an outage. Once the dependency recovers, scaling consumers aggressively would overload it again.

**Question:** How would you calculate safe recovery throughput and manage the backlog without making customer latency or data integrity worse?

### Q27.7 [M] — Active-Passive and Active-Active

**How do active-passive and active-active multi-region architectures differ in cost, operational complexity, latency, capacity, and data consistency?**

- Explain why active-active compute does not necessarily mean active-active writes to every data store.

### Q27.8 [M] — RTO and RPO

**What are recovery time objective (RTO) and recovery point objective (RPO), and how do they influence architecture and business continuity planning?**

- How would you validate these objectives through realistic recovery exercises rather than estimates alone?

### Q27.9 [S] — Replication and Conflict

**How do synchronous and asynchronous replication differ, and when do multi-region writes require conflict resolution?**

- Discuss data-loss windows, replication lag, write authority, reconciliation, and business invariants.

### Q27.10 [S] (Scenario) — Hidden Single Point of Failure

**Scenario:** A zonally redundant application still fails during an incident because all requests depend on one non-zonal component.

**Question:** How would you identify hidden shared dependencies and redesign the end-to-end failure domains?

- Include identity, DNS, network paths, secrets, database, message brokers, deployment infrastructure, and operational access.

### Q27.11 [S] (Scenario) — Regional Outage

**Scenario:** A regional outage affects a critical API. The application tier is deployed in two regions, but database replication and failover are not fully rehearsed.

**Question:** How would you respond and determine whether to fail over, degrade functionality, or wait for recovery?

- Relate the decision to RTO, RPO, data consistency, front-door routing, capacity, and operator authority.
- What must be verified before failback?

### Q27.12 [L] (Scenario) — Multi-Region Design Review

**Scenario:** A proposal requires active-active writes for every service to minimize latency worldwide.

**Question:** How would you challenge the requirement and develop an architecture aligned to business invariants and recovery targets?

- Which services need global writes, which can use regional write ownership, and which can tolerate asynchronous replication?
- How would you quantify the extra complexity and test failover/failback?

### Q27.13 [A] — Resilience Governance

**How would you govern availability objectives, recovery testing, dependency mapping, failure injection, incident review, and exception ownership across an enterprise?**

- What measurable evidence demonstrates that stated RTO/RPO and availability targets are credible?

---

## 28. Security Architecture

### Q28.1 [J] — Network Security Controls

**How do network firewalls, Network Security Groups, Web Application Firewalls, and DDoS protection address different threats?**

- Explain why none of these controls substitutes for secure application code, authentication, authorization, or data protection.

### Q28.2 [M] — Defender for Cloud and Sentinel

**What roles do Microsoft Defender for Cloud and Microsoft Sentinel play in cloud security posture, threat protection, and security operations?**

- Distinguish posture recommendations and workload protection from SIEM/SOAR use cases and incident workflows.

### Q28.3 [S] — Private Endpoint Security Boundary

**What security properties does a Private Endpoint provide, and what controls are still required on the resource's public endpoint and data plane?**

- Discuss private DNS, firewall/public network settings, identity authorization, exfiltration risks, and the limits of assuming a private IP guarantees secure access.

### Q28.4 [S] — Egress Control

**How would you restrict and monitor outbound access from production workloads without breaking dependency updates, telemetry, or service-to-service communication?**

- Compare centralized firewall policies, private endpoints, service tags/FQDN rules where supported, proxies, and allow-list maintenance.

### Q28.5 [S] (Scenario) — Leaked Application Credential

**Scenario:** A service-principal secret is observed being used from an unexpected location.

**Question:** How would you contain the incident, assess potential access, rotate/revoke credentials, and migrate toward managed identity or workload federation?

- Include token lifetime, audit evidence, role assignment review, downstream secret exposure, and safe re-deployment.

### Q28.6 [S] (Scenario) — Privilege Escalation in CI/CD

**Scenario:** A pipeline identity has permission to grant itself broader Azure roles and can deploy arbitrary code to production.

**Question:** How would you reduce the pipeline's privilege and prevent unauthorized role assignments or deployment changes?

- Discuss separate identities, constrained scopes, least privilege, workload federation, protected environments, approval policy, and audit monitoring.

### Q28.7 [S] — Key and Encryption Management

**How do platform-managed encryption keys, customer-managed keys, Key Vault keys, secrets, and certificates differ in control and operational burden?**

- Discuss rotation, revocation, availability dependencies, recovery, access separation, and whether the workload actually requires customer-managed keys.

### Q28.8 [S] — Software Supply-Chain Security

**How would you secure the path from source code and build dependencies to a deployed container or application artifact?**

- Cover dependency and image scanning, pinned actions/tooling, least-privilege build identities, artifact provenance, signed images where supported, SBOMs, isolated runners, and promotion of immutable artifacts.

### Q28.9 [S] (Scenario) — Compromised Pipeline Dependency

**Scenario:** A widely used third-party CI action or build dependency is compromised.

**Question:** How would you contain the pipeline risk and determine which artifacts or deployments are affected?

- Explain pinning to reviewed immutable versions, provenance verification, credential isolation, rebuild requirements, and evidence retention.

### Q28.10 [L] (Scenario) — Regulated Releases

**Scenario:** A regulated system requires documented approval and evidence, but the organization also needs frequent deployments.

**Question:** How would you design risk-based release controls that are auditable without adding a manual approval to every low-risk change?

- Include automated evidence, segregation of duties, protected deployment environments, policy checks, exception handling, and emergency-change review.

### Q28.11 [A] — Enterprise Security Governance

**How would you define mandatory security controls, recommended patterns, exception handling, and evidence requirements across enterprise Azure workloads?**

- How would you measure real risk reduction, remediation time, coverage, and false-positive burden rather than only counting enabled controls?

---

## 29. Cost & Performance Optimization

### Q29.1 [J] — Latency and Throughput

**How do latency, throughput, concurrency, and utilization differ, and how can improving one worsen another?**

- Use a queueing or resource-contention example to explain why more throughput can increase tail latency.

### Q29.2 [M] — Pricing Commitments

**How do consumption pricing, reservations, and Azure savings plans differ in commitment, flexibility, and potential savings?**

- How would you use measured baseline utilization and demand uncertainty to decide whether a commitment is appropriate?

### Q29.3 [M] — Cost Management and Attribution

**How would you use Azure Cost Management, tags, budgets, exports, and cost allocation to understand who or what drives spend?**

- Explain the limits of tags and how shared platform costs should be apportioned transparently.

### Q29.4 [S] — Web Workload Cost Drivers

**What are common Azure cost drivers for web and backend workloads, and how would you prioritize optimization?**

- Consider compute idle time, database capacity, Cosmos DB RUs, cache size, network egress, logs, backups, and overprovisioned recovery environments.
- Why should cost reductions be evaluated against SLOs and failure risk?

### Q29.5 [S] — Data Egress and Locality

**How do data transfer, region placement, chatty service calls, and data locality affect Azure cost and latency?**

- When is co-location helpful, and when do security, residency, resilience, or independent scaling requirements override it?

### Q29.6 [S] — Connection Reuse and Async Offloading

**How can connection reuse, batching, compression, caching, and asynchronous offloading improve cost or performance, and what trade-offs do they introduce?**

- Distinguish measured throughput/latency gains from assumptions and identify where compression or batching increases CPU or response latency.

### Q29.7 [S] (Scenario) — Cost Spike

**Scenario:** Cosmos DB and Application Insights dominate a monthly bill after a new release.

**Question:** How would you separate workload growth, inefficient queries, partition skew, telemetry volume, retention, and pricing-tier effects?

- Which unit-cost metrics would you track, such as cost per successful request, RU per operation, and telemetry per request?
- What safe change would you test first, and how would you monitor side effects?

### Q29.8 [S] (Scenario) — Over-Provisioned Service

**Scenario:** A workload remains under-utilized but must handle occasional peak demand and regional recovery.

**Question:** How would you rightsize it without reducing availability or leaving the recovery region unable to accept load?

- Consider demand distributions, headroom, autoscaling lag, load tests, commitments, and recovery capacity.

### Q29.9 [S] (Scenario) — Tail Latency

**Scenario:** API p99 latency rises while average utilization appears normal.

**Question:** How would you locate the bottleneck and decide between query tuning, connection pooling, scaling, caching, request shaping, or asynchronous processing?

- How would you prove that the change improves percentiles without moving the bottleneck downstream?

### Q29.10 [L/A] — FinOps and Performance Governance

**How would you govern unit economics, cost anomalies, performance objectives, commitment utilization, waste reduction, and optimization ownership across teams?**

- Which outcomes would you measure, and how would you prevent optimization incentives from encouraging unsafe undersizing or reduced observability?

---

## 30. Troubleshooting & Diagnostics

### Q30.1 [S] — Request-Path Investigation

**How would you trace a failed request from client DNS resolution through edge routing, network access, application execution, and downstream dependencies?**

- Explain the value of timestamps, correlation/trace IDs, deployment markers, and narrowing the investigation by failure domain.

### Q30.2 [S] — Diagnosing HTTP 403

**How would you distinguish a 403 caused by application authorization, APIM policy, Entra token validation, Azure RBAC, storage data-plane permissions, or network/access rules?**

- Which logs and identity/context fields would you inspect before changing permissions?

### Q30.3 [S] — Diagnosing HTTP 503

**How would you investigate a 503 from App Service, Container Apps, Front Door, Application Gateway, or a downstream service?**

- Explain why the response source and hop-by-hop health evidence matter.
- What metrics distinguish capacity exhaustion from failed probes, startup failures, and dependency saturation?

### Q30.4 [S] — Diagnosing Timeouts

**How would you isolate a timeout caused by DNS, connection establishment, TLS, queueing, server processing, or downstream I/O?**

- How would you compare client, server, dependency, and platform timing and identify whether cancellation actually stops the work?

### Q30.5 [S] — Azure Health and Activity

**When would you inspect Activity Log, Resource Health, Service Health, Network Watcher, Application Insights, and platform metrics?**

- How would you correlate a control-plane operation with data-plane impact?

### Q30.6 [S] (Scenario) — Deployment Succeeds, Users Fail

**Scenario:** A deployment pipeline reports success, but users receive errors after the release.

**Question:** How would you identify whether the problem is routing, environment configuration, permissions, schema compatibility, readiness, or a new application defect?

- What rollback criteria would you use, and how would you preserve evidence while restoring service?

### Q30.7 [S] (Scenario) — Cross-Service Incident

**Scenario:** Several services show errors at the same time, but no single component reports a clear outage.

**Question:** How would you coordinate containment, timeline construction, evidence collection, customer communication, and root-cause analysis?

- How would you distinguish a common dependency failure from correlated but independent symptoms?
- What actions would prevent recurrence without turning the post-incident review into blame assignment?

### Q30.8 [L] — Incident Management

**How would you establish incident severity, roles, escalation paths, customer communications, decision logs, and post-incident follow-through for Azure services?**

- How would you measure time to detect, mitigate, recover, and complete corrective actions?

### Q30.9 [A] — Diagnostic Capability Governance

**How would you standardize diagnostic access, telemetry retention, runbooks, support escalation, and incident exercises across an enterprise?**

- How would you balance access to production evidence with privacy, least privilege, and regulatory obligations?

---

## 31. Advanced Networking & Platform Services

### Q31.1 [S] — Hub-and-Spoke and Virtual WAN

**How do hub-and-spoke networking and Azure Virtual WAN differ, and what scale, routing, and operations requirements favor each?**

- Discuss centralized connectivity, transit, branch connectivity, peering limits/complexity, and regional design without assuming one topology is always superior.

### Q31.2 [S] — Centralized Egress and Azure Firewall

**How would you design controlled outbound connectivity with Azure Firewall or other egress controls?**

- Compare centralized versus distributed egress, route symmetry, throughput, DNS, availability, and operations overhead.

### Q31.3 [S] — Private Link Service Exposure

**How can a service be exposed privately to consumers in other VNets or tenants, and how do Private Link Service and private endpoints fit into the design?**

- Discuss approval, consumer DNS, isolation, scale, and the difference between private reachability and authorization.

### Q31.4 [S] — Private DNS Across Hybrid Networks

**How would you design private DNS resolution across spoke VNets, shared services, on-premises networks, and custom DNS infrastructure?**

- How would you detect overlapping zones, forwarding loops, stale records, and asymmetric resolution?

### Q31.5 [S] — Network Flow Diagnostics

**How would you diagnose denied or asymmetric network flows using effective routes, NSG rules, Network Watcher capabilities, firewall logs, and available flow telemetry?**

- What evidence is needed to distinguish routing, policy, DNS, and application-layer failures?

### Q31.6 [S] (Scenario) — SNAT Port Exhaustion

**Scenario:** Requests to external APIs fail intermittently only under high concurrency, while CPU and memory remain healthy.

**Question:** How would you determine whether outbound SNAT/connection exhaustion is involved, and what alternatives would you test?

- Include client connection reuse, NAT Gateway where appropriate, private connectivity, connection lifetime, and downstream limits.

### Q31.7 [L] — Enterprise Connectivity Architecture

**How would you design hub/spoke or Virtual WAN topology, private service access, DNS, egress controls, segmentation, and hybrid connectivity for multiple workloads?**

- How would you test zone and regional failure, route propagation, private name resolution, and central firewall availability?

### Q31.8 [A] — Network Governance

**What network guardrails, shared services, change controls, exception process, and compliance evidence would you govern centrally?**

- How would you avoid making central networking a bottleneck for routine workload changes?

---

## 32. Platform Engineering & Landing Zones

### Q32.1 [S] — Internal Developer Platform

**What is an internal developer platform, and how does it differ from a collection of infrastructure templates or a central operations team?**

- Discuss paved roads, self-service workflows, reusable capabilities, ownership, feedback, and developer experience.

### Q32.2 [S] — Landing Zones and Subscription Vending

**What capabilities should an Azure landing zone establish before application teams onboard, and what is subscription vending?**

- Cover tenant/hierarchy, identity, network connectivity, policy, logging, security, cost, and workload ownership.
- Explain why landing zones should enable workload autonomy rather than centrally owning every application deployment.

### Q32.3 [S] — Reusable Modules and Guardrails

**How should approved Bicep/Terraform modules, deployment templates, observability defaults, and security/cost guardrails be designed?**

- Discuss versioning, compatibility, testing, ownership, supported extension points, and safe deprecation.

### Q32.4 [S] (Scenario) — Inconsistent Workload Foundations

**Scenario:** Teams create their own networks, identities, gateways, diagnostic settings, and logging without common security or cost controls.

**Question:** Which capabilities belong in a landing zone or platform, and how would you migrate existing workloads toward them?

- Which controls should be centrally enforced, automatically provisioned, or left to workload teams?
- How would you prove that migration improved consistency without breaking delivery?

### Q32.5 [S] (Scenario) — Central Platform Bottleneck

**Scenario:** A platform team must manually approve or execute every application deployment, and delivery lead time is increasing.

**Question:** How would you redesign self-service, ownership, reusable workflows, and exception handling?

- Which actions can be safely delegated through constrained identities and policy-as-code?
- How would you measure adoption, developer satisfaction, deployment lead time, and policy compliance?

### Q32.6 [L] — Platform Product Strategy

**How would you choose what the platform team builds, buys, supports, or deliberately leaves to application teams?**

- Explain service ownership, support model, lifecycle, adoption feedback, paved-road escape hatches, and preventing premature platform abstractions.

### Q32.7 [A] — Platform Governance Outcomes

**How would you govern platform standards and exceptions while ensuring that the platform improves delivery, security, and reliability outcomes?**

- What metrics would show actual adoption and value rather than template count or infrastructure deployed?

---

## 33. Modernization & Enterprise Architecture

### Q33.1 [S] — Modernization Strategies

**How do rehost, replatform, refactor, rearchitect, rebuild, and replace differ, and how would you select among them?**

- Evaluate business value, supportability, technical debt, operational capability, outage tolerance, and the cost of carrying transitional architecture.

### Q33.2 [S] — Strangler Migration and Dual Run

**How does a strangler migration work, and how would you manage routing, data ownership, dual-run comparison, rollback, and decommissioning?**

- Explain why dual-writing to two systems can introduce consistency and reconciliation failures.

### Q33.3 [S] — Azure Migrate and Database Migration

**How would you use discovery and migration tooling to plan a legacy workload move, and what decisions still require engineering analysis?**

- Cover dependencies, network and identity changes, database compatibility, downtime, performance baselines, cutover, and post-migration validation.

### Q33.4 [S] (Scenario) — Modernization with Limited Downtime

**Scenario:** A legacy business application must move to Azure with a short outage window, and several dependencies cannot be changed at once.

**Question:** How would you sequence rehosting, platform migration, data migration, incremental refactoring, and cutover?

- What must be measured or rehearsed before committing to the migration window?
- How would you keep the system shippable and define a point beyond which rollback is no longer straightforward?

### Q33.5 [S] — Enterprise Data Architecture

**How would you separate operational data processing from analytics while enabling governed near-real-time data sharing?**

- Discuss event/CDC ingestion, batch processing, ownership, schemas, data cataloging, access, retention, lineage, and consistency.
- Why should analytical consumers generally avoid imposing uncontrolled query load on transactional systems?

### Q33.6 [S] — Enterprise Security and Operations Foundation

**What baseline capabilities should a landing zone provide for policy, logging, Defender for Cloud, Sentinel, Key Vault, incident-response access, and backup isolation?**

- Distinguish preventive, detective, and responsive controls and explain who owns remediation.

### Q33.7 [L] (Scenario) — Acquisition and Enterprise Hierarchy

**Scenario:** An acquisition brings separate tenants, subscriptions, identity providers, network connectivity, and regulatory obligations.

**Question:** How would you define the target identity/resource hierarchy and integrate systems incrementally without creating unsafe trust by default?

- Which boundaries should remain separate and what evidence would justify consolidation?
- How would you plan shared networking, cross-tenant access, policy alignment, and operational handover?

### Q33.8 [L] — Architecture Outcomes

**How would you define measurable architecture outcomes for availability, security, performance, cost, developer productivity, and maintainability?**

- How would you connect these outcomes to architecture decisions and avoid measuring only technology adoption?

### Q33.9 [L] — Governance as Guardrails

**How would you move enterprise governance from manual reviews to automated guardrails while retaining a credible path for justified exceptions?**

- Discuss policy-as-code, reusable patterns, risk tiers, evidence, exception owners, expiry, and continuous verification.

### Q33.10 [A] — Enterprise Architecture Direction

**How would you decide what to standardize across an enterprise, what to leave to teams, and how to evolve standards without breaking existing workloads?**

- Include operating model, regulatory constraints, modernization sequencing, architecture review, exception debt, outcome metrics, and deprecation strategy.

---

## 34. Code Reading & Debugging

For each snippet, ask the candidate to state what the code does, distinguish a confirmed defect from a context-dependent risk, and propose an appropriate fix. Snippets are illustrative and may rely on surrounding declarations that are not shown.

### Q34.1 [S] (Code) — Credential Choice

**Scenario:** This code runs in a workload hosted on Azure and uses a long-lived application secret.

```csharp
var credential = new ClientSecretCredential(tenantId, clientId, clientSecret);
```

**Question:** What is the risk in this deployment context, and what credential approach would you consider instead?

- Discuss managed identity or workload federation, required Azure permissions, local development, and how to verify the selected credential.
- Is `ClientSecretCredential` inherently incorrect, or is the suitability determined by where and how it is used?

### Q34.2 [S] (Code) — Azure SDK Client Lifetime

```csharp
public BlobClient GetBlobClient(string name)
{
    var service = new BlobServiceClient(connectionString);
    return service.GetBlobContainerClient("data").GetBlobClient(name);
}
```

**Question:** What could be improved about client construction and dependency management in a high-traffic ASP.NET Core API?

- Discuss reusing configured SDK client instances, dependency injection, testability, and avoiding the unsupported assumption that each construction necessarily opens a socket.

### Q34.3 [S] (Code) — Secret in Configuration

```json
{
  "ConnectionStrings": {
    "Sql": "Server=example;User Id=app;Password=replace-me;"
  }
}
```

**Question:** What risks arise if this file is committed or packaged with the application, and how should production authentication and configuration be designed?

- Include credential rotation if exposed, managed identity where supported, safe local-development secrets, and avoiding secret values in logs.

### Q34.4 [S] (Code) — HTTP Failure Handling

```csharp
var response = await httpClient.GetAsync(url, cancellationToken);
response.EnsureSuccessStatusCode();
```

**Question:** What does this code guarantee, what does it not guarantee, and what additional resilience or error-handling behavior might the calling workflow need?

- Consider timeouts, cancellation, transient failures, response-body disposal, status-specific handling, retries, and idempotency.
- Do not assume that adding retries is always correct.

### Q34.5 [S] (Code) — HTTP Client Lifetime

```csharp
public async Task<string> GetTextAsync(string url, CancellationToken cancellationToken)
{
    using var client = new HttpClient();
    return await client.GetStringAsync(url, cancellationToken);
}
```

**Question:** Why can creating and disposing `HttpClient` per operation be problematic under sustained load, and what are the current .NET patterns for managing it?

- Compare `IHttpClientFactory` and a suitably configured long-lived client; consider handler pooling, DNS changes, connection lifetime, and timeout policy.

### Q34.6 [S] (Code) — Database and Event Dual Write

```csharp
public async Task HandleAsync(Order order, CancellationToken cancellationToken)
{
    await db.SaveOrderAsync(order, cancellationToken);
    await serviceBus.SendMessageAsync(CreateEvent(order), cancellationToken);
}
```

**Question:** What failure window exists between the database commit and message publication, and how would you make eventual publication reliable?

- Discuss transactional outbox, idempotent event publication, consumer idempotency, and recovery of unpublished records.

### Q34.7 [S] (Code) — Safe Async and Cancellation

```csharp
public Order GetOrder(int id)
{
    return db.Orders.FindAsync(id).Result;
}
```

**Question:** What risks arise from blocking on asynchronous I/O in request-processing code, and how would you redesign the method?

- Discuss thread-pool starvation, exception behavior, cancellation, and why deadlock behavior depends on the execution environment rather than being guaranteed in every ASP.NET Core application.

### Q34.8 [S] (Code) — SQL Connection Ownership

```csharp
public SqlConnection CreateConnection()
{
    return new SqlConnection(connectionString);
}
```

**Question:** Is this method inherently wrong? What ownership and disposal contract must callers follow, and how can connection pooling still be used correctly?

- Discuss open/close scope, `using`/`await using` where applicable, pool fragmentation, and why a singleton open SQL connection is generally not the fix.

### Q34.9 [S] (Code) — Key Vault Calls on the Request Path

```csharp
public async Task<string> GetApiKeyAsync(CancellationToken cancellationToken)
{
    var secret = await secretClient.GetSecretAsync("PartnerApiKey", cancellationToken: cancellationToken);
    return secret.Value.Value;
}
```

**Question:** If this method is called for every incoming request, what reliability, latency, and cost concerns should be examined?

- Discuss safe caching, refresh and rotation requirements, failure behavior, least privilege, and keeping secrets out of logs.
- When might retrieving the secret on demand be appropriate rather than caching it?

### Q34.10 [S] (Code) — Cosmos DB Optimistic Concurrency

```csharp
var response = await container.ReadItemAsync<Order>(id, partitionKey, cancellationToken: cancellationToken);
var order = response.Resource;
order.Status = "Approved";
await container.ReplaceItemAsync(order, id, partitionKey, cancellationToken: cancellationToken);
```

**Question:** How could concurrent writers overwrite changes, and how would you implement a conditional update using the item's ETag?

- Discuss `IfMatchEtag`, conflict response handling, reread/retry policy, and domain-level concurrency rules.

### Q34.11 [S] (Code) — In-Process Session State

```csharp
public sealed class CartService
{
    private static readonly Dictionary<string, Cart> Carts = new();
}
```

**Question:** Why is this a poor store for user cart/session state in a scaled-out web application?

- Discuss process-local state, concurrent access, restart loss, multiple replicas, memory growth, and appropriate durable/distributed alternatives.

### Q34.12 [S] (Code) — Missing Operational Context

```csharp
public async Task<Order?> GetOrderAsync(int id, CancellationToken cancellationToken)
{
    return await db.Orders.FindAsync(new object?[] { id }, cancellationToken);
}
```

**Question:** What operational and correctness concerns would you consider before using this method in a production API?

- Discuss null/404 behavior, request cancellation, trace correlation, database dependency telemetry, safe structured logging, and avoiding indiscriminate logging of customer data.

### Q34.13 [S] (Code) — Retry Loop

```csharp
for (var attempt = 0; attempt < 10; attempt++)
{
    try
    {
        return await client.CallAsync(cancellationToken);
    }
    catch (Exception)
    {
    }
}

throw new InvalidOperationException("Operation failed");
```

**Question:** Which failure modes make this retry loop unsafe, and how would you design bounded retry behavior?

- Discuss swallowed errors, transient versus permanent failures, exponential backoff with jitter, cancellation, overall deadlines, retry multiplication, and idempotency.

### Q34.14 [S] (Code) — Service Health and Readiness

```csharp
var app = builder.Build();
app.MapGet("/", () => Results.Ok("Hello"));
app.Run();
```

**Question:** What readiness, liveness, and dependency-health signals might a production deployment require, and why should they not all be identical?

- Explain that the absence of a custom health endpoint is not automatically a defect; the requirements depend on hosting and orchestration.
- How could an over-broad dependency health check cause unnecessary restarts during a partial dependency outage?

---

## 35. Scenario-Based Interviews

These longer scenarios are intended for a 20–40 minute discussion. They combine multiple Azure concerns and should not be used as a checklist of trivia. Ask the candidate to state assumptions, identify evidence, propose options, explain trade-offs, and define verification criteria.

### Q35.1 [S] (Scenario) — Production 503s Across the Request Path

**Scenario:** An API on App Service sits behind Front Door. It returns intermittent 503 responses during a peak, while average CPU appears normal. Some requests show high downstream latency and others fail at the edge.

**Question:** Lead a structured investigation and propose immediate containment, root-cause analysis, and prevention.

- How would you isolate edge health probes, app restarts, autoscale lag, connection/thread pressure, and downstream saturation?
- What evidence would you collect before changing capacity or retry settings?
- What measurable release or load-test gate would prevent recurrence?

### Q35.2 [S] (Scenario) — Private Networking Fails in Production

**Scenario:** An application works in development but receives access errors in production when accessing Key Vault and Blob Storage through Private Endpoints. Name resolution sometimes returns public addresses.

**Question:** How would you systematically diagnose the identity, DNS, routing, and resource network-perimeter configuration?

- Distinguish authentication, authorization, public-network settings, private DNS links, custom forwarding, and application configuration.
- How would you validate the complete path from the workload rather than only test connectivity from an administrator's machine?

### Q35.3 [S] (Scenario) — Reliable Order Processing

**Scenario:** An order API saves to Azure SQL and publishes a Service Bus event. Consumers occasionally process duplicates, and some orders commit without their event being available.

**Question:** Redesign the end-to-end workflow so database changes and downstream processing remain reliable under retries, crashes, and lost acknowledgements.

- Discuss transactional outbox, idempotent consumers, deduplication keys, poison-message workflow, and reconciliation.
- How would you test process termination between every important step?

### Q35.4 [S] (Scenario) — Serverless Database Saturation

**Scenario:** A Functions workload handles a burst of queue messages by scaling out, after which Azure SQL connections are exhausted and queue latency increases sharply.

**Question:** How would you balance function concurrency, SQL capacity, pool behavior, batch size, and recovery throughput?

- Which metrics determine the safe number of concurrent database operations?
- How would you ensure backlog recovery does not recreate the overload?

### Q35.5 [S] (Scenario) — Cosmos DB Scale and Data Model

**Scenario:** A Cosmos DB-backed API performs well in testing but experiences RU spikes, 429 throttling, and high cost after onboarding several large tenants. One tenant dominates a partition key.

**Question:** How would you diagnose the access patterns and decide among query/index changes, throughput changes, partition-key redesign, tenant isolation, or a different data model?

- How would you assess migration complexity if the partition key cannot be changed in place?
- Which production-like load test and unit economics would guide the decision?

### Q35.6 [S] (Scenario) — Compromised Credential or Pipeline

**Scenario:** A service-principal secret is leaked and unusual Azure activity is observed. The CI pipeline that deploys the service has broad role-assignment permissions.

**Question:** Coordinate incident containment, credential revocation, access review, artifact validation, and redesign of the deployment identity.

- How would you establish the blast radius and preserve audit evidence?
- How would you migrate to workload federation or managed identity without losing deployment capability?
- Which preventive and detective controls should follow?

### Q35.7 [S] (Scenario) — Release Causes Telemetry Cost Spike

**Scenario:** After a release, Application Insights and Log Analytics costs double. At the same time, the team reports that sampling has made one intermittent production error difficult to diagnose.

**Question:** How would you optimize telemetry without losing critical operational, security, and audit evidence?

- Identify high-volume tables, noisy dimensions, duplicated instrumentation, retention, and sampling policy.
- Which metrics and trace signals should remain available to detect rare but critical failures?
- How would you put a cost budget and regression alert into the release process?

### Q35.8 [S] (Scenario) — Deployment Rollback Is Not Enough

**Scenario:** A deployment includes a database schema migration. The new application version fails health checks, but new writes have already used the expanded schema and rollback would break those records.

**Question:** How would you recover safely and redesign the deployment to support backward compatibility?

- Discuss expand-and-contract, feature flags, backward-compatible reads/writes, migration checkpoints, and rollback/roll-forward decisions.
- How would you prove compatibility while old and new instances coexist?

### Q35.9 [L] (Scenario) — 99.99% Availability with a Single-Region Data Tier

**Scenario:** A critical API is deployed to two regions behind Front Door, but the primary database, secrets dependency, and asynchronous processing path are effectively single-region. The business requires 99.99% availability.

**Question:** Develop an end-to-end resilience plan and explain which architectural and operational changes are necessary before committing to the target.

- Map failure domains and dependency SLAs; distinguish zonal HA from regional DR.
- Define RTO/RPO, replication and consistency behavior, recovery-region capacity, and controlled degradation.
- How would you rehearse regional failover and failback, including data validation and operator access?

### Q35.10 [L] (Scenario) — Landing Zone and Developer Autonomy

**Scenario:** Different teams independently provision networks, identities, monitoring, and compute. A central platform group has become a bottleneck because it manually reviews routine changes.

**Question:** Design a landing-zone and internal developer platform approach that introduces secure defaults and self-service without removing team ownership.

- Which capabilities should be mandatory guardrails, which should be reusable paved roads, and which should remain choices?
- How would you migrate existing workloads and manage exceptions?
- What outcomes would prove the platform improves both compliance and delivery lead time?

### Q35.11 [L] (Scenario) — SaaS Tenant Isolation and Noisy Neighbors

**Scenario:** A SaaS product has several very large tenants and thousands of smaller tenants. Tenants share APIs, queues, compute, and data infrastructure, and large customers sometimes degrade service for others.

**Question:** Design a tenant isolation and scaling model that balances cost, fairness, security, and operational complexity.

- Consider tenant-aware rate limits, compute cells, data partitioning, queue isolation, quotas, and dedicated resources for exceptional tenants.
- How would onboarding, offboarding, data deletion/export, and tenant migration work?
- Which metrics would detect noisy-neighbor impact and demonstrate fairness?

### Q35.12 [A] (Scenario) — Enterprise Azure Strategy

**Scenario:** An enterprise has many product teams, legacy workloads, regulatory requirements, multiple identity and networking patterns, and pressure to modernize while controlling cost.

**Question:** Propose an Azure strategy covering resource organization, landing zones, compute/data choices, identity, networking, observability, security, modernization sequencing, and governance.

- What would you enforce centrally, offer as a paved road, or leave to teams?
- How would you prioritize work by risk and business value rather than adopt every Azure service at once?
- Define measurable outcomes for security, availability, deployment lead time, cost per business transaction, and platform adoption.
- How would you evolve standards and retire exceptions without disrupting workloads?
