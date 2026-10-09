# AWS for Web and Backend Developers — Complete Interview Questions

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

## 2. AWS Global Infrastructure

- **(J)** What is an AWS Region?
  - What is an Availability Zone?
- **(J)** What is an edge location?
  - How does it differ from a Region?
- **(M)** What is a regional service?
  - What is a global service?
- **(M)** What is a service quota?
  - How would you plan for it?
- **(S)** A workload requires 99.99% availability.
  - Which regional and multi-AZ capabilities must exist?
- **(S)** How do edge locations improve performance?
  - When would you use CloudFront?
- **(L)** How would you choose Regions for a multi-region deployment?
- **(A)** How would you govern regional strategy across an enterprise?

---

## 3. AWS Account & Identity Basics

- **(J)** What is the AWS root user?
  - Why should it not be used daily?
- **(J)** What is an IAM user?
  - What is an IAM group?
- **(J)** What is an IAM role?
  - What is an IAM policy?
- **(M)** What are principals, actions, resources, and conditions?
  - How do they combine in a policy?
- **(M)** What is least privilege?
  - Why is it important?
- **(M)** What are temporary credentials?
  - What is AWS Security Token Service?
- **(S)** What is multi-factor authentication?
  - How would you enforce it?
- **(S)** An application uses long-lived access keys.
  - How would you migrate to IAM roles?
- **(L)** How would you design identity architecture for a workload?
- **(A)** How would you govern identity across an enterprise?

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
- **(S)** What is the AWS Shared Responsibility Model?
  - How does it apply to different service types?
- **(S)** A team expects AWS to handle all security.
  - What misunderstanding exists?
- **(L)** How would you evaluate managed versus self-managed services?
- **(A)** How would you govern cloud adoption across an enterprise?

---

## 5. IAM Fundamentals

- **(J)** What is an IAM policy?
  - What is an identity-based policy?
- **(J)** What is a resource-based policy?
  - How do they differ?
- **(M)** How are IAM policies evaluated?
  - What is explicit deny?
- **(M)** What is a permissions boundary?
  - When would you use one?
- **(S)** What is a Service Control Policy?
  - How does it apply across accounts?
- **(S)** What is cross-account role assumption?
  - How does it work?
- **(S)** What is the risk of `iam:PassRole`?
  - How would you restrict it?
- **(S)** An S3 bucket policy allows public access despite a restrictive identity policy.
  - How does effective authorization get evaluated?
- **(L)** How would you design IAM for a multi-account organization?
- **(A)** How would you govern IAM across an enterprise?

---

## 6. Compute Options Overview

- **(J)** What is Amazon EC2?
  - What is AWS Lambda?
- **(J)** What is Amazon ECS?
  - What is AWS Fargate?
- **(M)** How do you choose between EC2, ECS/Fargate, and Lambda?
  - What factors matter?
- **(M)** What is the operational control versus managed abstraction trade-off?
  - When would you accept more management overhead?
- **(S)** What workload characteristics favor Lambda?
  - What limitations exist?
- **(S)** A small API team is considering EKS.
  - Which simpler compute options should be evaluated first?
- **(S)** A workload has unpredictable traffic spikes.
  - Which compute options scale most efficiently?
- **(L)** How would you design a compute strategy for a product?
- **(A)** How would you govern compute choices across an enterprise?

---

## 7. EC2 Fundamentals

- **(J)** What is an Amazon Machine Image?
  - What is an instance family?
- **(J)** What is user data?
  - How is it used?
- **(M)** What is a security group?
  - How does it differ from a Network ACL?
- **(M)** What is Elastic Block Store?
  - What is an instance role?
- **(S)** What is an Application Load Balancer?
  - How does it route traffic?
- **(S)** What is an Auto Scaling group?
  - How does it decide when to scale?
- **(S)** An ASP.NET Core API on EC2 cannot keep up with traffic spikes.
  - How would you evaluate Auto Scaling, ECS/Fargate, and Lambda alternatives?
- **(S)** A rolling deployment reduces healthy capacity and causes errors.
  - How would minimum healthy percentage, health grace, and rollback change?
- **(L)** How would you design EC2 for a production workload?
- **(A)** How would you standardize EC2 across an enterprise?

---

## 8. Lambda Fundamentals

- **(J)** What is event-driven execution?
  - What is a stateless handler?
- **(J)** What is an execution role?
  - What is memory and timeout?
- **(M)** What is concurrency?
  - How does it work?
- **(M)** What is a cold start?
  - How would you mitigate it?
- **(S)** What is synchronous invocation?
  - What is asynchronous invocation?
- **(S)** What is an event source mapping?
  - How does it work?
- **(S)** A Lambda function times out even though its own computation is fast.
  - How would you investigate downstream calls, DNS, VPC networking, and connection reuse?
- **(S)** Lambda concurrency spikes and exhausts the RDS connection limit.
  - Which concurrency, pooling, RDS Proxy, and architecture controls would you use?
- **(S)** A Lambda deployment has acceptable warm latency but poor P99 cold starts.
  - How would package size, initialization, memory, and provisioned concurrency affect it?
- **(L)** How would you design a Lambda application for production?
- **(A)** How would you govern Lambda across an enterprise?

---

## 9. Container Fundamentals on AWS

- **(J)** What is Elastic Container Registry?
  - What is an ECS cluster?
- **(J)** What is a task definition?
  - What is a task?
  - What is a service?
- **(M)** What is the Fargate launch type?
  - How does it differ from EC2 launch type?
- **(M)** What is a load-balanced service?
  - How does it work?
- **(S)** What is a task role?
  - What is an execution role?
  - How do they differ?
- **(S)** What is task networking?
  - What is service discovery?
- **(S)** New ECS tasks start but repeatedly fail the load balancer health check.
  - Which container, port, path, timeout, and security-group settings would you inspect?
- **(S)** A rolling ECS deployment reduces healthy capacity and causes errors.
  - How would minimum healthy percentage, health grace, and deployment rollback change?
- **(S)** An application works locally with access keys but gets `AccessDenied` in ECS.
  - Which task role and credential-chain issues would you inspect?
- **(L)** How would you design container hosting for a workload?
- **(A)** How would you govern container platforms across an enterprise?

---

## 10. Storage Services

- **(J)** What is Amazon S3?
  - What is Amazon EBS?
- **(J)** What is Amazon EFS?
  - How does it differ from EBS?
- **(M)** How do you choose between S3, EBS, and EFS?
  - What access patterns matter?
- **(M)** What is block storage?
  - What is object storage?
  - What is file storage?
- **(S)** A workload needs shared file access across multiple EC2 instances.
  - Which storage service would you choose?
- **(L)** How would you design storage for a web application?
- **(A)** How would you govern storage across an enterprise?

---

## 11. S3 Fundamentals

- **(J)** What is a bucket?
  - What is an object?
  - What is a key?
- **(J)** What consistency model does S3 provide?
  - How does it affect applications?
- **(M)** What is a storage class?
  - What is lifecycle management?
- **(M)** What is versioning?
  - How does it help recovery?
- **(S)** What is a presigned URL?
  - How does it work?
- **(S)** What is Block Public Access?
  - Why is it important?
- **(S)** What is server-side encryption?
  - How does it work?
- **(S)** Users can download private S3 objects by guessing a public URL.
  - How should Block Public Access, policies, CloudFront, and presigned URLs work?
- **(S)** Large browser uploads overload the web servers.
  - How would direct multipart upload to S3 change the request path?
- **(L)** How would you design S3 for a web application?
- **(A)** How would you govern S3 across an enterprise?

---

## 12. Database Options Overview

- **(J)** What is Amazon RDS?
  - What is Amazon Aurora?
- **(J)** What is Amazon DynamoDB?
  - What is Amazon ElastiCache?
- **(M)** When would you choose a relational database?
  - When would you choose a key-value store?
