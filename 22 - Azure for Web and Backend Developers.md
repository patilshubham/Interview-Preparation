# Azure for Web and Backend Developers — Complete Interview Questions

Practical questions only. No repetition. Levels: **J** Junior · **M** Mid · **S** Senior · **L** Lead · **A** Architect. Follow-ups indented where they naturally occur in a real interview.

---

## 1. Prerequisites & Fundamentals

- **(J)** What is HTTP?
  - What is HTTPS?
- **(J)** What is DNS?
  - How does DNS resolution work?
- **(J)** What is TLS?
  - Why does it matter?
- **(J)** What is an IP address?
  - What is CIDR notation?
- **(M)** What is a REST API?
  - What makes an API RESTful?
- **(M)** What is a relational database?
  - What is a NoSQL database?
- **(M)** What is a container?
  - How does it differ from a virtual machine?
- **(S)** What is OAuth 2.0?
  - What is OpenID Connect?
- **(S)** What is infrastructure as code?
  - Why is it important?
- **(S)** What is observability?
  - What are logs, metrics, and traces?

---

## 2. Azure Global Infrastructure

- **(J)** What is an Azure region?
  - What is a geography?
- **(J)** What is an Availability Zone?
  - Why does it matter?
- **(M)** What is a region pair?
  - How does it affect disaster recovery?
- **(M)** What is a regional service?
  - What is a global service?
- **(S)** How do service limits and quotas affect architecture?
  - How would you plan for them?
- **(S)** A workload requires 99.99% availability.
  - Which regional and zonal capabilities must exist?
- **(L)** How would you choose regions for a multi-region deployment?
- **(A)** How would you govern regional strategy across an enterprise?

---

## 3. Resource Hierarchy & Governance

- **(J)** What is a Microsoft Entra tenant?
  - What is a subscription?
- **(J)** What is a resource group?
  - What is a resource?
- **(M)** What is a management group?
  - How does policy inheritance work?
- **(M)** What are tags?
  - How would you use them?
- **(S)** How do you organize subscriptions for a workload?
  - What factors matter?
- **(S)** A company has one subscription for everything.
  - What risks exist?
- **(S)** A team cannot identify who owns a resource.
  - How would tagging and naming standards help?
- **(L)** How would you design resource hierarchy for an enterprise?
- **(A)** How would you govern resource organization across an enterprise?

---

## 4. Core Cloud Concepts

- **(J)** What is elasticity?
  - What is scalability?
- **(J)** What is high availability?
  - What is fault tolerance?
- **(M)** What is a managed service?
  - What trade-offs does it introduce?
- **(M)** What is consumption-based pricing?
  - How does it differ from reserved capacity?
- **(S)** What is the Shared Responsibility Model?
  - How does it apply to different service types?
- **(S)** A team expects Azure to handle all security.
  - What misunderstanding exists?
- **(L)** How would you evaluate managed versus self-managed services?
- **(A)** How would you govern cloud adoption across an enterprise?

---

## 5. Identity & Access Fundamentals

- **(J)** What is Microsoft Entra ID?
  - How does it differ from on-premises Active Directory?
- **(J)** What is a user?
  - What is a group?
- **(J)** What is a service principal?
  - What is a managed identity?
- **(M)** What is Azure RBAC?
  - What is a role assignment?
- **(M)** What is a scope?
  - How does inheritance work?
- **(M)** What is least privilege?
  - Why is it important?
- **(S)** How do system-assigned and user-assigned managed identities differ?
  - When would you use each?
- **(S)** What is multi-factor authentication?
  - How would you enforce it?
- **(S)** An application uses a client secret to access Azure resources.
  - How would you migrate to managed identity?
- **(L)** How would you design identity architecture for a workload?
- **(A)** How would you govern identity across an enterprise?

---

## 6. Compute Options Overview

- **(J)** What is Azure App Service?
  - What is Azure Functions?
- **(J)** What is Azure Container Apps?
  - What is Azure Kubernetes Service?
- **(J)** What is a virtual machine?
  - When would you use one?
- **(M)** How do you choose between App Service and Container Apps?
  - What factors matter?
- **(M)** How do you choose between Functions and Container Apps?
  - What workload characteristics matter?
- **(S)** What requirements justify AKS?
  - What operational complexity does it introduce?
- **(S)** A small API team is considering AKS.
  - What alternatives should be evaluated first?
- **(S)** A workload has unpredictable traffic spikes.
  - Which compute options scale most efficiently?
- **(L)** How would you design a compute strategy for a product?
- **(A)** How would you govern compute choices across an enterprise?

---

## 7. App Service Fundamentals

- **(J)** What is an App Service plan?
  - What is a Web App?
- **(J)** What is a runtime stack?
  - What is an application setting?
- **(M)** What is a deployment slot?
  - How does a slot swap work?
- **(M)** What is scale up?
  - What is scale out?
- **(S)** What is Always On?
  - Why does it matter?
- **(S)** What is a Health Check?
  - How does it work?
- **(S)** An App Service returns intermittent 503 responses during traffic spikes.
  - How would you inspect plan capacity, autoscale, health, and downstream limits?
- **(S)** A deployment-slot swap moves a production connection string into staging.
  - Which slot-setting and release controls were missing?
- **(L)** How would you design App Service for a production workload?
- **(A)** How would you standardize App Service across an enterprise?

---

## 8. Azure Functions Fundamentals

- **(J)** What is a trigger?
  - What is a binding?
- **(J)** What is a Function App?
  - What is a hosting plan?
- **(M)** What is stateless execution?
  - Why does it matter?
- **(M)** What is an execution timeout?
  - How would you handle long-running work?
- **(S)** What is a cold start?
  - How would you mitigate it?
- **(S)** How does scaling work for Functions?
  - What limits exist?
- **(S)** A Function times out even though its own computation is quick.
  - How would you investigate trigger behavior, dependencies, networking, and connection reuse?
- **(S)** Function scaling opens too many Azure SQL connections.
  - Which host concurrency, pooling, and architectural controls would you apply?
- **(L)** How would you design a Function App for production?
- **(A)** How would you govern Functions across an enterprise?

---

## 9. Container Fundamentals on Azure

- **(J)** What is Azure Container Registry?
  - What is a container image?
- **(J)** What is a Container App?
  - What is a revision?
- **(M)** What is a Container Apps environment?
  - What is ingress?
- **(M)** What is a scale rule?
  - How does scale to zero work?
- **(S)** What is the difference between a revision and a deployment slot?
- **(S)** How does traffic splitting work in Container Apps?
- **(S)** A Container App revision starts successfully but receives no traffic.
  - Which ingress, target port, health probe, and traffic-weight settings would you inspect?
- **(S)** A Container App scales to zero and its first request violates the latency target.
  - Would minimum replicas, prewarming, or another hosting model fit better?
- **(L)** How would you design container hosting for a workload?
- **(A)** How would you govern container platforms across an enterprise?

---

## 10. Azure Kubernetes Service Overview

- **(J)** What is Kubernetes?
  - What is a pod?
- **(M)** What is a node pool?
  - What is a cluster?
- **(M)** What is a deployment in Kubernetes?
  - What is a service?
- **(S)** What is ingress?
  - How does it work in AKS?
- **(S)** What is a namespace?
  - How would you use them?
- **(S)** An AKS proposal adds substantial operational work for a small API estate.
  - Which App Service or Container Apps requirements should be evaluated first?
- **(L)** When would you recommend AKS over managed alternatives?
- **(A)** How would you govern Kubernetes adoption across an enterprise?

---

## 11. Storage Services

- **(J)** What is a storage account?
  - What is Blob Storage?
- **(J)** What is Azure Files?
  - What is Queue Storage?
- **(M)** What is Table Storage?
  - What is a managed disk?
- **(M)** How do you choose between Blob, Files, and Disks?
  - What access patterns matter?
