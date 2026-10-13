# AWS for Web and Backend Developers — Interview Question Bank

**Purpose:** A curated, interview-ready question bank covering AWS fundamentals, identity and access management, compute options, storage, databases, networking, messaging, observability, security, cost, deployment, and enterprise architecture for software engineers, senior engineers, technical leads, and software architects. Questions are organized by topic, progress from fundamentals to architect-level reasoning, and include realistic scenario-based questions with structured follow-ups. Main questions are independently understandable; follow-ups explore depth, trade-offs, failure modes, and production implications.

**How to use:** Levels indicate the depth of reasoning expected — [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Questions marked **(Scenario)** describe a realistic engineering situation. Questions marked **(Code)** include a snippet to read and critique. Short alternatives are optional, more conversational ways to open the same topic. This bank focuses on AWS for web and backend workloads; Azure, Docker, Kubernetes internals, CI/CD, and OS fundamentals have separate banks, though cross-references are noted where useful.

---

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

**Q1.15 [S]** What is the AWS Shared Responsibility Model, and how does it apply to different service types?

**Q1.16 [S] (Scenario)** A team expects AWS to handle all security automatically.

- **Q1.16.1:** What misunderstanding exists?
- **Q1.16.2:** How would you clarify responsibility boundaries between AWS and the application team?

**Q1.17 [L] (Scenario)** You are evaluating managed versus self-managed services for a workload.

- **Q1.17.1:** What factors drive the choice?
- **Q1.17.2:** How would you sequence migration to a managed service if the choice is correct?

**Q1.18 [A] (Scenario)** You are governing cloud adoption across an enterprise.

- **Q1.18.1:** What governance would you put in place?
- **Q1.18.2:** How would you balance standardization against team autonomy?

---

## 2. AWS Global Infrastructure

**Q2.1 [J]** What is an AWS Region, and what is an Availability Zone?

**Q2.2 [J]** What is an edge location, and how does it differ from a Region?

**Q2.3 [M]** What is a regional service, and what is a global service?

**Q2.4 [M]** What is a service quota, and how would you plan for it?

**Q2.5 [S] (Scenario)** A workload requires 99.99% availability.

- **Q2.5.1:** Which regional and multi-AZ capabilities must exist?
- **Q2.5.2:** How would you verify the target is achievable?

**Q2.6 [S]** How do edge locations improve performance, and when would you use CloudFront?

**Q2.7 [L] (Scenario)** You are choosing Regions for a multi-region deployment.

- **Q2.7.1:** What factors matter beyond latency?
- **Q2.7.2:** How would you handle data residency requirements?

**Q2.8 [A] (Scenario)** You are governing regional strategy across an enterprise.

- **Q2.8.1:** What would you standardize?
- **Q2.8.2:** How would you handle teams that need unapproved Regions?

---

## 3. AWS Account & Identity Basics

**Q3.1 [J]** What is the AWS root user, and why should it not be used daily?

**Q3.2 [J]** What is an IAM user, and what is an IAM group?

**Q3.3 [J]** What is an IAM role, and what is an IAM policy?

**Q3.4 [M]** What are principals, actions, resources, and conditions, and how do they combine in a policy?

**Q3.5 [M]** What is least privilege, and why is it important?

**Q3.6 [M]** What are temporary credentials, and what is AWS Security Token Service?

**Q3.7 [S]** What is multi-factor authentication, and how would you enforce it?

**Q3.8 [S] (Scenario)** An application uses long-lived access keys.

- **Q3.8.1:** How would you migrate to IAM roles?
- **Q3.8.2:** What would you change about the deployment pipeline?

**Q3.9 [S]** What is workforce federation, IAM Identity Center, workload roles, cross-account access, break-glass access, and permission boundaries?

**Q3.10 [S] (Scenario)** Security wants centralized controls while teams need deployment autonomy.

- **Q3.10.1:** Which organization, account, policy, and platform boundaries provide both?
- **Q3.10.2:** How would you design the model?

**Q3.11 [L] (Scenario)** You are designing identity architecture for a workload.

- **Q3.11.1:** How would you handle user identity, service identity, and workload identity separately?
- **Q3.11.2:** How would you sequence adoption?

**Q3.12 [L] (Scenario)** You are designing identity architecture across a platform.

- **Q3.12.1:** What would you standardize across workforce, customer, and workload identity?
- **Q3.12.2:** How would you handle multi-tenant requirements?

**Q3.13 [A] (Scenario)** You are governing identity across an enterprise.

- **Q3.13.1:** What governance would you put in place?
- **Q3.13.2:** How would you measure effectiveness?

---

## 4. IAM Fundamentals & Policy Evaluation

**Q4.1 [J]** What is an IAM policy, and what is an identity-based policy?

**Q4.2 [J]** What is a resource-based policy, and how do they differ?

**Q4.3 [M]** How are IAM policies evaluated, and what is explicit deny?

**Q4.4 [M]** What is a permissions boundary, and when would you use one?

**Q4.5 [S]** What is a Service Control Policy, and how does it apply across accounts?

**Q4.6 [S]** What is cross-account role assumption, and how does it work?

**Q4.7 [S]** What is the risk of `iam:PassRole`, and how would you restrict it?

**Q4.8 [S] (Scenario)** An S3 bucket policy allows public access despite a restrictive identity policy.

- **Q4.8.1:** How does effective authorization get evaluated?
- **Q4.8.2:** What would you fix?

**Q4.9 [L] (Scenario)** You are designing IAM for a multi-account organization.

- **Q4.9.1:** How would you structure roles, policies, and boundaries?
- **Q4.9.2:** How would you handle cross-account access?

**Q4.10 [A] (Scenario)** You are governing IAM across an enterprise.

- **Q4.10.1:** What governance would you put in place?
- **Q4.10.2:** How would you measure compliance?

---

## 5. Advanced IAM & Multi-Account

**Q5.1 [S]** What is an identity-based policy, and what is a resource-based policy?

**Q5.2 [S]** What is a permissions boundary, and how does it limit permissions?

**Q5.3 [S]** What is a session policy, and when would you use one?

**Q5.4 [S]** What is a Service Control Policy, and how does it apply across accounts?

**Q5.5 [S]** What is explicit deny precedence, and why does it matter?

**Q5.6 [S]** What is cross-account role assumption, and how would you secure it?

**Q5.7 [S]** What is `iam:PassRole` risk, and how would you restrict it?

**Q5.8 [S]** What is attribute-based access control, and how does it work?

**Q5.9 [S] (Scenario)** An application role can call `iam:PassRole` for powerful roles.

- **Q5.9.1:** What escalation path exists, and how would you restrict it?
- **Q5.9.2:** What would you change?

**Q5.10 [S] (Scenario)** A cross-account deployment role is assumed by an unintended principal.

- **Q5.10.1:** Which trust-policy conditions should be reviewed?
- **Q5.10.2:** What would you fix?

**Q5.11 [L] (Scenario)** You are designing advanced IAM for an organization.

- **Q5.11.1:** How would you structure policies, boundaries, and SCPs?
- **Q5.11.2:** How would you handle exceptions?

**Q5.12 [A] (Scenario)** You are governing IAM across an enterprise.

- **Q5.12.1:** What governance would you put in place?
- **Q5.12.2:** How would you measure effectiveness?

---

## 6. Compute Options & Selection

**Q6.1 [J]** What is Amazon EC2, and what is AWS Lambda?

**Q6.2 [J]** What is Amazon ECS, and what is AWS Fargate?

**Q6.3 [M]** How do you choose between EC2, ECS/Fargate, and Lambda, and what factors matter?

**Q6.4 [M]** What is the operational control versus managed abstraction trade-off, and when would you accept more management overhead?

**Q6.5 [S]** What workload characteristics favor Lambda, and what limitations exist?

**Q6.6 [S] (Scenario)** A small API team is considering EKS.

- **Q6.6.1:** Which simpler compute options should be evaluated first?
- **Q6.6.2:** What evidence would justify EKS?

**Q6.7 [S] (Scenario)** A workload has unpredictable traffic spikes.

- **Q6.7.1:** Which compute options scale most efficiently?
- **Q6.7.2:** What would you measure to compare them?

**Q6.8 [L] (Scenario)** You are designing a compute strategy for a product.

- **Q6.8.1:** How would you balance operational cost against capability?
- **Q6.8.2:** How would you handle workloads that span multiple compute models?

**Q6.9 [A] (Scenario)** You are governing compute choices across an enterprise.

- **Q6.9.1:** What standards would you set?
- **Q6.9.2:** How would you handle teams that resist?

---

## 7. EC2

**Q7.1 [J]** What is an Amazon Machine Image, and what is an instance family?

**Q7.2 [J]** What is user data, and how is it used?

**Q7.3 [M]** What is a security group, and how does it differ from a Network ACL?

**Q7.4 [M]** What is Elastic Block Store, and what is an instance role?

**Q7.5 [S]** What is an Application Load Balancer, and how does it route traffic?

**Q7.6 [S]** What is an Auto Scaling group, and how does it decide when to scale?

**Q7.7 [S] (Scenario)** An ASP.NET Core API on EC2 cannot keep up with traffic spikes.

- **Q7.7.1:** How would you evaluate Auto Scaling, ECS/Fargate, and Lambda alternatives?
- **Q7.7.2:** What would you change?

**Q7.8 [S] (Scenario)** A rolling deployment reduces healthy capacity and causes errors.

- **Q7.8.1:** How would minimum healthy percentage, health grace, and rollback change?
- **Q7.8.2:** What would you change?

**Q7.9 [L] (Scenario)** You are designing EC2 for a production workload.

- **Q7.9.1:** What instance, scaling, and networking settings would you standardize?
- **Q7.9.2:** How would you handle release strategy?

**Q7.10 [A] (Scenario)** You are standardizing EC2 across an enterprise.

- **Q7.10.1:** What would you enforce, and what would you recommend?
- **Q7.10.2:** How would you handle teams with unusual needs?

---

## 8. Lambda & Serverless

**Q8.1 [J]** What is event-driven execution, and what is a stateless handler?

**Q8.2 [J]** What is an execution role, and what is memory and timeout?

**Q8.3 [M]** What is concurrency, and how does it work?

**Q8.4 [M]** What is a cold start, and how would you mitigate it?

**Q8.5 [S]** What is synchronous invocation, and what is asynchronous invocation?

**Q8.6 [S]** What is an event source mapping, and how does it work?

**Q8.7 [S] (Scenario)** A Lambda function times out even though its own computation is fast.

- **Q8.7.1:** How would you investigate downstream calls, DNS, VPC networking, and connection reuse?
- **Q8.7.2:** What would you fix?

**Q8.8 [S] (Scenario)** Lambda concurrency spikes and exhausts the RDS connection limit.

- **Q8.8.1:** Which concurrency, pooling, RDS Proxy, and architecture controls would you use?
- **Q8.8.2:** What would you change?

**Q8.9 [S] (Scenario)** A Lambda deployment has acceptable warm latency but poor P99 cold starts.

- **Q8.9.1:** How would package size, initialization, memory, and provisioned concurrency affect it?
- **Q8.9.2:** What would you change?

**Q8.10 [S]** What are regional concurrency quotas, burst scaling, downstream overload, event-source backpressure, batch size, parallelization, cold-start contributors, provisioned concurrency, and idempotency?

**Q8.11 [S] (Scenario)** Lambda concurrency spikes and exhausts the RDS connection limit.

- **Q8.11.1:** Which concurrency, pooling, RDS Proxy, and architecture controls would you use?
- **Q8.11.2:** What would you change?

**Q8.12 [L] (Scenario)** You are designing a Lambda application for production.

- **Q8.12.1:** What concurrency, networking, and error-handling patterns would you standardize?
- **Q8.12.2:** How would you handle long-running work?

**Q8.13 [L] (Scenario)** You are designing serverless applications for scale.

- **Q8.13.1:** How would you handle concurrency, backpressure, and downstream protection?
- **Q8.13.2:** How would you test the design?

**Q8.14 [A] (Scenario)** You are governing Lambda across an enterprise.

- **Q8.14.1:** What governance would you put in place?
- **Q8.14.2:** How would you measure effectiveness?

**Q8.15 [A] (Scenario)** You are governing serverless across an enterprise.

- **Q8.15.1:** What standards would you set?
- **Q8.15.2:** How would you handle teams that resist?

---

## 9. Containers on AWS

**Q9.1 [J]** What is Elastic Container Registry, and what is an ECS cluster?

**Q9.2 [J]** What is a task definition, a task, and a service?

**Q9.3 [M]** What is the Fargate launch type, and how does it differ from EC2 launch type?

**Q9.4 [M]** What is a load-balanced service, and how does it work?

**Q9.5 [S]** What is a task role, what is an execution role, and how do they differ?

**Q9.6 [S]** What is task networking, and what is service discovery?

**Q9.7 [S] (Scenario)** New ECS tasks start but repeatedly fail the load balancer health check.

- **Q9.7.1:** Which container, port, path, timeout, and security-group settings would you inspect?
- **Q9.7.2:** What would you fix?

**Q9.8 [S] (Scenario)** A rolling ECS deployment reduces healthy capacity and causes errors.

- **Q9.8.1:** How would minimum healthy percentage, health grace, and deployment rollback change?
- **Q9.8.2:** What would you change?

**Q9.9 [S] (Scenario)** An application works locally with access keys but gets `AccessDenied` in ECS.

- **Q9.9.1:** Which task role and credential-chain issues would you inspect?
- **Q9.9.2:** What would you fix?

**Q9.10 [S]** What is image size, CPU and memory reservations, capacity-provider strategy, deployment circuit breaker, task-draining behavior, Spot capacity interruption, runtime security, and sidecar cost?

**Q9.11 [S] (Scenario)** A container ignores the ECS shutdown signal and drops requests during deployments.

- **Q9.11.1:** How should ASP.NET Core graceful shutdown and target draining work?
- **Q9.11.2:** What would you fix?

**Q9.12 [L] (Scenario)** You are designing container hosting for a workload.

- **Q9.12.1:** Which launch type, scaling, and networking settings would you standardize?
- **Q9.12.2:** How would you handle release strategy?

**Q9.13 [L] (Scenario)** You are designing container operations for production.

- **Q9.13.1:** What capacity, deployment, and runtime security settings would you standardize?
- **Q9.13.2:** How would you handle Spot capacity?

**Q9.14 [A] (Scenario)** You are governing container platforms across an enterprise.

- **Q9.14.1:** What would you standardize?
- **Q9.14.2:** How would you handle teams with different container needs?

**Q9.15 [A] (Scenario)** You are governing container operations across an enterprise.

- **Q9.15.1:** What governance would you put in place?
- **Q9.15.2:** How would you measure effectiveness?

---

## 10. Storage Services

**Q10.1 [J]** What is Amazon S3, and what is Amazon EBS?

**Q10.2 [J]** What is Amazon EFS, and how does it differ from EBS?

**Q10.3 [M]** How do you choose between S3, EBS, and EFS, and what access patterns matter?

**Q10.4 [M]** What is block storage, object storage, and file storage?

**Q10.5 [S] (Scenario)** A workload needs shared file access across multiple EC2 instances.

- **Q10.5.1:** Which storage service would you choose?
- **Q10.5.2:** What would you consider about protocol, performance, and cost?

**Q10.6 [L] (Scenario)** You are designing storage for a web application.

- **Q10.6.1:** How would you choose between services for different data types?
- **Q10.6.2:** How would you handle lifecycle and access control?

**Q10.7 [A] (Scenario)** You are governing storage across an enterprise.

- **Q10.7.1:** What governance would you put in place?
- **Q10.7.2:** How would you measure compliance?

---

## 11. S3

**Q11.1 [J]** What is a bucket, an object, and a key?

**Q11.2 [J]** What consistency model does S3 provide, and how does it affect applications?

**Q11.3 [M]** What is a storage class, and what is lifecycle management?

**Q11.4 [M]** What is versioning, and how does it help recovery?

**Q11.5 [S]** What is a presigned URL, and how does it work?

**Q11.6 [S]** What is Block Public Access, and why is it important?

**Q11.7 [S]** What is server-side encryption, and how does it work?

**Q11.8 [S] (Scenario)** Users can download private S3 objects by guessing a public URL.

- **Q11.8.1:** How should Block Public Access, policies, CloudFront, and presigned URLs work?
- **Q11.8.2:** What would you change?

**Q11.9 [S] (Scenario)** Large browser uploads overload the web servers.

- **Q11.9.1:** How would direct multipart upload to S3 change the request path?
- **Q11.9.2:** What would you implement?

**Q11.10 [L] (Scenario)** You are designing S3 for a web application.

- **Q11.10.1:** What would you standardize for access, lifecycle, and upload patterns?
- **Q11.10.2:** How would you handle sensitive data?

**Q11.11 [A] (Scenario)** You are governing S3 across an enterprise.

- **Q11.11.1:** What standards would you set?
- **Q11.11.2:** How would you handle teams that resist?

---

## 12. Database Options & Selection

**Q12.1 [J]** What is Amazon RDS, and what is Amazon Aurora?

**Q12.2 [J]** What is Amazon DynamoDB, and what is Amazon ElastiCache?

**Q12.3 [M]** When would you choose a relational database, and when would you choose a key-value store?

**Q12.4 [S]** How do you choose between RDS, Aurora, and DynamoDB, and what workload characteristics matter?

**Q12.5 [S] (Scenario)** A workload needs global distribution with low latency.

- **Q12.5.1:** Which database options would you evaluate?
- **Q12.5.2:** What trade-offs would you explain?

**Q12.6 [L] (Scenario)** You are designing a data strategy for a web application.

- **Q12.6.1:** How would you assign data to the right store?
- **Q12.6.2:** How would you handle consistency and operational concerns?

**Q12.7 [A] (Scenario)** You are governing database choices across an enterprise.

- **Q12.7.1:** What governance would you put in place?
- **Q12.7.2:** How would you handle teams that resist?

---

## 13. RDS & Aurora

**Q13.1 [J]** What is Multi-AZ deployment, and what is a read replica?

**Q13.2 [M]** What is automated backup, and what is point-in-time recovery?

**Q13.3 [M]** What is a parameter group, and what is a maintenance window?

**Q13.4 [S]** What is connection pooling, and what is RDS Proxy?

**Q13.5 [S]** What is IAM authentication, and how does it work?

**Q13.6 [S] (Scenario)** RDS CPU is low, but requests fail because all connections are in use.

- **Q13.6.1:** How would pooling, transaction lifetime, concurrency, and RDS Proxy help?
- **Q13.6.2:** What would you change?

**Q13.7 [S] (Scenario)** An RDS read replica returns stale data immediately after a write.

- **Q13.7.1:** Which consistency requirement should determine endpoint selection?
- **Q13.7.2:** What would you fix?

**Q13.8 [S] (Scenario)** A Multi-AZ database fails over and application errors continue for minutes.

- **Q13.8.1:** How should DNS, retries, connection pools, and transaction idempotency behave?
- **Q13.8.2:** What would you change?

**Q13.9 [S] (Scenario)** A schema migration locks a large production table.

- **Q13.9.1:** How would you use expand-and-contract deployment and online migration techniques?
- **Q13.9.2:** What would you change?

**Q13.10 [S]** What is RDS connection exhaustion, query plans and indexes, read-replica lag, failover behavior, Aurora endpoints, RDS Proxy transaction pinning, backup and restore testing, and online schema evolution?

**Q13.11 [S] (Scenario)** RDS CPU is low, but requests fail because all connections are in use.

- **Q13.11.1:** How would pooling, transaction lifetime, concurrency, and RDS Proxy help?
- **Q13.11.2:** What would you change?

**Q13.12 [L] (Scenario)** You are designing RDS for a production workload.

- **Q13.12.1:** What Multi-AZ, backup, and scaling settings would you standardize?
- **Q13.12.2:** How would you handle schema migration?

**Q13.13 [L] (Scenario)** You are designing database performance for a workload.

- **Q13.13.1:** How would you identify and remove bottlenecks?
- **Q13.13.2:** How would you test performance?

**Q13.14 [A] (Scenario)** You are governing RDS across an enterprise.

- **Q13.14.1:** What governance would you put in place?
- **Q13.14.2:** How would you measure compliance?

**Q13.15 [A] (Scenario)** You are governing database performance across an enterprise.

- **Q13.15.1:** What standards would you set?
- **Q13.15.2:** How would you handle teams that resist?

---

## 14. DynamoDB

**Q14.1 [J]** What is a partition key, and what is a sort key?

**Q14.2 [J]** What is an item, and what is a table?

**Q14.3 [M]** What is a Query, what is a Scan, and how do they differ?

**Q14.4 [M]** What is a global secondary index, and when would you use one?

**Q14.5 [S]** What is on-demand capacity, and what is provisioned capacity?

**Q14.6 [S]** What is a conditional write, and how does it support concurrency?

**Q14.7 [S]** What is a hot partition, and how would you identify and fix it?

**Q14.8 [S] (Scenario)** A DynamoDB table throttles despite unused total capacity.

- **Q14.8.1:** How would you identify a hot partition and redesign the key?
- **Q14.8.2:** What would you fix?

**Q14.9 [S] (Scenario)** A DynamoDB Scan works in testing but becomes slow and expensive in production.

- **Q14.9.1:** Which access pattern and index should replace it?
- **Q14.9.2:** What would you change?

**Q14.10 [S] (Scenario)** Concurrent workers overwrite each other's DynamoDB updates.

- **Q14.10.1:** How would conditional writes or optimistic concurrency prevent lost updates?
- **Q14.10.2:** What would you implement?

**Q14.11 [S]** What are composite key patterns, single-table design, sparse indexes, write sharding, optimistic concurrency, atomic counters, stream processing, Global Tables, adaptive capacity limits, and item-size and transaction limits?

**Q14.12 [S] (Scenario)** A DynamoDB table throttles despite unused total capacity.

- **Q14.12.1:** How would you identify a hot partition and redesign the key?
- **Q14.12.2:** What would you fix?

**Q14.13 [L] (Scenario)** You are designing DynamoDB for a production workload.

- **Q14.13.1:** How would you choose keys, indexes, and capacity?
- **Q14.13.2:** How would you handle hot partitions and cost?

**Q14.14 [L] (Scenario)** You are designing DynamoDB for advanced use cases.

- **Q14.14.1:** How would you handle single-table design, streams, and Global Tables?
- **Q14.14.2:** How would you test the design?

**Q14.15 [A] (Scenario)** You are governing DynamoDB across an enterprise.

- **Q14.15.1:** What governance would you put in place?
- **Q14.15.2:** How would you measure compliance?

---

## 15. ElastiCache & Caching

**Q15.1 [J]** What is a cache, and why is caching important?

**Q15.2 [M]** What is the cache-aside pattern, and how does it work?

**Q15.3 [M]** What is time-to-live, and what is invalidation?

**Q15.4 [S]** What is a cache stampede, and how would you prevent it?

**Q15.5 [S]** What is session storage, and what are the trade-offs of using ElastiCache for sessions?

**Q15.6 [S] (Scenario)** A cache is used for session state but sessions are lost during failover.

- **Q15.6.1:** How would you redesign session management?
- **Q15.6.2:** What would you change?

**Q15.7 [L] (Scenario)** You are designing caching for a web application.

- **Q15.7.1:** What would you cache, and what would you keep out of cache?
- **Q15.7.2:** How would you handle invalidation?

**Q15.8 [A] (Scenario)** You are governing caching across an enterprise.

- **Q15.8.1:** What standards would you set?
- **Q15.8.2:** How would you handle teams that resist?

---

## 16. Networking Fundamentals

**Q16.1 [J]** What is a Virtual Private Cloud, and what is a subnet?

**Q16.2 [J]** What is a route table, and what is an Internet Gateway?

**Q16.3 [M]** What is a NAT Gateway, and what is a security group?

**Q16.4 [M]** What is a Network ACL, and how does it differ from a security group?

**Q16.5 [S]** What makes a subnet public, and what makes it private?

**Q16.6 [S]** What is a public IP address, and what is a private IP address?

**Q16.7 [S] (Scenario)** A service in a private subnet cannot download an external dependency.

- **Q16.7.1:** How would route tables, NAT, DNS, and security controls explain it?
- **Q16.7.2:** What would you change?

**Q16.8 [S] (Scenario)** An application can reach AWS services only through an expensive NAT Gateway.

- **Q16.8.1:** Which VPC endpoints could remove that path?
- **Q16.8.2:** What would you change?

**Q16.9 [S] (Scenario)** Two security groups appear to allow traffic, but connections still time out.

- **Q16.9.1:** How would you trace routes, NACLs, target listeners, and return paths?
- **Q16.9.2:** What would you fix?

**Q16.10 [L] (Scenario)** You are designing networking for a web application.

- **Q16.10.1:** What topology, security, and DNS design would you standardize?
- **Q16.10.2:** How would you handle hybrid connectivity?

**Q16.11 [A] (Scenario)** You are governing networking across an enterprise.

- **Q16.11.1:** What governance would you put in place?
- **Q16.11.2:** How would you handle teams with unusual networking needs?

---

## 17. Advanced VPC Networking

**Q17.1 [S]** What is CIDR planning, and why is it important?

**Q17.2 [S]** What is a VPC endpoint, what is a gateway endpoint, and what is an interface endpoint?

**Q17.3 [S]** What is VPC peering, and what limitations exist?

**Q17.4 [S]** What is Transit Gateway, and when would you use it?

**Q17.5 [S]** What is PrivateLink, and how does it work?

**Q17.6 [S]** What is centralized egress, and why is it important?

**Q17.7 [S]** What is private DNS, and how does it work?

**Q17.8 [S]** What is IPv4 address exhaustion, and how would you plan for it?

**Q17.9 [S]** What are network flow logs, and how would you use them?

**Q17.10 [S] (Scenario)** NAT Gateway costs increase sharply after container scaling.

- **Q17.10.1:** How would you attribute traffic and redesign endpoints, caching, or egress?
- **Q17.10.2:** What would you change?

**Q17.11 [S] (Scenario)** A regional outage affects a critical API.

- **Q17.11.1:** How would RTO, RPO, data replication, traffic failover, and recovery testing determine the response?
- **Q17.11.2:** What would you do?

**Q17.12 [L] (Scenario)** You are designing advanced VPC architecture.

- **Q17.12.1:** How would you handle VPC peering, Transit Gateway, PrivateLink, and centralized egress?
- **Q17.12.2:** How would you test the design?

**Q17.13 [A] (Scenario)** You are governing VPC architecture across an enterprise.

- **Q17.13.1:** What governance would you put in place?
- **Q17.13.2:** How would you measure compliance?

---

## 18. Traffic & Content Delivery

**Q18.1 [J]** What is Route 53, and what is CloudFront?

**Q18.2 [J]** What is an Application Load Balancer, and what is API Gateway?

**Q18.3 [M]** What is AWS Certificate Manager, and how does it work?

**Q18.4 [M]** What is an alias record, and what is a routing policy?

**Q18.5 [S]** What is a CDN origin, and what is a cache behavior?

**Q18.6 [S]** What is Origin Access Control, and why is it important?

**Q18.7 [S]** What is cache invalidation, and how does it work?

**Q18.8 [S] (Scenario)** Users receive intermittent DNS failures after a regional migration.

- **Q18.8.1:** How would TTL, health checks, routing policy, and resolver behavior affect diagnosis?
- **Q18.8.2:** What would you change?

**Q18.9 [S] (Scenario)** CloudFront serves stale JavaScript after a release.

- **Q18.9.1:** How would immutable asset names, cache policies, and invalidations fix the deployment model?
- **Q18.9.2:** What would you change?

**Q18.10 [S] (Scenario)** An API behind CloudFront receives the wrong host or client IP.

- **Q18.10.1:** Which forwarded headers and trust configuration would you inspect?
- **Q18.10.2:** What would you fix?

**Q18.11 [L] (Scenario)** You are designing traffic routing for a web application.

- **Q18.11.1:** How would you choose between Route 53, CloudFront, and ALB?
- **Q18.11.2:** How would you handle multi-region routing?

**Q18.12 [A] (Scenario)** You are governing edge services across an enterprise.

- **Q18.12.1:** What standards would you set?
- **Q18.12.2:** How would you handle teams that resist?

---

## 19. API Gateway

**Q19.1 [J]** What is an HTTP API, and what is a REST API?

**Q19.2 [M]** What is a route, and what is an integration?

**Q19.3 [M]** What is Lambda proxy integration, and how does it work?

**Q19.4 [S]** What is request validation, and how would you configure it?

**Q19.5 [S]** What is authentication and authorization, and what is a Lambda authorizer?

**Q19.6 [S]** What is throttling, and what is a quota?

**Q19.7 [S]** What is a custom domain, and how does it work?

**Q19.8 [S]** What is CORS, and how would you configure it?

**Q19.9 [S] (Scenario)** An API Gateway subscription key is treated as end-user authentication.

- **Q19.9.1:** What security boundary is missing?
- **Q19.9.2:** What would you change?

**Q19.10 [L] (Scenario)** You are designing API Gateway for a platform.

- **Q19.10.1:** What routes, integrations, and security settings would you standardize?
- **Q19.10.2:** How would you handle teams that need different policies?

**Q19.11 [A] (Scenario)** You are governing APIs across an enterprise.

- **Q19.11.1:** What governance would you put in place?
- **Q19.11.2:** How would you measure compliance?

---

## 20. Messaging & Events

**Q20.1 [J]** What is Amazon SQS, and what is Amazon SNS?

**Q20.2 [J]** What is Amazon EventBridge, and what is a queue versus publish-subscribe?

**Q20.3 [M]** What is asynchronous decoupling, and why is it important?

**Q20.4 [S]** How do you choose between SQS, SNS, EventBridge, and Kinesis, and what delivery, ordering, and replay needs matter?

**Q20.5 [S] (Scenario)** A workload needs ordered message processing.

- **Q20.5.1:** Which service and features would you use?
- **Q20.5.2:** What trade-offs would you explain?

**Q20.6 [L] (Scenario)** You are designing messaging for a distributed application.

- **Q20.6.1:** How would you choose services and patterns?
- **Q20.6.2:** How would you handle reliability?

**Q20.7 [A] (Scenario)** You are governing messaging across an enterprise.

- **Q20.7.1:** What standards would you set?
- **Q20.7.2:** How would you handle teams that resist?

---

## 21. SQS

**Q21.1 [J]** What is a Standard queue, and what is a FIFO queue?

**Q21.2 [M]** What is at-least-once delivery, and what does it imply for consumers?

**Q21.3 [M]** What is visibility timeout, and what happens when it expires?

**Q21.4 [S]** What is long polling, and why use it?

**Q21.5 [S]** What is a dead-letter queue, and when does a message go there?

**Q21.6 [S]** What is redrive, and how does it work?

**Q21.7 [S]** What is message retention, and how would you configure it?

**Q21.8 [S] (Scenario)** An SQS consumer processes the same payment message twice.

- **Q21.8.1:** How would idempotency and visibility timeout address different causes?
- **Q21.8.2:** What would you fix?

**Q21.9 [S] (Scenario)** Messages reappear while a slow consumer is still working.

- **Q21.9.1:** How should visibility extension and processing duration be coordinated?
- **Q21.9.2:** What would you change?

**Q21.10 [S] (Scenario)** A dead-letter queue grows for hours without an alert.

- **Q21.10.1:** What telemetry, redrive, and operator workflow should exist?
- **Q21.10.2:** What would you implement?

**Q21.11 [L] (Scenario)** You are designing SQS for a production workload.

- **Q21.11.1:** What queue, DLQ, and error-handling patterns would you standardize?
- **Q21.11.2:** How would you handle poison messages?

**Q21.12 [A] (Scenario)** You are governing SQS across an enterprise.

- **Q21.12.1:** What governance would you put in place?
- **Q21.12.2:** How would you measure effectiveness?

---

## 22. SNS, EventBridge & Kinesis

**Q22.1 [J]** What is SNS fan-out, and what is an EventBridge rule?

**Q22.2 [M]** What is an event bus, and what is an archive?

**Q22.3 [M]** What is Kinesis Data Streams, and what is a shard?

**Q22.4 [S]** What is rule-based routing, and how does it work?

**Q22.5 [S]** What is ordered high-throughput streaming, and when would you use Kinesis?

**Q22.6 [S] (Scenario)** An SNS fan-out subscriber is unavailable.

- **Q22.6.1:** How do retry, queue subscription, and delivery durability affect the design?
- **Q22.6.2:** What would you change?

**Q22.7 [S] (Scenario)** EventBridge delivers events out of order.

- **Q22.7.1:** When is unordered routing acceptable, and when should SQS FIFO or Kinesis be used?
- **Q22.7.2:** What would you recommend?

**Q22.8 [S] (Scenario)** A Kinesis shard becomes hot because one customer generates most events.

- **Q22.8.1:** How would partition keys and shard capacity change?
- **Q22.8.2:** What would you fix?

**Q22.9 [L] (Scenario)** You are designing event-driven architecture.

- **Q22.9.1:** How would you choose between SNS, EventBridge, and Kinesis?
- **Q22.9.2:** How would you handle reliability and ordering?

**Q22.10 [A] (Scenario)** You are governing events across an enterprise.

- **Q22.10.1:** What standards would you set?
- **Q22.10.2:** How would you handle teams that resist?

---

## 23. Step Functions

**Q23.1 [J]** What is a state machine, and what is a workflow?

**Q23.2 [M]** What is a task state, what is a retry, and what is a catch?

**Q23.3 [M]** What is a parallel state, and what is a choice state?

**Q23.4 [S]** What is a long-running orchestration, and how does it work?

**Q23.5 [S]** What is a Standard workflow, and what is an Express workflow?

**Q23.6 [S] (Scenario)** A Step Functions workflow retries a non-idempotent Lambda and duplicates a side effect.

- **Q23.6.1:** Where should idempotency be enforced?
- **Q23.6.2:** What would you change?

**Q23.7 [S]** How would you avoid orchestration logic in Lambda chains?

**Q23.8 [L] (Scenario)** You are designing Step Functions for a production workload.

- **Q23.8.1:** What workflow patterns would you standardize?
- **Q23.8.2:** How would you handle idempotency and failure?

**Q23.9 [A] (Scenario)** You are governing Step Functions across an enterprise.

- **Q23.9.1:** What governance would you put in place?
- **Q23.9.2:** How would you measure effectiveness?

---

## 24. Configuration & Secrets

**Q24.1 [J]** What is an environment variable, and what is Systems Manager Parameter Store?

**Q24.2 [J]** What is Secrets Manager, and what is AWS Key Management Service?

**Q24.3 [M]** What is a secret, and what is a key?

**Q24.4 [M]** What is secret rotation, and how would you automate it?

**Q24.5 [S]** What is envelope encryption, and how does it work?

**Q24.6 [S]** What is a KMS key policy, and how does it interact with IAM policies?

**Q24.7 [S] (Scenario)** A container needs one secret but receives permission to list every production secret.

- **Q24.7.1:** How would resource-scoped access and rotation improve this?
- **Q24.7.2:** What would you change?

**Q24.8 [S] (Scenario)** A developer accidentally commits an AWS access key to a public repository.

- **Q24.8.1:** What immediate containment and investigation steps are required?
- **Q24.8.2:** What would you do?

**Q24.9 [L] (Scenario)** You are designing configuration and secret management.

- **Q24.9.1:** What would you standardize for configuration, secrets, and rotation?
- **Q24.9.2:** How would you handle teams with different approaches?

**Q24.10 [A] (Scenario)** You are governing secrets across an enterprise.

- **Q24.10.1:** What governance would you put in place?
- **Q24.10.2:** How would you handle regulated workloads?

---

## 25. Monitoring & Observability

**Q25.1 [J]** What is CloudWatch, and what is CloudTrail?

**Q25.2 [J]** What is a metric, and what is a log?

**Q25.3 [M]** What is an alarm, and how does it work?

**Q25.4 [M]** What is a dashboard, and what is a metric filter?

**Q25.5 [S]** What is distributed tracing, and how does it work?

**Q25.6 [S]** What is OpenTelemetry, and how does it integrate with AWS?

**Q25.7 [S]** What is a correlation identifier, and why is it important?

**Q25.8 [S] (Scenario)** API latency rises, but average CPU and request duration look normal.

- **Q25.8.1:** How would traces and percentile metrics expose tail latency?
- **Q25.8.2:** What would you investigate?

**Q25.9 [S] (Scenario)** CloudWatch costs grow faster than traffic.

- **Q25.9.1:** How would log volume, retention, dimensions, and trace sampling be optimized?
- **Q25.9.2:** What would you change?

**Q25.10 [S] (Scenario)** An alarm fires during every deployment and is routinely ignored.

- **Q25.10.1:** How would you redesign thresholds, deployment correlation, and runbooks?
- **Q25.10.2:** What would you change?

**Q25.11 [S]** What is a service-level indicator, a service-level objective, high-cardinality controls, trace sampling, embedded metrics, log retention and archival, cross-account observability, deployment correlation, and alarm fatigue prevention?

**Q25.12 [S] (Scenario)** API latency rises, but average CPU and request duration look normal.

- **Q25.12.1:** How would traces and percentile metrics expose tail latency?
- **Q25.12.2:** What would you investigate?

**Q25.13 [L] (Scenario)** You are designing observability for a web application.

- **Q25.13.1:** What telemetry, sampling, and alerting would you standardize?
- **Q25.13.2:** How would you balance cost against diagnostic value?

**Q25.14 [L] (Scenario)** You are designing observability at scale.

- **Q25.14.1:** How would you handle cross-account observability, sampling, and cost?
- **Q25.14.2:** How would you prevent alarm fatigue?

**Q25.15 [A] (Scenario)** You are governing observability across an enterprise.

- **Q25.15.1:** What governance would you put in place?
- **Q25.15.2:** How would you handle regulated workloads?

---

## 26. Deployment & Infrastructure as Code

**Q26.1 [J]** What is an immutable artifact, and why is immutability important?

**Q26.2 [J]** What is a container image, and how is it versioned?

**Q26.3 [M]** What is a rolling deployment, and what is blue-green?

**Q26.4 [M]** What is infrastructure as code, and why is it important?

**Q26.5 [S]** What is CloudFormation, what is AWS CDK, and what is Terraform?

**Q26.6 [S]** What is a change set, and how does it work?

**Q26.7 [S]** What is drift detection, and why is it important?

**Q26.8 [S]** What is a canary release, and how would you implement it?

**Q26.9 [S]** How do application and database deployments remain backward compatible?

**Q26.10 [S]** What is progressive delivery, weighted routing, feature flags, backward-compatible API changes, backward-compatible schema changes, automated health evaluation, infrastructure rollback limits, and disaster-recovery deployment parity?

**Q26.11 [S] (Scenario)** A blue-green release passes health checks but fails real business operations.

- **Q26.11.1:** Which readiness and synthetic checks should control promotion?
- **Q26.11.2:** What would you change?

**Q26.12 [L] (Scenario)** You are designing a deployment strategy.

- **Q26.12.1:** What would you standardize for artifacts, IaC, and health gates?
- **Q26.12.2:** How would you handle regulated workloads?

**Q26.13 [L] (Scenario)** You are designing advanced deployment for a workload.

- **Q26.13.1:** How would you handle progressive delivery, weighted routing, and automated health evaluation?
- **Q26.13.2:** How would you test the design?

**Q26.14 [A] (Scenario)** You are governing deployments across an enterprise.

- **Q26.14.1:** What governance would you put in place?
- **Q26.14.2:** How would you measure effectiveness?

---

## 27. .NET on AWS

**Q27.1 [J]** What is the AWS SDK for .NET, and what is the default credential provider chain?

**Q27.2 [M]** How do you run ASP.NET Core on ECS/Fargate, and how do you run it on Lambda?

**Q27.3 [M]** How should configuration be retrieved from Parameter Store or Secrets Manager?

**Q27.4 [S]** How should AWS SDK clients be reused, and why does it matter?

**Q27.5 [S]** How should EF Core connection pooling interact with RDS Proxy?

**Q27.6 [S]** How should a .NET SQS consumer handle duplicate delivery?

**Q27.7 [S] (Scenario)** An ASP.NET Core service creates a new AWS SDK client per request.

- **Q27.7.1:** What connection and resource issues can client reuse prevent?
- **Q27.7.2:** What would you change?

**Q27.8 [S] (Scenario)** EF Core transient retries repeat an operation that also publishes an SNS message.

- **Q27.8.1:** How would transaction and idempotency boundaries change?
- **Q27.8.2:** What would you fix?

**Q27.9 [S] (Scenario)** A .NET Lambda keeps configuration and database clients in static fields.

- **Q27.9.1:** Which state is safe to reuse across invocations?
- **Q27.9.2:** What would you change?

**Q27.10 [S] (Scenario)** A container ignores the ECS shutdown signal and drops requests during deployments.

- **Q27.10.1:** How should ASP.NET Core graceful shutdown and target draining work?
- **Q27.10.2:** What would you fix?

**Q27.11 [S] (Scenario)** Local development, CI, and production each use different credential mechanisms.

- **Q27.11.1:** How should the default credential chain preserve one code path?
- **Q27.11.2:** What would you change?

**Q27.12 [S] (Scenario)** A background .NET worker polls SQS but loses messages after exceptions.

- **Q27.12.1:** How should deletion, visibility, cancellation, and partial failures work?
- **Q27.12.2:** What would you fix?

**Q27.13 [S] (Scenario)** A service logs full AWS request objects containing secrets or personal data.

- **Q27.13.1:** How would structured logging and redaction change?
- **Q27.13.2:** What would you implement?

**Q27.14 [S] (Scenario)** An ASP.NET Core API must choose between ECS/Fargate and Lambda.

- **Q27.14.1:** Which traffic, latency, execution, deployment, and cost characteristics decide?
- **Q27.14.2:** What would you recommend?

**Q27.15 [L] (Scenario)** You are designing a .NET application for AWS.

- **Q27.15.1:** What SDK, identity, resilience, and telemetry patterns would you standardize?
- **Q27.15.2:** How would you handle the mix of ECS/Fargate and Lambda?

**Q27.16 [A] (Scenario)** You are standardizing .NET on AWS across an enterprise.

- **Q27.16.1:** What would you enforce, and what would you recommend?
- **Q27.16.2:** How would you handle teams that resist?

---

## 28. Reliability, Multi-Region & Resilience

**Q28.1 [S]** What is a timeout budget, and how would you set one?

**Q28.2 [S]** What is retry with exponential backoff and jitter, and why is jitter important?

**Q28.3 [S]** What is a circuit breaker, and how does it work?

**Q28.4 [S]** What is bulkhead isolation, and when would you use it?

**Q28.5 [S]** What is rate limiting, and what is load shedding?

**Q28.6 [S]** What is queue-based load leveling, and how does it work?

**Q28.7 [S]** What is graceful degradation, and how would you design it?

**Q28.8 [S]** What is Multi-AZ design, and how does it improve resilience?

**Q28.9 [S] (Scenario)** A Multi-AZ architecture still fails because every component depends on one NAT Gateway or cache node.

- **Q28.9.1:** How would you find hidden single points of failure?
- **Q28.9.2:** What would you fix?

**Q28.10 [S]** What is backup and restore, pilot light, warm standby, active-passive, and active-active?

**Q28.11 [S]** What is Route 53 failover, and what is Global Accelerator?

**Q28.12 [S]** What is data replication, and what is conflict handling?

**Q28.13 [S]** What are RTO and RPO, and how do they drive design?

**Q28.14 [S] (Scenario)** A regional outage affects a critical API.

- **Q28.14.1:** How would RTO, RPO, data replication, traffic failover, and recovery testing determine the response?
- **Q28.14.2:** What would you do?

**Q28.15 [S] (Scenario)** An organization wants active-active multi-region writes for all services.

- **Q28.15.1:** Which workloads actually justify the conflict and operational complexity?
- **Q28.15.2:** What would you recommend?

**Q28.16 [S]** What is failure-mode analysis, dependency criticality, cell and blast-radius design, static stability, graceful degradation, recovery testing, quota and capacity planning, and runbooks and game days?

**Q28.17 [L] (Scenario)** You are designing resilient distributed systems.

- **Q28.17.1:** What resilience patterns would you standardize?
- **Q28.17.2:** How would you test them?

**Q28.18 [L] (Scenario)** You are designing a multi-region architecture.

- **Q28.18.1:** How would you balance availability, consistency, and cost?
- **Q28.18.2:** How would you handle data replication and conflict?

**Q28.19 [L] (Scenario)** You are designing reliability engineering.

- **Q28.19.1:** How would you handle failure-mode analysis and dependency criticality?
- **Q28.19.2:** How would you test the design?

**Q28.20 [A] (Scenario)** You are governing resilience across an enterprise.

- **Q28.20.1:** What governance would you put in place?
- **Q28.20.2:** How would you measure effectiveness?

**Q28.21 [A] (Scenario)** You are governing multi-region strategy across an enterprise.

- **Q28.21.1:** What standards would you set?
- **Q28.21.2:** How would you handle teams that resist?

**Q28.22 [A] (Scenario)** You are governing multi-region architecture across an enterprise.

- **Q28.22.1:** What would you standardize?
- **Q28.22.2:** How would you handle regulated workloads?

---

## 29. Security Architecture & Supply Chain

**Q29.1 [S]** What is workload identity, and how does it work?

**Q29.2 [S]** What is KMS envelope encryption, and how does it work?

**Q29.3 [S]** What are key policies and grants, and how do they interact?

**Q29.4 [S]** What is secret rotation, and how would you implement it?

**Q29.5 [S]** What are WAF managed and custom rules, and how would you use them?

**Q29.6 [S]** What is Shield, and what does it protect?

**Q29.7 [S]** What is GuardDuty, and what does it detect?

**Q29.8 [S]** What is Security Hub, and how does it aggregate findings?

**Q29.9 [S]** What are VPC egress restrictions, and why are they important?

**Q29.10 [S]** What is private service access, and how does it work?

**Q29.11 [S] (Scenario)** A compromised workload makes calls to unexpected external hosts.

- **Q29.11.1:** Which egress controls and network evidence would help contain it?
- **Q29.11.2:** What would you do?

**Q29.12 [S]** What is ECR image scanning, dependency scanning, signed images and artifacts, build-role least privilege, protected deployment roles, immutable artifact promotion, and a software bill of materials?

**Q29.13 [S] (Scenario)** A popular third-party pipeline action is compromised.

- **Q29.13.1:** How would version pinning, provenance, and runner isolation reduce exposure?
- **Q29.13.2:** What would you change?

**Q29.14 [S]** What is identity-first access, multi-account isolation, least-privilege roles, central detection with local ownership, data classification, key and secret lifecycle, threat modeling, and incident containment?

**Q29.15 [S] (Scenario)** Security wants centralized controls while teams need deployment autonomy.

- **Q29.15.1:** Which organization, account, policy, and platform boundaries provide both?
- **Q29.15.2:** What would you design?

**Q29.16 [L] (Scenario)** You are designing security architecture for a web application.

- **Q29.16.1:** What network, identity, and platform controls would you standardize?
- **Q29.16.2:** How would you test them?

**Q29.17 [L] (Scenario)** You are designing supply-chain security.

- **Q29.17.1:** What controls would you standardize?
- **Q29.17.2:** How would you measure effectiveness?

**Q29.18 [L] (Scenario)** You are engineering security.

- **Q29.18.1:** How would you handle identity, detection, and lifecycle?
- **Q29.18.2:** How would you measure effectiveness?

**Q29.19 [A] (Scenario)** You are governing security across an enterprise.

- **Q29.19.1:** What governance would you put in place?
- **Q29.19.2:** How would you handle regulated workloads?

**Q29.20 [A] (Scenario)** You are governing supply-chain security across an enterprise.

- **Q29.20.1:** What standards would you set?
- **Q29.20.2:** How would you handle teams that resist?

**Q29.21 [A] (Scenario)** You are governing security architecture across an enterprise.

- **Q29.21.1:** What would you enforce, and what would you recommend?
- **Q29.21.2:** How would you measure effectiveness?

---

## 30. Cost & Performance Optimization

**Q30.1 [S]** What are cost allocation tags, and how would you use them?

**Q30.2 [S]** What is Cost Explorer, and what are budgets?

**Q30.3 [S]** What are Compute Savings Plans, Reserved Instances, and Spot capacity?

**Q30.4 [S]** What is S3 lifecycle optimization, and how does it reduce cost?

**Q30.5 [S]** What is DynamoDB capacity mode, and how does it affect cost?

**Q30.6 [S]** What is NAT Gateway data-processing cost, and how would you reduce it?

**Q30.7 [S]** What is cross-AZ data transfer cost, and how would you reduce it?

**Q30.8 [S]** What is log ingestion and retention cost, and how would you control it?

**Q30.9 [S] (Scenario)** Monthly cost doubles after a new feature launch.

- **Q30.9.1:** How would tags, Cost Explorer, service metrics, and unit economics isolate the cause?
- **Q30.9.2:** What would you optimize?

**Q30.10 [S] (Scenario)** Reserved capacity reduces cost but usage is changing rapidly.

- **Q30.10.1:** How would you balance commitment coverage against flexibility?
- **Q30.10.2:** What would you recommend?

**Q30.11 [S]** What is an end-to-end latency budget, edge caching, compression, connection reuse, asynchronous offloading, data locality, load testing, quota testing, and tail-latency analysis?

**Q30.12 [S] (Scenario)** An API has high tail latency.

- **Q30.12.1:** How would you investigate?
- **Q30.12.2:** What would you change?

**Q30.13 [S]** What is unit economics, cost attribution, architecture cost drivers, commitment utilization, waste elimination, performance-cost trade-offs, and cost anomaly response?

**Q30.14 [L] (Scenario)** You are designing cost optimization for a workload.

- **Q30.14.1:** How would you identify the biggest cost drivers?
- **Q30.14.2:** What would you change?

**Q30.15 [L] (Scenario)** You are designing for performance.

- **Q30.15.1:** How would you identify and remove bottlenecks?
- **Q30.15.2:** How would you measure improvement?

**Q30.16 [L] (Scenario)** You are collaborating with FinOps.

- **Q30.16.1:** How would you use unit economics and cost attribution?
- **Q30.16.2:** How would you measure effectiveness?

**Q30.17 [A] (Scenario)** You are governing cost across an enterprise.

- **Q30.17.1:** What governance would you put in place?
- **Q30.17.2:** How would you handle teams that resist?

**Q30.18 [A] (Scenario)** You are governing performance across an enterprise.

- **Q30.18.1:** What standards would you set?
- **Q30.18.2:** How would you measure effectiveness?

---

## 31. Troubleshooting & Incident Leadership

**Q31.1 [S]** How would you trace a request from DNS to application?

**Q31.2 [S]** What is CloudTrail used for?

**Q31.3 [S]** How would you use CloudWatch to diagnose an issue?

**Q31.4 [S]** What are VPC Flow Logs, and how would you use them?

**Q31.5 [S]** How would you check service quotas and throttling?

**Q31.6 [S]** How would you check recent deployments and configuration drift?

**Q31.7 [S]** How would you check dependency health and regional events?

**Q31.8 [S]** How would you diagnose an `AccessDenied` error?

**Q31.9 [S] (Scenario)** A deployment succeeds but users report errors.

- **Q31.9.1:** How would you investigate?
- **Q31.9.2:** What would you change?

**Q31.10 [S]** What is containment before diagnosis completeness, evidence preservation, cross-service correlation, AWS Support escalation, customer communication, post-incident corrective actions, and systemic prevention?

**Q31.11 [S] (Scenario)** A production incident affects multiple services.

- **Q31.11.1:** How would you lead the response?
- **Q31.11.2:** How would you prevent recurrence?

**Q31.12 [L] (Scenario)** You are troubleshooting a complex AWS issue.

- **Q31.12.1:** How would you organize the investigation?
- **Q31.12.2:** How would you prevent recurrence?

**Q31.13 [L] (Scenario)** You are leading an incident.

- **Q31.13.1:** How would you handle containment, communication, and root cause?
- **Q31.13.2:** How would you improve the response for next time?

**Q31.14 [A] (Scenario)** You are governing troubleshooting across an enterprise.

- **Q31.14.1:** What governance would you put in place?
- **Q31.14.2:** How would you measure effectiveness?

**Q31.15 [A] (Scenario)** You are governing incident response across an enterprise.

- **Q31.15.1:** What standards would you set?
- **Q31.15.2:** How would you handle teams that resist?

---

## 32. Platform Engineering & Multi-Account Architecture

**Q32.1 [S]** What is account vending, and what are network and identity foundations?

**Q32.2 [S]** What are approved infrastructure modules?

**Q32.3 [S]** What are deployment templates?

**Q32.4 [S]** What are observability defaults?

**Q32.5 [S]** What are security guardrails?

**Q32.6 [S]** What is developer self-service, and what are escape hatches?

**Q32.7 [S] (Scenario)** Teams provision separate NAT Gateways, databases, and observability stacks with little governance.

- **Q32.7.1:** What should a platform standardize?
- **Q32.7.2:** What would you change?

**Q32.8 [S] (Scenario)** A central platform team is a bottleneck for all deployments.

- **Q32.8.1:** How would you redesign ownership and self-service?
- **Q32.8.2:** What would you change?

**Q32.9 [S]** What is AWS Organizations, what are organizational units, and what are workload and environment accounts?

**Q32.10 [S]** What are shared services, security and log-archive accounts, Service Control Policies, and delegated administration?

**Q32.11 [S] (Scenario)** A company has no multi-account strategy.

- **Q32.11.1:** How would you design one?
- **Q32.11.2:** How would you sequence adoption?

**Q32.12 [L] (Scenario)** You are building a platform on AWS.

- **Q32.12.1:** What would the platform provide, and what would it require?
- **Q32.12.2:** How would you balance standardization against team autonomy?

**Q32.13 [L] (Scenario)** You are designing multi-account architecture.

- **Q32.13.1:** How would you handle organizational units, accounts, and SCPs?
- **Q32.13.2:** How would you sequence adoption?

**Q32.14 [A] (Scenario)** You are governing platform engineering across an enterprise.

- **Q32.14.1:** What governance would you put in place?
- **Q32.14.2:** How would you measure effectiveness?

**Q32.15 [A] (Scenario)** You are governing multi-account architecture across an organization.

- **Q32.15.1:** What standards would you set?
- **Q32.15.2:** How would you handle acquisitions?

---

## 33. Modernization & Enterprise Architecture

**Q33.1 [S]** What is rehost, replatform, refactor, repurchase, retain, and retire?

**Q33.2 [S]** What is a strangler migration?

**Q33.3 [S]** What is database migration and validation?

**Q33.4 [S]** What is dual-run and rollback?

**Q33.5 [S]** What is managed-service adoption?

**Q33.6 [S] (Scenario)** A legacy application must migrate to AWS without a long outage.

- **Q33.6.1:** How would rehost, replatform, and incremental refactoring be sequenced?
- **Q33.6.2:** What would you do?

**Q33.7 [S]** What are preventive, detective, and responsive controls?

**Q33.8 [S]** What is organization-wide CloudTrail, central security findings, KMS and secret ownership, data perimeter, workload and tenant isolation, supply-chain trust, and incident-response access?

**Q33.9 [S] (Scenario)** A regulated system requires approvals, but releases must remain frequent.

- **Q33.9.1:** How would you automate evidence and use risk-based gates?
- **Q33.9.2:** What would you recommend?

**Q33.10 [S]** What are operational workloads and analytical workloads, data ownership and sharing, streaming and batch ingestion, governance and cataloging, encryption and retention, data residency, and backup isolation?

**Q33.11 [S] (Scenario)** A company needs real-time analytics on operational data.

- **Q33.11.1:** How would you design the data platform?
- **Q33.11.2:** How would you handle governance?

**Q33.12 [S]** What are availability targets by user journey, failure domains, bulkheads and cells, queue buffering, dependency degradation, regional evacuation, and disaster-recovery validation?

**Q33.13 [S] (Scenario)** A Multi-AZ architecture still fails because every component depends on one NAT Gateway or cache node.

- **Q33.13.1:** How would you find hidden single points of failure?
- **Q33.13.2:** What would you fix?

**Q33.14 [S]** What is an AWS Well-Architected review, and how would you lead one?

**Q33.15 [S]** What is Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization, and Sustainability in the Well-Architected Framework?

**Q33.16 [S] (Scenario)** A workload requires high availability but has a limited budget.

- **Q33.16.1:** How would you apply the Well-Architected pillars?
- **Q33.16.2:** What would you recommend?

**Q33.17 [S]** What is data ownership, consistency requirements, polyglot persistence, read scaling and caching, partition strategy, retention and archival, cross-region data protection, and restore validation?

**Q33.18 [S] (Scenario)** A SaaS platform has a few very large tenants and thousands of small tenants.

- **Q33.18.1:** How would accounts, data partitions, queues, and cells limit noisy neighbors?
- **Q33.18.2:** What would you design?

**Q33.19 [S] (Scenario)** A workload requires 99.99% availability, but its database is single-region.

- **Q33.19.1:** Which failure modes and costs must be addressed?
- **Q33.19.2:** What would you recommend?

**Q33.20 [S] (Scenario)** An organization wants active-active multi-region writes for all services.

- **Q33.20.1:** Which workloads actually justify the conflict and operational complexity?
- **Q33.20.2:** What would you recommend?

**Q33.21 [S]** What is infrastructure modules and policies, tagging and ownership, service and region restrictions, security and cost guardrails, architecture decision records, Well-Architected reviews, and exception ownership and expiration?

**Q33.22 [S] (Scenario)** A central team approves every resource deployment.

- **Q33.22.1:** How would you move to guardrails?
- **Q33.22.2:** What would you change?

**Q33.23 [S]** What is availability, security, performance, deployment autonomy, recovery capability, developer productivity, cost efficiency, and operational complexity?

**Q33.24 [S]** How would you measure architecture outcomes?

**Q33.25 [L] (Scenario)** You are planning a modernization for a large enterprise.

- **Q33.25.1:** How would you sequence the phases?
- **Q33.25.2:** How would you keep the system shippable throughout?

**Q33.26 [L] (Scenario)** You are designing a web platform.

- **Q33.26.1:** How would you handle edge, compute, data, and observability?
- **Q33.26.2:** How would you sequence adoption?

**Q33.27 [L] (Scenario)** You are designing multi-region architecture.

- **Q33.27.1:** How would you handle failover, failback, and data replication?
- **Q33.27.2:** How would you test the design?

**Q33.28 [L] (Scenario)** You are designing security architecture.

- **Q33.28.1:** How would you handle preventive, detective, and responsive controls?
- **Q33.28.2:** How would you measure effectiveness?

**Q33.29 [L] (Scenario)** You are designing a data platform.

- **Q33.29.1:** How would you handle operational, analytical, and streaming data?
- **Q33.29.2:** How would you measure effectiveness?

**Q33.30 [L] (Scenario)** You are designing reliability architecture.

- **Q33.30.1:** How would you handle availability targets, failure domains, and disaster recovery?
- **Q33.30.2:** How would you test the design?

**Q33.31 [L] (Scenario)** You are designing governance.

- **Q33.31.1:** What guardrails, policy, and exception ownership would you standardize?
- **Q33.31.2:** How would you move from manual gates to guardrails?

**Q33.32 [L] (Scenario)** You are designing for architecture outcomes.

- **Q33.32.1:** How would you measure availability, security, performance, and cost?
- **Q33.32.2:** How would you handle teams that resist?

**Q33.33 [A] (Scenario)** You are governing modernization across an enterprise.

- **Q33.33.1:** What governance would you put in place?
- **Q33.33.2:** How would you measure effectiveness?

**Q33.34 [A] (Scenario)** You are governing multi-account architecture across an organization.

- **Q33.34.1:** What governance would you put in place?
- **Q33.34.2:** How would you handle teams that resist?

**Q33.35 [A] (Scenario)** You are governing identity across an enterprise.

- **Q33.35.1:** What standards would you set?
- **Q33.35.2:** How would you handle regulated workloads?

**Q33.36 [A] (Scenario)** You are governing network architecture across an enterprise.

- **Q33.36.1:** What would you standardize?
- **Q33.36.2:** How would you handle teams that resist?

**Q33.37 [A] (Scenario)** You are governing web platform architecture across an enterprise.

- **Q33.37.1:** What governance would you put in place?
- **Q33.37.2:** How would you measure effectiveness?

**Q33.38 [A] (Scenario)** You are governing multi-region architecture across an enterprise.

- **Q33.38.1:** What would you standardize?
- **Q33.38.2:** How would you handle regulated workloads?

**Q33.39 [A] (Scenario)** You are governing security architecture across an enterprise.

- **Q33.39.1:** What would you enforce, and what would you recommend?
- **Q33.39.2:** How would you handle teams that resist?

**Q33.40 [A] (Scenario)** You are governing data architecture across an enterprise.

- **Q33.40.1:** What standards would you set?
- **Q33.40.2:** How would you handle regulated workloads?

**Q33.41 [A] (Scenario)** You are governing reliability across an enterprise.

- **Q33.41.1:** What would you standardize?
- **Q33.41.2:** How would you handle teams that resist?

**Q33.42 [A] (Scenario)** You are governing across an enterprise.

- **Q33.42.1:** What governance would you put in place?
- **Q33.42.2:** How would you measure effectiveness?

**Q33.43 [A] (Scenario)** You are governing architecture outcomes across an enterprise.

- **Q33.43.1:** What would you standardize, and what would you leave to teams?
- **Q33.43.2:** How would you handle regulated workloads?

---

## 34. Code Reading & Debugging

For each snippet: state what the code does, identify what is wrong or risky, and propose the fix.

**Q34.1 [S] (Code)** What is wrong with this credential usage?

```csharp
var credentials = new BasicAWSCredentials(accessKey, secretKey);
var client = new AmazonS3Client(credentials);
```

- **Q34.1.1:** What would you use instead in AWS?

**Q34.2 [S] (Code)** What is wrong with this S3 client usage?

```csharp
public async Task UploadAsync(string key, Stream data)
{
    using var client = new AmazonS3Client();
    await client.PutObjectAsync(new PutObjectRequest { BucketName = "mybucket", Key = key, InputStream = data });
}
```

- **Q34.2.1:** What resource issue does this cause?

**Q34.3 [S] (Code)** What is wrong with this configuration?

```json
{
  "AWS": {
    "AccessKey": "AKIA...",
    "SecretKey": "secret"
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
public async Task ProcessMessageAsync(SQSMessage message)
{
    await _db.SaveAsync(message.Body);
    await _sns.PublishAsync(newEvent);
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

- **Q34.9.1:** What RDS risk exists?

**Q34.10 [S] (Code)** What is wrong with this configuration retrieval?

```csharp
public async Task<Config> GetConfigAsync()
{
    return await _parameterStore.GetParameterAsync("config");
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
var connectionString = "Server=mydb...;User Id=admin;Password=secret123;";
```

- **Q34.16.1:** What would you use instead?

**Q34.17 [S] (Code)** What is wrong with this DynamoDB update?

```csharp
var item = await _dynamoDb.GetItemAsync(id, key);
item.Name = "updated";
await _dynamoDb.PutItemAsync(item);
```

- **Q34.17.1:** What concurrency problem is present?

**Q34.18 [S] (Code)** What is wrong with this DynamoDB insert?

```csharp
await _dynamoDb.PutItemAsync(new Item { Id = Guid.NewGuid().ToString() });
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

**Q35.1 [S] (Scenario)** An EC2 API returns 503 during traffic spikes.

*Short alternative (optional):* "Tell me how you've debugged intermittent 503s on EC2."

- **Q35.1.1:** How would you investigate?
- **Q35.1.2:** What would you fix?
- **Q35.1.3:** How would you prevent recurrence?

**Q35.2 [S] (Scenario)** New ECS tasks start but fail the load balancer health check.

- **Q35.2.1:** How would you diagnose?
- **Q35.2.2:** What would you fix?
- **Q35.2.3:** How would you prevent recurrence?

**Q35.3 [S] (Scenario)** A Lambda function times out even though its computation is quick.

- **Q35.3.1:** How would you diagnose?
- **Q35.3.2:** What would you fix?
- **Q35.3.3:** How would you prevent recurrence?

**Q35.4 [S] (Scenario)** Lambda concurrency exhausts RDS connections.

- **Q35.4.1:** How would you investigate?
- **Q35.4.2:** What would you change?
- **Q35.4.3:** How would you prevent recurrence?

**Q35.5 [S] (Scenario)** A Lambda has poor P99 cold starts.

- **Q35.5.1:** How would you investigate?
- **Q35.5.2:** What would you change?
- **Q35.5.3:** How would you measure improvement?

**Q35.6 [S] (Scenario)** An application works locally but gets `AccessDenied` in ECS.

- **Q35.6.1:** How would you diagnose?
- **Q35.6.2:** What would you fix?
- **Q35.6.3:** How would you prevent recurrence?

**Q35.7 [S] (Scenario)** NAT Gateway costs increase sharply after container scaling.

- **Q35.7.1:** How would you investigate?
- **Q35.7.2:** What would you change?
- **Q35.7.3:** How would you prevent recurrence?

**Q35.8 [S] (Scenario)** A DynamoDB table throttles despite unused capacity.

- **Q35.8.1:** How would you diagnose?
- **Q35.8.2:** What would you fix?
- **Q35.8.3:** How would you prevent recurrence?

**Q35.9 [S] (Scenario)** Private S3 objects are publicly accessible by URL guessing.

- **Q35.9.1:** How would you contain?
- **Q35.9.2:** What would you fix?
- **Q35.9.3:** How would you prevent recurrence?

**Q35.10 [S] (Scenario)** An SQS consumer processes the same payment twice.

- **Q35.10.1:** How would you diagnose?
- **Q35.10.2:** What would you fix?
- **Q35.10.3:** How would you prevent recurrence?

**Q35.11 [S] (Scenario)** A dead-letter queue grows for hours without an alert.

- **Q35.11.1:** How would you detect?
- **Q35.11.2:** What would you implement?
- **Q35.11.3:** How would you prevent recurrence?

**Q35.12 [S] (Scenario)** An RDS commit succeeds but the SNS event is never sent.

- **Q35.12.1:** How would you diagnose?
- **Q35.12.2:** What would you implement?
- **Q35.12.3:** How would you prevent recurrence?

**Q35.13 [S] (Scenario)** An AWS access key is committed to a public repository.

- **Q35.13.1:** How would you contain?
- **Q35.13.2:** What would you rotate?
- **Q35.13.3:** How would you prevent recurrence?

**Q35.14 [S] (Scenario)** A KMS-encrypted object produces `AccessDenied` despite correct S3 permissions.

- **Q35.14.1:** How would you diagnose?
- **Q35.14.2:** What would you fix?
- **Q35.14.3:** How would you prevent recurrence?

**Q35.15 [S] (Scenario)** CloudWatch costs grow faster than traffic.

- **Q35.15.1:** How would you investigate?
- **Q35.15.2:** What would you optimize?
- **Q35.15.3:** How would you prevent recurrence?

**Q35.16 [S] (Scenario)** A Multi-AZ application fails because of a single NAT Gateway.

- **Q35.16.1:** How would you diagnose?
- **Q35.16.2:** What would you fix?
- **Q35.16.3:** How would you prevent recurrence?

**Q35.17 [S] (Scenario)** A regional outage affects a critical API.

- **Q35.17.1:** How would you respond?
- **Q35.17.2:** What would you change?
- **Q35.17.3:** How would you prepare for next time?

**Q35.18 [S] (Scenario)** An ASP.NET Core service creates a new AWS SDK client per request.

- **Q35.18.1:** How would you diagnose?
- **Q35.18.2:** What would you fix?
- **Q35.18.3:** How would you prevent recurrence?

**Q35.19 [S] (Scenario)** A container drops requests during ECS deployment.

- **Q35.19.1:** How would you diagnose?
- **Q35.19.2:** What would you fix?
- **Q35.19.3:** How would you prevent recurrence?

**Q35.20 [S] (Scenario)** A startup wants EKS for a small API estate.

- **Q35.20.1:** How would you evaluate?
- **Q35.20.2:** What would you recommend?
- **Q35.20.3:** What would you consider?

**Q35.21 [S] (Scenario)** An organization wants active-active multi-region writes for all services.

- **Q35.21.1:** How would you evaluate?
- **Q35.21.2:** What would you recommend?
- **Q35.21.3:** What would you consider?

**Q35.22 [S] (Scenario)** A legacy application must migrate to AWS without a long outage.

- **Q35.22.1:** How would you plan?
- **Q35.22.2:** What would you do first?
- **Q35.22.3:** How would you measure success?

**Q35.23 [S] (Scenario)** An ASP.NET Core API must choose between ECS/Fargate and Lambda.

- **Q35.23.1:** Which traffic, latency, execution, deployment, and cost characteristics decide?
- **Q35.23.2:** What would you recommend?
- **Q35.23.3:** What would you consider for the long term?

**Q35.24 [S] (Scenario)** A company requires portability across clouds.

- **Q35.24.1:** Which AWS managed-service benefits and exit costs would you make explicit?
- **Q35.24.2:** What would you recommend?
- **Q35.24.3:** How would you sequence the choice?

**Q35.25 [S] (Scenario)** A SaaS platform has a few very large tenants and thousands of small tenants.

- **Q35.25.1:** How would accounts, data partitions, queues, and cells limit noisy neighbors?
- **Q35.25.2:** What would you design?
- **Q35.25.3:** How would you handle onboarding and offboarding tenants?

**Q35.26 [S] (Scenario)** A workload requires 99.99% availability, but its database is single-region.

- **Q35.26.1:** Which failure modes and costs must be addressed?
- **Q35.26.2:** What would you recommend?
- **Q35.26.3:** How would you sequence the change?

**Q35.27 [S] (Scenario)** Teams provision separate NAT Gateways, databases, and observability stacks with little governance.

- **Q35.27.1:** What should a platform standardize?
- **Q35.27.2:** What would you change?
- **Q35.27.3:** How would you sequence adoption?

**Q35.28 [S] (Scenario)** A central platform team is a bottleneck for all deployments.

- **Q35.28.1:** How would you redesign ownership and self-service?
- **Q35.28.2:** What would you change?
- **Q35.28.3:** How would you measure progress?

**Q35.29 [S] (Scenario)** Security wants centralized controls while teams need deployment autonomy.

- **Q35.29.1:** Which organization, account, policy, and platform boundaries provide both?
- **Q35.29.2:** What would you design?
- **Q35.29.3:** How would you measure whether the balance is working?

**Q35.30 [L] (Scenario)** A workload requires 99.99% availability, but its database is single-region.

- **Q35.30.1:** Which failure modes and costs must be addressed?
- **Q35.30.2:** What would you recommend?
- **Q35.30.3:** How would you sequence the change?

**Q35.31 [L] (Scenario)** A company must connect multiple VPCs and on-premises.

- **Q35.31.1:** How would you design the network?
- **Q35.31.2:** What would you change?
- **Q35.31.3:** How would you measure effectiveness?

**Q35.32 [L] (Scenario)** A web application must serve global users with low latency.

- **Q35.32.1:** How would you design the architecture?
- **Q35.32.2:** What would you change?
- **Q35.32.3:** How would you measure effectiveness?

**Q35.33 [L] (Scenario)** A company needs real-time analytics on operational data.

- **Q35.33.1:** How would you design the data platform?
- **Q35.33.2:** How would you handle governance?
- **Q35.33.3:** How would you measure effectiveness?

**Q35.34 [L] (Scenario)** A Multi-AZ architecture still fails because every component depends on one NAT Gateway or cache node.

- **Q35.34.1:** How would you find hidden single points of failure?
- **Q35.34.2:** What would you fix?
- **Q35.34.3:** How would you prevent recurrence?

**Q35.35 [A] (Scenario)** You are governing AWS for web and backend workloads across an enterprise with many teams, legacy systems, and regulatory obligations.

- **Q35.35.1:** What would you standardize, and what would you leave to teams?
- **Q35.35.2:** How would you handle regulated workloads?
- **Q35.35.3:** How would you measure whether the standards are succeeding?
- **Q35.35.4:** How would you evolve the standards over time without breaking teams?

**Q35.36 [A] (Scenario)** You are choosing between AWS-native managed services and self-managed platforms for a new workload.

- **Q35.36.1:** What evidence would you require?
- **Q35.36.2:** What alternatives would you evaluate?
- **Q35.36.3:** How would you sequence adoption if managed services are chosen?
- **Q35.36.4:** How would you measure whether the choice was right?

**Q35.37 [A] (Scenario)** You are designing a multi-account, multi-region AWS architecture for a regulated enterprise.

- **Q35.37.1:** How would you handle organization hierarchy, network, identity, and observability?
- **Q35.37.2:** How would you handle data residency and cross-region replication?
- **Q35.37.3:** How would you handle failover and disaster recovery?
- **Q35.37.4:** How would you measure success?

---

*End of question bank.*