- **(S)** How do you choose between RDS, Aurora, and DynamoDB?
  - What workload characteristics matter?
- **(S)** A workload needs global distribution with low latency.
  - Which database options would you evaluate?
- **(L)** How would you design a data strategy for a web application?
- **(A)** How would you govern database choices across an enterprise?

---

## 13. RDS & Aurora

- **(J)** What is Multi-AZ deployment?
  - What is a read replica?
- **(M)** What is automated backup?
  - What is point-in-time recovery?
- **(M)** What is a parameter group?
  - What is a maintenance window?
- **(S)** What is connection pooling?
  - What is RDS Proxy?
- **(S)** What is IAM authentication?
  - How does it work?
- **(S)** RDS CPU is low, but requests fail because all connections are in use.
  - How would pooling, transaction lifetime, concurrency, and RDS Proxy help?
- **(S)** An RDS read replica returns stale data immediately after a write.
  - Which consistency requirement should determine endpoint selection?
- **(S)** A Multi-AZ database fails over and application errors continue for minutes.
  - How should DNS, retries, connection pools, and transaction idempotency behave?
- **(S)** A schema migration locks a large production table.
  - How would you use expand-and-contract deployment and online migration techniques?
- **(L)** How would you design RDS for a production workload?
- **(A)** How would you govern RDS across an enterprise?

---

## 14. DynamoDB

- **(J)** What is a partition key?
  - What is a sort key?
- **(J)** What is an item?
  - What is a table?
- **(M)** What is a Query?
  - What is a Scan?
  - How do they differ?
- **(M)** What is a global secondary index?
  - When would you use one?
- **(S)** What is on-demand capacity?
  - What is provisioned capacity?
- **(S)** What is a conditional write?
  - How does it support concurrency?
- **(S)** What is a hot partition?
  - How would you identify and fix it?
- **(S)** A DynamoDB table throttles despite unused total capacity.
  - How would you identify a hot partition and redesign the key?
- **(S)** A DynamoDB Scan works in testing but becomes slow and expensive in production.
  - Which access pattern and index should replace it?
- **(S)** Concurrent workers overwrite each other's DynamoDB updates.
  - How would conditional writes or optimistic concurrency prevent lost updates?
- **(L)** How would you design DynamoDB for a production workload?
- **(A)** How would you govern DynamoDB across an enterprise?

---

## 15. ElastiCache & Caching

- **(J)** What is a cache?
  - Why is caching important?
- **(M)** What is the cache-aside pattern?
  - How does it work?
- **(M)** What is time-to-live?
  - What is invalidation?
- **(S)** What is a cache stampede?
  - How would you prevent it?
- **(S)** What is session storage?
  - What are the trade-offs of using ElastiCache for sessions?
- **(S)** A cache is used for session state but sessions are lost during failover.
  - How would you redesign session management?
- **(L)** How would you design caching for a web application?
- **(A)** How would you govern caching across an enterprise?

---

## 16. Networking Fundamentals

- **(J)** What is a Virtual Private Cloud?
  - What is a subnet?
- **(J)** What is a route table?
  - What is an Internet Gateway?
- **(M)** What is a NAT Gateway?
  - What is a security group?
- **(M)** What is a Network ACL?
  - How does it differ from a security group?
- **(S)** What makes a subnet public?
  - What makes it private?
- **(S)** What is a public IP address?
  - What is a private IP address?
- **(S)** A service in a private subnet cannot download an external dependency.
  - How would route tables, NAT, DNS, and security controls explain it?
- **(S)** An application can reach AWS services only through an expensive NAT Gateway.
  - Which VPC endpoints could remove that path?
- **(S)** Two security groups appear to allow traffic, but connections still time out.
  - How would you trace routes, NACLs, target listeners, and return paths?
- **(L)** How would you design networking for a web application?
- **(A)** How would you govern networking across an enterprise?

---

## 17. VPC Networking (Intermediate & Advanced)

- **(S)** What is CIDR planning?
  - Why is it important?
- **(S)** What is a VPC endpoint?
  - What is a gateway endpoint?
  - What is an interface endpoint?
- **(S)** What is VPC peering?
  - What limitations exist?
- **(S)** What is Transit Gateway?
  - When would you use it?
- **(S)** What is PrivateLink?
  - How does it work?
- **(S)** What is centralized egress?
  - Why is it important?
- **(S)** What is private DNS?
  - How does it work?
- **(S)** What is IPv4 address exhaustion?
  - How would you plan for it?
- **(S)** What are network flow logs?
  - How would you use them?
- **(S)** NAT Gateway costs increase sharply after container scaling.
  - How would you attribute traffic and redesign endpoints, caching, or egress?
- **(L)** How would you design advanced VPC architecture?
- **(A)** How would you govern VPC architecture across an enterprise?

---

## 18. Traffic & Content Delivery

- **(J)** What is Route 53?
  - What is CloudFront?
- **(J)** What is an Application Load Balancer?
  - What is API Gateway?
- **(M)** What is AWS Certificate Manager?
  - How does it work?
- **(M)** What is an alias record?
  - What is a routing policy?
- **(S)** What is a CDN origin?
  - What is a cache behavior?
- **(S)** What is Origin Access Control?
  - Why is it important?
- **(S)** What is cache invalidation?
  - How does it work?
- **(S)** Users receive intermittent DNS failures after a regional migration.
  - How would TTL, health checks, routing policy, and resolver behavior affect diagnosis?
- **(S)** CloudFront serves stale JavaScript after a release.
  - How would immutable asset names, cache policies, and invalidations fix the deployment model?
- **(S)** An API behind CloudFront receives the wrong host or client IP.
  - Which forwarded headers and trust configuration would you inspect?
- **(L)** How would you design traffic routing for a web application?
- **(A)** How would you govern edge services across an enterprise?

---

## 19. API Gateway

- **(J)** What is an HTTP API?
  - What is a REST API?
- **(M)** What is a route?
  - What is an integration?
- **(M)** What is Lambda proxy integration?
  - How does it work?
- **(S)** What is request validation?
  - How would you configure it?
- **(S)** What is authentication and authorization?
  - What is a Lambda authorizer?
- **(S)** What is throttling?
  - What is a quota?
- **(S)** What is a custom domain?
  - How does it work?
- **(S)** What is CORS?
  - How would you configure it?
- **(S)** An API Gateway subscription key is treated as end-user authentication.
  - What security boundary is missing?
- **(L)** How would you design API Gateway for a platform?
- **(A)** How would you govern APIs across an enterprise?

---

## 20. Messaging & Events Overview

- **(J)** What is Amazon SQS?
  - What is Amazon SNS?
- **(J)** What is Amazon EventBridge?
  - What is a queue versus publish-subscribe?
- **(M)** What is asynchronous decoupling?
  - Why is it important?
- **(S)** How do you choose between SQS, SNS, EventBridge, and Kinesis?
  - What delivery, ordering, and replay needs matter?
- **(S)** A workload needs ordered message processing.
  - Which service and features would you use?
- **(L)** How would you design messaging for a distributed application?
- **(A)** How would you govern messaging across an enterprise?

---

## 21. SQS

- **(J)** What is a Standard queue?
  - What is a FIFO queue?
- **(M)** What is at-least-once delivery?
  - What does it imply for consumers?
- **(M)** What is visibility timeout?
  - What happens when it expires?
- **(S)** What is long polling?
  - Why use it?
- **(S)** What is a dead-letter queue?
  - When does a message go there?
- **(S)** What is redrive?
  - How does it work?
- **(S)** What is message retention?
  - How would you configure it?
- **(S)** An SQS consumer processes the same payment message twice.
  - How would idempotency and visibility timeout address different causes?
- **(S)** Messages reappear while a slow consumer is still working.
  - How should visibility extension and processing duration be coordinated?
- **(S)** A dead-letter queue grows for hours without an alert.
  - What telemetry, redrive, and operator workflow should exist?