- **(S)** What are block blobs?
  - What are append blobs?
  - What are page blobs?
- **(S)** A workload needs shared file access across multiple VMs.
  - Which storage service would you choose?
- **(L)** How would you design storage for a web application?
- **(A)** How would you govern storage across an enterprise?

---

## 12. Blob Storage Fundamentals

- **(J)** What is a container?
  - What is a blob?
- **(J)** What is a virtual directory?
  - How does it differ from a real directory?
- **(M)** What is an access tier?
  - What is lifecycle management?
- **(M)** What is versioning?
  - What is soft delete?
- **(S)** What is a Shared Access Signature?
  - How does it work?
- **(S)** What is a User Delegation SAS?
  - How does it differ from an account SAS?
- **(S)** What is public-access prevention?
  - Why is it important?
- **(S)** Users can download private blobs after a long-lived SAS leaks.
  - How would user-delegation SAS, short expiry, scope, and revocation improve the design?
- **(S)** Large browser uploads overwhelm the web application.
  - How would direct block-blob upload change the request path?
- **(L)** How would you design Blob Storage for a web application?
- **(A)** How would you govern Blob Storage across an enterprise?

---

## 13. Database Options Overview

- **(J)** What is Azure SQL Database?
  - What is Azure Database for PostgreSQL?
- **(J)** What is Azure Cosmos DB?
  - What is Azure Managed Redis?
- **(M)** When would you choose a relational database?
  - When would you choose a document database?
- **(M)** What is a key-value store?
  - When would you use one?
- **(S)** How do you choose between Azure SQL and Cosmos DB?
  - What workload characteristics matter?
- **(S)** A workload needs global distribution with low latency.
  - Which database options would you evaluate?
- **(L)** How would you design a data strategy for a web application?
- **(A)** How would you govern database choices across an enterprise?

---

## 14. Azure SQL Database

- **(J)** What is a service tier?
  - What is a compute tier?
- **(M)** What is zone redundancy?
  - Why does it matter?
- **(M)** What is point-in-time restore?
  - How does it work?
- **(S)** What is geo-replication?
  - What is a failover group?
- **(S)** What is connection pooling?
  - Why is it important?
- **(S)** Azure SQL CPU is low, but requests fail because the connection pool is exhausted.
  - Which transaction, pooling, and application patterns would you inspect?
- **(S)** A geo-replicated Azure SQL secondary returns stale data after a write.
  - Which consistency requirement should determine the read endpoint?
- **(S)** A failover group switches regions, but application errors continue.
  - How should DNS, retries, pools, and idempotency behave?
- **(S)** A schema migration locks a large production table.
  - How would expand-and-contract deployment reduce the risk?
- **(L)** How would you design Azure SQL for a production workload?
- **(A)** How would you govern Azure SQL across an enterprise?

---

## 15. Azure Database for PostgreSQL

- **(J)** What is a flexible server?
  - What is a single server?
- **(M)** What is high availability?
  - How does it work?
- **(M)** What is read replica?
  - When would you use one?
- **(S)** What is connection pooling?
  - How does PgBouncer help?
- **(S)** A PostgreSQL workload has high read traffic.
  - How would you scale reads?
- **(S)** A migration from on-premises PostgreSQL is planned.
  - What compatibility and operational factors matter?
- **(L)** How would you design PostgreSQL for a production workload?
- **(A)** How would you govern PostgreSQL across an enterprise?

---

## 16. Azure Cosmos DB

- **(J)** What is a container?
  - What is an item?
- **(J)** What is a partition key?
  - Why is it important?
- **(M)** What is a Request Unit?
  - How is it consumed?
- **(M)** What is a consistency level?
  - How do they differ?
- **(S)** What is a logical partition?
  - What is a physical partition?
- **(S)** What is a point read?
  - Why is it more efficient than a query?
- **(S)** What is an indexing policy?
  - How would you customize it?
- **(S)** What is optimistic concurrency?
  - How do ETags support it?
- **(S)** Cosmos DB returns frequent 429 responses despite low average usage.
  - How would partition keys, hot partitions, and Request Units explain it?
- **(S)** A Cosmos DB cross-partition query works in testing but becomes expensive in production.
  - How would access patterns and partition design change?
- **(S)** Concurrent Cosmos DB updates overwrite each other.
  - How would ETags and conditional writes prevent lost updates?
- **(L)** How would you design Cosmos DB for a production workload?
- **(A)** How would you govern Cosmos DB across an enterprise?

---

## 17. Azure Managed Redis

- **(J)** What is a cache?
  - Why is caching important?
- **(M)** What is the cache-aside pattern?
  - How does it work?
- **(M)** What is expiration?
  - What is invalidation?
- **(S)** What is a cache stampede?
  - How would you prevent it?
- **(S)** What is session state?
  - What are the trade-offs of storing it in cache?
- **(S)** A cache is used for session state but sessions are lost during failover.
  - How would you redesign session management?
- **(L)** How would you design caching for a web application?
- **(A)** How would you govern caching across an enterprise?

---

## 18. Networking Fundamentals

- **(J)** What is a Virtual Network?
  - What is a subnet?
- **(J)** What is a Network Security Group?
  - What is a route table?
- **(M)** What is a public IP address?
  - What is a NAT Gateway?
- **(M)** What is a Private Endpoint?
  - How does it differ from a Service Endpoint?
- **(S)** What is VNet peering?
  - How does it work?
- **(S)** What is a Private DNS zone?
  - Why is it important?
- **(S)** An App Service with VNet Integration cannot be reached privately from the VNet.
  - What misunderstanding exists between outbound integration and inbound Private Endpoint?
- **(S)** A service resolves a Private Endpoint to its public address.
  - Which Private DNS link and name-resolution path would you inspect?
- **(S)** An application in a subnet cannot reach the internet after forced tunneling.
  - How would routes, firewall policy, NAT, and DNS explain it?
- **(S)** Cloud clients intermittently exhaust outbound connections.
  - How would SNAT ports, connection reuse, NAT Gateway, and private endpoints affect the diagnosis?
- **(L)** How would you design networking for a web application?
- **(A)** How would you govern networking across an enterprise?

---

## 19. Traffic & API Services

- **(J)** What is Azure Front Door?
  - What is Application Gateway?
- **(J)** What is Azure Load Balancer?
  - What is API Management?
- **(M)** What is Azure DNS?
  - How does it work?
- **(M)** How do you choose between Front Door and Application Gateway?
  - What factors matter?
- **(S)** What is a Web Application Firewall?
  - When is it needed?
- **(S)** What is TLS termination?
  - Where should it occur?
- **(S)** Front Door marks an origin unhealthy while direct requests succeed.
  - Which host header, certificate, path, and probe behavior would you verify?
- **(S)** Application Gateway returns 502 for healthy application instances.
  - Which backend protocol, probe, DNS, and timeout evidence would you inspect?
- **(S)** Front Door serves stale static assets after deployment.
  - How would immutable asset names and cache policy change the release model?
- **(L)** How would you design traffic routing for a web application?
- **(A)** How would you govern edge services across an enterprise?

---

## 20. API Management

- **(J)** What is an API?
  - What is an operation?
- **(M)** What is a product?
  - What is a subscription?
- **(M)** What is a policy?
  - How does it work?
- **(S)** What is JWT validation?
  - How would you configure it?
- **(S)** What is rate limiting?
  - What is a quota?
- **(S)** What is request transformation?
  - When would you use it?
- **(S)** What is caching in API Management?
  - How does it work?
- **(S)** An API Management subscription key is treated as end-user authentication.
  - What security boundary is missing?
- **(L)** How would you design API Management for a platform?
- **(A)** How would you govern APIs across an enterprise?

---

## 21. Messaging & Events Overview

- **(J)** What is Service Bus?
  - What is Event Grid?
- **(J)** What is Event Hubs?
  - What is Queue Storage?
