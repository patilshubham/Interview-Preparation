# AWS for Web and Backend Developers — Interview Question Bank

**Purpose:** A curated interview question bank covering AWS fundamentals, identity and access management, compute, storage, databases, networking, messaging, observability, security, cost, deployment, and enterprise architecture for software engineers, senior engineers, technical leads, and software architects. Questions progress from fundamentals to architecture-level reasoning and emphasize practical trade-offs, production diagnosis, and operational outcomes.

**How to use:** Difficulty markers indicate the expected depth: [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Scenario questions test application and judgment; code questions test behavior, risks, and fixes. Use discussion bullets selectively as interviewer prompts rather than a mandatory checklist. Cross-cutting topics are kept in their primary sections to reduce repetition.

## Table of Contents

1. [Cloud & AWS Fundamentals](#1-cloud--aws-fundamentals)
2. [AWS Global Infrastructure](#2-aws-global-infrastructure)
3. [AWS Account & Identity Basics](#3-aws-account--identity-basics)
4. [IAM Fundamentals & Policy Evaluation](#4-iam-fundamentals--policy-evaluation)
5. [Advanced IAM & Multi-Account](#5-advanced-iam--multi-account)
6. [Compute Options & Selection](#6-compute-options--selection)
7. [EC2](#7-ec2)
8. [Lambda & Serverless](#8-lambda--serverless)
9. [Containers on AWS](#9-containers-on-aws)
10. [Storage Services](#10-storage-services)
11. [S3](#11-s3)
12. [Database Options & Selection](#12-database-options--selection)
13. [RDS & Aurora](#13-rds--aurora)
14. [DynamoDB](#14-dynamodb)
15. [ElastiCache & Caching](#15-elasticache--caching)
16. [Networking Fundamentals](#16-networking-fundamentals)
17. [Advanced VPC Networking](#17-advanced-vpc-networking)
18. [Traffic & Content Delivery](#18-traffic--content-delivery)
19. [API Gateway](#19-api-gateway)
20. [Messaging & Events](#20-messaging--events)
21. [SQS](#21-sqs)
22. [SNS, EventBridge & Kinesis](#22-sns-eventbridge--kinesis)
23. [Step Functions](#23-step-functions)
24. [Configuration & Secrets](#24-configuration--secrets)
25. [Monitoring & Observability](#25-monitoring--observability)
26. [Deployment & Infrastructure as Code](#26-deployment--infrastructure-as-code)
27. [.NET on AWS](#27-net-on-aws)
28. [Reliability, Multi-Region & Resilience](#28-reliability-multi-region--resilience)
29. [Security Architecture & Supply Chain](#29-security-architecture--supply-chain)
30. [Cost & Performance Optimization](#30-cost--performance-optimization)
31. [Troubleshooting & Incident Leadership](#31-troubleshooting--incident-leadership)
32. [Platform Engineering & Multi-Account Architecture](#32-platform-engineering--multi-account-architecture)
33. [Modernization & Enterprise Architecture](#33-modernization--enterprise-architecture)
34. [Code Reading & Debugging](#34-code-reading--debugging)
35. [Scenario-Based Interviews](#35-scenario-based-interviews)

---

## 1. Cloud & AWS Fundamentals

### Q1.1 [J] — Core web protocols
**What roles do DNS, HTTP/HTTPS, TLS, and IP addressing play when a browser calls a backend API?**
- Trace the request from name resolution through connection establishment to the application response.
- Explain what TLS protects and what it does not protect.

### Q1.2 [J] — Cloud elasticity and availability
**What is the difference between scalability, elasticity, high availability, and fault tolerance?**
- Give an example where a system scales but is still not highly available.
- Explain why adding instances does not automatically remove shared failure points.

### Q1.3 [M] — Managed services and responsibility
**How does the AWS Shared Responsibility Model change across a managed database, EC2, Lambda, and a container service?**
- Distinguish security *of* the cloud from security *in* the cloud.
- Identify application-team responsibilities that remain even when AWS manages the underlying infrastructure.

### Q1.4 [M] — Consumption and commitments
**How would you explain the difference between on-demand usage, commitment-based discounts, and interruptible capacity such as Spot Instances?**
- Compare flexibility, interruption risk, utilization uncertainty, and financial commitment.
- Explain why a discount is not necessarily a saving if it encourages unused capacity.

### Q1.5 [S] — Observability and IaC
**Why are infrastructure as code and observability foundational to operating AWS workloads reliably?**
- Distinguish logs, metrics, and traces, and explain what each is best at diagnosing.
- Explain how version-controlled infrastructure and measured outcomes support repeatability and safer change.

### Q1.6 [S] (Scenario) — Managed versus self-managed services
**Scenario:** A team is deciding whether to operate its own database and message broker on EC2 or adopt AWS managed services.

**Question:** How would you make and validate the decision?
- Compare operational burden, feature fit, control, portability, failure modes, support model, cost, and exit strategy.
- Describe a migration path that limits risk and proves value before broad adoption.

### Q1.7 [A] (Scenario) — Cloud adoption governance
**Scenario:** Multiple business units are adopting AWS with different security, delivery, and cost practices.

**Question:** Design a governance model that provides safe defaults without turning the platform team into an approval bottleneck.
- What should be mandatory guardrails versus recommended patterns?
- How would you handle exceptions, ownership, and measurable outcomes?

---

## 2. AWS Global Infrastructure

### Q2.1 [J] — Regions and Availability Zones
**What is an AWS Region, and how does an Availability Zone differ from a data center?**
- Explain why multi-AZ deployment is generally a regional resilience strategy rather than a multi-region strategy.

### Q2.2 [M] — Regional and global services
**How do regional and global AWS services differ, and why does the distinction matter operationally?**
- Discuss resource scope, service endpoints, quotas, replication, and account-level configuration.
- Give an example of a global control plane with regional workload resources.

### Q2.3 [M] — Edge locations
**How can CloudFront edge locations improve user experience, and when will a CDN not materially reduce latency?**
- Consider cacheability, dynamic requests, origin latency, cache keys, and geographic distribution.

### Q2.4 [S] (Scenario) — Availability target
**Scenario:** A service has a 99.99% availability objective, but its API, database, and outbound dependency topology has not been measured.

**Question:** How would you determine whether the target is achievable and design toward it?
- Translate the objective into an error budget and user-journey availability model.
- Identify regional, AZ, dependency, quota, and deployment failure modes; define verification tests.

### Q2.5 [L] (Scenario) — Region selection
**Scenario:** A company needs low latency for global customers and must comply with data-residency obligations.

**Question:** How would you select Regions and decide which data and services can be replicated across them?
- Consider latency, service availability, resilience, legal requirements, data transfer, operating model, and recovery objectives.
- Explain how you would verify service and feature availability in candidate Regions before committing.

---

## 3. AWS Account & Identity Basics

### Q3.1 [J] — Root user and IAM identities
**What is the AWS account root user, and how should it be protected?**
- Explain why routine automation and daily administration should use controlled identities instead.
- Identify the limited situations where root-user access may be required.

### Q3.2 [J] — Users, groups, roles, and policies
**How do IAM users, groups, roles, and policies differ?**
- Explain why roles and temporary credentials are generally preferable for workloads to long-lived access keys.

### Q3.3 [M] — Temporary credentials and STS
**What does AWS Security Token Service (STS) do, and how does role assumption produce temporary credentials?**
- Explain credential expiration, session duration, trust policies, and permission policies.

### Q3.4 [M] — MFA and workforce federation
**How would you provide workforce access to AWS using federation and multi-factor authentication rather than creating a separate long-lived IAM user for every employee?**
- Discuss IAM Identity Center, the external identity provider, access assignments, and auditing.

### Q3.5 [S] (Scenario) — Eliminate long-lived keys
**Scenario:** A backend service and its CI pipeline both use static AWS access keys stored in configuration.

**Question:** Design a migration to short-lived credentials with minimal disruption.
- Identify the appropriate workload role or federated pipeline role for each environment.
- Explain secret revocation, credential discovery, pipeline changes, and controls that prevent key reintroduction.

### Q3.6 [L] (Scenario) — Identity boundaries
**Scenario:** A platform serves employees, external customers, and workloads across multiple AWS accounts.

**Question:** Design separate identity and authorization boundaries for workforce access, customer sign-in, and service-to-service access.
- Clarify which identities belong in AWS IAM and which belong in an application identity system.
- Discuss tenant isolation, role assumption, emergency access, auditing, and lifecycle ownership.

---

## 4. IAM Fundamentals & Policy Evaluation

### Q4.1 [J] — IAM policy structure
**What are the principal, action, resource, effect, and condition elements of an IAM policy?**
- Explain how resource ARNs and condition keys narrow a permission.

### Q4.2 [M] — Policy evaluation
**How does AWS evaluate identity-based policies, resource-based policies, permissions boundaries, session policies, and organization policies?**
- Explain implicit deny and explicit deny.
- Distinguish a permissions boundary or SCP, which limits permissions, from a policy that grants permissions.
- Explain why service-specific policy behavior—especially for KMS and cross-account access—must be checked rather than inferred from one simplified rule.

### Q4.3 [M] — Resource-based versus identity-based policies
**When would you use an identity-based policy rather than a resource-based policy, or use both?**
- Compare an application's role permissions with an S3 bucket policy or KMS key policy.
- Explain the extra trust and authorization considerations for cross-account access.

### Q4.4 [S] — Permission boundaries and organization controls
**How do permissions boundaries and AWS Organizations Service Control Policies (SCPs) differ?**
- Explain their scope, how each constrains effective permissions, and why neither grants permissions on its own.
- Identify important scope exceptions, including the Organizations management account.

### Q4.5 [S] (Scenario) — Unexpected S3 access
**Scenario:** An S3 object is accessible anonymously even though an application role has a restrictive identity policy.

**Question:** How would you diagnose the effective access path and remove unintended public access?
- Inspect bucket and access-point policies, Block Public Access, object ownership/ACL configuration where relevant, and access logs.
- Explain why restricting one IAM role does not, by itself, make a resource private to every possible principal.

### Q4.6 [S] (Scenario) — Restrict `iam:PassRole`
**Scenario:** A deployment role can pass a powerful execution role to an AWS service.

**Question:** Explain the privilege-escalation path and redesign the permissions.
- Scope `iam:PassRole` to the exact roles and services required.
- Verify that the passed role's own permissions and the service's trust relationship do not create an unintended escalation path.

---

## 5. Advanced IAM & Multi-Account

### Q5.1 [S] — Secure cross-account role assumption
**How would you secure cross-account role assumption between a deployment account and a workload account?**
- Discuss trust policy principals, `sts:ExternalId` where appropriate, source identity, session tags, MFA or federation requirements, and session duration.
- Explain why `ExternalId` is not a universal substitute for a correctly scoped trust policy.

### Q5.2 [S] — Attribute-based access control
**What is attribute-based access control (ABAC), and when is it preferable to maintaining many resource-specific policies?**
- Discuss trusted tag creation, immutable or controlled attributes, naming conventions, and failure modes caused by missing or incorrect tags.

### Q5.3 [S] (Scenario) — Unexpected principal assumes a role
**Scenario:** CloudTrail shows an unexpected principal assuming a cross-account deployment role.

**Question:** How would you contain the issue and establish how the trust relationship was abused?
- Review the trust policy, caller identity, session context, external identity provider, CloudTrail events, and organization controls.
- Describe credential/session containment, evidence preservation, and preventive regression tests.

### Q5.4 [L] (Scenario) — IAM model for an organization
**Scenario:** A growing organization has many accounts, teams, deployment pipelines, and exceptions to its baseline IAM policies.

**Question:** Design a scalable model for roles, permission boundaries, SCPs, centralized workforce access, and exception handling.
- Separate preventive limits from workload-level grants and detective controls.
- Explain ownership, break-glass review, policy testing, and how you would reduce standing privilege over time.

---

## 6. Compute Options & Selection

### Q6.1 [J] — Compute choices
**What are the core differences between EC2, ECS, Fargate, EKS, and Lambda?**
- Distinguish a compute service, a container orchestrator, a managed container runtime, a Kubernetes control plane, and an event-driven function service.

### Q6.2 [M] — Choose a compute model
**How would you choose between EC2, ECS on Fargate, ECS on EC2, EKS, and Lambda for a web or background workload?**
- Consider execution duration, traffic pattern, startup and latency needs, hardware or OS control, portability, scaling behavior, operational skills, and total cost.
- Explain which measurable workload evidence would change your initial recommendation.

### Q6.3 [S] — Managed abstraction versus control
**When is additional infrastructure control worth the management burden of self-managed compute?**
- Discuss specialized networking, host-level agents, GPU or hardware needs, persistent workloads, compliance, operational maturity, and upgrade responsibility.

### Q6.4 [S] (Scenario) — Avoid unnecessary platform complexity
**Scenario:** A small team wants to introduce EKS to host a few stateless APIs, but it has no Kubernetes operating experience.

**Question:** Evaluate simpler alternatives and state what evidence would justify EKS.
- Compare ECS/Fargate, ECS on EC2, Lambda, and EKS against actual requirements—not familiarity or fashion.
- Include platform ownership, upgrades, incident response, deployment workflow, portability needs, and multi-team scale.

### Q6.5 [L] (Scenario) — Compute portfolio
**Scenario:** A product has latency-sensitive APIs, bursty event processing, and steady background workers.

**Question:** Design a compute portfolio that uses more than one execution model without fragmenting operations unnecessarily.
- Explain which capabilities should be shared, such as identity, telemetry, deployment controls, and secrets access.
- Describe how you would compare cost per successful business operation, not just compute price.

---

## 7. EC2

### Q7.1 [J] — AMIs and instance families
**What are an Amazon Machine Image (AMI) and an EC2 instance family, and how do you choose an instance type?**
- Relate CPU, memory, storage, network performance, architecture, and workload measurements to selection.

### Q7.2 [J] — Instance initialization and roles
**What is EC2 user data, and how does an instance profile provide AWS permissions to software running on an instance?**
- Discuss boot-time configuration, idempotence, sensitive values, and why secrets should not be embedded in user data or an AMI.

### Q7.3 [M] — Security groups and network ACLs
**How do security groups differ from network ACLs, and how do they affect traffic to an EC2 instance?**
- Explain statefulness, rule direction, subnet-level versus resource-level controls, and return traffic.

### Q7.4 [M] — Auto Scaling and load balancing
**How do an Application Load Balancer and an EC2 Auto Scaling group work together?**
- Explain health checks, scaling metrics, cooldown/warm-up behavior, replacement of unhealthy instances, and capacity limits.

### Q7.5 [S] (Scenario) — EC2 API saturation
**Scenario:** An ASP.NET Core API on EC2 returns intermittent 503s during traffic spikes, while average CPU remains moderate.

**Question:** Diagnose the bottleneck before recommending a scaling or hosting change.
- Inspect load-balancer target health, request rate and latency percentiles, thread-pool and connection pressure, memory, downstream latency, and Auto Scaling activity.
- Explain how you would distinguish insufficient capacity from unhealthy targets or a saturated dependency.

### Q7.6 [S] (Scenario) — Deployment reduces capacity
**Scenario:** A rolling deployment takes too many instances out of service and increases errors.

**Question:** How would you revise the deployment and health strategy?
- Evaluate minimum healthy capacity, instance warm-up, health-check grace, target deregistration delay, surge capacity, and rollback behavior.
- State how you would prove that sufficient capacity remains during the worst part of deployment.

### Q7.7 [L] (Scenario) — EC2 production baseline
**Scenario:** Several teams manage production EC2 fleets with inconsistent images, patching, scaling, and release practices.

**Question:** Define a baseline that standardizes risk controls while allowing justified workload differences.
- Cover image provenance, patching, instance roles, network exposure, scaling, backups, observability, and deployment strategy.

---

## 8. Lambda & Serverless

### Q8.1 [J] — Lambda execution model
**What happens during a Lambda invocation, and what does it mean for a handler to be stateless?**
- Distinguish reusable execution-environment state from durable application state.
- Explain memory, timeout, execution role, and temporary storage at a high level.

### Q8.2 [M] — Invocation and event source mappings
**How do synchronous invocation, asynchronous invocation, and event-source mappings differ in error handling and retry behavior?**
- Compare caller-visible errors, service-managed retries, batch processing, partial batch failure handling, and dead-letter or failure destinations where supported.

### Q8.3 [M] — Cold starts and concurrency
**What causes Lambda cold starts, and how do concurrency limits and provisioned concurrency affect latency and scale?**
- Distinguish reserved concurrency from provisioned concurrency.
- Discuss initialization work, package size, runtime, memory allocation, VPC configuration, burst scaling, and cost.

### Q8.4 [S] — Design for retries and backpressure
**How do you design Lambda handlers and event-source consumers to remain correct under retries, duplicate events, and burst traffic?**
- Explain idempotency keys, bounded concurrency, batch size, partial batch responses, retry policy, DLQs or destinations, and downstream protection.
- Identify which guarantees depend on the invocation mode or event source.

### Q8.5 [S] (Scenario) — Lambda timeouts despite fast computation
**Scenario:** A Lambda function's business logic executes quickly in tests, but production invocations frequently time out.

**Question:** Diagnose the difference between compute time and total invocation time.
- Investigate initialization, DNS, VPC routing, security groups, NAT or VPC endpoints, connection establishment, downstream latency, and SDK retry behavior.
- Use traces and phase-level timing to verify the fix instead of simply increasing the timeout.

### Q8.6 [S] (Scenario) — Lambda exhausts database connections
**Scenario:** A traffic burst increases Lambda concurrency and exhausts the connection limit on RDS.

**Question:** Protect the database while retaining acceptable throughput and latency.
- Estimate possible concurrent connections and distinguish Lambda execution concurrency from connection-pool behavior.
- Evaluate reserved concurrency, pooling, RDS Proxy, transaction pinning, queue buffering, and a different compute or data-access pattern.

### Q8.7 [S] (Scenario) — Poor P99 cold-start latency
**Scenario:** Warm invocations meet the latency target, but P99 latency is unacceptable during scale-out.

**Question:** Identify the cold-start contributors and choose mitigations based on the workload's latency and cost objectives.
- Compare initialization refactoring, package trimming, memory tuning, provisioned concurrency, and architectural alternatives.
- Explain how you would measure cold and warm paths separately.

### Q8.8 [L] (Scenario) — Production serverless standards
**Scenario:** Multiple teams are deploying event-driven workloads with inconsistent retry policies, concurrency limits, and failure handling.

**Question:** Define reusable standards for serverless reliability without forcing every workload into the same shape.
- Cover idempotency, observability, timeout budgets, downstream protection, long-running workflows, and failure recovery.
- Define measurable rollout and operational outcomes.

---

## 9. Containers on AWS

### Q9.1 [J] — ECS building blocks
**What are an Amazon ECS task definition, task, service, and cluster?**
- Explain how ECR fits into the image lifecycle and how a service maintains desired task count.

### Q9.2 [M] — Fargate versus EC2 launch type
**How does ECS on Fargate differ from ECS on EC2?**
- Compare host management, capacity control, placement, privileged or host-level needs, Spot options, and pricing.

### Q9.3 [S] — Task roles and networking
**How do an ECS task execution role and task role differ, and how does `awsvpc` networking affect connectivity?**
- Explain which permissions are used to pull images or publish logs versus those used by application code.
- Discuss subnet routing, security groups, service discovery, and load-balancer target configuration.

### Q9.4 [S] (Scenario) — ECS health-check failure
**Scenario:** ECS tasks start successfully but repeatedly fail the load balancer's health checks.

**Question:** Trace the failure from container startup through target registration.
- Check application bind address and port, health path, readiness timing, container and target-group health checks, security groups, logs, and startup dependencies.
- Explain why increasing the grace period alone may mask rather than fix the underlying issue.

### Q9.5 [S] (Scenario) — Graceful shutdown during deployment
**Scenario:** An ASP.NET Core container receives a termination signal during deployment and drops in-flight requests.

**Question:** Design graceful shutdown and load-balancer draining behavior.
- Discuss signal handling, host shutdown timeout, readiness, target deregistration delay, long-running requests, and idempotent client retries.
- Explain how deployment settings and application behavior must be tested together.

### Q9.6 [S] — Container production controls
**What operational risks are affected by image size, CPU/memory settings, capacity-provider strategy, deployment circuit breakers, and task draining?**
- Include image scanning, non-root execution, secret delivery, logging, Spot interruption handling, and sidecar overhead.

### Q9.7 [L] (Scenario) — Container platform design
**Scenario:** A product needs a secure container platform for several teams with varied traffic and availability needs.

**Question:** Design the ECS deployment, scaling, networking, runtime-security, and release standards.
- State which defaults can be automated and which exceptions need a documented justification.
- Include how you would test capacity and deployment failure modes.

---

## 10. Storage Services

### Q10.1 [J] — Object, block, and file storage
**How do object storage, block storage, and file storage differ, and what are S3, EBS, and EFS designed for?**
- Relate the storage model to access pattern, attachment, sharing, durability, and latency.

### Q10.2 [M] — Choosing storage
**How would you choose among S3, EBS, and EFS for uploads, database files, shared application files, and archived documents?**
- Discuss throughput, IOPS, latency, concurrency, availability, lifecycle, backup, and total cost.

### Q10.3 [S] (Scenario) — Shared file access
**Scenario:** Several EC2 instances must read and write the same directory structure concurrently.

**Question:** Evaluate EFS and alternatives against the application's file semantics and performance requirements.
- Check NFS compatibility, locking behavior, throughput mode, access points, network security, and cost.
- Explain when object storage with an explicit application-level access pattern may be a better fit.

### Q10.4 [L] (Scenario) — Storage portfolio
**Scenario:** A web application stores user uploads, generated reports, transactional records, and audit archives.

**Question:** Assign each data type to an appropriate storage service and define lifecycle, access, and recovery controls.
- Consider access frequency, retention, encryption, versioning, data classification, and recovery objectives.

---

## 11. S3

### Q11.1 [J] — Buckets, objects, and keys
**What are an S3 bucket, object, and key, and how does an object key differ from a filesystem path?**
- Explain prefixes, naming, object metadata, and why an application should not assume S3 is a conventional hierarchical filesystem.

### Q11.2 [M] — Consistency and versioning
**What consistency guarantees does S3 provide, and how do versioning and lifecycle policies support recovery and retention?**
- Explain strong read-after-write consistency for object PUT and DELETE operations and the separate design concerns around concurrent writers and application workflows.
- Discuss noncurrent-version retention and delete markers.

### Q11.3 [M] — Presigned URLs and direct uploads
**How does an S3 presigned URL work, and what controls should surround browser-based uploads and downloads?**
- Explain that a presigned URL grants time-limited access to a specific operation rather than making the object public.
- Consider expiration, object key scope, content-size/type validation, malware scanning, multipart upload, and incomplete-upload cleanup.

### Q11.4 [S] — Encryption and public access
**How do S3 Block Public Access, bucket policies, IAM policies, object ownership settings, and server-side encryption interact?**
- Distinguish access control from encryption; encryption alone does not make an object private.
- Explain when a customer-managed KMS key introduces additional authorization requirements.

### Q11.5 [S] (Scenario) — Private files accessible externally
**Scenario:** Users can retrieve supposedly private S3 content through URLs shared outside the application.

**Question:** Determine whether the objects are public, the URLs are presigned, or an intermediary is serving them, then close the exposure.
- Inspect public-access settings, bucket/access-point policies, relevant ACLs, CloudFront behavior and Origin Access Control (OAC), and access evidence.
- Include containment, access-key or URL invalidation implications, and regression checks.

### Q11.6 [S] (Scenario) — Offload browser uploads
**Scenario:** Large uploads pass through the web API, consuming application bandwidth and causing timeouts.

**Question:** Redesign the flow so the browser uploads directly to S3 without bypassing application authorization or validation.
- Discuss short-lived presigned multipart uploads, upload completion, metadata persistence, size limits, malware/content checks, and abandoned multipart cleanup.

### Q11.7 [L] (Scenario) — Enterprise S3 baseline
**Scenario:** Many teams create buckets for customer data, logs, and artifacts with inconsistent controls.

**Question:** Define a secure S3 baseline with appropriate flexibility for different data classes.
- Cover public-access prevention, encryption, ownership, logging, lifecycle, retention, replication, recovery, and exception governance.

---

## 12. Database Options & Selection

### Q12.1 [J] — Database categories
**What are the main differences among relational databases, key-value/document databases, and caches?**
- Explain why a cache is not automatically a durable system of record.

### Q12.2 [M] — Choose the database
**How would you decide between RDS, Aurora, DynamoDB, and ElastiCache for a new backend feature?**
- Start with access patterns, transactions, query flexibility, consistency, scale, latency, availability, operational skills, and cost.
- Explain why a database should not be selected from throughput claims alone.

### Q12.3 [S] (Scenario) — Low-latency global data
**Scenario:** A service needs low-latency reads across Regions but also has transactional updates and strict correctness requirements.

**Question:** Compare plausible data architectures and identify the consistency or write-ownership compromises each requires.
- Consider regional replicas, cache placement, DynamoDB Global Tables, application-level partitioning, and a single-writer model.
- Distinguish low-latency reads from globally consistent multi-region writes.

### Q12.4 [L] (Scenario) — Data strategy
**Scenario:** A web application has relational transactions, high-volume lookup traffic, temporary session state, and analytical reporting.

**Question:** Design a data-store strategy that avoids both a single-store bottleneck and unnecessary polyglot complexity.
- Define ownership, sources of truth, consistency boundaries, retention, backup/restore, and operational responsibility.

---

## 13. RDS & Aurora

### Q13.1 [J] — Multi-AZ and read replicas
**How does an RDS Multi-AZ deployment differ from a read replica?**
- Explain high availability/failover versus read scaling and replication lag.
- Avoid assuming that a standby intended for availability is automatically a read-scaling endpoint; behavior varies by deployment option.

### Q13.2 [M] — Backup and recovery
**How do automated backups and point-in-time recovery work, and how would you establish that they meet a recovery objective?**
- Discuss retention, recovery time, restoration into a separate environment, data validation, and application cutover.

### Q13.3 [M] — Connection pools and RDS Proxy
**How do application connection pooling and RDS Proxy address connection pressure, and what problems do they not solve?**
- Discuss connection limits, transaction duration, pooling across application instances, proxy overhead, and session/transaction pinning.

### Q13.4 [S] (Scenario) — Connection exhaustion
**Scenario:** Database CPU is low, but requests fail because the database has no available client connections.

**Question:** Identify why connection usage is high and choose the right mitigation.
- Inspect active/idle connections, pool sizes, transaction lifetime, leaks, application concurrency, and connection acquisition time.
- Explain why raising the database connection limit alone may postpone rather than solve the problem.

### Q13.5 [S] (Scenario) — Read-after-write correctness
**Scenario:** A user updates a record and immediately reads stale data from a read replica.

**Question:** Design a read path that meets the required consistency without sending every query to the primary unnecessarily.
- Discuss read-your-writes requirements, replica lag, endpoint selection, routing windows, and bounded fallback to the writer.

### Q13.6 [S] (Scenario) — Failover and migrations
**Scenario:** After a database failover, application errors continue; a separate schema release has also locked a large table.

**Question:** Explain how connection handling and schema-evolution strategy should be improved.
- Cover DNS re-resolution, pooled connection recovery, bounded retries, idempotency, transaction state, expand-and-contract changes, and online migration techniques.
- Explain how to test failover and migration impact in a production-like environment.

### Q13.7 [S] — Query and Aurora performance
**How would you investigate a slow RDS or Aurora workload before increasing instance size?**
- Consider query plans, indexes, lock contention, I/O, buffer/cache behavior, connection saturation, replica lag, and workload-specific metrics.
- Explain when read replicas, Aurora endpoints, or a different schema/access pattern would help.

### Q13.8 [L] (Scenario) — Production database standards
**Scenario:** Several product teams run business-critical relational databases with inconsistent backup, failover, migration, and access practices.

**Question:** Define a baseline that addresses recovery, availability, data security, performance, and safe change.
- Include tested restores, Multi-AZ needs, patching, parameter changes, monitoring, migration gates, and clearly owned exceptions.

---

## 14. DynamoDB

### Q14.1 [J] — Tables and keys
**What are a DynamoDB table, item, partition key, and sort key?**
- Explain how key design determines the efficient query patterns available to an application.

### Q14.2 [M] — Query, Scan, and indexes
**How do `Query` and `Scan` differ, and how do global secondary indexes support access patterns?**
- Discuss read cost, filtering versus key conditions, index projection, write amplification, and index consistency characteristics.

### Q14.3 [M] — Capacity and conditional writes
**How do on-demand and provisioned capacity differ, and how can conditional writes prevent lost updates?**
- Explain throttling, optimistic concurrency, and the relationship between capacity planning and access-pattern design.

### Q14.4 [S] (Scenario) — Throttling with unused table capacity
**Scenario:** A DynamoDB table throttles certain requests even though overall table capacity appears underused.

**Question:** Diagnose partition-key skew and determine whether the issue is a hot key, index, or another throughput constraint.
- Inspect throttling reasons, consumed capacity, key distribution, item size, and index access patterns.
- Evaluate key redesign, write sharding, caching, adaptive capacity behavior, and the impact on query simplicity.

### Q14.5 [S] (Scenario) — Scan becomes costly
**Scenario:** A table-wide Scan is acceptable in a small test but becomes expensive and slow as the dataset grows.

**Question:** Redesign the access pattern so routine requests do not depend on scanning the table.
- Consider partition/sort key design, a GSI, materialized views, streams, pagination, and whether the request belongs in an analytical store.

### Q14.6 [S] (Scenario) — Concurrent updates
**Scenario:** Two workers read the same item and overwrite each other's changes.

**Question:** Design an update protocol that prevents lost updates and handles a failed conditional write.
- Discuss version attributes, condition expressions, atomic update expressions, idempotency, and retry limits.

### Q14.7 [S] — Advanced data modeling
**How would you decide whether to use single-table design, multiple tables, sparse indexes, streams, or Global Tables?**
- Tie the choice to query patterns, entity relationships, operational complexity, write distribution, replication semantics, and item/transaction limits.
- Explain why single-table design is a tool rather than a universal requirement.

### Q14.8 [L] (Scenario) — Production DynamoDB design
**Scenario:** A multi-tenant API has skewed tenant sizes, strict latency objectives, and unpredictable growth.

**Question:** Design keys, indexes, capacity, isolation, and cost controls that can evolve with the workload.
- Address noisy neighbors, hot tenants, tenant-specific access patterns, backup/restore, and load testing using realistic key distributions.

---

## 15. ElastiCache & Caching

### Q15.1 [J] — Cache fundamentals
**What problems does caching solve, and what new correctness and operational risks does it introduce?**
- Discuss latency, throughput, stale values, eviction, memory limits, and cache failure behavior.

### Q15.2 [M] — Cache-aside and invalidation
**How does cache-aside work, and how would you handle TTL, explicit invalidation, and concurrent updates?**
- Explain the consistency window and why invalidation is often harder than cache lookup.

### Q15.3 [S] — Cache stampede and hot keys
**What are cache stampedes and hot keys, and how would you reduce their impact?**
- Discuss request coalescing, jittered TTLs, stale-while-revalidate, rate limiting, and selective replication where supported.

### Q15.4 [S] (Scenario) — Cache-backed sessions fail over
**Scenario:** Users are logged out after a cache node failure, and application instances do not share local session state.

**Question:** Decide whether sessions should remain in a distributed cache, move to a different state model, or tolerate reauthentication.
- Define which data is authoritative, expected durability, failure behavior, encryption, and session-expiration requirements.

### Q15.5 [L] (Scenario) — Cache strategy
**Scenario:** A web application caches customer data, authorization decisions, and expensive reference lookups.

**Question:** Define what should and should not be cached and how the design remains correct during updates and cache outages.
- Discuss sensitive data, tenant-specific cache keys, invalidation, fail-open versus fail-closed behavior for authorization data, and measurable hit-rate/latency goals.

---

## 16. Networking Fundamentals

### Q16.1 [J] — VPCs and subnets
**What is a VPC, what is a subnet, and how do route tables and an Internet Gateway affect reachability?**
- Explain why a subnet is not public solely because it has a public IP address range.

### Q16.2 [M] — Public and private subnets
**What makes a subnet public or private in AWS, and what role does a NAT Gateway play?**
- Distinguish inbound reachability from outbound access and describe the route, address, and security requirements.

### Q16.3 [M] — Security groups and NACLs
**How do security groups and network ACLs differ when a connection traverses a VPC?**
- Trace both directions of a TCP flow and identify where stateless rules or ephemeral ports can cause problems.

### Q16.4 [S] (Scenario) — Private workload cannot reach a dependency
**Scenario:** A service in a private subnet cannot download an external package or call a public API.

**Question:** Trace the network path and determine whether the failure is caused by routing, DNS, security controls, or the destination.
- Inspect route tables, NAT placement/state, security groups, NACLs, DNS resolution, and relevant flow logs.
- State what evidence would distinguish a timeout from a name-resolution or authorization failure.

### Q16.5 [S] (Scenario) — AWS service calls incur NAT cost
**Scenario:** Private workloads use a NAT Gateway to access S3 and other AWS APIs, creating cost and dependency concerns.

**Question:** Identify which traffic can use VPC endpoints and explain the security and routing changes required.
- Distinguish gateway endpoints from interface endpoints and account for endpoint policies, private DNS, and service/Region support.

### Q16.6 [L] (Scenario) — Web application network design
**Scenario:** A production API needs public ingress, private application and database tiers, and connectivity to a corporate network.

**Question:** Design subnet placement, routes, DNS, security groups, egress, and hybrid connectivity.
- Explain segmentation, AZ resilience, IP planning, inspection requirements, and how the design will be tested.

---

## 17. Advanced VPC Networking

### Q17.1 [S] — CIDR and address planning
**How would you plan VPC and subnet CIDRs for a growing organization with many accounts and hybrid connectivity?**
- Consider overlap with on-premises networks, peering limitations, future Regions, IPv6, subnet growth, and IP demand from task/pod-per-task networking.

### Q17.2 [S] — Peering, Transit Gateway, and PrivateLink
**When would you choose VPC peering, Transit Gateway, or AWS PrivateLink?**
- Compare transitive routing, consumer/provider boundaries, scale, route management, address overlap, and cost.
- Explain why these services solve different connectivity problems rather than being interchangeable.

### Q17.3 [S] — Endpoints, DNS, and centralized egress
**How do gateway/interface VPC endpoints, private DNS, and centralized egress change the network path and security model?**
- Discuss endpoint policy, DNS conflicts, cross-AZ data transfer, inspection, availability, and troubleshooting visibility.

### Q17.4 [S] (Scenario) — Unexpected NAT cost
**Scenario:** NAT Gateway cost and processed bytes rise after a large increase in container tasks.

**Question:** Attribute the traffic and reduce unnecessary egress without weakening security or availability.
- Correlate flow logs, NAT metrics, application dependencies, image pulls, telemetry export, and endpoint access.
- Compare endpoints, caching, egress consolidation, and per-AZ topology using total cost and failure impact.

### Q17.5 [L] (Scenario) — Multi-VPC and hybrid network
**Scenario:** An organization needs controlled connectivity among many VPCs, shared services, and on-premises networks.

**Question:** Design the routing and security architecture and explain the criteria for centralization.
- Consider Transit Gateway, Direct Connect/VPN, route propagation, segmentation, inspection, overlapping CIDRs, DNS resolution, and failure domains.

---

## 18. Traffic & Content Delivery

### Q18.1 [J] — Route 53, CloudFront, and ALB
**What roles do Route 53, CloudFront, and an Application Load Balancer play in serving a web application?**
- Trace DNS routing, edge caching, TLS termination, and request forwarding.

### Q18.2 [M] — DNS records and certificates
**How do Route 53 alias records and routing policies work, and how does AWS Certificate Manager fit into TLS configuration?**
- Discuss DNS TTL, certificate validation/renewal, health checks, and the difference between routing decisions and application health.

### Q18.3 [S] — CDN cache design
**How would you define CloudFront cache behaviors, cache keys, origin selection, and invalidation for a web application and API?**
- Discuss cache-control headers, query strings/cookies/headers, immutable asset names, personalized content, and origin protection.

### Q18.4 [S] (Scenario) — Stale assets after a release
**Scenario:** Users receive an old JavaScript bundle after deployment even though the application servers run the new release.

**Question:** Diagnose the cache path and redesign asset versioning and release behavior.
- Explain immutable content-hashed assets, HTML/document caching, invalidation scope, and safe rollback behavior.

### Q18.5 [S] (Scenario) — Wrong host or client IP
**Scenario:** An API behind CloudFront and an ALB records incorrect scheme, host, or client IP information.

**Question:** Determine which proxy headers are forwarded and which hops the application is configured to trust.
- Discuss forwarded-header processing, origin restrictions, header spoofing, and why arbitrary client-supplied headers must not be trusted as authoritative.

### Q18.6 [L] (Scenario) — Global traffic strategy
**Scenario:** A web application must serve global users and survive a regional failure, but its database cannot support unrestricted multi-region writes.

**Question:** Design edge delivery, health-based routing, regional failover, and data ownership.
- Explain what Route 53 or Global Accelerator can and cannot fail over, and how recovery objectives and failback would be tested.

---

## 19. API Gateway

### Q19.1 [J] — API Gateway API types
**How do API Gateway HTTP APIs and REST APIs differ, and how should you choose between them?**
- Compare required features, integrations, authorization options, request/response processing, observability, and cost; avoid treating the labels as interchangeable generic API styles.

### Q19.2 [M] — Routes and integrations
**What are API Gateway routes and integrations, and how does Lambda proxy integration shape the request and response contract?**
- Discuss payload formats, error mapping, timeouts, and what happens when the backend returns an unexpected response.

### Q19.3 [S] — API security and traffic controls
**How do authentication, authorization, API keys, throttling, quotas, request validation, and CORS differ?**
- Explain why an API key is not, by itself, proof of end-user identity.
- Discuss authorization placement and protection against abusive clients and oversized or invalid requests.

### Q19.4 [S] (Scenario) — API key mistaken for identity
**Scenario:** A service treats an API Gateway subscription key as end-user authentication and authorization.

**Question:** Identify the missing security controls and propose a correct authorization design.
- Discuss a suitable authorizer or identity provider, token validation, per-user/per-tenant authorization, secret handling, and throttling.

### Q19.5 [L] (Scenario) — API platform standards
**Scenario:** Multiple teams expose public APIs with different authentication, domain, lifecycle, throttling, and observability practices.

**Question:** Define API platform standards that preserve teams' ability to meet legitimate service-specific requirements.
- Separate mandatory security controls from design conventions and define exception ownership and review.

---

## 20. Messaging & Events

### Q20.1 [J] — Queue versus publish-subscribe
**How does a queue differ from publish-subscribe messaging, and what are SQS, SNS, EventBridge, and Kinesis intended to do?**
- Describe the consumer model, routing model, ordering, replay, retention, and throughput characteristics at a high level.

### Q20.2 [M] — Asynchronous decoupling
**What reliability and operational problems can asynchronous messaging solve, and which new problems does it introduce?**
- Discuss eventual consistency, duplicate delivery, ordering, poison messages, backlog growth, and consumer lag.

### Q20.3 [S] — Select a messaging service
**How would you choose among SQS, SNS, EventBridge, and Kinesis for a particular event flow?**
- Start with delivery semantics, fan-out, filtering, replay, event retention, ordering scope, throughput, and consumer independence.
- Explain when combining services adds value and when it only adds operational complexity.

### Q20.4 [S] (Scenario) — Ordering requirement
**Scenario:** Business events must be processed in order for each customer, but different customers can be processed concurrently.

**Question:** Choose an appropriate messaging design and define its ordering boundary.
- Compare SQS FIFO message groups and Kinesis partition keys, including throughput, hot-key, replay, and consumer-scaling implications.

### Q20.5 [L] (Scenario) — Event-driven architecture
**Scenario:** A business transaction must notify several independently owned services, some of which may be unavailable for hours.

**Question:** Design event publication, fan-out, retries, replay, schema evolution, and consumer recovery.
- Address transactional outbox, duplicate processing, event versioning, DLQs, ownership, and end-to-end observability.

---

## 21. SQS

### Q21.1 [J] — Standard and FIFO queues
**How do SQS Standard and FIFO queues differ in ordering and delivery behavior?**
- Explain the practical meaning of at-least-once delivery and the need for idempotent consumers.

### Q21.2 [M] — Visibility timeout and polling
**What are visibility timeout and long polling, and how do they affect queue processing?**
- Explain what happens when processing exceeds the visibility timeout and how a consumer should extend visibility safely.

### Q21.3 [M] — Dead-letter queues and redrive
**How do a dead-letter queue, redrive policy, message retention, and redrive-to-source workflow fit together?**
- Discuss poison messages, retry budgets, diagnosis before replay, and protection against replaying harmful side effects.

### Q21.4 [S] (Scenario) — Duplicate payment processing
**Scenario:** An SQS consumer creates a payment, times out before deleting the message, and later processes it again.

**Question:** Design the processing flow so redelivery cannot create a second charge.
- Explain durable idempotency at the business side-effect boundary, provider idempotency keys where available, transaction handling, and acknowledgment/deletion order.
- Distinguish idempotency from simply increasing the visibility timeout.

### Q21.5 [S] (Scenario) — Growing DLQ
**Scenario:** A dead-letter queue has accumulated failed messages for hours without an alert.

**Question:** Design detection, triage, safe redrive, and ownership.
- Include queue age/depth metrics, alarms, failure classification, replay limits, and a documented operator workflow.

### Q21.6 [L] (Scenario) — Queue production baseline
**Scenario:** Several teams use queues for business-critical work but handle retries, partial failures, and message deletion differently.

**Question:** Define standards for queue configuration and consumers without assuming every message has the same business semantics.
- Cover idempotency, visibility, batch behavior, DLQs, encryption, least privilege, metrics, and poison-message policy.

---

## 22. SNS, EventBridge & Kinesis

### Q22.1 [J] — SNS fan-out and EventBridge routing
**How do SNS topic fan-out and EventBridge rule-based routing differ?**
- Discuss subscriber types, event filtering, source/target integration, retry behavior, and when message durability needs a queue between producer and consumer.

### Q22.2 [M] — EventBridge archives and replay
**What are EventBridge event buses, archives, and replay, and what do they enable operationally?**
- Consider event retention, replaying against changed consumers, idempotency, schema evolution, and replay volume controls.

### Q22.3 [M] — Kinesis Data Streams
**What are shards and partition keys in Kinesis Data Streams, and how do they affect ordering and throughput?**
- Explain why events with the same partition key are grouped into a shard and how skew creates hot-shard behavior.

### Q22.4 [S] (Scenario) — Unavailable fan-out subscriber
**Scenario:** One SNS subscriber is unavailable while other subscribers continue processing.

**Question:** How would you make delivery durable for the affected consumer and recover without coupling all subscribers to its outage?
- Evaluate SQS subscription, subscription delivery policies, redrive support and limits for the endpoint type, and consumer-specific monitoring.

### Q22.5 [S] (Scenario) — Out-of-order events and hot shard
**Scenario:** An event-driven application sees out-of-order updates, while one Kinesis shard is overloaded by a large customer.

**Question:** Decide which ordering guarantee the business requires and redesign partitioning or processing accordingly.
- Compare EventBridge routing with FIFO queues and ordered streaming; include per-entity ordering, key distribution, resharding, and downstream concurrency.

### Q22.6 [L] (Scenario) — Enterprise event strategy
**Scenario:** Many teams publish domain events with inconsistent schemas, retention, ownership, and failure recovery.

**Question:** Design an event platform and governance model that supports independent teams without claiming global ordering or exactly-once business effects by default.
- Cover schema compatibility, producer/consumer ownership, replay rules, observability, sensitive payloads, and operational service levels.

---

## 23. Step Functions

### Q23.1 [J] — Workflow orchestration
**What is a Step Functions state machine, and how do task, choice, parallel, retry, and catch states fit together?**
- Explain the difference between workflow coordination and business logic that belongs inside a service.

### Q23.2 [M] — Standard versus Express workflows
**How do Standard and Express Step Functions workflows differ, and what execution characteristics determine the choice?**
- Consider duration, invocation pattern, execution history, throughput, pricing, and delivery/error behavior.

### Q23.3 [S] — Idempotency across retries
**How should an orchestration handle retries when a task might have completed its external side effect before returning an error?**
- Discuss durable idempotency, compensating actions, timeout ambiguity, retry classification, and state-machine error handling.

### Q23.4 [S] (Scenario) — Duplicate side effect
**Scenario:** A Step Functions retry invokes a Lambda that creates a shipment; the first invocation may have succeeded even though the workflow recorded a timeout.

**Question:** Redesign the task contract and workflow so retries do not create duplicate shipments.
- Identify the durable idempotency key and the system that owns it.
- Explain when a compensation is appropriate and how operators recover a workflow that cannot safely retry automatically.

### Q23.5 [L] (Scenario) — Production orchestration
**Scenario:** A business process spans several services and may run for hours or days, with human review and recoverable failures.

**Question:** Design the workflow boundaries, state storage, timeout/retry policy, audit trail, and recovery process.
- Identify what belongs in Step Functions versus a domain service or durable event/message store.

---

## 24. Configuration & Secrets

### Q24.1 [J] — Configuration versus secrets
**How do ordinary configuration, sensitive secrets, and encryption keys differ, and which AWS services commonly manage them?**
- Compare environment variables, Systems Manager Parameter Store, Secrets Manager, and AWS KMS.

### Q24.2 [M] — Rotation and envelope encryption
**How does secret rotation work, and how does envelope encryption protect data?**
- Explain the relationship among plaintext data, data keys, and KMS-protected key material.
- Discuss rotation impact on applications that cache credentials or hold long-lived connections.

### Q24.3 [S] — KMS authorization
**How do a KMS key policy, IAM policy, and KMS grant interact when an application needs to decrypt data?**
- Explain why correct S3 permissions may be insufficient for an object encrypted with a customer-managed KMS key.
- Discuss key lifecycle, cross-account use, and auditability.

### Q24.4 [S] (Scenario) — Overbroad secret access
**Scenario:** A container needs one database password but can list and retrieve many production secrets.

**Question:** Reduce the access scope and establish a maintainable rotation approach.
- Use workload-specific roles and resource-scoped permissions; avoid relying on naming conventions as the only barrier.
- Discuss rollout, overlapping credentials, cache refresh, and rotation failure alerts.

### Q24.5 [S] (Scenario) — Exposed access key
**Scenario:** An AWS access key is committed to a public repository.

**Question:** Describe the containment and investigation sequence, then remove the systemic cause.
- Revoke or deactivate the credential promptly, investigate CloudTrail activity and potential persistence, and rotate any affected secrets.
- Explain why deleting the commit alone is not containment and how scanning/pre-commit/CI controls prevent recurrence.

### Q24.6 [L] (Scenario) — Enterprise secret lifecycle
**Scenario:** Teams use different approaches to retrieve, cache, rotate, and audit secrets.

**Question:** Define common standards for secret ownership, least privilege, rotation, incident response, and regulated workloads.
- Include evidence of rotation effectiveness, application adoption, and exception expiry.

---

## 25. Monitoring & Observability

### Q25.1 [J] — CloudWatch and CloudTrail
**How do CloudWatch and CloudTrail differ, and when would you use each during an incident?**
- Distinguish workload/operational telemetry from records of AWS API activity and account changes.

### Q25.2 [M] — Metrics, logs, alarms, and traces
**What do metrics, logs, and distributed traces reveal, and how would you connect them to a single request or operation?**
- Explain correlation/trace identifiers, percentile latency, dimensions, and why average latency can conceal tail problems.

### Q25.3 [S] — SLOs and alerting
**How would you define a service-level indicator (SLI), service-level objective (SLO), and actionable alert for a backend API?**
- Choose user-relevant indicators and alert on symptoms or error-budget risk rather than every low-level anomaly.
- Explain cardinality, sampling, retention, and alert fatigue trade-offs.

### Q25.4 [S] (Scenario) — Tail latency with normal averages
**Scenario:** Users report intermittent slowness, but average CPU and average request duration appear normal.

**Question:** Build a diagnostic approach that exposes tail latency and identifies where requests spend their time.
- Inspect P95/P99 metrics, trace spans, dependency latency, connection pools, throttling, queue age, and request cohorts.
- Explain how to validate that an intervention improves the user journey instead of shifting latency elsewhere.

### Q25.5 [S] (Scenario) — Observability bill rises
**Scenario:** CloudWatch costs grow faster than traffic after teams increase log detail, metric dimensions, and trace retention.

**Question:** Reduce cost while keeping sufficient diagnostic and compliance evidence.
- Investigate ingestion, custom metrics, high-cardinality dimensions, retention, sampling, and archive requirements.
- Separate routine telemetry from security/audit records with different retention and access controls.

### Q25.6 [L] (Scenario) — Cross-account observability
**Scenario:** A platform has many workload accounts, inconsistent dashboards, and alerts that responders routinely ignore.

**Question:** Design an observability baseline that supports central visibility and local ownership.
- Cover service-level objectives, standard dimensions, trace propagation, alert ownership, runbooks, deployment correlation, and cost accountability.

---

## 26. Deployment & Infrastructure as Code

### Q26.1 [J] — Immutable artifacts
**What is an immutable build artifact, and why should the same tested artifact be promoted through environments?**
- Explain provenance, reproducibility, versioning, and why rebuilding separately for production weakens confidence.

### Q26.2 [M] — Deployment strategies
**How do rolling, blue-green, and canary deployments differ, and what conditions make each unsafe?**
- Discuss capacity, database compatibility, session/state behavior, observation windows, rollback, and whether traffic can actually be shifted independently.

### Q26.3 [M] — Infrastructure as code choices
**How do CloudFormation, AWS CDK, and Terraform differ at a practical level?**
- Compare abstraction, state management, drift handling, reviewability, provider/resource coverage, and team expertise rather than treating one tool as universally best.

### Q26.4 [S] — Drift and controlled change
**What are infrastructure drift and CloudFormation change sets, and how should they fit into production change control?**
- Explain how to detect unexpected changes and why a preview is not a substitute for assessing application-level impact.

### Q26.5 [S] (Scenario) — Healthy checks but failed release
**Scenario:** A blue-green deployment passes target health checks but breaks a critical customer journey after promotion.

**Question:** Improve release gates and rollback criteria so they test business behavior as well as process health.
- Include synthetic transactions, dependency readiness, error rates and latency, data compatibility, and the limits of automatic rollback after irreversible side effects.

### Q26.6 [L] (Scenario) — Delivery platform baseline
**Scenario:** Teams have inconsistent artifact promotion, IaC review, security scanning, release gates, and emergency change processes.

**Question:** Design a delivery baseline that is auditable and safe without requiring manual approval for every low-risk change.
- Cover automated evidence, protected deployment roles, policy checks, separation of duties where required, progressive delivery, and exception expiry.

---

## 27. .NET on AWS

### Q27.1 [J] — AWS SDK credential chain
**How does the AWS SDK for .NET resolve credentials, and how can the same application code run locally, in CI, and in AWS without embedding access keys?**
- Discuss local profiles or federation, CI role assumption, ECS task roles, and Lambda execution roles.

### Q27.2 [M] — Hosting ASP.NET Core
**How would you choose between hosting ASP.NET Core on ECS/Fargate and adapting a workload to Lambda?**
- Consider request model, long-running work, startup and latency, connection lifecycle, scaling, deployment, and cost.

### Q27.3 [M] — SDK clients and database pooling
**How should AWS SDK clients and database connections be reused in a .NET service?**
- Explain client lifetime, thread safety of typical SDK clients, `HttpClient` lifetime management, and database connection pooling.
- Distinguish reuse of a client/pool from keeping a database connection or transaction open indefinitely.

### Q27.4 [S] (Scenario) — ECS `AccessDenied`
**Scenario:** A .NET service works locally using developer credentials but receives `AccessDenied` in ECS.

**Question:** Diagnose the identity actually used by the running task and determine which permission is missing.
- Inspect the task role versus execution role, credential provider behavior, target resource policy, KMS permissions if applicable, and relevant CloudTrail evidence.
- Avoid fixing the issue by copying developer credentials into the container.

### Q27.5 [S] (Scenario) — Database update and SNS publish
**Scenario:** A .NET handler commits an RDS transaction and then publishes an SNS event; a crash between the two operations can leave the database updated but the event missing.

**Question:** Design reliable event publication and idempotent consumer behavior.
- Discuss the transactional outbox, relay retries, event identifiers, deduplication, and the limit of a database transaction spanning an unrelated messaging service.

### Q27.6 [S] (Scenario) — SQS worker semantics
**Scenario:** A background .NET worker deletes an SQS message after a handler throws, or stops processing without making the message visible again.

**Question:** Correct the lifecycle around processing, cancellation, deletion, visibility, and partial batch failures.
- Include graceful shutdown, poison-message handling, idempotency, and visibility extension for long-running work.

### Q27.7 [S] (Scenario) — Static state in Lambda
**Scenario:** A .NET Lambda caches an SDK client, configuration values, and user-specific data in static fields.

**Question:** Which values are safe to reuse across warm invocations, and how do you avoid leaking stale or cross-request state?
- Distinguish reusable clients and immutable configuration from invocation-specific/user-specific mutable data.
- Discuss configuration refresh, credential handling, concurrency safety, and connection reuse.

### Q27.8 [S] — Production .NET conventions
**What .NET-specific patterns would you standardize for retries, timeouts, cancellation, logging, health checks, and graceful shutdown on AWS?**
- Discuss bounded retries with jitter, idempotency, structured redaction, correlation/trace propagation, and distinguishing liveness from readiness.

### Q27.9 [L] (Scenario) — .NET reference platform
**Scenario:** Multiple teams build APIs and workers on AWS using different SDK, identity, telemetry, and resilience patterns.

**Question:** Define a reusable .NET reference platform while preserving room for workload-specific behavior.
- Explain which shared libraries or templates reduce risk and which abstractions would only hide AWS-specific semantics.

---

## 28. Reliability, Multi-Region & Resilience

### Q28.1 [S] — Timeout and retry budgets
**How do timeout budgets, retries with exponential backoff and jitter, circuit breakers, bulkheads, rate limits, and load shedding work together?**
- Explain how retries can amplify overload and why each layer should not independently consume the full end-to-end timeout.
- Discuss idempotency and retrying only failures that are plausibly transient.

### Q28.2 [S] — Multi-AZ design
**What failure modes does Multi-AZ design mitigate, and what shared dependencies can still cause an outage?**
- Examine NAT, DNS, identity, caches, deployment pipelines, quotas, external services, and regional control-plane dependencies.

### Q28.3 [S] — RTO and RPO
**What are recovery time objective (RTO) and recovery point objective (RPO), and how do they drive backup and disaster-recovery choices?**
- Compare backup-and-restore, pilot light, warm standby, and active-active in terms of cost, recovery steps, data loss, and validation.

### Q28.4 [S] (Scenario) — Hidden single point of failure
**Scenario:** An application spans multiple AZs, but all instances depend on one NAT Gateway and one cache node.

**Question:** Identify the hidden failure domains and redesign the dependencies in proportion to the availability target.
- Include AZ-specific routes, cache failover, endpoint alternatives, degradation behavior, and failure-injection tests.

### Q28.5 [S] (Scenario) — Active-active pressure
**Scenario:** Product leadership wants active-active writes in every Region, but the data model contains transactions and conflicting updates.

**Question:** Challenge the requirement and recommend the simplest architecture that meets the actual business objective.
- Compare single-writer with regional read replicas, asynchronous replication, conflict resolution, and service-specific multi-region capabilities.
- Include the operational cost of split-brain prevention, failover, failback, and recovery tests.

### Q28.6 [L] (Scenario) — Resilience engineering
**Scenario:** A critical service has availability targets but no dependency inventory, tested recovery plan, or failure-mode analysis.

**Question:** Create a resilience improvement plan that prioritizes risk and proves recovery capability.
- Cover dependency criticality, blast radius, quotas/capacity, graceful degradation, game days, runbooks, and measurable recovery tests.

### Q28.7 [A] (Scenario) — Enterprise recovery strategy
**Scenario:** A regulated enterprise has workloads with different business criticality, regional restrictions, and recovery budgets.

**Question:** Define a tiered recovery strategy and enterprise standards without imposing active-active multi-region on every workload.
- Explain how tiers are assigned, tested, funded, audited, and updated as business impact changes.

---

## 29. Security Architecture & Supply Chain

### Q29.1 [S] — Workload identity and data protection
**How should workloads obtain AWS permissions, and how do KMS, secret management, and encryption controls fit into a defense-in-depth design?**
- Include temporary credentials, least privilege, key policies, rotation, and separation of duties.

### Q29.2 [S] — Detection and edge protection
**What do AWS WAF, AWS Shield, GuardDuty, and Security Hub do, and how do their responsibilities differ?**
- Discuss preventive filtering versus threat detection and finding aggregation.
- Explain why enabling a security service does not automatically eliminate the need for response ownership and tuning.

### Q29.3 [S] — Egress and private service access
**How would you constrain workload egress and private access to AWS services without preventing legitimate operations?**
- Discuss VPC endpoints, DNS controls, firewall/proxy options, service allowlists, flow logs, and the difficulty of safely allowing arbitrary public endpoints.

### Q29.4 [S] — Software supply-chain controls
**How would you secure source dependencies, build pipelines, container images, artifacts, and deployment identities?**
- Cover dependency/image scanning, pinned action versions, build isolation, provenance/attestation, artifact signatures, SBOMs, and promotion of the same artifact.
- Explain what each control detects or prevents—and what it cannot guarantee.

### Q29.5 [S] (Scenario) — Compromised pipeline dependency
**Scenario:** A widely used third-party pipeline action is compromised and could access build secrets and deployment credentials.

**Question:** Contain exposure and redesign the build-to-deploy trust chain.
- Discuss credential scope and lifetime, immutable version pinning, runner isolation, provenance verification, secret access, and audit evidence.

### Q29.6 [L] (Scenario) — Security architecture with team autonomy
**Scenario:** Security wants centrally enforced controls while product teams need independent deployment schedules and ownership.

**Question:** Design preventive, detective, and responsive controls across AWS Organizations, accounts, network boundaries, workload roles, and the delivery platform.
- Separate central policy ownership from application risk ownership; define the exception path and response metrics.

### Q29.7 [A] (Scenario) — Regulated enterprise security
**Scenario:** An enterprise must demonstrate consistent security controls across many AWS accounts while supporting data-specific regulatory obligations.

**Question:** Define an evidence-based security operating model.
- Cover data classification, identity lifecycle, encryption/key ownership, centralized detection, incident access, supply-chain assurance, and control validation.
- Describe how evidence stays current and exceptions are time-bounded.

---

## 30. Cost & Performance Optimization

### Q30.1 [S] — Cost allocation and budgets
**How would you use cost allocation tags, Cost Explorer, budgets, and cost-anomaly detection to attribute cloud spend to products and teams?**
- Explain the limits of untagged shared costs and how you would allocate platform costs transparently.

### Q30.2 [S] — Compute commitments and Spot
**How do Savings Plans, Reserved Instances, and Spot capacity differ, and how would you decide what portion of a workload to commit?**
- Consider workload stability, eligible usage, commitment flexibility, interruption tolerance, and commitment utilization.

### Q30.3 [S] — Network, storage, and telemetry cost
**Which design choices commonly drive NAT, cross-AZ transfer, S3, database, and logging costs?**
- Explain how to verify cost drivers with usage evidence before optimizing.
- Include the risk of reducing observability, durability, or resilience to achieve a short-term bill reduction.

### Q30.4 [S] (Scenario) — Cost doubles after launch
**Scenario:** Monthly AWS cost doubles after a new feature is released, but request volume has risen only modestly.

**Question:** Establish the cost attribution and unit economics needed to identify the cause.
- Correlate billing data with deployment timelines, resource utilization, data transfer, logs, retries, storage growth, and request-level usage.
- Prioritize changes by expected savings, engineering effort, performance impact, and risk.

### Q30.5 [S] (Scenario) — High tail latency
**Scenario:** An API has poor P99 latency despite acceptable average response time and average resource utilization.

**Question:** Diagnose the tail and evaluate performance-cost trade-offs using measurement rather than guesswork.
- Consider queuing, saturation, connection reuse, dependency latency, cache misses, cold starts, GC, and load shape.
- Define load tests and before/after success criteria.

### Q30.6 [L] (Scenario) — FinOps operating model
**Scenario:** Teams receive monthly cost reports but have no ownership of unit cost, idle capacity, or commitment decisions.

**Question:** Design a FinOps feedback loop that connects architecture decisions to business outcomes.
- Use cost per transaction/customer/job, allocation quality, commitment utilization, anomaly response time, and reliability/performance guardrails as measures.

---

## 31. Troubleshooting & Incident Leadership

### Q31.1 [S] — Trace a request end to end
**How would you trace a failing request from DNS and TLS through edge services, load balancing, compute, AWS APIs, and the database?**
- Explain what each layer's logs, metrics, traces, and configuration evidence can confirm or rule out.

### Q31.2 [S] — Diagnose `AccessDenied`
**What systematic steps would you take to diagnose an AWS `AccessDenied` error?**
- Verify the caller identity and exact action/resource; inspect identity/resource policies, trust policies, SCPs/RCPs, boundaries, session policies, conditions, and KMS-specific controls.
- Include CloudTrail and service-specific error context instead of broadening permissions blindly.

### Q31.3 [S] — Change and quota correlation
**How would you distinguish a code regression from configuration drift, quota exhaustion, throttling, or an AWS service event?**
- Correlate deployment and IaC changes with health metrics, service quotas, CloudTrail, regional health signals, and dependency telemetry.

### Q31.4 [S] (Scenario) — Deployment succeeds but users see errors
**Scenario:** A deployment pipeline reports success, but a subset of customers receives errors in production.

**Question:** Lead a diagnosis that limits customer impact while preserving evidence.
- Identify affected user journeys and cohorts, compare versions and dependencies, and choose containment or rollback using observed risk.
- Explain how to validate recovery and capture corrective actions.

### Q31.5 [S] (Scenario) — Multi-service incident
**Scenario:** A production incident affects the API, message consumers, and database, and several teams have competing root-cause theories.

**Question:** Organize the incident response and decide when to mitigate before root cause is certain.
- Define incident command, communication cadence, workstreams, decision logging, customer updates, and evidence preservation.
- Separate immediate recovery from follow-up root-cause analysis and systemic prevention.

### Q31.6 [L] — Incident learning
**How would you turn repeated AWS incidents into measurable reliability improvements rather than a list of action items?**
- Prioritize systemic fixes, assign clear owners, define due dates and verification evidence, and track recurrence, detection time, recovery time, and error-budget impact.

---

## 32. Platform Engineering & Multi-Account Architecture

### Q32.1 [S] — AWS Organizations foundations
**How do AWS Organizations, organizational units, workload accounts, and shared-service accounts support isolation and governance?**
- Discuss environment/account separation, blast radius, billing, access boundaries, delegated administration, and why OU design should reflect enforceable policy differences.

### Q32.2 [S] — Landing zone controls
**What foundation capabilities should exist before many teams deploy independently into AWS?**
- Consider account vending, identity federation, organization-wide audit logs, security detection, network/DNS foundations, cost allocation, and baseline guardrails.

### Q32.3 [S] — Platform modules and escape hatches
**What should an internal cloud platform provide as approved modules, deployment templates, observability defaults, and self-service APIs?**
- Explain how to provide a safe default path without creating a bespoke platform abstraction for every AWS feature.
- Define how teams request, document, and retire exceptions.

### Q32.4 [S] (Scenario) — Platform becomes a bottleneck
**Scenario:** A central platform team approves every infrastructure change, delaying delivery and encouraging teams to bypass it.

**Question:** Redesign ownership and self-service while maintaining required guardrails.
- Separate automated policy enforcement from human architectural consultation.
- Measure lead time, change failure rate, adoption, exception volume, and platform satisfaction.

### Q32.5 [L] (Scenario) — Multi-account adoption
**Scenario:** A company operates from one AWS account and must introduce account isolation for production, non-production, security, logs, and shared services.

**Question:** Design and sequence the transition without disrupting critical workloads.
- Address account boundaries, organization policies, centralized audit, cross-account roles, network connectivity, and migration dependencies.

### Q32.6 [A] (Scenario) — Platform governance across teams
**Scenario:** A large enterprise needs standard foundations, but acquisitions and business units have different maturity levels and regulatory needs.

**Question:** Define platform governance and a migration path that allows controlled variation.
- State which guardrails are non-negotiable, how policy is tested, who owns exceptions, and how platform value is measured.

---

## 33. Modernization & Enterprise Architecture

### Q33.1 [S] — Migration strategies
**How would you choose among rehost, replatform, refactor, repurchase, retain, and retire for a legacy application portfolio?**
- Tie the choice to business value, dependency constraints, technical debt, skills, risk, time, and ongoing operating cost.

### Q33.2 [S] (Scenario) — Migrate with a short outage window
**Scenario:** A legacy application must move to AWS with minimal downtime and cannot be rewritten before migration.

**Question:** Plan a phased migration that keeps the system shippable and defines safe cutover and rollback points.
- Consider dependency mapping, data replication, compatibility, rehearsal, validation, DNS/traffic switching, and rollback limits after writes occur in the new environment.

### Q33.3 [S] — Data platform choices
**How would you separate operational transactions from analytical and streaming workloads while maintaining clear data ownership?**
- Compare event/CDC, batch and streaming ingestion, data cataloging, governance, lineage, retention, encryption, and residency requirements.

### Q33.4 [S] (Scenario) — Real-time analytics
**Scenario:** A business wants near-real-time analytics from operational data but cannot allow analytical queries to degrade the transactional service.

**Question:** Design the ingestion and analytical platform and define its consistency and governance contracts.
- Evaluate CDC or domain events, streaming/batch processing, analytical storage, replay, schema evolution, and data-quality controls.

### Q33.5 [S] (Scenario) — Multi-tenant noisy neighbors
**Scenario:** A SaaS platform has a few very large tenants and thousands of small tenants with uneven traffic and storage growth.

**Question:** Design isolation and fairness controls that scale without creating a separate account for every tenant by default.
- Consider tenant-aware partitioning, queues, rate limits, resource quotas, cells, dedicated resources for exceptional tenants, and tenant lifecycle operations.

### Q33.6 [S] — Well-Architected review
**What is the AWS Well-Architected Framework, and how would you use its six pillars to evaluate an existing workload?**
- Connect Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, and Sustainability to evidence and prioritized improvements.
- Explain how business context determines trade-offs rather than treating a review as a binary compliance checklist.

### Q33.7 [S] (Scenario) — Availability requirement and regional database
**Scenario:** A service has a 99.99% availability objective, but its only database writer is in one Region.

**Question:** Determine which failure modes prevent the target from being met and recommend an appropriately scoped recovery design.
- Separate AZ failover from regional disaster recovery; define RTO/RPO, data-loss tolerance, writer ownership, and failback procedure.
- Challenge the availability number if it is not tied to a user journey and measurable failure budget.

### Q33.8 [S] — Architecture outcomes
**How would you measure whether an architecture is improving availability, security, developer productivity, recovery, performance, and cost?**
- Use outcome measures such as SLO attainment, change lead time/failure rate, recovery-test results, security finding age, unit cost, and service ownership.
- Explain why counting AWS services or completed design reviews is not enough.

### Q33.9 [L] (Scenario) — Enterprise modernization roadmap
**Scenario:** A large organization must modernize legacy systems, introduce managed services, improve resilience, and preserve frequent delivery.

**Question:** Build a phased roadmap with technical guardrails, architecture decisions, and measurable exit criteria.
- Prioritize by business risk and dependencies, keep changes reversible where possible, and define how the system remains releasable during migration.

### Q33.10 [A] (Scenario) — Enterprise architecture decisions
**Scenario:** Teams disagree about AWS-native managed services versus self-managed platforms, centralized governance versus autonomy, and single-region versus multi-region designs.

**Question:** Establish a decision framework that resolves these debates based on evidence and business constraints.
- Require explicit assumptions, alternatives, operational ownership, security and regulatory constraints, lifecycle/exit costs, and measurable success criteria.
- Explain how architecture decision records, time-bounded exceptions, and periodic reviews keep decisions current.

---

## 34. Code Reading & Debugging

For each snippet, ask the candidate to explain the behavior, identify only defects that follow from the supplied context, state assumptions, and propose a safe correction. Do not assume that a pattern is incorrect merely because an alternative exists.

### Q34.1 [S] (Code) — Static AWS credentials
**What is risky about constructing an AWS client with static access keys, and how would you replace it for local development and an AWS-hosted workload?**

```csharp
var credentials = new BasicAWSCredentials(accessKey, secretKey);
var client = new AmazonS3Client(credentials);
```

- Discuss the SDK credential provider chain, workload roles, temporary credentials, and secret revocation.

### Q34.2 [S] (Code) — AWS client lifetime
**What would you review about the lifetime and configuration of this S3 client in a high-throughput service?**

```csharp
public async Task UploadAsync(string bucket, string key, Stream data)
{
    using var client = new AmazonS3Client();
    await client.PutObjectAsync(new PutObjectRequest
    {
        BucketName = bucket,
        Key = key,
        InputStream = data
    });
}
```

- Explain why repeatedly creating and disposing clients can waste reusable resources, and when client lifetime should be managed by dependency injection.
- Also review stream ownership, cancellation, error handling, and upload size/multipart requirements.

### Q34.3 [S] (Code) — Secrets in configuration
**What is the security risk in this configuration, and how should the application obtain credentials instead?**

```json
{
  "AWS": {
    "AccessKey": "AKIA...",
    "SecretKey": "secret"
  }
}
```

- Discuss secret scanning, credential revocation if exposed, role-based credentials, and handling non-AWS local development.

### Q34.4 [S] (Code) — HTTP response handling
**What behavior does this code guarantee, and what production concerns must be handled around it?**

```csharp
using var response = await httpClient.GetAsync(url, cancellationToken);
response.EnsureSuccessStatusCode();
```

- Discuss timeout/cancellation, status-specific handling, response-body ownership, bounded retries for transient failures, and idempotency.
- Do not assume every HTTP call should be retried.

### Q34.5 [S] (Code) — Nullable response and failure contract
**How should this method define and handle a missing, unsuccessful, or invalid response?**

```csharp
public async Task<Data?> GetDataAsync(CancellationToken cancellationToken)
{
    return await _httpClient.GetFromJsonAsync<Data>(url, cancellationToken);
}
```

- Discuss nullable return semantics, deserialization errors, HTTP exceptions, validation, and whether callers need a domain-specific result.

### Q34.6 [S] (Code) — Database write plus event publish
**What failure window exists between the database write and event publication, and how would you make the operation reliable?**

```csharp
public async Task ProcessMessageAsync(SqsMessage message)
{
    await _db.SaveAsync(message.Body);
    await _sns.PublishAsync(newEvent);
}
```

- Discuss crash timing, duplicate message delivery, transaction boundaries, an outbox, and idempotent side effects.
- Explain why wrapping these two independent calls in ordinary application code does not create a distributed transaction.

### Q34.7 [S] (Code) — Host lifetime
**What does this host startup code already handle, and what else would you verify for graceful shutdown of a worker?**

```csharp
public static void Main(string[] args)
{
    var host = Host.CreateDefaultBuilder(args).Build();
    host.Run();
}
```

- Recognize that the generic host supports shutdown signals and hosted-service lifecycle; do not label this code defective without additional context.
- Discuss cancellation propagation, stopping message intake, finishing or releasing in-flight work, and shutdown timeouts.

### Q34.8 [S] (Code) — HTTP client lifetime
**What problems can arise from creating an `HttpClient` per operation, and what lifetime strategy would you choose?**

```csharp
public async Task CallAsync(CancellationToken cancellationToken)
{
    using var client = new HttpClient();
    using var response = await client.GetAsync(url, cancellationToken);
    response.EnsureSuccessStatusCode();
}
```

- Discuss connection reuse, socket exhaustion, DNS refresh considerations, `IHttpClientFactory`, and long-lived clients with an appropriate handler lifetime.

### Q34.9 [S] (Code) — Database connection disposal
**What is missing from this connection-creation method, and how does ADO.NET connection pooling affect the diagnosis?**

```csharp
public SqlConnection CreateConnection()
{
    return new SqlConnection(connectionString);
}
```

- Explain that creating a `SqlConnection` is not inherently wrong because pooling is normally handled by the provider; callers must reliably dispose opened connections.
- Discuss connection-string consistency, pool exhaustion, and limits under serverless concurrency.

### Q34.10 [S] (Code) — Configuration retrieval
**What concerns should be addressed when retrieving configuration from Parameter Store on the request path?**

```csharp
public async Task<string> GetParameterAsync(CancellationToken cancellationToken)
{
    var response = await _ssm.GetParameterAsync(
        new GetParameterRequest { Name = "/app/setting", WithDecryption = true },
        cancellationToken);
    return response.Parameter.Value;
}
```

- Discuss least-privilege access, decryption authorization, caching and refresh, throttling, startup failure behavior, and whether a given value is configuration or a secret.

### Q34.11 [S] (Code) — Health checks
**What operational questions should determine which health endpoints this API exposes?**

```csharp
app.MapGet("/", () => "Hello");
// No explicit readiness or liveness endpoint is configured.
```

- Discuss liveness versus readiness, load-balancer/orchestrator integration, dependency checks, and avoiding restart loops caused by checking every dependency in liveness.

### Q34.12 [S] (Code) — Async database access
**What risks arise from synchronously blocking on asynchronous database work in an ASP.NET Core request path?**

```csharp
public Order? GetOrder(int id)
{
    return _db.Orders.FindAsync(id).GetAwaiter().GetResult();
}
```

- Discuss thread starvation, scalability, exception behavior, cancellation, and the benefits of async all the way through.

### Q34.13 [S] (Code) — Unbounded retry loop
**What makes this retry loop unsafe, and how would you redesign it?**

```csharp
for (var i = 0; i < 10; i++)
{
    try
    {
        return await _client.CallAsync(cancellationToken);
    }
    catch (Exception)
    {
        // ignored
    }
}

throw new InvalidOperationException("Call failed after retries.");
```

- Discuss exception classification, backoff with jitter, an end-to-end timeout budget, cancellation, logging, and retry amplification.
- Explain why retries are dangerous for non-idempotent operations unless the operation has a deduplication contract.

### Q34.14 [S] (Code) — SQL credentials
**What is risky about embedding database credentials in source code, and what other protections are needed after moving them to a secret store?**

```csharp
var connectionString = "Server=mydb.example;User Id=admin;Password=secret123;";
```

- Discuss credential rotation, least-privilege database users, TLS, secret redaction, and IAM database authentication where supported and appropriate.

### Q34.15 [S] (Code) — DynamoDB lost update
**How can concurrent calls overwrite each other's changes in this read-modify-write flow, and how would you prevent it?**

```csharp
var item = await repository.GetAsync(id, cancellationToken);
item.Name = "updated";
await repository.PutAsync(item, cancellationToken);
```

- Discuss conditional writes, version attributes, update expressions, and whether the repository API preserves concurrency conditions.

### Q34.16 [S] (Code) — DynamoDB duplicate create
**What correctness requirement determines whether this insert needs a condition or idempotency key?**

```csharp
await repository.PutAsync(
    new Item { Id = Guid.NewGuid().ToString() },
    cancellationToken);
```

- Explain that a random identifier does not by itself make a retried business operation idempotent; connect the idempotency key to the caller's logical operation.

### Q34.17 [S] (Code) — In-process session state
**Why is this in-memory session store unsafe for a scaled-out or restarted service, and when might local memory still be appropriate?**

```csharp
public sealed class CartService
{
    private static readonly Dictionary<string, Cart> Carts = new();
}
```

- Discuss per-process state, thread safety, eviction, durability, tenant/user isolation, and a shared store or stateless design.

### Q34.18 [S] (Code) — Correlation and sensitive logging
**What telemetry is useful here, and how would you add it without leaking customer data or secrets?**

```csharp
_logger.LogInformation("Processing order");
```

- Discuss structured fields, trace/correlation identifiers, order identifiers with appropriate data handling, log levels, redaction, and cardinality.

### Q34.19 [S] (Code) — Database retry safety
**What must be known before adding retries around this SQL operation?**

```csharp
var result = await _sqlClient.ExecuteAsync(query, cancellationToken);
```

- Discuss transient-error classification, command timeout, transaction state, idempotency, connection recovery, and the risk of retrying a write whose outcome is unknown.

### Q34.20 [S] (Code) — Dependency isolation
**How would you protect the application when an external dependency becomes slow or unavailable?**

```csharp
public async Task CallExternalAsync(CancellationToken cancellationToken)
{
    using var response = await _httpClient.GetAsync(externalUrl, cancellationToken);
    response.EnsureSuccessStatusCode();
}
```

- Discuss timeouts, bounded retries, circuit breaking, bulkheads, concurrency limits, fallback behavior, and whether the operation can safely be degraded.

---

## 35. Scenario-Based Interviews

Use these for 20–40 minute discussions. Ask the candidate to clarify assumptions, prioritize containment, explain the evidence they would gather, compare options, and define measurable verification. Avoid repeating the same scenario in multiple service sections; use this section to assess end-to-end reasoning across boundaries.

### Q35.1 [S] (Scenario) — API returns 503 under load
**Scenario:** An EC2-hosted API returns intermittent 503 responses during traffic spikes. CPU averages look normal, but target health fluctuates.

**Question:** Lead the investigation from ingress to downstream dependencies and recommend the smallest safe mitigation.
- Which load-balancer, instance, application, and dependency signals would you correlate?
- How would you distinguish capacity shortage, failed health checks, connection exhaustion, and a dependency outage?
- What test would demonstrate that the issue is resolved?

### Q35.2 [S] (Scenario) — Serverless scale overwhelms a database
**Scenario:** A Lambda-based API scales rapidly and exhausts its RDS connections, producing timeouts across otherwise healthy requests.

**Question:** Restore service and redesign the capacity relationship between the API and database.
- Estimate concurrency and connection demand; inspect connection reuse, transaction duration, and RDS Proxy behavior.
- Compare reserved concurrency, queue buffering, pooling, query optimization, and alternative compute patterns.
- Define a load test and alarm thresholds for preventing recurrence.

### Q35.3 [S] (Scenario) — ECS deployment drops in-flight requests
**Scenario:** New ECS tasks become healthy, but users see errors during rollout because old tasks stop while requests are still running.

**Question:** Correct the deployment lifecycle across the application, ECS, and load balancer.
- Discuss readiness, signal handling, target deregistration delay, service deployment configuration, and request duration.
- Explain how you would test rollback and shutdown under realistic load.

### Q35.4 [S] (Scenario) — Private S3 data exposure
**Scenario:** Sensitive objects in S3 are reachable outside the intended application flow, and logs show requests from unexpected sources.

**Question:** Contain the exposure, establish the access path, and prevent recurrence.
- Check policies, Block Public Access, ACLs where relevant, presigned URLs, CloudFront OAC, KMS permissions, and access logs.
- Describe evidence collection, key/URL invalidation decisions, notification, and regression tests.

### Q35.5 [S] (Scenario) — Duplicate payment from SQS
**Scenario:** A consumer processes an SQS message, successfully charges a customer, and crashes before deleting the message. Redelivery triggers another attempt.

**Question:** Make the business operation safe under duplicate delivery and uncertain outcomes.
- Identify the durable idempotency boundary, payment-provider support, message acknowledgment order, and reconciliation needs.
- Explain why FIFO ordering or a longer visibility timeout alone does not guarantee exactly-once business effects.

### Q35.6 [S] (Scenario) — Database commits but event is missing
**Scenario:** An order commits in RDS, but downstream services never receive the SNS event after a process crash.

**Question:** Redesign event publication and recovery while preserving transactional correctness.
- Discuss outbox persistence, relay retries, event identity, consumer deduplication, and replay.
- State how you would monitor and reconcile stuck unpublished events.

### Q35.7 [S] (Scenario) — AWS credentials compromised
**Scenario:** A long-lived AWS access key was committed to a public repository and may have been used by an unknown party.

**Question:** Lead containment, investigation, recovery, and prevention.
- Explain revocation/deactivation, CloudTrail analysis, resource/persistence checks, affected secret rotation, and stakeholder communication.
- Replace the underlying credential model with workload roles or short-lived federation and test the controls.

### Q35.8 [S] (Scenario) — KMS denial despite S3 access
**Scenario:** An application can read an S3 object according to its S3 policy but receives `AccessDenied` for an object encrypted with a customer-managed KMS key.

**Question:** Diagnose the combined authorization path and restore only the required access.
- Inspect the caller identity, KMS key policy, IAM permissions, grants, encryption context where relevant, and cross-account configuration.
- Explain how to test both allowed and denied cases without granting broad decrypt access.

### Q35.9 [S] (Scenario) — AWS cost anomaly
**Scenario:** A new application release is followed by a large increase in monthly AWS cost, although user traffic changed only slightly.

**Question:** Find the cost driver and choose optimizations without undermining reliability or observability.
- Correlate cost categories with deployment changes, data transfer, NAT bytes, logs/metrics, retries, storage, and database usage.
- Define a unit-cost measure and how you would guard it with alerts or budgets.

### Q35.10 [S] (Scenario) — Regional outage and recovery
**Scenario:** A regional outage affects a critical API. The application tier can be recreated elsewhere, but database replication is asynchronous and failover is untested.

**Question:** Lead the recovery decision and propose changes after the incident.
- Use RTO, RPO, data integrity, dependency availability, DNS/traffic shift, write ownership, and business impact to choose the response.
- Explain how to prevent split-brain, validate recovery, and rehearse failback safely.

### Q35.11 [S] (Scenario) — EKS versus simpler compute
**Scenario:** A startup wants to adopt EKS for a small group of APIs because Kubernetes is common in the market, but it has no team to operate the platform.

**Question:** Evaluate whether the operational and technical benefits justify the platform cost.
- Compare ECS/Fargate, ECS on EC2, Lambda, and EKS using required capabilities, staffing, scaling, deployment, security, and exit costs.
- Define evidence that would justify migration later.

### Q35.12 [S] (Scenario) — Multi-cloud portability
**Scenario:** An organization requires portability across cloud providers, while its product team wants to use AWS-native managed services for faster delivery.

**Question:** Clarify which portability requirements are real and choose a defensible boundary between portable code and provider-specific services.
- Compare application/API portability, data portability, operational portability, and exit cost.
- Explain why recreating a common denominator across clouds can create complexity without delivering practical portability.

### Q35.13 [S] (Scenario) — Large and small SaaS tenants
**Scenario:** A SaaS platform serves a few very large customers and thousands of small customers. Large tenants cause queue backlogs and uneven database load.

**Question:** Design tenancy controls that preserve fairness and isolate exceptional workloads without unnecessary per-tenant infrastructure.
- Consider tenant-aware limits, queue partitioning, storage keys, noisy-neighbor monitoring, cells, dedicated tiers, onboarding, and offboarding.
- Define how tenant isolation and cost are measured.

### Q35.14 [S] (Scenario) — Multi-AZ but not resilient
**Scenario:** A service is deployed across multiple AZs, yet an outage occurs when a shared cache or outbound dependency fails.

**Question:** Find the unmodeled dependencies and design proportionate resilience improvements.
- Construct a dependency/failure-domain map and separate essential from optional dependencies.
- Discuss multi-AZ placement, graceful degradation, connection behavior, quotas, and failure-injection tests.

### Q35.15 [L] (Scenario) — Connect many VPCs and on-premises
**Scenario:** An enterprise needs connectivity among multiple application VPCs, shared services, and on-premises networks, including some environments with overlapping IP ranges.

**Question:** Design the routing, segmentation, DNS, and inspection model.
- Compare Transit Gateway, VPC peering, PrivateLink, VPN/Direct Connect, and alternatives for overlapping CIDRs.
- Explain blast radius, centralized versus distributed egress, ownership, and how failover is tested.

### Q35.16 [L] (Scenario) — Global web application
**Scenario:** A web application must deliver low latency to users in several continents, maintain availability through a regional outage, and keep regulated data within approved locations.

**Question:** Propose an edge, traffic-routing, compute, and data architecture that meets those constraints.
- Distinguish edge caching from moving dynamic computation closer to users.
- Explain data residency, write ownership, regional failover/failback, and the measurements required to validate the design.

### Q35.17 [L] (Scenario) — Real-time data platform
**Scenario:** Operational systems need to expose near-real-time data for analytics without putting reporting load on transactional databases.

**Question:** Design data ingestion, processing, analytical storage, governance, and recovery.
- Compare CDC/domain events, batch versus streaming, replay, schema evolution, data quality, access controls, and retention.
- Define freshness, completeness, and cost objectives.

### Q35.18 [L] (Scenario) — Platform engineering bottleneck
**Scenario:** Every AWS infrastructure change requires a central platform ticket, so teams create unmanaged resources to meet delivery deadlines.

**Question:** Redesign the platform as a product with self-service and enforceable guardrails.
- Identify golden paths, reusable modules, automated policy checks, account vending, documentation, support boundaries, and escape hatches.
- Measure developer lead time, change safety, adoption, drift, security exceptions, and unit cost.

### Q35.19 [L] (Scenario) — Legacy modernization with continuous delivery
**Scenario:** A legacy application must move to AWS in stages, has a database with tight consistency requirements, and cannot tolerate a long outage.

**Question:** Propose a migration sequence that keeps the product releasable and limits irreversible cutover risk.
- Cover dependency mapping, rehost/replatform/refactor choices, data synchronization, compatibility, rehearsals, cutover checks, rollback boundaries, and post-migration optimization.

### Q35.20 [A] (Scenario) — Enterprise AWS architecture strategy
**Scenario:** A regulated enterprise has many teams, acquisitions, legacy systems, uneven AWS maturity, and pressure to reduce cost while improving reliability.

**Question:** Design an enterprise operating and architecture model that establishes strong security and reliability controls while preserving team ownership.
- Define account and identity foundations, shared networking and observability, approved compute/data patterns, delivery guardrails, and exception governance.
- Explain how you would phase adoption, handle acquisitions and regulated workloads, and measure real outcomes.

### Q35.21 [A] (Scenario) — Decide between managed and self-managed platforms
**Scenario:** A strategic workload could use AWS-native managed services or self-managed software on EC2/containers. The business values delivery speed but is concerned about lock-in and long-term operating cost.

**Question:** Lead a decision process that makes assumptions, alternatives, risks, and exit costs explicit.
- Evaluate required capabilities, reliability model, staffing, security, data portability, failure recovery, cost over time, and vendor-specific dependencies.
- Define a limited proof of concept, adoption sequence, and objective measures for revisiting the decision.

### Q35.22 [A] (Scenario) — Multi-account, multi-region regulated workload
**Scenario:** A regulated enterprise needs multiple AWS accounts, regional resiliency, centralized security evidence, and restrictions on where customer data can be stored or replicated.

**Question:** Design the architecture and operating model, including recovery and control validation.
- Address organization hierarchy, workload identity, network and DNS, logging/monitoring, key ownership, data residency, replication boundaries, and emergency access.
- Define RTO/RPO and test evidence; explain what happens when an approved Region or shared service is unavailable.