- **(L)** How would you design SQS for a production workload?
- **(A)** How would you govern SQS across an enterprise?

---

## 22. SNS, EventBridge & Kinesis

- **(J)** What is SNS fan-out?
  - What is an EventBridge rule?
- **(M)** What is an event bus?
  - What is an archive?
- **(M)** What is Kinesis Data Streams?
  - What is a shard?
- **(S)** What is rule-based routing?
  - How does it work?
- **(S)** What is ordered high-throughput streaming?
  - When would you use Kinesis?
- **(S)** An SNS fan-out subscriber is unavailable.
  - How do retry, queue subscription, and delivery durability affect the design?
- **(S)** EventBridge delivers events out of order.
  - When is unordered routing acceptable, and when should SQS FIFO or Kinesis be used?
- **(S)** A Kinesis shard becomes hot because one customer generates most events.
  - How would partition keys and shard capacity change?
- **(L)** How would you design event-driven architecture?
- **(A)** How would you govern events across an enterprise?

---

## 23. Step Functions

- **(J)** What is a state machine?
  - What is a workflow?
- **(M)** What is a task state?
  - What is a retry?
  - What is a catch?
- **(M)** What is a parallel state?
  - What is a choice state?
- **(S)** What is a long-running orchestration?
  - How does it work?
- **(S)** What is a Standard workflow?
  - What is an Express workflow?
- **(S)** A Step Functions workflow retries a non-idempotent Lambda and duplicates a side effect.
  - Where should idempotency be enforced?
- **(S)** How would you avoid orchestration logic in Lambda chains?
- **(L)** How would you design Step Functions for a production workload?
- **(A)** How would you govern Step Functions across an enterprise?

---

## 24. Configuration & Secrets

- **(J)** What is an environment variable?
  - What is Systems Manager Parameter Store?
- **(J)** What is Secrets Manager?
  - What is AWS Key Management Service?
- **(M)** What is a secret?
  - What is a key?
- **(M)** What is secret rotation?
  - How would you automate it?
- **(S)** What is envelope encryption?
  - How does it work?
- **(S)** What is a KMS key policy?
  - How does it interact with IAM policies?
- **(S)** A container needs one secret but receives permission to list every production secret.
  - How would resource-scoped access and rotation improve this?
- **(S)** A developer accidentally commits an AWS access key to a public repository.
  - What immediate containment and investigation steps are required?
- **(L)** How would you design configuration and secret management?
- **(A)** How would you govern secrets across an enterprise?

---

## 25. Monitoring & Observability

- **(J)** What is CloudWatch?
  - What is CloudTrail?
- **(J)** What is a metric?
  - What is a log?
- **(M)** What is an alarm?
  - How does it work?
- **(M)** What is a dashboard?
  - What is a metric filter?
- **(S)** What is distributed tracing?
  - How does it work?
- **(S)** What is OpenTelemetry?
  - How does it integrate with AWS?
- **(S)** What is a correlation identifier?
  - Why is it important?
- **(S)** API latency rises, but average CPU and request duration look normal.
  - How would traces and percentile metrics expose tail latency?
- **(S)** CloudWatch costs grow faster than traffic.
  - How would log volume, retention, dimensions, and trace sampling be optimized?
- **(S)** An alarm fires during every deployment and is routinely ignored.
  - How would you redesign thresholds, deployment correlation, and runbooks?
- **(L)** How would you design observability for a web application?
- **(A)** How would you govern observability across an enterprise?

---

## 26. Deployment Fundamentals

- **(J)** What is an immutable artifact?
  - Why is immutability important?
- **(J)** What is a container image?
  - How is it versioned?
- **(M)** What is a rolling deployment?
  - What is blue-green?
- **(M)** What is infrastructure as code?
  - Why is it important?
- **(S)** What is CloudFormation?
  - What is AWS CDK?
  - What is Terraform?
- **(S)** What is a change set?
  - How does it work?
- **(S)** What is drift detection?
  - Why is it important?
- **(S)** What is a canary release?
  - How would you implement it?
- **(S)** How do application and database deployments remain backward compatible?
- **(L)** How would you design a deployment strategy?
- **(A)** How would you govern deployments across an enterprise?

---

## 27. .NET on AWS

- **(J)** What is the AWS SDK for .NET?
  - What is the default credential provider chain?
- **(M)** How do you run ASP.NET Core on ECS/Fargate?
  - How do you run it on Lambda?
- **(M)** How should configuration be retrieved from Parameter Store or Secrets Manager?
- **(S)** How should AWS SDK clients be reused?
  - Why does it matter?
- **(S)** How should EF Core connection pooling interact with RDS Proxy?
- **(S)** How should a .NET SQS consumer handle duplicate delivery?
- **(S)** An ASP.NET Core service creates a new AWS SDK client per request.
  - What connection and resource issues can client reuse prevent?
- **(S)** EF Core transient retries repeat an operation that also publishes an SNS message.
  - How would transaction and idempotency boundaries change?
- **(S)** A .NET Lambda keeps configuration and database clients in static fields.
  - Which state is safe to reuse across invocations?
- **(S)** A container ignores the ECS shutdown signal and drops requests during deployments.
  - How should ASP.NET Core graceful shutdown and target draining work?
- **(S)** Local development, CI, and production each use different credential mechanisms.
  - How should the default credential chain preserve one code path?
- **(S)** A background .NET worker polls SQS but loses messages after exceptions.
  - How should deletion, visibility, cancellation, and partial failures work?
- **(S)** A service logs full AWS request objects containing secrets or personal data.
  - How would structured logging and redaction change?
- **(S)** An ASP.NET Core API must choose between ECS/Fargate and Lambda.
  - Which traffic, latency, execution, deployment, and cost characteristics decide?
- **(L)** How would you design a .NET application for AWS?
- **(A)** How would you standardize .NET on AWS across an enterprise?

---

## 28. Advanced IAM & Policy Evaluation

- **(S)** What is an identity-based policy?
  - What is a resource-based policy?
- **(S)** What is a permissions boundary?
  - How does it limit permissions?
- **(S)** What is a session policy?
  - When would you use one?
- **(S)** What is a Service Control Policy?
  - How does it apply across accounts?
- **(S)** What is explicit deny precedence?
  - Why does it matter?
- **(S)** What is cross-account role assumption?
  - How would you secure it?
- **(S)** What is `iam:PassRole` risk?
  - How would you restrict it?
- **(S)** What is attribute-based access control?
  - How does it work?
- **(S)** An application role can call `iam:PassRole` for powerful roles.
  - What escalation path exists, and how would you restrict it?
- **(S)** A cross-account deployment role is assumed by an unintended principal.
  - Which trust-policy conditions should be reviewed?
- **(L)** How would you design advanced IAM for an organization?
- **(A)** How would you govern IAM across an enterprise?

---

## 29. Advanced Network Architecture

- **(S)** What is VPC peering?
  - What limitations exist?
- **(S)** What is Transit Gateway?
  - When would you use it?
- **(S)** What is PrivateLink?
  - How does it work?
- **(S)** What is an interface endpoint?
  - What is a gateway endpoint?
- **(S)** What is centralized egress?
  - Why is it important?
- **(S)** What is private DNS?
  - How does it work?
- **(S)** What is cross-account connectivity?
  - How would you design it?
- **(S)** What is IPv4 address exhaustion?
  - How would you plan for it?
- **(S)** What are network flow logs?
  - How would you use them?
- **(S)** A regional outage affects a critical API.
  - How would RTO, RPO, data replication, traffic failover, and recovery testing determine the response?
- **(L)** How would you design advanced network architecture?
- **(A)** How would you govern network architecture across an enterprise?

---

## 30. Serverless Internals & Scaling

- **(S)** What are regional concurrency quotas?
  - How do they affect scaling?
- **(S)** What is burst scaling?
  - How does it work?
- **(S)** What is downstream overload?
  - How would you prevent it?