- **(M)** What is a queue?
  - What is publish-subscribe?
- **(M)** What is an event stream?
  - How does it differ from a queue?
- **(S)** How do you choose between Service Bus, Event Grid, Event Hubs, and Queue Storage?
  - What delivery, ordering, and replay needs matter?
- **(S)** A workload needs ordered message processing.
  - Which service and features would you use?
- **(L)** How would you design messaging for a distributed application?
- **(A)** How would you govern messaging across an enterprise?

---

## 22. Service Bus

- **(J)** What is a queue?
  - What is a topic?
- **(J)** What is a subscription?
  - How does it differ from a queue?
- **(M)** What is peek-lock receive mode?
  - How does it work?
- **(M)** What is a dead-letter queue?
  - When does a message go there?
- **(S)** What is lock duration?
  - What happens when a lock expires?
- **(S)** What is duplicate detection?
  - How does it differ from consumer idempotency?
- **(S)** What are sessions?
  - When would you use them?
- **(S)** A Service Bus consumer processes the same payment message twice.
  - How would idempotency and lock duration address different causes?
- **(S)** A message lock expires during slow processing and another instance receives the message.
  - How should renewal and handler duration be designed?
- **(S)** A dead-letter queue grows for hours without an alert.
  - What telemetry, replay, and operator workflow should exist?
- **(L)** How would you design Service Bus for a production workload?
- **(A)** How would you govern Service Bus across an enterprise?

---

## 23. Event Grid & Event Hubs

- **(J)** What is an event?
  - What is a publisher?
  - What is a subscriber?
- **(M)** What is an event subscription?
  - What is filtering?
- **(M)** What is a partition?
  - What is a consumer group?
- **(S)** What is checkpointing?
  - How does it work?
- **(S)** What is Capture?
  - When would you use it?
- **(S)** Event Grid delivers duplicate or out-of-order notifications.
  - What assumptions must the handler avoid?
- **(S)** One Event Hubs partition is overloaded because a single customer produces most events.
  - How would partition-key design change?
- **(L)** How would you design event-driven architecture?
- **(A)** How would you govern events across an enterprise?

---

## 24. Configuration & Secrets

- **(J)** What is an application setting?
  - What is a connection string?
- **(J)** What is Azure Key Vault?
  - What is Azure App Configuration?
- **(M)** What is a secret?
  - What is a key?
  - What is a certificate?
- **(M)** What is a Key Vault reference?
  - How does it work?
- **(S)** What is a managed identity?
  - How does it access Key Vault?
- **(S)** What is secret rotation?
  - How would you automate it?
- **(S)** An application has secrets in source code.
  - How would you remediate?
- **(S)** A Key Vault firewall change blocks production during secret refresh.
  - How would caching, private access, and rollout controls reduce impact?
- **(L)** How would you design configuration and secret management?
- **(A)** How would you govern secrets across an enterprise?

---

## 25. Monitoring & Observability

- **(J)** What is Azure Monitor?
  - What is Application Insights?
- **(J)** What is a Log Analytics workspace?
  - What is an alert?
- **(M)** What is the Activity Log?
  - How does it differ from application logs?
- **(M)** What is a metric?
  - What is a trace?
- **(S)** What is distributed tracing?
  - How does it work?
- **(S)** What is KQL?
  - How would you use it?
- **(S)** What is sampling?
  - How does adaptive sampling work?
- **(S)** API latency rises, but average response time remains normal.
  - How would Application Insights percentiles and dependency traces reveal tail latency?
- **(S)** Adaptive sampling hides rare critical failures.
  - Which telemetry should remain unsampled or use separate metrics?
- **(S)** Log Analytics cost doubles after a release.
  - How would table volume, verbosity, retention, and data-collection rules identify the cause?
- **(S)** An alert fires during every deployment and responders ignore it.
  - How would thresholds, deployment annotations, and runbooks improve it?
- **(L)** How would you design observability for a web application?
- **(A)** How would you govern observability across an enterprise?

---

## 26. Deployment Fundamentals

- **(J)** What is an immutable artifact?
  - Why is immutability important?
- **(J)** What is a container image?
  - How is it versioned?
- **(M)** What is a deployment slot?
  - What is a revision?
- **(M)** What is infrastructure as code?
  - Why is it important?
- **(S)** What is Bicep?
  - What is an ARM template?
  - What is Terraform?
- **(S)** What is a what-if deployment?
  - How does it work?
- **(S)** What is blue-green deployment?
  - What is canary deployment?
- **(S)** How do application and database deployments remain backward compatible?
- **(L)** How would you design a deployment strategy?
- **(A)** How would you govern deployments across an enterprise?

---

## 27. .NET on Azure

- **(J)** What is the Azure SDK for .NET?
  - What is `Azure.Identity`?
- **(M)** What is `DefaultAzureCredential`?
  - How does it find a credential?
- **(M)** How do you deploy ASP.NET Core to App Service?
  - How do you deploy to Container Apps?
- **(S)** How should Azure SDK clients be reused?
  - Why does it matter?
- **(S)** How should EF Core connection pooling interact with Azure SQL limits?
- **(S)** How should a .NET Service Bus consumer handle duplicate delivery?
- **(S)** An ASP.NET Core service creates a new `BlobServiceClient` for every request.
  - What connection and resource issues can client reuse prevent?
- **(S)** `DefaultAzureCredential` selects an unexpected developer credential locally.
  - How would you make local identity behavior explicit without changing production code?
- **(S)** EF Core transient retries repeat an operation that also sends a Service Bus message.
  - How would transaction and idempotency boundaries change?
- **(S)** A .NET isolated Function stores database and SDK clients in reusable services.
  - Which state is safe across invocations?
- **(S)** A Container App ignores its termination signal and drops requests during revision rollout.
  - How should ASP.NET Core graceful shutdown work?
- **(S)** A Service Bus processor abandons messages after cancellation and repeatedly redelivers them.
  - How should settlement, lock renewal, and shutdown coordinate?
- **(S)** App Configuration refresh causes a burst of Key Vault requests.
  - How should caching and refresh intervals be designed?
- **(L)** How would you design a .NET application for Azure?
- **(A)** How would you standardize .NET on Azure across an enterprise?

---

## 28. Caching Strategies

- **(J)** What is caching?
  - Why is it important?
- **(M)** What is cache-aside?
  - What is write-through?
- **(M)** What is expiration?
  - What is sliding expiration?
- **(S)** What is cache invalidation?
  - How would you handle it?
- **(S)** What is a cache stampede?
  - How would you prevent it?
- **(S)** A cache is used for session state but sessions are lost during failover.
  - How would you redesign session management?
- **(L)** How would you design caching for a web application?
- **(A)** How would you govern caching across an enterprise?

---

## 29. Resilience Patterns

- **(J)** What is a retry?
  - Why is it important?
- **(M)** What is exponential backoff?
  - What is jitter?
- **(M)** What is a circuit breaker?
  - How does it work?
- **(S)** What is a timeout?
  - How would you set one?
- **(S)** What is bulkhead isolation?
  - When would you use it?
- **(S)** What is rate limiting?
  - What is load shedding?
- **(S)** A downstream service is slow but not failing.
  - How would timeout, retry, and circuit breaker policies interact?
- **(S)** Retries make an outage worse.
  - How would you prevent retry storms?
- **(L)** How would you design resilience for a distributed application?
- **(A)** How would you govern resilience across an enterprise?

---

## 30. Multi-Region Architecture

- **(J)** What is a multi-region deployment?
  - Why would you use one?
- **(M)** What is active-passive?
  - What is active-active?
- **(M)** What is RTO?
  - What is RPO?
- **(S)** What is data replication?
  - How does it work?
- **(S)** What is conflict resolution?
  - When is it needed?
- **(S)** A workload requires 99.99% availability, but its data tier is single-region.
  - Which failure modes and costs must be addressed?
- **(S)** An organization wants active-active multi-region writes for every service.
  - Which workloads justify the conflict and operational complexity?
- **(S)** A regional outage affects a critical API.
  - How would RTO, RPO, data replication, and Front Door failover determine the response?
- **(L)** How would you design a multi-region architecture?
- **(A)** How would you govern multi-region strategy across an enterprise?

---

## 31. Security Architecture

- **(J)** What is a firewall?
  - What is a Web Application Firewall?
- **(M)** What is DDoS Protection?
  - How does it work?
- **(M)** What is Defender for Cloud?
  - What does it provide?
- **(S)** What is Microsoft Sentinel?
  - How does it integrate?
- **(S)** What is a private endpoint?
  - Why is it more secure than a public endpoint?
- **(S)** What is egress restriction?
  - Why is it important?
- **(S)** A storage account is reachable publicly despite Private Endpoints.
  - Which public network and firewall settings remain relevant?
- **(S)** A leaked service-principal secret is used from an unexpected location.
  - How would you contain it and migrate to workload federation?
- **(S)** A CI pipeline can assign itself broader Azure roles.
  - Which deployment identity and role-assignment permissions should be restricted?
- **(L)** How would you design security architecture for a web application?
- **(A)** How would you govern security across an enterprise?

---

## 32. Cost Optimization

- **(J)** What is consumption-based pricing?
  - What is a reservation?
- **(M)** What is Azure Savings Plan?
  - How does it differ from a reservation?
- **(M)** What is Cost Management?
  - How would you use it?
- **(S)** What are common cost drivers for web applications?
  - How would you optimize them?
- **(S)** What is data egress?
  - How can it become expensive?
- **(S)** What is Log Analytics ingestion cost?
  - How would you control it?
- **(S)** Cosmos DB and Application Insights dominate the monthly bill.
  - Which usage and unit-cost metrics would you inspect first?
- **(S)** A workload is over-provisioned but under-utilized.
  - How would you rightsize it?
- **(L)** How would you design cost optimization for a workload?
- **(A)** How would you govern cost across an enterprise?

---

## 33. Performance Optimization

- **(J)** What is latency?
  - What is throughput?
- **(M)** What is a latency budget?
  - How would you use one?
- **(M)** What is compression?
  - When would you use it?
- **(S)** What is connection reuse?
  - Why is it important?
- **(S)** What is asynchronous offloading?
  - When would you use it?
- **(S)** What is data locality?
  - How does it affect performance?
- **(S)** A web application has high tail latency.
  - How would you investigate?
- **(L)** How would you design for performance?
- **(A)** How would you govern performance across an enterprise?

---

## 34. Troubleshooting Method

- **(S)** How would you trace a request from DNS to application?
- **(S)** What is the Activity Log used for?
- **(S)** How would you use Application Insights to diagnose an issue?
- **(S)** What is Network Watcher?
  - How would you use it?
- **(S)** What is Resource Health?
  - What is Service Health?
- **(S)** How would you diagnose a 403 response?
- **(S)** How would you diagnose a 503 response?
- **(S)** How would you diagnose a timeout?
- **(S)** A deployment succeeds but users report errors.
  - How would you investigate?
- **(L)** How would you troubleshoot a complex Azure issue?
- **(A)** How would you govern troubleshooting across an enterprise?

---

## 35. Advanced Networking

- **(S)** What is hub-and-spoke topology?
  - Why is it used?
- **(S)** What is Virtual WAN?
  - How does it differ from hub-and-spoke?
- **(S)** What is centralized egress?
  - Why is it important?
- **(S)** What is Azure Firewall?
  - How does it work?
- **(S)** What is Private Link?
  - How does it work?
- **(S)** What is Private DNS resolution?
  - How does it work across VNets?
- **(S)** What is NSG flow logging?
  - How would you use it?
- **(S)** What is hybrid connectivity?
  - How would you design it?
- **(S)** What causes SNAT port exhaustion?
  - How would you prevent it?
- **(L)** How would you design network architecture for a web application?
- **(A)** How would you govern network architecture across an enterprise?

---

## 36. Advanced App Service & Container Apps

- **(S)** What is instance warm-up?
  - Why does it matter?
- **(S)** How do you choose an autoscale signal?
  - What factors matter?
- **(S)** What is per-app scaling?
  - How does it differ from plan-level scaling?
- **(S)** What is KEDA-based scaling in Container Apps?
  - How does it work?
- **(S)** How does revision traffic and rollback work?
- **(S)** How would you protect downstream capacity?
- **(S)** What is zone-redundant hosting?
  - How does it work?
- **(S)** A Container App scales to zero and its first request violates the latency target.
  - Would minimum replicas, prewarming, or another hosting model fit better?
- **(L)** How would you design scalable hosting for a workload?
- **(A)** How would you govern hosting across an enterprise?

---

## 37. Advanced Functions & Event-Driven Reliability

- **(S)** What are trigger-specific delivery semantics?
- **(S)** How does host instance scaling work?
- **(S)** What are concurrency controls?
- **(S)** What is batch processing?
- **(S)** What is partial failure behavior?
- **(S)** What is duplicate invocation?
- **(S)** What is Durable Functions orchestration determinism?
- **(S)** What are storage-provider dependencies?
- **(S)** What is idempotent activity design?
- **(S)** A Durable Functions orchestration behaves differently during replay.
  - Which nondeterministic code should move into activities?
- **(L)** How would you design reliable event-driven processing?
- **(A)** How would you govern event-driven architecture across an enterprise?

---

## 38. Advanced Azure SQL Performance & Resilience

- **(S)** What is a connection limit?
  - What is a worker limit?
- **(S)** What is Query Store?
  - How would you use it?
- **(S)** What is an execution plan?
  - How would you analyze it?
- **(S)** What is read scale-out?
  - When would you use it?
- **(S)** What is an elastic pool?
  - When would you use one?
- **(S)** What is geo-replication lag?
  - How would you monitor it?
- **(S)** What is online schema evolution?
- **(S)** What are retry and transaction boundaries?
- **(S)** What is restore testing?
  - Why is it important?
- **(S)** A schema migration locks a large production table.
  - How would expand-and-contract deployment reduce the risk?
- **(L)** How would you design Azure SQL for high performance?
- **(A)** How would you govern database performance across an enterprise?

---

## 39. Advanced Cosmos DB Design

- **(S)** What are hierarchical partition keys?
- **(S)** What are synthetic partition keys?
- **(S)** How do you estimate Request Units?
- **(S)** What is autoscale throughput?
- **(S)** What is query fan-out?
- **(S)** What are global secondary indexing alternatives?
- **(S)** What is multi-region writes?
- **(S)** What is conflict resolution?
- **(S)** What is session-token propagation?
- **(S)** What is Change Feed Processor?
- **(S)** What is integrated cache?
  - What are the trade-offs?
- **(S)** A Cosmos DB cross-partition query works in testing but becomes expensive in production.
  - How would access patterns and partition design change?
- **(L)** How would you design Cosmos DB for global scale?
- **(A)** How would you govern Cosmos DB across an enterprise?

---

## 40. Advanced Event-Driven Reliability

- **(S)** What is at-least-once delivery?
- **(S)** What is an idempotency key?
- **(S)** What is the Transactional Outbox pattern?
- **(S)** What are Service Bus transactions?
- **(S)** What is message ordering scope?
- **(S)** What is lock-loss recovery?
- **(S)** What is poison-message quarantine?
- **(S)** What is schema evolution?
- **(S)** What is replay and repair?
- **(S)** What is eventual-consistency observability?
- **(S)** A database transaction commits, but its Service Bus event is never sent.
  - How would a Transactional Outbox close the dual-write gap?
- **(L)** How would you design reliable event-driven integration?
- **(A)** How would you govern event-driven reliability across an enterprise?

---

## 41. Advanced Resilience Patterns