- **(S)** What is event-source backpressure?
  - How does it work?
- **(S)** What is batch size?
  - What is parallelization?
- **(S)** What are cold-start contributors?
  - How would you reduce them?
- **(S)** What is provisioned concurrency?
  - What are the trade-offs?
- **(S)** What is idempotency?
  - How does it relate to duplicate delivery?
- **(S)** Lambda concurrency spikes and exhausts the RDS connection limit.
  - Which concurrency, pooling, RDS Proxy, and architecture controls would you use?
- **(L)** How would you design serverless applications for scale?
- **(A)** How would you govern serverless across an enterprise?

---

## 31. Container Production Operations

- **(S)** What is image size?
  - How does it affect startup time?
- **(S)** What are CPU and memory reservations?
  - How do they work?
- **(S)** What is a capacity-provider strategy?
  - How would you choose one?
- **(S)** What is a deployment circuit breaker?
  - How does it work?
- **(S)** What is task-draining behavior?
  - Why is it important?
- **(S)** What is Spot capacity interruption?
  - How would you handle it?
- **(S)** What is runtime security?
  - How would you implement it?
- **(S)** What is sidecar cost and complexity?
  - When would you use a sidecar?
- **(S)** A container ignores the ECS shutdown signal and drops requests during deployments.
  - How should ASP.NET Core graceful shutdown and target draining work?
- **(L)** How would you design container operations for production?
- **(A)** How would you govern container operations across an enterprise?

---

## 32. Database Performance

- **(S)** What is RDS connection exhaustion?
  - How would you prevent it?
- **(S)** What are query plans and indexes?
  - How would you analyze them?
- **(S)** What is read-replica lag?
  - How would you monitor it?
- **(S)** What is failover behavior?
  - How does it work?
- **(S)** What are Aurora endpoints?
  - How do they work?
- **(S)** What is RDS Proxy transaction pinning?
  - How does it affect performance?
- **(S)** What is backup and restore testing?
  - Why is it important?
- **(S)** What is online schema evolution?
  - How would you implement it?
- **(S)** RDS CPU is low, but requests fail because all connections are in use.
  - How would pooling, transaction lifetime, concurrency, and RDS Proxy help?
- **(L)** How would you design database performance for a workload?
- **(A)** How would you govern database performance across an enterprise?

---

## 33. DynamoDB Advanced Design

- **(S)** What are composite key patterns?
  - How do they work?
- **(S)** What is single-table design?
  - When is it justified?
- **(S)** What are sparse indexes?
  - When would you use them?
- **(S)** What is write sharding?
  - How does it work?
- **(S)** What is optimistic concurrency?
  - How do conditional writes support it?
- **(S)** What are atomic counters?
  - How do they work?
- **(S)** What is stream processing?
  - How does it work?
- **(S)** What are Global Tables?
  - How do they work?
- **(S)** What are adaptive capacity limits?
  - How do they affect design?
- **(S)** What are item-size and transaction limits?
  - How do they affect design?
- **(S)** A DynamoDB table throttles despite unused total capacity.
  - How would you identify a hot partition and redesign the key?
- **(L)** How would you design DynamoDB for advanced use cases?
- **(A)** How would you govern DynamoDB across an enterprise?

---

## 34. Event-Driven Reliability

- **(S)** What is the Transactional Outbox pattern?
  - How does it work?
- **(S)** What is at-least-once processing?
  - What does it imply?
- **(S)** What is an idempotency key?
  - How would you use it?
- **(S)** What is ordering scope?
  - How does it affect design?
- **(S)** What is poison-message quarantine?
  - How would you implement it?
- **(S)** What is retry and dead-letter strategy?
  - How would you design it?
- **(S)** What is event schema evolution?
  - How would you handle it?
- **(S)** What is replay and repair?
  - How would you implement it?
- **(S)** What is eventual-consistency observability?
  - How would you monitor it?
- **(S)** An order is stored in RDS, but the event publishing it is lost.
  - How would a Transactional Outbox close the dual-write gap?
- **(L)** How would you design reliable event-driven integration?
- **(A)** How would you govern event-driven reliability across an enterprise?

---

## 35. Resilience Patterns

- **(S)** What is a timeout budget?
  - How would you set one?
- **(S)** What is retry with exponential backoff and jitter?
  - Why is jitter important?
- **(S)** What is a circuit breaker?
  - How does it work?
- **(S)** What is bulkhead isolation?
  - When would you use it?
- **(S)** What is rate limiting?
  - What is load shedding?
- **(S)** What is queue-based load leveling?
  - How does it work?
- **(S)** What is graceful degradation?
  - How would you design it?
- **(S)** What is Multi-AZ design?
  - How does it improve resilience?
- **(S)** A Multi-AZ architecture still fails because every component depends on one NAT Gateway or cache node.
  - How would you find hidden single points of failure?
- **(L)** How would you design resilient distributed systems?
- **(A)** How would you govern resilience across an enterprise?

---

## 36. Multi-Region Patterns

- **(S)** What is backup and restore?
  - What is pilot light?
- **(S)** What is warm standby?
  - What is active-passive?
- **(S)** What is active-active?
  - What are the trade-offs?
- **(S)** What is Route 53 failover?
  - What is Global Accelerator?
- **(S)** What is data replication?
  - What is conflict handling?
- **(S)** What are RTO and RPO?
  - How do they drive design?
- **(S)** A regional outage affects a critical API.
  - How would RTO, RPO, data replication, traffic failover, and recovery testing determine the response?
- **(S)** An organization wants active-active multi-region writes for all services.
  - Which workloads actually justify the conflict and operational complexity?
- **(L)** How would you design a multi-region architecture?
- **(A)** How would you govern multi-region strategy across an enterprise?

---

## 37. Security Architecture

- **(S)** What is workload identity?
  - How does it work?
- **(S)** What is KMS envelope encryption?
  - How does it work?
- **(S)** What are key policies and grants?
  - How do they interact?
- **(S)** What is secret rotation?
  - How would you implement it?
- **(S)** What are WAF managed and custom rules?
  - How would you use them?
- **(S)** What is Shield?
  - What does it protect?
- **(S)** What is GuardDuty?
  - What does it detect?
- **(S)** What is Security Hub?
  - How does it aggregate findings?
- **(S)** What are VPC egress restrictions?
  - Why are they important?
- **(S)** What is private service access?
  - How does it work?
- **(S)** A compromised workload makes calls to unexpected external hosts.
  - Which egress controls and network evidence would help contain it?
- **(L)** How would you design security architecture for a web application?
- **(A)** How would you govern security across an enterprise?

---

## 38. Supply-Chain Security

- **(S)** What is ECR image scanning?
  - How does it work?
- **(S)** What is dependency scanning?
  - Why is it important?
- **(S)** What are signed images and artifacts?
  - How would you implement signing?
- **(S)** What is build-role least privilege?
  - How would you enforce it?
- **(S)** What are protected deployment roles?
  - How do they work?
- **(S)** What is immutable artifact promotion?
  - Why is it important?
- **(S)** What is a software bill of materials?
  - How would you generate one?
- **(S)** A popular third-party pipeline action is compromised.
  - How would version pinning, provenance, and runner isolation reduce exposure?
- **(L)** How would you design supply-chain security?
- **(A)** How would you govern supply-chain security across an enterprise?

---

## 39. Observability at Scale

- **(S)** What is a service-level indicator?
  - What is a service-level objective?
- **(S)** What are high-cardinality controls?
  - Why are they important?
- **(S)** What is trace sampling?
  - How does it work?
- **(S)** What are embedded metrics?
  - How do they work?
- **(S)** What is log retention and archival?
  - How would you design it?
- **(S)** What is cross-account observability?
  - How would you implement it?
- **(S)** What is deployment correlation?
  - How would you achieve it?
- **(S)** How would you prevent alarm fatigue?
- **(S)** API latency rises, but average CPU and request duration look normal.
  - How would traces and percentile metrics expose tail latency?