- **(S)** What is a timeout budget?
- **(S)** What is retry with exponential backoff and jitter?
- **(S)** What is a circuit breaker?
- **(S)** What is bulkhead isolation?
- **(S)** What is rate limiting?
- **(S)** What is load shedding?
- **(S)** What is queue-based load leveling?
- **(S)** What is graceful degradation?
- **(S)** What is zone-redundant design?
- **(S)** A zone-redundant application still fails because every request depends on one non-zonal component.
  - How would you find the hidden failure domain?
- **(S)** A queue buffers an outage but creates a massive recovery backlog.
  - How would consumer scaling and downstream protection balance recovery speed?
- **(L)** How would you design resilient distributed systems?
- **(A)** How would you govern resilience across an enterprise?

---

## 42. Advanced Security Architecture

- **(S)** What is a managed identity?
  - What is workload federation?
- **(S)** What is Key Vault key lifecycle?
  - What is secret lifecycle?
- **(S)** What are customer-managed keys?
  - When would you use them?
- **(S)** What is Private Link?
  - How does it secure access?
- **(S)** What are WAF policies?
  - How would you configure them?
- **(S)** What is DDoS Protection?
  - How does it work?
- **(S)** What is Defender for Cloud?
  - What does it provide?
- **(S)** What is Microsoft Sentinel?
  - How would you integrate it?
- **(S)** What are egress restrictions?
- **(S)** What is just-in-time privileged access?
- **(S)** A regulated system requires approvals, but releases must remain frequent.
  - How would you automate evidence and use risk-based gates?
- **(L)** How would you design security architecture for a regulated workload?
- **(A)** How would you govern security across an enterprise?

---

## 43. Supply-Chain Security

- **(S)** What is container registry scanning?
- **(S)** What is dependency scanning?
- **(S)** What are signed images?
- **(S)** What is a federated CI/CD identity?
- **(S)** What are protected deployment environments?
- **(S)** What is immutable artifact promotion?
- **(S)** What is a software bill of materials?
- **(S)** A popular third-party pipeline action is compromised.
  - How would version pinning, provenance, and runner isolation reduce exposure?
- **(L)** How would you design supply-chain security?
- **(A)** How would you govern supply-chain security across an enterprise?

---

## 44. Observability at Scale

- **(S)** What is a service-level indicator?
  - What is a service-level objective?
- **(S)** What is sampling?
  - What is adaptive sampling?
- **(S)** What are high-cardinality controls?
- **(S)** What are Log Analytics table plans?
  - What is retention?
- **(S)** What is workspace topology?
- **(S)** What is cross-resource correlation?
- **(S)** What are deployment markers?
- **(S)** How would you prevent alert fatigue?
- **(S)** API latency rises, but average response time remains normal.
  - How would Application Insights percentiles and dependency traces reveal tail latency?
- **(L)** How would you design observability at scale?
- **(A)** How would you govern observability across an enterprise?

---

## 45. Advanced Deployment

- **(S)** What is a slot swap?
  - What is warm-up?
- **(S)** What is Container Apps revision traffic?
- **(S)** What are Front Door weighted origins?
- **(S)** What are feature flags?
- **(S)** What are backward-compatible API changes?
- **(S)** What are backward-compatible schema changes?
- **(S)** What is automated health evaluation?
- **(S)** What are infrastructure rollback limits?
- **(S)** What is disaster-recovery deployment parity?
- **(S)** A deployment-slot swap moves a production connection string into staging.
  - Which slot-setting and release controls were missing?
- **(L)** How would you design advanced deployment for a workload?
- **(A)** How would you govern deployment across an enterprise?

---

## 46. Platform Engineering on Azure

- **(S)** What is an internal developer platform?
- **(S)** What is a landing zone?
  - What is subscription vending?
- **(S)** What are approved Bicep or Terraform modules?
- **(S)** What are deployment templates?
- **(S)** What are observability defaults?
- **(S)** What are security and cost guardrails?
- **(S)** What is developer self-service?
- **(S)** What are escape hatches?
- **(S)** Teams create separate networks, gateways, identities, and logging without common controls.
  - What should a landing zone and platform standardize?
- **(S)** A central platform team is a bottleneck for all deployments.
  - How would you redesign ownership and self-service?
- **(L)** How would you build a platform on Azure?
- **(A)** How would you govern platform engineering across an enterprise?

---

## 47. Production Readiness

- **(S)** What are service-level objectives?
- **(S)** What is capacity planning?
  - What is quota review?
- **(S)** What is dependency failure behavior?
- **(S)** What is backup and restore evidence?
- **(S)** What is a security review?
- **(S)** What is a cost forecast?
- **(S)** What is operational ownership?
- **(S)** What is a rollback plan?
  - What is a recovery plan?
- **(S)** A workload is about to go to production.
  - What readiness checks would you require?
- **(L)** How would you design production readiness?
- **(A)** How would you govern production readiness across an enterprise?

---

## 48. Incident Leadership

- **(S)** What is containment?
- **(S)** What is evidence preservation?
- **(S)** What is cross-service correlation?
- **(S)** What is Azure support escalation?
- **(S)** What is customer communication?
- **(S)** What are post-incident corrective actions?
- **(S)** What is systemic prevention?
- **(S)** A production incident affects multiple services.
  - How would you lead the response?
- **(L)** How would you lead an incident?
- **(A)** How would you govern incident response across an enterprise?

---

## 49. FinOps Collaboration

- **(S)** What is unit economics?
- **(S)** What is cost attribution?
- **(S)** What are architecture cost drivers?
- **(S)** What is commitment utilization?
- **(S)** What is waste elimination?
- **(S)** What are performance-cost trade-offs?
- **(S)** What is cost anomaly response?
- **(S)** Cosmos DB and Application Insights dominate the monthly bill.
  - Which usage and unit-cost metrics would you inspect first?
- **(L)** How would you collaborate with FinOps?
- **(A)** How would you govern cost across an enterprise?

---

## 50. Modernization

- **(S)** What is rehost?
  - What is refactor?
  - What is rearchitect?
  - What is rebuild?
  - What is replace?
- **(S)** What is a strangler migration?
- **(S)** What is Azure Migrate?
- **(S)** What is database migration?
- **(S)** What is dual-run?
- **(S)** What is rollback?
- **(S)** What is managed-service adoption?
- **(S)** A legacy application must move to Azure without a long outage.
  - How would rehost, managed-service adoption, and incremental refactoring be sequenced?
- **(L)** How would you plan a modernization?
- **(A)** How would you govern modernization across an enterprise?

---

## 51. Enterprise Hierarchy & Landing Zones

- **(S)** What is an Entra tenant strategy?
- **(S)** What are management groups?
- **(S)** What are subscriptions by workload and environment?
- **(S)** What is resource-group ownership?
- **(S)** What is Azure Policy inheritance?
- **(S)** What are central platform subscriptions?
- **(S)** What are security and log-archive boundaries?
- **(S)** A company has no landing zone.
  - How would you design one?
- **(L)** How would you design enterprise hierarchy?
- **(A)** How would you govern enterprise hierarchy across an organization?

---

## 52. Identity Architecture

- **(S)** What is workforce federation?
- **(S)** What is customer identity?
- **(S)** What are managed workload identities?
- **(S)** What is cross-tenant access?
- **(S)** What is Privileged Identity Management?
- **(S)** What is break-glass access?
- **(S)** What is central policy with subscription isolation?
- **(S)** Security wants centralized controls while teams need deployment autonomy.
  - Which tenant, subscription, policy, identity, and platform boundaries provide both?
- **(L)** How would you design identity architecture?
- **(A)** How would you govern identity across an enterprise?

---

## 53. Network Architecture

- **(S)** What is hub-and-spoke?
  - What is Virtual WAN?
- **(S)** What is Private Link service exposure?
- **(S)** What is centralized egress?
  - What is distributed egress?
- **(S)** What are Azure Firewall and WAF boundaries?
- **(S)** What is Private DNS architecture?
- **(S)** What is hybrid connectivity?
- **(S)** What is network segmentation?
- **(S)** What is DDoS protection?
- **(S)** A company must connect multiple VNets and on-premises.
  - How would you design the network?
- **(L)** How would you design network architecture?
- **(A)** How would you govern network architecture across an enterprise?

---

## 54. Web Platform Architecture

- **(S)** What is a Front Door edge tier?
- **(S)** What is API Management?
- **(S)** What are App Service, Container Apps, and Functions?
- **(S)** What are domain-aligned data stores?
- **(S)** What is asynchronous integration?
- **(S)** What is shared observability?
- **(S)** What is self-service delivery?
- **(S)** A web application must serve global users with low latency.
  - How would you design the architecture?
- **(L)** How would you design a web platform?
- **(A)** How would you govern web platform architecture across an enterprise?

---

## 55. Multi-Region Architecture (Advanced)

- **(S)** What are business RTO and RPO?
- **(S)** What are regional service capabilities?
- **(S)** What is Front Door traffic routing?
- **(S)** What is stateless compute replication?
- **(S)** What is data replication?
- **(S)** What is a conflict strategy?
- **(S)** What is failover orchestration?
- **(S)** What is failback?
- **(S)** A workload requires 99.99% availability, but its data tier is single-region.
  - Which failure modes and costs must be addressed?
- **(S)** An organization wants active-active multi-region writes for every service.
  - Which workloads justify the conflict and operational complexity?
- **(L)** How would you design multi-region architecture?
- **(A)** How would you govern multi-region architecture across an enterprise?

---

## 56. Security Architecture (Advanced)

- **(S)** What are preventive controls?
  - What are detective controls?
  - What are responsive controls?
- **(S)** What are organization-wide activity and diagnostic logs?
- **(S)** What are Defender for Cloud and Sentinel?
- **(S)** What is Key Vault ownership?
- **(S)** What is a data perimeter?
- **(S)** What is workload and tenant isolation?
- **(S)** What is supply-chain trust?
- **(S)** What is incident-response access?
- **(S)** A regulated system requires approvals, but releases must remain frequent.
  - How would you automate evidence and use risk-based gates?
- **(L)** How would you design security architecture?
- **(A)** How would you govern security architecture across an enterprise?

---

## 57. Data Platform Architecture

- **(S)** What are operational workloads?
  - What are analytical workloads?
- **(S)** What is data ownership?
  - What is data sharing?
- **(S)** What is streaming ingestion?
  - What is batch ingestion?
- **(S)** What is governance?
  - What is cataloging?
- **(S)** What is encryption?
  - What is retention?
- **(S)** What is data residency?
- **(S)** What is backup isolation?
- **(S)** A company needs real-time analytics on operational data.
  - How would you design the data platform?
- **(L)** How would you design a data platform?
- **(A)** How would you govern data architecture across an enterprise?

---

## 58. Reliability Architecture

- **(S)** What are availability targets by user journey?
- **(S)** What are failure domains?
- **(S)** What are bulkheads?
  - What are cells?
- **(S)** What is queue buffering?
- **(S)** What is dependency degradation?
- **(S)** What is regional evacuation?
- **(S)** What is disaster-recovery validation?
- **(S)** A zone-redundant application still fails because every request depends on one non-zonal component.
  - How would you find the hidden failure domain?
- **(L)** How would you design reliability architecture?
- **(A)** How would you govern reliability across an enterprise?

---

## 59. Governance

- **(S)** What is Azure Policy?
- **(S)** What are infrastructure modules?
- **(S)** What is tagging?
  - What is ownership?
- **(S)** What are service and region restrictions?
- **(S)** What are security and cost guardrails?
- **(S)** What are architecture decision records?
- **(S)** What are Well-Architected reviews?
- **(S)** What is exception ownership?
  - What is exception expiration?
- **(S)** A central team approves every resource deployment.
  - How would you move to guardrails?
- **(L)** How would you design governance?
- **(A)** How would you govern across an enterprise?

---

## 60. Architecture Outcomes

- **(S)** What is availability?
- **(S)** What is security?
- **(S)** What is performance?
- **(S)** What is deployment autonomy?
- **(S)** What is recovery capability?
- **(S)** What is developer productivity?
- **(S)** What is cost efficiency?
- **(S)** What is operational complexity?
- **(S)** How would you measure architecture outcomes?
- **(L)** How would you design for architecture outcomes?
- **(A)** How would you govern architecture outcomes across an enterprise?

---

## 61. Scenario-Based Questions — Compute & Deployment Failures

**S1. App Service 503s During Traffic Spikes**
An ASP.NET Core API on App Service returns intermittent 503 responses during traffic spikes.
- How would you inspect plan capacity, autoscale, health, and downstream limits?
- What would you change?

**S2. Slot Swap Moves Connection String**
A deployment-slot swap moves a production connection string into staging.
- Which slot-setting and release controls were missing?
- What would you fix?

**S3. Container App Revision Receives No Traffic**
A Container App revision starts successfully but receives no traffic.
- Which ingress, target port, health probe, and traffic-weight settings would you inspect?
- What would you change?

**S4. Container App Cold Start Latency**
A Container App scales to zero and its first request violates the latency target.
- Would minimum replicas, prewarming, or another hosting model fit better?
- What would you recommend?

**S5. Function Timeout Despite Fast Computation**
A Function times out even though its own computation is quick.
- How would you investigate trigger behavior, dependencies, networking, and connection reuse?
- What would you fix?

**S6. Function Scaling Exhausts SQL Connections**
Function scaling opens too many Azure SQL connections.
- Which host concurrency, pooling, and architectural controls would you apply?
- What would you change?

**S7. Durable Functions Replay Nondeterminism**
A Durable Functions orchestration behaves differently during replay.
- Which nondeterministic code should move into activities?
- What would you fix?

**S8. AKS for Small API Estate**
An AKS proposal adds substantial operational work for a small API estate.
- Which App Service or Container Apps requirements should be evaluated first?
- What would you recommend?

---

## 62. Scenario-Based Questions — Networking & Request-Path Troubleshooting

**S9. VNet Integration vs Private Endpoint Confusion**
An App Service with VNet Integration cannot be reached privately from the VNet.
- What misunderstanding exists between outbound integration and inbound Private Endpoint?
- What would you change?

**S10. Private Endpoint Resolves to Public Address**
A service resolves a Private Endpoint to its public address.
- Which Private DNS link and name-resolution path would you inspect?
- What would you fix?

**S11. Forced Tunneling Blocks Internet**
An application in a subnet cannot reach the internet after forced tunneling.
- How would routes, firewall policy, NAT, and DNS explain it?
- What would you change?

**S12. Front Door Origin Unhealthy**
Front Door marks an origin unhealthy while direct requests succeed.
- Which host header, certificate, path, and probe behavior would you verify?
- What would you fix?

**S13. Application Gateway 502**
Application Gateway returns 502 for healthy application instances.
- Which backend protocol, probe, DNS, and timeout evidence would you inspect?
- What would you change?

**S14. SNAT Port Exhaustion**
Cloud clients intermittently exhaust outbound connections.
- How would SNAT ports, connection reuse, NAT Gateway, and private endpoints affect the diagnosis?
- What would you change?

**S15. NSG Allows Flow But Traffic Blocked**
Network Security Groups allow a flow, but traffic is still blocked.
- Which routes, application listeners, firewall rules, and return path would you trace?
- What would you fix?

**S16. Front Door Serves Stale Assets**
Front Door serves stale static assets after deployment.
- How would immutable asset names and cache policy change the release model?
- What would you change?

---

## 63. Scenario-Based Questions — Data & Storage Problems