- **(L)** How would you design observability at scale?
- **(A)** How would you govern observability across an enterprise?

---

## 40. Performance Optimization

- **(S)** What is an end-to-end latency budget?
  - How would you set one?
- **(S)** What is edge caching?
  - How does it improve performance?
- **(S)** What is compression?
  - When would you use it?
- **(S)** What is connection reuse?
  - Why is it important?
- **(S)** What is asynchronous offloading?
  - When would you use it?
- **(S)** What is data locality?
  - How does it affect performance?
- **(S)** What is load testing?
  - What is quota testing?
- **(S)** What is tail-latency analysis?
  - How would you perform it?
- **(S)** An API has high tail latency.
  - How would you investigate?
- **(L)** How would you design for performance?
- **(A)** How would you govern performance across an enterprise?

---

## 41. Cost Optimization

- **(S)** What are cost allocation tags?
  - How would you use them?
- **(S)** What is Cost Explorer?
  - What are budgets?
- **(S)** What are Compute Savings Plans?
  - What are Reserved Instances?
  - What is Spot capacity?
- **(S)** What is S3 lifecycle optimization?
  - How does it reduce cost?
- **(S)** What is DynamoDB capacity mode?
  - How does it affect cost?
- **(S)** What is NAT Gateway data-processing cost?
  - How would you reduce it?
- **(S)** What is cross-AZ data transfer cost?
  - How would you reduce it?
- **(S)** What is log ingestion and retention cost?
  - How would you control it?
- **(S)** Monthly cost doubles after a new feature launch.
  - How would tags, Cost Explorer, service metrics, and unit economics isolate the cause?
- **(S)** Reserved capacity reduces cost but usage is changing rapidly.
  - How would you balance commitment coverage against flexibility?
- **(L)** How would you design cost optimization for a workload?
- **(A)** How would you govern cost across an enterprise?

---

## 42. Advanced Deployment

- **(S)** What is progressive delivery?
  - How does it work?
- **(S)** What is weighted routing?
  - How would you implement it?
- **(S)** What are feature flags?
  - How do they separate deployment from release?
- **(S)** What are backward-compatible API changes?
  - What are backward-compatible schema changes?
- **(S)** What is automated health evaluation?
  - How would you implement it?
- **(S)** What are infrastructure rollback limits?
  - How would you handle them?
- **(S)** What is disaster-recovery deployment parity?
  - Why is it important?
- **(S)** A blue-green release passes health checks but fails real business operations.
  - Which readiness and synthetic checks should control promotion?
- **(L)** How would you design advanced deployment for a workload?
- **(A)** How would you govern deployment across an enterprise?

---

## 43. Troubleshooting Method

- **(S)** How would you trace a request from DNS to application?
- **(S)** What is CloudTrail used for?
- **(S)** How would you use CloudWatch to diagnose an issue?
- **(S)** What are VPC Flow Logs?
  - How would you use them?
- **(S)** How would you check service quotas and throttling?
- **(S)** How would you check recent deployments and configuration drift?
- **(S)** How would you check dependency health and regional events?
- **(S)** How would you diagnose an `AccessDenied` error?
- **(S)** A deployment succeeds but users report errors.
  - How would you investigate?
- **(L)** How would you troubleshoot a complex AWS issue?
- **(A)** How would you govern troubleshooting across an enterprise?

---

## 44. Workload Service Selection

- **(S)** What is managed service value?
  - What is portability?
- **(S)** How do you choose between Lambda, containers, and EC2?
  - What factors matter?
- **(S)** How do you choose between relational, key-value, cache, and object storage?
  - What access patterns matter?
- **(S)** How do you choose between queue, event bus, and stream?
  - What delivery and replay needs matter?
- **(S)** What is operational skill and ownership?
  - How does it affect service selection?
- **(S)** What is exit and migration cost?
  - How would you evaluate it?
- **(S)** A startup wants EKS for a small API estate with no Kubernetes experience.
  - Which simpler compute options should be evaluated first?
- **(L)** How would you select services for a new workload?
- **(A)** How would you govern service selection across an enterprise?

---

## 45. Well-Architected Decision Making

- **(S)** What is Operational Excellence?
- **(S)** What is Security?
- **(S)** What is Reliability?
- **(S)** What is Performance Efficiency?
- **(S)** What is Cost Optimization?
- **(S)** What is Sustainability?
- **(S)** How do you make trade-offs between pillars?
  - Give an example.
- **(S)** A workload requires high availability but has a limited budget.
  - How would you apply the Well-Architected pillars?
- **(L)** How would you lead a Well-Architected review?
- **(A)** How would you govern Well-Architected across an enterprise?

---

## 46. Reliability Engineering

- **(S)** What is failure-mode analysis?
- **(S)** What is dependency criticality?
- **(S)** What is cell and blast-radius design?
- **(S)** What is static stability?
- **(S)** What is graceful degradation?
- **(S)** What is recovery testing?
- **(S)** What is quota and capacity planning?
- **(S)** What are runbooks and game days?
- **(S)** A Multi-AZ architecture still fails because every component depends on one NAT Gateway or cache node.
  - How would you find hidden single points of failure?
- **(L)** How would you design reliability engineering?
- **(A)** How would you govern reliability across an enterprise?

---

## 47. Data Architecture

- **(S)** What is data ownership?
- **(S)** What are consistency requirements?
- **(S)** What is polyglot persistence?
  - When is it justified?
- **(S)** What is read scaling and caching?
- **(S)** What is partition strategy?
- **(S)** What is retention and archival?
- **(S)** What is cross-region data protection?
- **(S)** What is restore validation?
- **(S)** A SaaS platform has a few very large tenants and thousands of small tenants.
  - How would accounts, data partitions, queues, and cells limit noisy neighbors?
- **(L)** How would you design a data architecture?
- **(A)** How would you govern data architecture across an enterprise?

---

## 48. Security Engineering

- **(S)** What is identity-first access?
- **(S)** What is multi-account isolation?
- **(S)** What are least-privilege roles?
- **(S)** What is central detection with local ownership?
- **(S)** What is data classification?
- **(S)** What is key and secret lifecycle?
- **(S)** What is threat modeling?
- **(S)** What is incident containment?
- **(S)** Security wants centralized controls while teams need deployment autonomy.
  - Which organization, account, policy, and platform boundaries provide both?
- **(L)** How would you engineer security?
- **(A)** How would you govern security across an enterprise?

---

## 49. Platform Engineering

- **(S)** What is account vending?
- **(S)** What are network and identity foundations?
- **(S)** What are approved infrastructure modules?
- **(S)** What are deployment templates?
- **(S)** What are observability defaults?
- **(S)** What are security guardrails?
- **(S)** What is developer self-service?
- **(S)** What are escape hatches?
- **(S)** Teams provision separate NAT Gateways, databases, and observability stacks with little governance.
  - What should a platform standardize?
- **(S)** A central platform team is a bottleneck for all deployments.
  - How would you redesign ownership and self-service?
- **(L)** How would you build a platform on AWS?
- **(A)** How would you govern platform engineering across an enterprise?

---

## 50. Production Readiness

- **(S)** What are service-level objectives?
- **(S)** What is capacity and quota review?
- **(S)** What is dependency failure behavior?
- **(S)** What is backup and restore evidence?
- **(S)** What is a security review?
- **(S)** What is a cost forecast?
- **(S)** What is operational ownership?
- **(S)** What is a rollback and recovery plan?
- **(S)** A workload is about to go to production.
  - What readiness checks would you require?
- **(L)** How would you design production readiness?
- **(A)** How would you govern production readiness across an enterprise?

---

## 51. Incident Leadership

- **(S)** What is containment before diagnosis completeness?
- **(S)** What is evidence preservation?
- **(S)** What is cross-service correlation?
- **(S)** What is AWS Support escalation?
- **(S)** What is customer communication?
- **(S)** What are post-incident corrective actions?
- **(S)** What is systemic prevention?
- **(S)** A production incident affects multiple services.
  - How would you lead the response?
- **(L)** How would you lead an incident?
- **(A)** How would you govern incident response across an enterprise?

---

## 52. FinOps Collaboration

- **(S)** What is unit economics?
- **(S)** What is cost attribution?
- **(S)** What are architecture cost drivers?
- **(S)** What is commitment utilization?
- **(S)** What is waste elimination?
- **(S)** What are performance-cost trade-offs?
- **(S)** What is cost anomaly response?
- **(S)** Monthly cost doubles after a new feature launch.
  - How would tags, Cost Explorer, service metrics, and unit economics isolate the cause?
- **(L)** How would you collaborate with FinOps?
- **(A)** How would you govern cost across an enterprise?

---

## 53. Modernization

- **(S)** What is rehost?
  - What is replatform?
  - What is refactor?
  - What is repurchase?
  - What is retain?
  - What is retire?
- **(S)** What is a strangler migration?
- **(S)** What is database migration and validation?
- **(S)** What is dual-run and rollback?
- **(S)** What is managed-service adoption?
- **(S)** A legacy application must migrate to AWS without a long outage.
  - How would rehost, replatform, and incremental refactoring be sequenced?
- **(L)** How would you plan a modernization?
- **(A)** How would you govern modernization across an enterprise?

---

## 54. Multi-Account Architecture

- **(S)** What is AWS Organizations?
- **(S)** What are organizational units?
- **(S)** What are workload and environment accounts?
- **(S)** What are shared services?
- **(S)** What are security and log-archive accounts?
- **(S)** What are Service Control Policies?
- **(S)** What is delegated administration?
- **(S)** A company has no multi-account strategy.
  - How would you design one?
- **(L)** How would you design multi-account architecture?
- **(A)** How would you govern multi-account architecture across an organization?

---

## 55. Identity Architecture

- **(S)** What is workforce federation?
- **(S)** What is IAM Identity Center?
- **(S)** What are workload roles?
- **(S)** What is cross-account access?
- **(S)** What is break-glass access?
- **(S)** What are permission boundaries?
- **(S)** What is central policy with account isolation?
- **(S)** Security wants centralized controls while teams need deployment autonomy.
  - Which organization, account, policy, and platform boundaries provide both?
- **(L)** How would you design identity architecture?
- **(A)** How would you govern identity across an enterprise?

---

## 56. Network Architecture

- **(S)** What is VPC-per-workload boundaries?
- **(S)** What is hub-and-spoke connectivity?
- **(S)** What is Transit Gateway?
- **(S)** What is PrivateLink for service exposure?
- **(S)** What is centralized or distributed egress?
- **(S)** What is DNS architecture?
- **(S)** What is hybrid connectivity?
- **(S)** What is network segmentation?
- **(S)** A company must connect multiple VPCs and on-premises.
  - How would you design the network?
- **(L)** How would you design network architecture?
- **(A)** How would you govern network architecture across an enterprise?

---

## 57. Web Platform Architecture

- **(S)** What is edge protection and caching?
- **(S)** What is an API and load-balancing tier?
- **(S)** What are container and serverless compute?
- **(S)** What are domain-aligned data stores?
- **(S)** What is asynchronous integration?
- **(S)** What is shared observability?
- **(S)** What is self-service delivery?
- **(S)** A web application must serve global users with low latency.
  - How would you design the architecture?
- **(L)** How would you design a web platform?
- **(A)** How would you govern web platform architecture across an enterprise?

---

## 58. Multi-Region Architecture (Architect)

- **(S)** What are business RTO and RPO?
- **(S)** What are regional service capabilities?
- **(S)** What is traffic routing?
- **(S)** What is stateless compute replication?
- **(S)** What is data replication?
- **(S)** What is a conflict strategy?
- **(S)** What is failover orchestration?
- **(S)** What is failback?
- **(S)** A workload requires 99.99% availability, but its database is single-region.
  - Which failure modes and costs must be addressed?
- **(S)** An organization wants active-active multi-region writes for all services.
  - Which workloads actually justify the conflict and operational complexity?
- **(L)** How would you design multi-region architecture?
- **(A)** How would you govern multi-region architecture across an enterprise?

---

## 59. Security Architecture (Architect)

- **(S)** What are preventive controls?
  - What are detective controls?
  - What are responsive controls?
- **(S)** What is organization-wide CloudTrail?
- **(S)** What are central security findings?
- **(S)** What is KMS and secret ownership?
- **(S)** What is a data perimeter?
- **(S)** What is workload and tenant isolation?
- **(S)** What is supply-chain trust?
- **(S)** What is incident-response access?
- **(S)** A regulated system requires approvals, but releases must remain frequent.
  - How would you automate evidence and use risk-based gates?
- **(L)** How would you design security architecture?
- **(A)** How would you govern security architecture across an enterprise?

---

## 60. Data Platform Architecture

- **(S)** What are operational workloads?
  - What are analytical workloads?
- **(S)** What is data ownership and sharing?
- **(S)** What is streaming and batch ingestion?
- **(S)** What is governance and cataloging?
- **(S)** What is encryption and retention?
- **(S)** What is data residency?
- **(S)** What is backup isolation?
- **(S)** A company needs real-time analytics on operational data.
  - How would you design the data platform?
- **(L)** How would you design a data platform?
- **(A)** How would you govern data architecture across an enterprise?

---

## 61. Reliability Architecture (Architect)

- **(S)** What are availability targets by user journey?
- **(S)** What are failure domains?
- **(S)** What are bulkheads and cells?
- **(S)** What is queue buffering?
- **(S)** What is dependency degradation?
- **(S)** What is regional evacuation?
- **(S)** What is disaster-recovery validation?
- **(S)** A Multi-AZ architecture still fails because every component depends on one NAT Gateway or cache node.
  - How would you find hidden single points of failure?
- **(L)** How would you design reliability architecture?
- **(A)** How would you govern reliability across an enterprise?

---

## 62. Governance

- **(S)** What are infrastructure modules and policies?
- **(S)** What is tagging and ownership?
- **(S)** What are service and region restrictions?
- **(S)** What are security and cost guardrails?
- **(S)** What are architecture decision records?
- **(S)** What are Well-Architected reviews?
- **(S)** What is exception ownership and expiration?
- **(S)** A central team approves every resource deployment.
  - How would you move to guardrails?
- **(L)** How would you design governance?
- **(A)** How would you govern across an enterprise?

---

## 63. Architecture Outcomes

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

## 64. Scenario-Based Questions — Compute & Deployment Failures

**S1. EC2 Cannot Keep Up with Traffic Spikes**
An ASP.NET Core API on EC2 cannot keep up with traffic spikes.
- How would you evaluate Auto Scaling, ECS/Fargate, and Lambda alternatives?
- What would you change?

**S2. ECS Tasks Fail Health Check**
New ECS tasks start but repeatedly fail the load balancer health check.
- Which container, port, path, timeout, and security-group settings would you inspect?
- What would you fix?

**S3. Rolling ECS Deployment Causes Errors**
A rolling ECS deployment reduces healthy capacity and causes errors.
- How would minimum healthy percentage, health grace, and deployment rollback change?
- What would you change?

**S4. Lambda Timeout Despite Fast Computation**
A Lambda function times out even though its own computation is fast.
- How would you investigate downstream calls, DNS, VPC networking, and connection reuse?
- What would you fix?

**S5. Lambda Concurrency Exhausts RDS Connections**
Lambda concurrency spikes and exhausts the RDS connection limit.
- Which concurrency, pooling, RDS Proxy, and architecture controls would you use?
- What would you change?

**S6. Poor P99 Cold Starts**
A Lambda deployment has acceptable warm latency but poor P99 cold starts.
- How would package size, initialization, memory, and provisioned concurrency affect it?
- What would you change?