**S17. SQL Connection Pool Exhaustion**
Azure SQL CPU is low, but requests fail because the connection pool is exhausted.
- Which transaction, pooling, and application patterns would you inspect?
- What would you change?

**S18. Geo-Replicated SQL Stale Read**
A geo-replicated Azure SQL secondary returns stale data after a write.
- Which consistency requirement should determine the read endpoint?
- What would you fix?

**S19. Failover Group Switch Errors**
A failover group switches regions, but application errors continue.
- How should DNS, retries, pools, and idempotency behave?
- What would you change?

**S20. Schema Migration Locks Table**
A schema migration locks a large production table.
- How would expand-and-contract deployment reduce the risk?
- What would you change?

**S21. Cosmos DB 429s Despite Low Usage**
Cosmos DB returns frequent 429 responses despite low average usage.
- How would partition keys, hot partitions, and Request Units explain it?
- What would you fix?

**S22. Cosmos DB Cross-Partition Query Expensive**
A Cosmos DB cross-partition query works in testing but becomes expensive in production.
- How would access patterns and partition design change?
- What would you change?

**S23. Cosmos DB Lost Updates**
Concurrent Cosmos DB updates overwrite each other.
- How would ETags and conditional writes prevent lost updates?
- What would you implement?

**S24. Long-Lived SAS Leak**
Users can download private blobs after a long-lived SAS leaks.
- How would user-delegation SAS, short expiry, scope, and revocation improve the design?
- What would you change?

**S25. Browser Uploads Overwhelm Web App**
Large browser uploads overwhelm the web application.
- How would direct block-blob upload change the request path?
- What would you implement?

---

## 64. Scenario-Based Questions — Messaging & Distributed Failures

**S26. Duplicate Payment Processing**
A Service Bus consumer processes the same payment message twice.
- How would idempotency and lock duration address different causes?
- What would you fix?

**S27. Lock Expires During Slow Processing**
A message lock expires during slow processing and another instance receives the message.
- How should renewal and handler duration be designed?
- What would you change?

**S28. Dead-Letter Queue Grows Unnoticed**
A dead-letter queue grows for hours without an alert.
- What telemetry, replay, and operator workflow should exist?
- What would you implement?

**S29. Topic Subscribers Need Independent Retries**
Topic subscribers need independent retries and filters.
- How should subscriptions be configured?
- What would you change?

**S30. Event Grid Duplicate or Out-of-Order**
Event Grid delivers duplicate or out-of-order notifications.
- What assumptions must the handler avoid?
- What would you change?

**S31. Event Hubs Hot Partition**
One Event Hubs partition is overloaded because a single customer produces most events.
- How would partition-key design change?
- What would you fix?

**S32. Database Commits But Event Never Sent**
A database transaction commits, but its Service Bus event is never sent.
- How would a Transactional Outbox close the dual-write gap?
- What would you implement?

**S33. Function Retries Non-Idempotent Side Effect**
A Function retries a non-idempotent side effect after an ambiguous timeout.
- Where should idempotency be enforced?
- What would you change?

---

## 65. Scenario-Based Questions — Identity & Security Failures

**S34. DefaultAzureCredential 403 in Production**
Local development works with `DefaultAzureCredential`, but production receives 403.
- Which credential source, managed identity, scope, and role assignment would you inspect?
- What would you fix?

**S35. Contributor Cannot Read Key Vault Secrets**
An application has a Contributor role but cannot read Key Vault secrets.
- How do control-plane and data-plane permissions differ?
- What would you change?

**S36. System-Assigned Identity Lost on Recreation**
A system-assigned managed identity is lost when a resource is recreated.
- When would a user-assigned identity be safer?
- What would you recommend?

**S37. Storage Account Publicly Reachable**
A storage account is reachable publicly despite Private Endpoints.
- Which public network and firewall settings remain relevant?
- What would you fix?

**S38. Leaked Service Principal Secret**
A leaked service-principal secret is used from an unexpected location.
- How would you contain it and migrate to workload federation?
- What would you do?

**S39. API Management Key as Authentication**
An API Management subscription key is treated as end-user authentication.
- What security boundary is missing?
- What would you change?

**S40. Key Vault Firewall Blocks Production**
A Key Vault firewall change blocks production during secret refresh.
- How would caching, private access, and rollout controls reduce impact?
- What would you fix?

**S41. CI Pipeline Can Escalate Roles**
A CI pipeline can assign itself broader Azure roles.
- Which deployment identity and role-assignment permissions should be restricted?
- What would you change?

---

## 66. Scenario-Based Questions — Observability, Reliability & Cost

**S42. Tail Latency Hidden by Averages**
API latency rises, but average response time remains normal.
- How would Application Insights percentiles and dependency traces reveal tail latency?
- What would you investigate?

**S43. Sampling Hides Critical Failures**
Adaptive sampling hides rare critical failures.
- Which telemetry should remain unsampled or use separate metrics?
- What would you change?

**S44. Log Analytics Cost Doubles**
Log Analytics cost doubles after a release.
- How would table volume, verbosity, retention, and data-collection rules identify the cause?
- What would you change?

**S45. Alert Fatigue During Deployments**
An alert fires during every deployment and responders ignore it.
- How would thresholds, deployment annotations, and runbooks improve it?
- What would you change?

**S46. Hidden Single Point of Failure**
A zone-redundant application still fails because every request depends on one non-zonal component.
- How would you find the hidden failure domain?
- What would you fix?

**S47. Recovery Backlog After Outage**
A queue buffers an outage but creates a massive recovery backlog.
- How would consumer scaling and downstream protection balance recovery speed?
- What would you change?

**S48. Regional Outage Affects Critical API**
A regional outage affects a critical API.
- How would RTO, RPO, data replication, and Front Door failover determine the response?
- What would you do?

**S49. Cosmos DB and App Insights Cost Spike**
Cosmos DB and Application Insights dominate the monthly bill.
- Which usage and unit-cost metrics would you inspect first?
- What would you optimize?

---

## 67. Scenario-Based Questions — .NET Implementation Decisions

**S50. New BlobServiceClient Per Request**
An ASP.NET Core service creates a new `BlobServiceClient` for every request.
- What connection and resource issues can client reuse prevent?
- What would you change?

**S51. DefaultAzureCredential Unexpected Local Credential**
`DefaultAzureCredential` selects an unexpected developer credential locally.
- How would you make local identity behavior explicit without changing production code?
- What would you change?

**S52. EF Core Retry Duplicates Service Bus Message**
EF Core transient retries repeat an operation that also sends a Service Bus message.
- How would transaction and idempotency boundaries change?
- What would you fix?

**S53. .NET Isolated Function Static Clients**
A .NET isolated Function stores database and SDK clients in reusable services.
- Which state is safe across invocations?
- What would you change?

**S54. Container App Ignores Termination Signal**
A Container App ignores its termination signal and drops requests during revision rollout.
- How should ASP.NET Core graceful shutdown work?
- What would you fix?

**S55. Service Bus Processor Abandons After Cancellation**
A Service Bus processor abandons messages after cancellation and repeatedly redelivers them.
- How should settlement, lock renewal, and shutdown coordinate?
- What would you change?

**S56. App Configuration Refresh Bursts Key Vault**
App Configuration refresh causes a burst of Key Vault requests.
- How should caching and refresh intervals be designed?
- What would you change?

**S57. Choosing Between App Service, Container Apps, and Functions**
An ASP.NET Core API must choose between App Service, Container Apps, and Functions.
- Which workload and operational characteristics decide?
- What would you recommend?

---

## 68. Scenario-Based Questions — Senior & Architect Decisions

**S58. AKS as Enterprise Standard**
A team wants AKS mainly because it is considered the enterprise standard.
- Which requirements justify its operational complexity?
- What would you recommend?

**S59. Cloud Portability Requirement**
A company requires cloud portability.
- Which Azure managed-service benefits and migration costs would you make explicit?
- What would you recommend?