**S7. AccessDenied in ECS**
An application works locally with access keys but gets `AccessDenied` in ECS.
- Which task role and credential-chain issues would you inspect?
- What would you fix?

**S8. Blue-Green Fails Business Operations**
A blue-green release passes health checks but fails real business operations.
- Which readiness and synthetic checks should control promotion?
- What would you change?

---

## 65. Scenario-Based Questions — Networking & Request-Path Troubleshooting

**S9. Private Subnet Cannot Download External Dependency**
A service in a private subnet cannot download an external dependency.
- How would route tables, NAT, DNS, and security controls explain it?
- What would you change?

**S10. Expensive NAT Gateway for AWS Services**
An application can reach AWS services only through an expensive NAT Gateway.
- Which VPC endpoints could remove that path?
- What would you change?

**S11. ALB Returns 502**
An ALB returns 502 while targets appear healthy.
- Which application response, connection, timeout, protocol, and log evidence would you check?
- What would you fix?

**S12. Intermittent DNS Failures After Migration**
Users receive intermittent DNS failures after a regional migration.
- How would TTL, health checks, routing policy, and resolver behavior affect diagnosis?
- What would you change?

**S13. CloudFront Serves Stale JavaScript**
CloudFront serves stale JavaScript after a release.
- How would immutable asset names, cache policies, and invalidations fix the deployment model?
- What would you change?

**S14. CloudFront Wrong Host or Client IP**
An API behind CloudFront receives the wrong host or client IP.
- Which forwarded headers and trust configuration would you inspect?
- What would you fix?

**S15. Security Groups Allow But Connections Time Out**
Two security groups appear to allow traffic, but connections still time out.
- How would you trace routes, NACLs, target listeners, and return paths?
- What would you fix?

**S16. NAT Gateway Costs Increase After Scaling**
NAT Gateway costs increase sharply after container scaling.
- How would you attribute traffic and redesign endpoints, caching, or egress?
- What would you change?

---

## 66. Scenario-Based Questions — Data & Storage Problems

**S17. RDS Connection Exhaustion**
RDS CPU is low, but requests fail because all connections are in use.
- How would pooling, transaction lifetime, concurrency, and RDS Proxy help?
- What would you change?

**S18. RDS Read Replica Stale Read**
An RDS read replica returns stale data immediately after a write.
- Which consistency requirement should determine endpoint selection?
- What would you fix?

**S19. Multi-AZ Failover Errors**
A Multi-AZ database fails over and application errors continue for minutes.
- How should DNS, retries, connection pools, and transaction idempotency behave?
- What would you change?

**S20. Schema Migration Locks Table**
A schema migration locks a large production table.
- How would you use expand-and-contract deployment and online migration techniques?
- What would you change?

**S21. DynamoDB Throttles Despite Unused Capacity**
A DynamoDB table throttles despite unused total capacity.
- How would you identify a hot partition and redesign the key?
- What would you fix?

**S22. DynamoDB Scan Becomes Slow and Expensive**
A DynamoDB Scan works in testing but becomes slow and expensive in production.
- Which access pattern and index should replace it?
- What would you change?

**S23. Concurrent DynamoDB Updates Overwrite**
Concurrent workers overwrite each other's DynamoDB updates.
- How would conditional writes or optimistic concurrency prevent lost updates?
- What would you implement?

**S24. Private S3 Objects Publicly Accessible**
Users can download private S3 objects by guessing a public URL.
- How should Block Public Access, policies, CloudFront, and presigned URLs work?
- What would you change?

**S25. Browser Uploads Overload Web Servers**
Large browser uploads overload the web servers.
- How would direct multipart upload to S3 change the request path?
- What would you implement?

---

## 67. Scenario-Based Questions — Messaging & Distributed Failures

**S26. Duplicate Payment Processing**
An SQS consumer processes the same payment message twice.
- How would idempotency and visibility timeout address different causes?
- What would you fix?

**S27. Messages Reappear During Slow Processing**
Messages reappear while a slow consumer is still working.
- How should visibility extension and processing duration be coordinated?
- What would you change?

**S28. Dead-Letter Queue Grows Unnoticed**
A dead-letter queue grows for hours without an alert.
- What telemetry, redrive, and operator workflow should exist?
- What would you implement?

**S29. SNS Fan-Out Subscriber Unavailable**
An SNS fan-out subscriber is unavailable.
- How do retry, queue subscription, and delivery durability affect the design?
- What would you change?

**S30. EventBridge Out-of-Order Events**
EventBridge delivers events out of order.
- When is unordered routing acceptable, and when should SQS FIFO or Kinesis be used?
- What would you recommend?

**S31. Kinesis Hot Shard**
A Kinesis shard becomes hot because one customer generates most events.
- How would partition keys and shard capacity change?
- What would you fix?

**S32. RDS Commit but Event Lost**
An order is stored in RDS, but the event publishing it is lost.
- How would a Transactional Outbox close the dual-write gap?
- What would you implement?

**S33. Step Functions Non-Idempotent Retry**
A Step Functions workflow retries a non-idempotent Lambda and duplicates a side effect.
- Where should idempotency be enforced?
- What would you change?

---

## 68. Scenario-Based Questions — Security & Access Failures

**S34. Access Key Committed to Public Repo**
A developer accidentally commits an AWS access key to a public repository.
- What immediate containment and investigation steps are required?
- What would you do?

**S35. S3 Bucket Policy Allows Public Access**
An S3 bucket policy allows public access despite an identity policy that appears restrictive.
- How does effective authorization get evaluated?
- What would you fix?

**S36. IAM PassRole Escalation Path**
An application role can call `iam:PassRole` for powerful roles.
- What escalation path exists, and how would you restrict it?
- What would you change?

**S37. KMS AccessDenied Despite S3 Permissions**
A KMS-encrypted object produces `AccessDenied` even though S3 permissions are correct.
- Which key policy and role permissions must align?
- What would you fix?

**S38. Container Has Overly Broad Secret Access**
A container needs one secret but receives permission to list every production secret.
- How would resource-scoped access and rotation improve this?
- What would you change?

**S39. WAF Blocks Legitimate Requests**
WAF blocks legitimate API requests after a managed-rule update.
- How would count mode, canary rollout, and rule telemetry reduce risk?
- What would you change?

**S40. Compromised Workload Makes Unexpected External Calls**
A compromised workload makes calls to unexpected external hosts.
- Which egress controls and network evidence would help contain it?
- What would you do?

**S41. Cross-Account Role Assumed by Unintended Principal**
A cross-account deployment role is assumed by an unintended principal.
- Which trust-policy conditions should be reviewed?
- What would you fix?

---

## 69. Scenario-Based Questions — Observability, Reliability & Cost

**S42. Tail Latency Hidden by Averages**
API latency rises, but average CPU and request duration look normal.
- How would traces and percentile metrics expose tail latency?
- What would you investigate?

**S43. CloudWatch Costs Grow Faster Than Traffic**
CloudWatch costs grow faster than traffic.
- How would log volume, retention, dimensions, and trace sampling be optimized?
- What would you change?

**S44. Alarm Fatigue During Deployments**
An alarm fires during every deployment and is routinely ignored.
- How would you redesign thresholds, deployment correlation, and runbooks?
- What would you change?

**S45. Regional Outage Affects Critical API**
A regional outage affects a critical API.
- How would RTO, RPO, data replication, traffic failover, and recovery testing determine the response?
- What would you do?

**S46. Hidden Single Point of Failure**
A Multi-AZ architecture still fails because every component depends on one NAT Gateway or cache node.
- How would you find hidden single points of failure?
- What would you fix?

**S47. Recovery Backlog After Outage**
A queue absorbs an outage but creates a massive recovery backlog.
- How would consumer scaling and downstream protection balance recovery speed?
- What would you change?

**S48. Cost Doubles After Feature Launch**
Monthly cost doubles after a new feature launch.
- How would tags, Cost Explorer, service metrics, and unit economics isolate the cause?
- What would you optimize?

**S49. Reserved Capacity vs Flexibility**
Reserved capacity reduces cost but usage is changing rapidly.
- How would you balance commitment coverage against flexibility?
- What would you recommend?

---

## 70. Scenario-Based Questions — .NET Implementation Decisions

**S50. New AWS SDK Client Per Request**
An ASP.NET Core service creates a new AWS SDK client per request.
- What connection and resource issues can client reuse prevent?
- What would you change?

**S51. EF Core Retry Duplicates SNS Message**
EF Core transient retries repeat an operation that also publishes an SNS message.
- How would transaction and idempotency boundaries change?
- What would you fix?

**S52. .NET Lambda Static Clients**
A .NET Lambda keeps configuration and database clients in static fields.
- Which state is safe to reuse across invocations?
- What would you change?

**S53. Container Ignores ECS Shutdown Signal**
A container ignores the ECS shutdown signal and drops requests during deployments.
- How should ASP.NET Core graceful shutdown and target draining work?
- What would you fix?

**S54. Different Credential Mechanisms Across Environments**
Local development, CI, and production each use different credential mechanisms.
- How should the default credential chain preserve one code path?
- What would you change?

**S55. .NET Worker Loses SQS Messages**
A background .NET worker polls SQS but loses messages after exceptions.
- How should deletion, visibility, cancellation, and partial failures work?
- What would you fix?

**S56. Logging Secrets or Personal Data**
A service logs full AWS request objects containing secrets or personal data.
- How would structured logging and redaction change?
- What would you implement?

**S57. Choosing Between ECS/Fargate and Lambda**
An ASP.NET Core API must choose between ECS/Fargate and Lambda.
- Which traffic, latency, execution, deployment, and cost characteristics decide?
- What would you recommend?

---

## 71. Scenario-Based Questions — Senior & Architect Decisions

**S58. EKS for Small API Estate**
A startup wants EKS for a small API estate with no Kubernetes experience.
- Which simpler compute options should be evaluated first?
- What would you recommend?

**S59. Cloud Portability Requirement**
A company requires portability across clouds.
- Which AWS managed-service benefits and exit costs would you make explicit?
- What would you recommend?

**S60. SaaS with Mixed Tenant Sizes**
A SaaS platform has a few very large tenants and thousands of small tenants.
- How would accounts, data partitions, queues, and cells limit noisy neighbors?
- What would you design?

**S61. 99.99% Availability with Single-Region Database**
A workload requires 99.99% availability, but its database is single-region.
- Which failure modes and costs must be addressed?
- What would you recommend?

**S62. Fragmented NAT Gateways, Databases, Observability**
Teams provision separate NAT Gateways, databases, and observability stacks with little governance.
- What should a platform standardize?
- What would you change?

**S63. Active-Active Multi-Region for All Services**
An organization wants active-active multi-region writes for all services.
- Which workloads actually justify the conflict and operational complexity?
- What would you recommend?

**S64. Legacy Migration Without Long Outage**
A legacy application must migrate to AWS without a long outage.
- How would rehost, replatform, and incremental refactoring be sequenced?
- What would you do?

**S65. Centralized Security vs Team Autonomy**
Security wants centralized controls while teams need deployment autonomy.
- Which organization, account, policy, and platform boundaries provide both?
- What would you design?

---

## 72. Code Reading & Debugging

Read each snippet. What is wrong, and how would you fix it?

**(S)** No IAM role
```csharp
var credentials = new BasicAWSCredentials(accessKey, secretKey);
var client = new AmazonS3Client(credentials);
```

**(S)** New client per request
```csharp
public async Task UploadAsync(string key, Stream data)
{
    using var client = new AmazonS3Client();
    await client.PutObjectAsync(new PutObjectRequest { BucketName = "mybucket", Key = key, InputStream = data });
}
```

**(S)** Secret in configuration
```json
{
  "AWS": {
    "AccessKey": "AKIA...",
    "SecretKey": "secret"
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
public async Task ProcessMessageAsync(SQSMessage message)
{
    await _db.SaveAsync(message.Body);
    await _sns.PublishAsync(newEvent);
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
    return await _parameterStore.GetParameterAsync("config");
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
var connectionString = "Server=mydb...;User Id=admin;Password=secret123;";
```

**(S)** No conditional write
```csharp
var item = await _dynamoDb.GetItemAsync(id, key);
item.Name = "updated";
await _dynamoDb.PutItemAsync(item);
```

**(S)** No partition key strategy
```csharp
await _dynamoDb.PutItemAsync(new Item { Id = Guid.NewGuid().ToString() });
```

**(S)** No session handling
```csharp
public class CartService
{
    private static Dictionary<string, Cart> _carts = new();
}
```

**(S)** No Parameter Store reference
```xml
<appSettings>
    <add key="Secret" value="hardcoded-secret" />
</appSettings>
```

**(S)** No IAM authentication for RDS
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

## 73. Real-World Scenario Scripts

**S66. The Intermittent 503**
An EC2 API returns 503 during traffic spikes.
- How would you investigate?
- What would you fix?
- How would you prevent recurrence?

**S67. The ECS Health Check Failure**
New ECS tasks start but fail the load balancer health check.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S68. The Lambda Timeout**
A Lambda function times out even though its computation is quick.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S69. The RDS Connection Exhaustion**
Lambda concurrency exhausts RDS connections.
- How would you investigate?
- What would you change?
- How would you prevent recurrence?

**S70. The Cold Start Violation**
A Lambda has poor P99 cold starts.
- How would you investigate?
- What would you change?
- How would you measure improvement?

**S71. The AccessDenied in ECS**
An application works locally but gets `AccessDenied` in ECS.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S72. The NAT Gateway Cost Spike**
NAT Gateway costs increase sharply after container scaling.
- How would you investigate?
- What would you change?
- How would you prevent recurrence?

**S73. The DynamoDB Hot Partition**
A DynamoDB table throttles despite unused capacity.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S74. The S3 Public Access**
Private S3 objects are publicly accessible by URL guessing.
- How would you contain?
- What would you fix?
- How would you prevent recurrence?

**S75. The Duplicate Payment**
An SQS consumer processes the same payment twice.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S76. The Dead-Letter Queue Blind Spot**
A dead-letter queue grows for hours without an alert.
- How would you detect?
- What would you implement?
- How would you prevent recurrence?

**S77. The Dual-Write Gap**
An RDS commit succeeds but the SNS event is never sent.
- How would you diagnose?
- What would you implement?
- How would you prevent recurrence?

**S78. The Access Key Leak**
An AWS access key is committed to a public repository.
- How would you contain?
- What would you rotate?
- How would you prevent recurrence?

**S79. The KMS AccessDenied**
A KMS-encrypted object produces `AccessDenied` despite correct S3 permissions.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S80. The CloudWatch Cost Spike**
CloudWatch costs grow faster than traffic.
- How would you investigate?
- What would you optimize?
- How would you prevent recurrence?

**S81. The Hidden Failure Domain**
A Multi-AZ application fails because of a single NAT Gateway.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S82. The Regional Outage**
A regional outage affects a critical API.
- How would you respond?
- What would you change?
- How would you prepare for next time?

**S83. The .NET Client Reuse Issue**
An ASP.NET Core service creates a new AWS SDK client per request.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S84. The Graceful Shutdown Failure**
A container drops requests during ECS deployment.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S85. The EKS Decision**
A startup wants EKS for a small API estate.
- How would you evaluate?
- What would you recommend?
- What would you consider?

**S86. The Multi-Region Trade-Off**
An organization wants active-active multi-region writes for all services.
- How would you evaluate?
- What would you recommend?
- What would you consider?

**S87. The Legacy Migration**
A legacy application must migrate to AWS without a long outage.
- How would you plan?
- What would you do first?
- How would you measure success?