**S60. SaaS with Mixed Tenant Sizes**
A SaaS platform has a few very large tenants and thousands of small tenants.
- How would subscriptions, compute cells, data partitions, and queues limit noisy neighbors?
- What would you design?

**S61. 99.99% Availability with Single-Region Data**
A workload requires 99.99% availability, but its data tier is single-region.
- Which failure modes and costs must be addressed?
- What would you recommend?

**S62. Fragmented Networks, Identities, and Logging**
Teams create separate networks, gateways, identities, and logging without common controls.
- What should a landing zone and platform standardize?
- What would you change?

**S63. Active-Active Multi-Region for Every Service**
An organization wants active-active multi-region writes for every service.
- Which workloads justify the conflict and operational complexity?
- What would you recommend?

**S64. Legacy Migration Without Long Outage**
A legacy application must move to Azure without a long outage.
- How would rehost, managed-service adoption, and incremental refactoring be sequenced?
- What would you do?

**S65. Centralized Security vs Team Autonomy**
Security wants centralized controls while teams need deployment autonomy.
- Which tenant, subscription, policy, identity, and platform boundaries provide both?
- What would you design?

---

## 69. Code Reading & Debugging

Read each snippet. What is wrong, and how would you fix it?

**(S)** No managed identity
```csharp
var credential = new ClientSecretCredential(tenantId, clientId, clientSecret);
```

**(S)** New client per request
```csharp
public async Task<BlobClient> GetBlobAsync(string name)
{
    var client = new BlobServiceClient(connectionString);
    return client.GetBlobContainerClient("data").GetBlobClient(name);
}
```

**(S)** Secret in configuration
```json
{
  "ConnectionStrings": {
    "Sql": "Server=...;Password=secret123;"
  }
}
```

**(S)** No retry policy
```csharp
var response = await httpClient.GetAsync(url);
response.EnsureSuccessStatusCode();
```

**(S)** No cancellation token
```csharp
public async Task<Data> GetDataAsync()
{
    return await _httpClient.GetFromJsonAsync<Data>(url);
}
```

**(S)** No idempotency
```csharp
public async Task ProcessMessageAsync(ServiceBusReceivedMessage message)
{
    await _db.SaveAsync(message.Body);
    await _serviceBus.SendAsync(newEvent);
}
```

**(S)** No graceful shutdown
```csharp
public static void Main(string[] args)
{
    var host = Host.CreateDefaultBuilder(args).Build();
    host.Run();
}
```

**(S)** Static HttpClient misuse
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

**(S)** No connection pooling
```csharp
public SqlConnection GetConnection()
{
    return new SqlConnection(connectionString);
}
```

**(S)** No cache
```csharp
public async Task<Config> GetConfigAsync()
{
    return await _keyVault.GetSecretAsync("config");
}
```

**(S)** No health check
```csharp
app.MapGet("/", () => "Hello");
// No health endpoint
```

**(S)** No telemetry
```csharp
public async Task<Order> GetOrderAsync(int id)
{
    return await _db.Orders.FindAsync(id);
}
```

**(S)** Blocking async
```csharp
public Order GetOrder(int id)
{
    return _db.Orders.FindAsync(id).Result;
}
```

**(S)** No timeout
```csharp
var response = await _httpClient.GetAsync(url);
```

**(S)** No circuit breaker
```csharp
for (int i = 0; i < 10; i++)
{
    try { return await _client.CallAsync(); }
    catch { }
}
```

**(S)** Connection string in code
```csharp
var connectionString = "Server=tcp:myserver.database.windows.net;...";
```

**(S)** No ETag concurrency
```csharp
var item = await container.ReadItemAsync<Item>(id, partitionKey);
item.Resource.Name = "updated";
await container.ReplaceItemAsync(item.Resource, id, partitionKey);
```

**(S)** No partition key strategy
```csharp
await container.CreateItemAsync(new Item { Id = Guid.NewGuid().ToString() });
```

**(S)** No session handling
```csharp
public class CartService
{
    private static Dictionary<string, Cart> _carts = new();
}
```

**(S)** No Key Vault reference
```xml
<appSettings>
    <add key="Secret" value="hardcoded-secret" />
</appSettings>
```

**(S)** No managed identity for SQL
```csharp
var connectionString = "Server=...;User Id=admin;Password=secret123;";
```

**(S)** No distributed tracing
```csharp
_logger.LogInformation("Processing order");
// No correlation ID
```

**(S)** No retry on transient failure
```csharp
var result = await _sqlClient.ExecuteAsync(query);
```

**(S)** No bulkhead isolation
```csharp
public async Task CallExternalAsync()
{
    await _httpClient.GetAsync(externalUrl);
}
```

---

## 70. Real-World Scenario Scripts

**S66. The Intermittent 503**
An App Service API returns 503 during traffic spikes.
- How would you investigate?
- What would you fix?
- How would you prevent recurrence?

**S67. The Slot Swap Disaster**
A slot swap moves a production connection string into staging.
- How would you recover?
- What would you change?
- How would you prevent recurrence?

**S68. The Container App No Traffic**
A Container App revision starts but receives no traffic.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S69. The Cold Start Violation**
A Container App scales to zero and the first request is too slow.
- How would you investigate?
- What would you change?
- How would you measure improvement?

**S70. The Function Timeout**
A Function times out even though its computation is quick.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S71. The SQL Connection Exhaustion**
Function scaling exhausts Azure SQL connections.
- How would you investigate?
- What would you change?
- How would you prevent recurrence?

**S72. The Private Endpoint DNS Failure**
A service resolves a Private Endpoint to its public address.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S73. The SNAT Exhaustion**
Cloud clients intermittently exhaust outbound connections.
- How would you investigate?
- What would you change?
- How would you prevent recurrence?

**S74. The Cosmos DB 429 Storm**
Cosmos DB returns frequent 429 responses despite low usage.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S75. The Lost Update**
Concurrent Cosmos DB updates overwrite each other.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S76. The SAS Leak**
A long-lived SAS leaks and private blobs are downloaded.
- How would you contain?
- What would you rotate?
- How would you prevent recurrence?

**S77. The Duplicate Payment**
A Service Bus consumer processes the same payment twice.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S78. The Dead-Letter Queue Blind Spot**
A dead-letter queue grows for hours without an alert.
- How would you detect?
- What would you implement?
- How would you prevent recurrence?

**S79. The Dual-Write Gap**
A database commits but its Service Bus event is never sent.
- How would you diagnose?
- What would you implement?
- How would you prevent recurrence?

**S80. The 403 in Production**
Local development works but production receives 403.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S81. The Leaked Service Principal**
A service-principal secret is leaked and used from an unexpected location.
- How would you contain?
- What would you rotate?
- How would you prevent recurrence?

**S82. The Public Storage Account**
A storage account is publicly reachable despite Private Endpoints.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S83. The Log Cost Spike**
Log Analytics cost doubles after a release.
- How would you investigate?
- What would you optimize?
- How would you prevent recurrence?

**S84. The Hidden Failure Domain**
A zone-redundant application fails because of a non-zonal dependency.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S85. The Regional Outage**
A regional outage affects a critical API.
- How would you respond?
- What would you change?
- How would you prepare for next time?

**S86. The .NET Client Reuse Issue**
An ASP.NET Core service creates a new `BlobServiceClient` per request.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S87. The Graceful Shutdown Failure**
A Container App drops requests during revision rollout.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S88. The AKS Decision**
A team wants AKS for a small API estate.
- How would you evaluate?
- What would you recommend?
- What would you consider?

**S89. The Multi-Region Trade-Off**
An organization wants active-active multi-region writes for every service.
- How would you evaluate?
- What would you recommend?
- What would you consider?

**S90. The Legacy Migration**
A legacy application must move to Azure without a long outage.
- How would you plan?
- What would you do first?
- How would you measure success?