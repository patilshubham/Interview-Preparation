# Kubernetes, Helm, Flux GitOps & Terraform — Interview Question Bank

**Purpose:** A practical interview bank for engineers, senior engineers, technical leads, and architects working with Kubernetes-based delivery platforms. It covers workload operation, cluster behavior, Helm packaging, Flux reconciliation, Terraform-managed infrastructure, and the boundaries between them.

**How to use:** Difficulty markers indicate expected depth: **[J]** Junior · **[M]** Mid · **[S]** Senior · **[L]** Lead · **[A]** Architect. Scenario questions test diagnosis and decisions; code-reading questions test whether a candidate can distinguish a definite defect from a context-dependent risk. Follow-up bullets are prompts for deeper discussion, not a checklist that every answer must cover.

**Scope note:** Cloud-provider specifics, container build fundamentals, CI systems, and operating-system fundamentals can be covered in companion banks. This bank focuses on how those concerns interact with Kubernetes, Helm, Flux, and Terraform.

---

## Table of Contents

1. [Container, Kubernetes & Platform Fundamentals](#1-container-kubernetes--platform-fundamentals)
2. [Combined Delivery Model & Tool Ownership](#2-combined-delivery-model--tool-ownership)
3. [Kubernetes Architecture & Reconciliation](#3-kubernetes-architecture--reconciliation)
4. [Core Kubernetes Objects & Metadata](#4-core-kubernetes-objects--metadata)
5. [Pods & Lifecycle](#5-pods--lifecycle)
6. [Deployments, Services & Networking](#6-deployments-services--networking)
7. [Configuration, Secrets & Health Probes](#7-configuration-secrets--health-probes)
8. [Resource Management & Scheduling](#8-resource-management--scheduling)
9. [Storage & Stateful Workloads](#9-storage--stateful-workloads)
10. [Kubernetes Security, Multi-Tenancy & Supply Chain](#10-kubernetes-security-multi-tenancy--supply-chain)
11. [Autoscaling & Availability](#11-autoscaling--availability)
12. [Helm Fundamentals](#12-helm-fundamentals)
13. [Helm Chart Authoring & Values Design](#13-helm-chart-authoring--values-design)
14. [Helm Release Lifecycle & Testing](#14-helm-release-lifecycle--testing)
15. [GitOps Fundamentals & Flux](#15-gitops-fundamentals--flux)
16. [Flux Sources, Kustomizations & Helm Releases](#16-flux-sources-kustomizations--helm-releases)
17. [Terraform Fundamentals & State](#17-terraform-fundamentals--state)
18. [Terraform Language, Modules & Delivery](#18-terraform-language-modules--delivery)
19. [Kubernetes Application Debugging](#19-kubernetes-application-debugging)
20. [.NET on Kubernetes](#20-net-on-kubernetes)
21. [Platform Engineering, Multi-Cluster & Governance](#21-platform-engineering-multi-cluster--governance)
22. [Reliability, Performance & Disaster Recovery](#22-reliability-performance--disaster-recovery)
23. [Anti-Patterns & Common Failure States](#23-anti-patterns--common-failure-states)
24. [Code Reading & Debugging](#24-code-reading--debugging)
25. [Scenario-Based Interviews](#25-scenario-based-interviews)

---

## 1. Container, Kubernetes & Platform Fundamentals

### Q1.1 [J] — Processes, Signals & Containers
**What is a process, what is a signal, and how does a container use operating-system isolation?**
- Distinguish a container from a virtual machine without implying that a container has its own kernel.
- Explain the roles of namespaces, cgroups, the container image, and the runtime at a high level.

### Q1.2 [J] — Images & Registries
**What is a container image, how is it different from a running container, and what role does a registry play?**
- Discuss image layers, tags, digests, provenance, and why a tag alone may not identify immutable content.

### Q1.3 [J] — Network Fundamentals
**How do DNS, HTTP, TCP, and TLS contribute to a typical request from a client to a Kubernetes-hosted application?**
- Describe where name resolution, connection establishment, encryption, and HTTP routing can fail.

### Q1.4 [M] — Declarative Configuration
**What is YAML used for in Kubernetes, and what kinds of errors can occur even when a YAML document parses successfully?**
- Distinguish syntax validity from Kubernetes schema validation, admission-policy acceptance, and runtime correctness.

### Q1.5 [M] — Git as a Delivery Primitive
**How do commits, branches, pull requests, and protected branches support traceable infrastructure and application delivery?**
- Discuss reviewability, provenance, emergency changes, and the limits of treating Git history alone as proof of what is running.

### Q1.6 [S] — Infrastructure as Code
**What problems does infrastructure as code solve, and what failure modes does it introduce if state, ownership, and access are poorly managed?**

### Q1.7 [S] — Immutable Artifacts
**What does it mean to promote an immutable application artifact between environments, and how would you prove that production runs the artifact that was tested?**
- Consider image digests, signatures, build provenance, chart versions, and environment-specific configuration.

### Q1.8 [S] — Observability Fundamentals
**How do logs, metrics, traces, events, and deployment metadata complement one another during an incident?**
- Explain what each signal can show, where cardinality or retention costs arise, and how to correlate a symptom with a release.

### Q1.9 [J] — Kubernetes Purpose
**What problems does Kubernetes solve, and what operational responsibilities remain even when a managed Kubernetes service is used?**

### Q1.10 [J] — Cluster, Node & Control Plane
**What are a cluster, control plane, and worker node, and how do their responsibilities differ?**

### Q1.11 [M] — Core Control-Plane Components
**What do the API server, etcd, scheduler, controller manager, kubelet, and container runtime do?**
- Trace the high-level path from submitting a Deployment to a container starting on a node.
- Distinguish control-plane decisions from node-level execution.

### Q1.12 [S] — Desired State & Self-Healing
**How does Kubernetes use desired state and reconciliation to maintain a workload, and what does “self-healing” not guarantee?**
- Explain why Kubernetes may recreate a Pod without recovering data, fixing a bad release, or guaranteeing application-level correctness.

### Q1.13 [S] (Scenario) — Unhealthy Node
**Scenario:** A node stops reporting healthy status while several application Pods are running on it.

**Question:** How would Kubernetes respond, and what determines whether replacement Pods become available?
- Consider node-controller behavior, eviction timing, workload controllers, scheduling capacity, storage attachment, and disruption constraints.
- Explain what you would inspect before assuming that a new Pod will start immediately.

### Q1.14 [L] (Scenario) — Cluster Topology & Isolation
**Scenario:** You must define a Kubernetes cluster pattern for production services with different availability, compliance, and resource needs.

**Question:** How would you choose node pools, failure-domain placement, environment boundaries, and tenant isolation?
- Explain the criteria for a shared cluster, dedicated node pools, and dedicated clusters.
- Discuss operational cost, blast radius, privilege boundaries, and the exceptions process.

### Q1.15 [A] (Scenario) — Enterprise Kubernetes Strategy
**Scenario:** Multiple business units want Kubernetes, but they differ in scale, criticality, skills, and regulatory requirements.

**Question:** What platform capabilities and governance would you establish, and how would you measure whether they improve outcomes?
- Define measurable outcomes such as deployment lead time, reliability, security posture, recovery performance, platform adoption, and cost attribution.
- Explain which decisions should be centrally enforced and which should remain with product teams.

---

## 2. Combined Delivery Model & Tool Ownership

### Q2.1 [J] — Tool Responsibilities
**At a high level, what are Terraform, Kubernetes, Helm, and Flux each responsible for?**

### Q2.2 [M] — Desired State Across Layers
**How would you divide ownership among Terraform-managed infrastructure, Kubernetes resources, Helm charts, Flux reconciliation, and CI-built artifacts?**
- Give examples such as cloud networks and clusters, application Deployments, chart templates, and Git-tracked environment configuration.
- Explain why the exact boundary may vary, but each resource or field needs a deliberate ownership model.

### Q2.3 [M] — Git as Source of Truth
**In a GitOps platform, what does “Git is the source of truth” mean, and what does it not mean?**
- Distinguish approved desired configuration from live state, generated artifacts, secrets held outside Git, and runtime state.

### Q2.4 [S] — One Authoritative Owner
**Why is it risky for Terraform and Flux, or two Flux reconciliations, to manage the same Kubernetes resource?**
- Discuss conflicting reconciliation, server-side apply field ownership, drift, lifecycle ordering, and incident recovery.
- Distinguish intentional field-level co-management from two controllers competing to own the same fields.

### Q2.5 [S] (Scenario) — Terraform and Flux Conflict
**Scenario:** Terraform creates a namespace and application resources inside it, while Flux also declares those objects. Each apply or reconciliation changes fields set by the other tool.

**Question:** How would you establish a safe ownership boundary and migrate without an outage?
- Inventory the actual resources, fields, state entries, and reconciliation sources before changing ownership.
- Consider importing, removing from state without destroying, moving configuration, and sequencing the handoff.
- Explain how you would detect similar conflicts automatically.

### Q2.6 [S] — Build, Release & Deployment
**How would you separate source-code CI, artifact creation, artifact verification, environment promotion, and cluster reconciliation?**
- Explain why a successful image build or Terraform apply is not the same as a healthy application rollout.

### Q2.7 [L] (Scenario) — Standard Toolchain with Exceptions
**Scenario:** A platform team wants a standard delivery model, while one product team needs a custom operator and a different rollout strategy.

**Question:** What would you standardize, what would you permit teams to change, and how would exceptions be reviewed and retired?
- Consider interface contracts, security controls, support ownership, and evidence needed to justify an exception.

### Q2.8 [A] (Scenario) — Enterprise Control-Plane Ownership
**Scenario:** An enterprise has several clouds, clusters, platform teams, and regulated workloads.

**Question:** How would you assign ownership for infrastructure, cluster add-ons, application resources, artifacts, secrets, and runtime policy without creating gaps or overlapping authority?
- Describe an ownership matrix, audit evidence, escalation routes, and a periodic review process.

---

## 3. Kubernetes Architecture & Reconciliation

### Q3.1 [S] — Spec, Status & Generation
**How do `spec`, `status`, `metadata.generation`, `metadata.resourceVersion`, and `status.observedGeneration` differ?**
- Explain why `generation` and `resourceVersion` are not interchangeable, and how status conditions communicate controller progress.

### Q3.2 [S] — Controller Reconciliation
**What does a Kubernetes controller do, and how should a robust reconcile loop behave when events are duplicated, delayed, or missed?**
- Discuss idempotency, retries, rate limiting, optimistic concurrency, and observing actual state before taking action.

### Q3.3 [S] — Eventual Convergence
**What is eventual convergence in a declarative control plane, and which factors can prevent or delay it?**
- Consider unavailable dependencies, invalid specs, permissions, quotas, provider outages, and non-idempotent external side effects.

### Q3.4 [S] — API Writes & Concurrency
**How does Kubernetes persist API objects, and how do resource versions and optimistic concurrency help prevent lost updates?**
- Explain why clients should retry appropriate conflicts instead of overwriting newer changes blindly.

### Q3.5 [S] — Watch-Based Controllers
**How do list/watch APIs help controllers observe changes, and how should a controller recover from a dropped watch or expired resource version?**

### Q3.6 [S] — Admission Control
**Where do authentication, authorization, admission, validation, and persistence fit into a Kubernetes API request?**
- Distinguish admission mutation/validation from RBAC authorization and runtime enforcement.

### Q3.7 [S] — Finalizers & Garbage Collection
**How do finalizers, owner references, and Kubernetes garbage collection differ?**
- Explain how a finalizer can leave an object terminating when cleanup never completes, and why a finalizer is not a general-purpose deletion lock.

### Q3.8 [S] — CRDs & Operators
**What does a CustomResourceDefinition add to the API, and what additional behavior does an operator provide?**
- Discuss schema validation, conversion/defaulting webhooks, controller behavior, status conditions, and lifecycle support.

### Q3.9 [S] (Scenario) — Controller Not Reconciling
**Scenario:** A custom resource exists, but its status never advances and the expected workload is not created.

**Question:** How would you narrow the problem to API validation, controller health, permissions, dependencies, or reconcile logic?
- Inspect resource conditions, events, controller logs, leader status, RBAC, and the controller's observed generation.
- Explain which evidence would distinguish a stuck controller from a rejected or invalid resource.

### Q3.10 [S] (Scenario) — CRD Upgrade Compatibility
**Scenario:** A new operator version changes a CRD schema while existing custom resources use fields or versions that are no longer accepted.

**Question:** How would you plan a compatible migration and verify that rollback remains possible?
- Consider served and storage versions, conversion, stored-object migration, controller compatibility, and install/upgrade ordering.
- Discuss why deleting and recreating a CRD can be destructive to custom resources.

### Q3.11 [L] (Scenario) — Designing a Controller
**Scenario:** You need to build a controller that provisions an external resource and reflects its status in Kubernetes.

**Question:** How would you design reconciliation, retries, cleanup, observability, and recovery from partial external failures?
- Explain idempotency and how to avoid duplicate external resources.
- Describe unit, API/integration, fault-injection, and upgrade tests.

### Q3.12 [A] (Scenario) — Enterprise CRD Lifecycle
**Scenario:** Many teams depend on platform CRDs and operators, with different upgrade windows and criticality.

**Question:** How would you govern compatibility, ownership, deprecation, version support, and lifecycle testing across clusters?

---

## 4. Core Kubernetes Objects & Metadata

### Q4.1 [J] — Pod, ReplicaSet & Deployment
**What are Pods, ReplicaSets, and Deployments, and why do most stateless applications use a Deployment rather than a standalone Pod?**

### Q4.2 [J] — Service & Configuration Objects
**What problems do Services, ConfigMaps, and Secrets solve, and how are their lifecycles different from a Pod's lifecycle?**

### Q4.3 [M] — Workload Controller Selection
**When would you choose a Deployment, StatefulSet, DaemonSet, Job, or CronJob?**
- Explain the identity, ordering, storage, scheduling, and retry semantics that matter for each workload.

### Q4.4 [M] — Names, Labels & Selectors
**How do object names, namespaces, labels, and selectors work together, and what operational problems arise from inconsistent labels?**
- Discuss selectors as contracts between controllers and Services; avoid changing a controller's immutable selector casually.

### Q4.5 [M] — Labels vs Annotations
**When should information be stored in labels versus annotations?**
- Consider selection/query requirements, cardinality, ownership, provenance, and metadata size.

### Q4.6 [S] — Owner References & Lifecycle
**How do owner references affect dependent-resource deletion, and when would you avoid using an owner reference?**
- Discuss namespace scope, cluster-scoped resources, and cases where a dependent should outlive its creator.

### Q4.7 [S] (Scenario) — Service Has No Endpoints
**Scenario:** A Deployment is available, but a Service has no ready endpoints.

**Question:** What would you inspect to determine whether the problem is selector mismatch, readiness, namespace, port mapping, or endpoint publication?
- Use the EndpointSlice and Pod labels/conditions as evidence rather than assuming the Service itself is broken.

### Q4.8 [S] (Scenario) — Unexpected Resource Deletion
**Scenario:** A resource disappears after its apparent owner is deleted.

**Question:** How would you establish whether owner references, a GitOps prune operation, a Helm uninstall, Terraform destroy, or a human action caused the deletion?
- Explain what logs, events, inventory, audit records, and state history you would consult.

### Q4.9 [L] (Scenario) — Workload Standards
**Scenario:** A platform supports web APIs, queue workers, scheduled tasks, and stateful systems.

**Question:** What workload patterns and metadata standards would you provide as supported defaults, and where would you allow exceptions?

---

## 5. Pods & Lifecycle

### Q5.1 [J] — Pod Lifecycle
**What do the Pod phases `Pending`, `Running`, `Succeeded`, and `Failed` mean, and why are they not a complete description of container health?**
- Distinguish Pod phase from container states such as `Waiting`, `Running`, and `Terminated`, including waiting reasons like `CrashLoopBackOff`.

### Q5.2 [J] — Init Containers & Sidecars
**How do init containers and sidecars differ, and when is a sidecar justified?**
- Discuss startup ordering, resource accounting, shared volumes, failure coupling, and the operational cost of adding another container.

### Q5.3 [M] — Container Restart Behavior
**How do container restart behavior and Pod `restartPolicy` work, and how does that differ from a Deployment replacing a failed Pod?**

### Q5.4 [S] — Shared Pod Networking & Storage
**What do containers in the same Pod share, and how would you choose between an `emptyDir`, projected volume, and persistent volume for inter-container data?**

### Q5.5 [S] — Graceful Termination
**What happens when Kubernetes terminates a Pod, and how should the application, endpoint removal, `preStop` hook, `SIGTERM`, and termination grace period coordinate?**
- Explain that hook duration consumes the termination grace period and that forceful termination can occur when the grace period expires.
- Discuss long-running requests, connection draining, worker cancellation, and idempotent shutdown.

### Q5.6 [S] (Scenario) — Node Drain Interrupts Work
**Scenario:** A Pod works normally but a node drain causes failed requests or lost in-flight messages.

**Question:** How would you diagnose the interaction among readiness, replica placement, PodDisruptionBudget, termination handling, and application-level work completion?
- Distinguish voluntary disruptions from node failure and other involuntary disruptions.
- Explain what the PDB does and does not guarantee.

### Q5.7 [L] (Scenario) — Production Pod Template
**Scenario:** You are defining the default Pod template for production services.

**Question:** Which lifecycle, security, resource, probe, placement, and observability settings belong in the default, and which should remain workload-specific?
- Include how you would test drain, rollout, node loss, slow startup, and termination under load.

---

## 6. Deployments, Services & Networking

### Q6.1 [J] — Deployment & Rollout
**How does a Deployment manage ReplicaSets and desired replica count, and how does a rolling update progress?**

### Q6.2 [M] — Rollout Controls
**How do `maxSurge`, `maxUnavailable`, readiness, resource quotas, and scheduling capacity affect a Deployment rollout?**
- Explain why both old and new Pods can remain present while a rollout is stalled.

### Q6.3 [S] — Rollback Semantics
**What does a Deployment rollback restore, and what application or data changes might not be reversible by rolling back the manifest?**
- Consider schema changes, external side effects, feature flags, and image/chart provenance.

### Q6.4 [J] — Service Types
**What are `ClusterIP`, `NodePort`, and `LoadBalancer` Services, and how do their exposure and operational implications differ?**

### Q6.5 [M] — Cluster Networking & DNS
**How do Pod IPs, Service virtual IPs, EndpointSlices, and Kubernetes DNS cooperate to route traffic?**
- Explain why Pod IPs should generally not be treated as durable application addresses.

### Q6.6 [M] — Headless Service
**What does a headless Service change, and when is it useful for StatefulSets or direct endpoint discovery?**

### Q6.7 [M] — Ingress & Gateway API
**What role does an Ingress resource play, and why does it require an Ingress controller? How does Gateway API extend or differ from the Ingress model?**
- Discuss implementation support and maturity for the particular controller and API features being proposed.

### Q6.8 [S] — CNI, kube-proxy & CoreDNS
**What responsibilities do the CNI plugin, kube-proxy or its replacement, and CoreDNS have?**
- Explain why their implementation details vary by cluster distribution and networking stack.

### Q6.9 [S] — NetworkPolicy
**How does a NetworkPolicy restrict traffic, and what must be true for the cluster network implementation to enforce it?**
- Discuss ingress and egress isolation, additive allow rules, DNS dependencies, and how to validate policy behavior.

### Q6.10 [S] — Network Failure Domains
**How would you distinguish a DNS failure, connection timeout, refused connection, TLS failure, HTTP 404, and HTTP 503 in a service-to-service request?**

### Q6.11 [S] (Scenario) — Works Through Port Forwarding, Fails Through Ingress
**Scenario:** An application responds through `kubectl port-forward` but returns 503 through its public route.

**Question:** How would you trace the request through DNS, load balancer, Ingress/Gateway controller, route, Service, endpoints, and application?
- Check Service `port` versus `targetPort`, endpoint readiness, host/path matching, TLS settings, and controller-specific backend diagnostics.

### Q6.12 [S] (Scenario) — Cross-Namespace Connectivity
**Scenario:** One Pod resolves a service name but cannot connect, while another namespace can reach it.

**Question:** How would you separate DNS naming, NetworkPolicy, service selection, port, and application-level causes?

### Q6.13 [S] — Service Mesh Trade-Offs
**When does a service mesh provide enough value to justify its operational cost?**
- Consider mutual TLS, identity, retries, traffic shaping, telemetry, latency, sidecar or ambient overhead, and the risk of duplicating capabilities elsewhere.

### Q6.14 [L] (Scenario) — Enterprise Networking Design
**Scenario:** A platform hosts internal APIs, public endpoints, privileged services, and regulated workloads across multiple clusters.

**Question:** How would you define ingress, egress, DNS, identity, policy, and failure-domain standards without blocking legitimate service-specific needs?

---

## 7. Configuration, Secrets & Health Probes

### Q7.1 [J] — ConfigMap, Secret & Delivery Mechanisms
**How do ConfigMaps and Secrets differ, and when would you inject configuration through environment variables versus mounted files?**
- Explain that a Kubernetes Secret's `data` field is base64-encoded, not thereby encrypted; security depends on access control and cluster configuration as well.

### Q7.2 [M] — Configuration Reload
**What happens when a ConfigMap or Secret changes, and what determines whether a running application observes the new value?**
- Distinguish environment variables, normal projected volume updates, `subPath` mounts, application reload behavior, and explicit restart triggers.

### Q7.3 [S] — External Secret Delivery
**How would you choose among an external secret manager, External Secrets Operator, Secret Store CSI Driver, and workload identity?**
- Discuss whether secrets are copied into Kubernetes, rotation semantics, application reload behavior, key permissions, and auditability.

### Q7.4 [S] (Scenario) — Secret Exposure
**Scenario:** A secret was committed to Git, then removed from the latest commit, but it may remain in Git history, artifacts, state, caches, logs, or running workloads.

**Question:** How would you contain exposure, rotate credentials, identify all copies, and prevent recurrence?
- Treat rotation/revocation as the immediate priority; deleting a file or rewriting history does not invalidate a leaked credential.

### Q7.5 [J] — Startup, Readiness & Liveness
**What do startup, readiness, and liveness probes test, and what does Kubernetes do when each fails?**

### Q7.6 [M] — Probe Design
**How should probe paths, timeouts, periods, failure thresholds, and initial delays be selected for a real application?**
- Explain why readiness failure normally removes a Pod from ready service endpoints, while liveness failure can restart the container.
- Discuss startup probes for slow initialization and the risk of using one expensive deep-dependency check for every probe.

### Q7.7 [S] (Scenario) — Slow Startup Causes Restart Loop
**Scenario:** A .NET service requires several minutes to warm caches, but liveness checks begin too early and repeatedly restart it.

**Question:** How would you redesign startup, readiness, and liveness behavior and verify that it does not hide genuine deadlocks?

### Q7.8 [S] (Scenario) — Downstream Outage Makes Every Pod Unready
**Scenario:** Readiness checks synchronously call a database and all replicas become unready during a database outage, preventing useful health responses or recovery traffic.

**Question:** How would you distinguish process health from serving readiness and dependency degradation?
- Consider whether the application can safely serve some requests while a dependency is degraded, and avoid making liveness depend on a transient downstream outage without a clear reason.

### Q7.9 [L] (Scenario) — Enterprise Configuration and Secret Standards
**Scenario:** Different teams handle configuration, secret rotation, and health probes differently.

**Question:** What safe defaults and minimum requirements would you establish, and how would you accommodate applications that need reloads or specialized readiness semantics?

---

## 8. Resource Management & Scheduling

### Q8.1 [J] — Requests & Limits
**What do CPU and memory requests and limits mean, and how do they influence scheduling and runtime enforcement?**
- Distinguish scheduler capacity accounting from CPU throttling and memory-limit enforcement.

### Q8.2 [M] — QoS Classes & Eviction
**How are Kubernetes QoS classes determined, and how do requests, limits, node pressure, and eviction priority interact?**
- Avoid assuming that every `OOMKilled` container was selected by the node-pressure eviction process; container/cgroup OOM and node eviction are different mechanisms.

### Q8.3 [S] — CPU Throttling
**Why can a CPU-limited container be throttled even when the node has idle CPU capacity, and how would you determine whether the limit harms latency?**
- Consider throttling metrics, request/limit configuration, workload burstiness, and measured latency before changing policy.

### Q8.4 [S] — Memory & Ephemeral Storage
**How would you diagnose memory-limit termination when average usage looks normal, and how do working set, peak usage, runtime metrics, and ephemeral-storage pressure affect the investigation?**
- Include the limits of time-averaged dashboards and the need to correlate container, Pod, node, and runtime measurements.

### Q8.5 [S] — Placement Constraints
**How do node selectors, node affinity, Pod affinity/anti-affinity, taints/tolerations, topology spread constraints, and priority classes affect placement?**
- Compare hard constraints with preferences and explain how overly restrictive rules can leave workloads Pending.

### Q8.6 [S] — Quotas & Noisy Neighbors
**How would ResourceQuota and LimitRange help control a shared namespace, and what problems do they not solve?**
- Consider quota scope, missing defaults, priority, node-pool capacity, and noisy-neighbor workload behavior.

### Q8.7 [S] (Scenario) — Pending Pod on Healthy Nodes
**Scenario:** A Pod remains Pending while the nodes appear Ready and cluster CPU utilization looks low.

**Question:** How would you identify the actual scheduling blocker?
- Inspect scheduler events, requests, allocatable resources, affinity, taints, topology constraints, PVC binding, quota, and node selectors.
- Explain why aggregate utilization alone does not prove that a Pod fits on any eligible node.

### Q8.8 [S] (Scenario) — .NET Memory After Limit Change
**Scenario:** After a container memory limit is lowered, the .NET process's memory behavior changes and the container is killed, but dashboard figures seem inconsistent.

**Question:** Which runtime, GC, cgroup, container, and node metrics would you compare before changing the limit?

### Q8.9 [S] — Dedicated and Specialized Capacity
**How would you schedule high-priority services, Spot/preemptible workloads, GPU workloads, and dedicated tenants without wasting capacity or weakening isolation?**
- Consider topology, autoscaler behavior, disruption tolerance, taints, quotas, and fallback capacity.

### Q8.10 [L] (Scenario) — Resource Standards
**Scenario:** Teams either over-request resources and inflate cost or under-request and create contention.

**Question:** How would you set request/limit guidance, measure utilization, handle runtimes with different behavior, and provide a safe exception process?

## 9. Storage & Stateful Workloads

### Q9.1 [J] — Volume Types
**How do Pod-scoped ephemeral volumes and persistent storage differ, and what happens to each when a Pod is replaced?**

### Q9.2 [M] — PV, PVC & StorageClass
**How do PersistentVolumes, PersistentVolumeClaims, and StorageClasses work together, including dynamic provisioning and binding?**
- Explain how access mode, topology, volume binding mode, and a CSI driver can affect scheduling.

### Q9.3 [S] — Access Modes & Reclaim Policy
**What do the common volume access modes guarantee, and how do reclaim policy and storage-provider behavior affect deletion and reuse?**
- Do not equate an access mode with an application-level locking or consistency guarantee.

### Q9.4 [S] — StatefulSet Storage
**How does a StatefulSet provide stable identity and per-replica volume claims, and what does it not provide automatically for a distributed database?**
- Consider quorum, replication, backup, application consistency, and operator responsibilities.

### Q9.5 [S] — Volume Expansion & Recovery
**How would you plan volume expansion, backup, restore, and recovery testing for a stateful workload?**
- Distinguish snapshot availability from application-consistent backup and a successfully tested restore.

### Q9.6 [S] (Scenario) — Moving a State Store to Kubernetes
**Scenario:** A team proposes moving a production database into Kubernetes because all other services run there.

**Question:** What requirements would you evaluate before choosing a self-managed stateful workload over a managed database service?
- Compare reliability, operational skills, patching, upgrades, backup consistency, restore time, performance, portability, and total cost.
- Explain which Kubernetes features help and which database responsibilities remain with the team.

### Q9.7 [L] (Scenario) — Storage Platform Standard
**Scenario:** Teams require different performance tiers, retention, encryption, recovery objectives, and data-residency controls.

**Question:** How would you define supported StorageClasses, backup/restore ownership, retention, access, and exception policies?
- Explain how you would prove recoverability through scheduled restore exercises rather than policy declarations alone.

---

## 10. Kubernetes Security, Multi-Tenancy & Supply Chain

### Q10.1 [S] — RBAC & Service Accounts
**How do ServiceAccounts, Roles, ClusterRoles, RoleBindings, and ClusterRoleBindings work together?**
- Explain least privilege, namespace scope, token projection, and why an application should not inherit broad permissions by default.

### Q10.2 [S] — Workload Hardening
**How would you use security contexts, non-root execution, a read-only root filesystem, Linux capabilities, seccomp, and Pod Security Standards to reduce container risk?**
- Discuss necessary writable paths, application compatibility, and how to test enforcement without treating every workload as identical.

### Q10.3 [S] (Scenario) — Overprivileged Service Account
**Scenario:** A compromised application Pod can list Secrets in namespaces unrelated to its workload.

**Question:** How would you establish the access path, limit privilege, rotate exposed credentials, and prevent recurrence?
- Check both Kubernetes RBAC and any cloud permissions made available through workload identity.

### Q10.4 [S] — Tenant Isolation
**What boundaries do namespaces, RBAC, NetworkPolicy, ResourceQuota, admission policy, node pools, and separate clusters provide, and where are their limits?**
- Compare soft multi-tenancy with stronger isolation for mutually untrusted or regulated tenants.

### Q10.5 [S] (Scenario) — Shared Cluster Decision
**Scenario:** One cluster hosts development, production, and multiple business tenants with different data sensitivity and incident tolerance.

**Question:** Which security, blast-radius, cost, and operating-model factors would lead you to separate namespaces, node pools, clusters, accounts, or environments?

### Q10.6 [S] — Image Supply-Chain Controls
**How do image scanning, image digests, signing, signature verification, SBOMs, build provenance, trusted registries, and admission policies address different supply-chain risks?**
- Explain why scanning alone does not prove that a deployed image came from an approved build.

### Q10.7 [S] (Scenario) — Mutable Image Tag
**Scenario:** An image tag changes after approval, and a later rollout uses different bytes under the same tag.

**Question:** How would you make artifact identity and deployment authorization verifiable from build through runtime?
- Consider digest pinning, signature/provenance verification, promotion records, and what the admission policy actually verifies.

### Q10.8 [S] — Admission Policy Design
**How would you choose and operate built-in admission policies, OPA Gatekeeper, Kyverno, or another policy engine?**
- Consider policy expressiveness, ownership, testing, failure behavior, audit visibility, and operational support.
- Explain how you would progress from audit to enforcement and manage emergency exceptions.

### Q10.9 [S] (Scenario) — Policy Differs by Environment
**Scenario:** A deployment passes policy in staging but is blocked in production, where the policy bundle has changed.

**Question:** How would you investigate the mismatch and roll out policy changes without making production dependent on untested rules?

### Q10.10 [L] (Scenario) — Security and Supply-Chain Baseline
**Scenario:** Several teams build and deploy workloads with different security maturity and release processes.

**Question:** Which controls would be mandatory, which would be advisory, and how would you measure adoption, exception risk, and actual risk reduction?

### Q10.11 [A] (Scenario) — Regulated Multi-Tenant Platform
**Scenario:** An enterprise must host regulated and non-regulated applications across multiple clusters and regions.

**Question:** How would you define trust boundaries, identity, data separation, evidence retention, policy ownership, and time-bound exceptions?
- Include how requirements are mapped to verifiable controls instead of relying on a generic “compliant cluster” label.

---

## 11. Autoscaling & Availability

### Q11.1 [S] — Horizontal Pod Autoscaler
**How does the Horizontal Pod Autoscaler calculate desired replicas, and how do metrics, requests, readiness, and stabilization behavior affect scaling?**
- Explain why CPU utilization is generally calculated relative to a CPU request and how missing requests can make a utilization target unusable or ambiguous.

### Q11.2 [S] — HPA, Cluster Autoscaler & KEDA
**How do HPA, cluster autoscaling, KEDA, and Vertical Pod Autoscaler solve different scaling problems, and where can their interactions be problematic?**
- Discuss queue depth, metric lag, cold starts, node provisioning delay, and conflicting ownership of resource recommendations.

### Q11.3 [S] — Downstream Capacity
**How should scaling policy account for the maximum capacity of a database, API, message broker, or other downstream dependency?**
- Consider per-replica connection pools, concurrency controls, backpressure, queue lag, and load shedding.

### Q11.4 [S] — Disruptions & Replica Placement
**How do replicas, topology spread, anti-affinity, PodDisruptionBudgets, readiness, and rolling-update settings contribute to availability?**
- Distinguish planned voluntary disruptions from failures that Kubernetes cannot prevent.

### Q11.5 [S] (Scenario) — Scale-Out Causes an Outage
**Scenario:** HPA adds replicas during a traffic spike, but the database reaches its connection limit and request latency increases across the system.

**Question:** How would you cap or shape load, tune scaling signals, and prove that added replicas improve end-to-end capacity?

### Q11.6 [S] (Scenario) — Cluster Autoscaler Too Slow
**Scenario:** New Pods remain Pending during a burst because node provisioning and image startup take longer than the traffic ramp.

**Question:** How would you determine the capacity buffer, minimum node count, node provisioning behavior, image-pull time, and application warm-up needed for the latency objective?

### Q11.7 [S] (Scenario) — Queue Worker Termination
**Scenario:** Event-driven workers scale down while processing messages, causing retries and duplicate effects.

**Question:** How should message visibility/lease renewal, graceful shutdown, cancellation, idempotency, and termination grace periods work together?

### Q11.8 [L] (Scenario) — Availability Standard
**Scenario:** Several production services share clusters but have different traffic patterns and service-level objectives.

**Question:** How would you standardize scaling signals, disruption controls, capacity planning, failure-domain placement, and availability testing without applying one replica policy to every service?

### Q11.9 [A] (Scenario) — Fleet-Wide Capacity Governance
**Scenario:** Many teams compete for limited capacity across regions and node pools.

**Question:** How would you govern quotas, priorities, capacity reserves, autoscaling, cost attribution, and business-criticality exceptions?

---

## 12. Helm Fundamentals

### Q12.1 [J] — Chart & Release
**What is a Helm chart, what is a Helm release, and how do they differ from a live Kubernetes workload?**

### Q12.2 [J] — Chart Files
**What are `Chart.yaml`, `values.yaml`, `templates/`, `charts/`, and `values.schema.json` used for?**

### Q12.3 [M] — Values & Overrides
**How does Helm combine chart defaults with supplied values files and command-line overrides, and why should override precedence be tested?**

### Q12.4 [M] — Chart Distribution
**How do traditional chart repositories and OCI registries differ in how they package and distribute charts?**

### Q12.5 [S] — Helm Lifecycle
**How do install, upgrade, rollback, uninstall, release history, and release storage work at a high level?**
- Discuss why a Helm rollback primarily reverses release-managed Kubernetes resources and does not automatically reverse database or external side effects.

### Q12.6 [S] — Hooks
**What problem do Helm hooks solve, and what risks arise from hook ordering, deletion policy, retries, and failed hook Jobs?**
- Explain why hooks should be used deliberately and why hook-created resources may not behave like ordinary release-managed resources.

### Q12.7 [S] (Scenario) — Immutable Field Upgrade
**Scenario:** Helm renders valid manifests, but an upgrade fails because a field on an existing Kubernetes resource is immutable.

**Question:** How would you identify the changed field and select among a compatible migration, controlled replacement, or a staged resource handoff?
- Include stateful data, downtime, ownership, and rollback implications.

### Q12.8 [S] (Scenario) — Values Type Mismatch
**Scenario:** A Helm value intended as a string renders as a boolean or number and the API rejects the resulting object.

**Question:** How would you diagnose type coercion and prevent it with schema validation, quoting, and template tests?

### Q12.9 [L] (Scenario) — Production Chart Contract
**Scenario:** Multiple teams consume a shared chart and require predictable upgrades across environments.

**Question:** How would you design the chart structure, values contract, versioning, defaults, support policy, and deprecation process?

### Q12.10 [A] (Scenario) — Enterprise Chart Governance
**Scenario:** Hundreds of releases use a collection of platform charts with varying quality and upgrade cadence.

**Question:** How would you govern chart provenance, compatibility, ownership, security, test evidence, and support without forcing all workloads into one chart?

---

## 13. Helm Chart Authoring & Values Design

### Q13.1 [S] — Template Language
**How do Helm values, built-in objects, named templates, functions, pipelines, conditionals, and `range` loops work together?**
- Explain scope changes inside loops and the role of `$` as the root context.

### Q13.2 [S] — Template Readability
**How would you decide when to extract helpers, split templates, or remove conditional complexity from a chart?**
- Discuss whether a chart is exposing a stable product interface or encoding every possible Kubernetes option.

### Q13.3 [S] — Values Schema & Defaults
**How do you design a public values contract with safe defaults, schema validation, environment-specific overrides, and backward-compatible evolution?**
- Explain when to reject an invalid value rather than silently choose a fallback.

### Q13.4 [S] — Reproducible Rendering
**What makes Helm rendering deterministic, and how can dependencies, lookup calls, cluster capabilities, random functions, and default changes complicate reproducibility?**

### Q13.5 [S] — Dependencies & Library Charts
**When are chart dependencies or library charts useful, and what risks arise from global values, helper-name collisions, and tightly coupled chart versions?**

### Q13.6 [S] — CRDs in Charts
**How does Helm treat CRDs placed in a chart's `crds/` directory, and why is this lifecycle model limited for CRD upgrades and deletion?**
- Explain why installing a new CRD schema is not the same as migrating existing custom resources or ensuring a compatible controller upgrade.

### Q13.7 [S] (Scenario) — Shared Resource Ownership
**Scenario:** Two Helm releases try to create or claim the same cluster-scoped resource, such as a shared CRD or cluster-wide policy.

**Question:** How would you choose a single owner and transition existing releases safely?

### Q13.8 [S] (Scenario) — Default Change Breaks Consumers
**Scenario:** A chart release changes a default and silently changes resource requests, exposure, or security posture in production.

**Question:** How would chart versioning, schema contracts, release notes, golden tests, and staged promotion reduce the risk?

### Q13.9 [S] (Scenario) — Database Migration and Rollback
**Scenario:** A Helm rollback restores an earlier application version, but a database migration has already changed the schema.

**Question:** How would you design expand/contract migrations, compatibility windows, job ownership, and release sequencing so rollback remains safe where possible?

### Q13.10 [L] (Scenario) — Shared Chart Strategy
**Scenario:** Leadership requests one universal chart for web APIs, background workers, scheduled jobs, and stateful services.

**Question:** How would you decide what belongs in common helpers or library charts, what requires separate charts, and how exceptions should be maintained?

### Q13.11 [L] (Scenario) — Upgrade-Test Strategy
**Scenario:** Chart templates pass linting, but upgrades still break existing releases.

**Question:** What test layers would you implement, including render tests, schema checks, ephemeral-cluster tests, upgrade-path tests, and migration tests?

---

## 14. Helm Release Lifecycle & Testing

### Q14.1 [S] — Atomic Upgrades, Wait & Timeout
**What do Helm's `--atomic`, `--wait`, and timeout settings do, and what do they not guarantee?**
- Discuss the release resource readiness criteria, hooks, workload health, and why a successful Helm operation does not prove end-user correctness.

### Q14.2 [S] — Remediation & Rollback Limits
**How would you set rollback and remediation policy for a stateless API versus a stateful workload or schema-changing release?**

### Q14.3 [S] — Release History & Recovery
**How would you use Helm release history and stored release state to diagnose a failed upgrade, and what risks arise from manually editing release storage?**

### Q14.4 [S] — Test Layers
**What should Helm linting, rendering, values-schema validation, Kubernetes schema validation, unit tests, ephemeral-cluster tests, and upgrade tests each verify?**
- Explain which classes of failures remain undetected by rendering alone.

### Q14.5 [S] (Scenario) — Failed Pre-Upgrade Hook
**Scenario:** A pre-upgrade Job fails, leaves resources behind, and causes subsequent upgrades to fail.

**Question:** How would you diagnose hook execution and cleanup, make the operation idempotent, and design recovery from partially completed work?

### Q14.6 [S] (Scenario) — CRD Compatibility Failure
**Scenario:** A chart upgrade deploys a controller version before the API schema or custom resources are compatible.

**Question:** How would you sequence CRD, controller, and custom-resource changes and test both upgrade and rollback paths?

### Q14.7 [L] (Scenario) — Standard Release Pipeline
**Scenario:** Different teams deploy charts with inconsistent validation and approval requirements.

**Question:** What should be mandatory in chart publication and deployment pipelines, and which checks belong in a development sandbox versus a protected production environment?

### Q14.8 [A] (Scenario) — Chart Portfolio Governance
**Scenario:** A platform team owns dozens of charts and has limited capacity to support them all.

**Question:** How would you set support tiers, release cadence, compatibility policy, deprecation timelines, and measurable quality standards?

---

## 15. GitOps Fundamentals & Flux

### Q15.1 [J] — GitOps & Pull-Based Delivery
**What is GitOps, and how does a pull-based reconciler differ from a CI pipeline that pushes changes to a cluster?**
- Discuss identity exposure, auditability, drift correction, and the fact that GitOps still relies on secure source and controller configuration.

### Q15.2 [M] — Reconciliation & Drift
**How does Flux compare desired state in its source with live cluster state, and what kinds of drift can it detect or correct?**
- Explain that reconciliation behavior depends on the controller, object inventory, field ownership, and configuration—not on a universal promise that every manual field change will always be reverted.

### Q15.3 [M] — Flux Components
**What are Flux source-controller, kustomize-controller, helm-controller, and notification-controller responsible for?**

### Q15.4 [M] — Key Flux Resources
**What are `GitRepository`, `OCIRepository`, `HelmRepository`, `Kustomization`, and `HelmRelease`, and how do they relate?**

### Q15.5 [S] — Source Artifacts & Revisions
**How does Flux turn a source into an artifact, and how would you confirm which revision and artifact a reconciliation actually applied?**
- Discuss source readiness, observed revision, build/render output, target path, interval, and controller status.

### Q15.6 [S] — Pruning & Inventory
**How does Flux pruning work, why is resource inventory important, and what safety risks arise when a source path or ownership boundary changes?**
- Explain the implications of `prune: true` and `prune: false`; neither should be chosen without understanding resource lifecycle.

### Q15.7 [S] — Dependencies & Health
**How do Flux `Kustomization` dependencies, health checks, wait behavior, and timeouts coordinate platform and application deployment?**
- Explain why dependency readiness is only as meaningful as the health signals being checked, and why circular dependencies prevent progress.

### Q15.8 [S] — Server-Side Apply & Field Ownership
**How does server-side apply field ownership affect Flux reconciliation when another manager changes the same Kubernetes fields?**
- Discuss conflicts, managed fields, force-conflict choices, and why broad co-management is difficult to reason about.

### Q15.9 [S] (Scenario) — Flux Reverts an Emergency Patch
**Scenario:** An engineer patches a production Deployment with `kubectl`, but Flux later restores the committed configuration.

**Question:** What break-glass process would let the team mitigate the incident while restoring a reviewed, auditable desired state?
- Include emergency authorization, reconciliation suspension only when justified, Git correction, audit evidence, and a check that the live system has converged afterward.

### Q15.10 [S] (Scenario) — Old Revision Applied
**Scenario:** A `GitRepository` reports Ready, but the downstream `Kustomization` still appears to apply an older revision.

**Question:** How would you trace the source artifact, revision, path, reconciliation interval, dependencies, and controller events to find the discrepancy?

### Q15.11 [S] (Scenario) — Unexpected Pruning
**Scenario:** A production object is deleted after a change to a Flux source path or manifest tree.

**Question:** How would you reconstruct the deletion path and strengthen path ownership, review, inventory inspection, and staged rollout?

### Q15.12 [S] — Image Automation & Promotion
**How should Flux image automation, image policies, tags/digests, Git commit ownership, and environment promotion interact?**
- Explain why automatically updating production to the newest matching tag may bypass needed validation or approval.

### Q15.13 [S] — Progressive Delivery
**How would you model canary or blue/green delivery alongside GitOps, metrics-based promotion, traffic shifting, feature flags, and rollback?**
- Distinguish Git's desired configuration from live rollout state and customer-cohort behavior.

### Q15.14 [S] (Scenario) — Canary Failure for One Cohort
**Scenario:** Aggregate canary metrics look healthy, but users in one geography or customer segment experience a high error rate.

**Question:** What segmented metrics and rollout controls would you require before promoting the release?

### Q15.15 [L] (Scenario) — Flux Platform Design
**Scenario:** A platform has many teams, clusters, environments, and different release approvals.

**Question:** How would you design repository/path ownership, sources, reconciliation dependencies, pruning, image promotion, secret handling, and emergency changes?

### Q15.16 [A] (Scenario) — GitOps Governance
**Scenario:** An enterprise wants repeatable delivery but has regulated production environments, regional variance, and independently owned services.

**Question:** What GitOps rules would be centrally enforced, which would be configurable, and how would you measure reconciliation reliability, change safety, auditability, and team autonomy?

---

## 16. Flux Sources, Kustomizations & Helm Releases

### Q16.1 [S] — Source Authentication & Rotation
**How would you configure and rotate credentials for Git, OCI, and Helm sources while minimizing the blast radius of a compromised credential?**
- Consider read-only deploy keys, short-lived identity where supported, secret ownership, expiry alerts, and redundant access paths.

### Q16.2 [S] (Scenario) — Expired Source Credential
**Scenario:** A deploy key expires and Flux stops receiving new source revisions, but already-running applications remain healthy.

**Question:** How would you detect the incident, restore source access, verify current desired state, and test credential rotation before the next expiry?

### Q16.3 [S] — Kustomization Controls
**How do `path`, `targetNamespace`, `prune`, `dependsOn`, `healthChecks`, `wait`, `timeout`, `suspend`, and reconciliation requests affect a Flux Kustomization?**
- Explain the distinction between ordering, health validation, and deletion behavior.

### Q16.4 [S] — Secret Decryption & Tenant Boundaries
**How should SOPS decryption keys, controller service accounts, repository permissions, source references, and tenant namespaces be scoped?**
- Discuss why access to encrypted Git content and access to the decryption key are both relevant security boundaries.

### Q16.5 [S] (Scenario) — Dependency Not Actually Healthy
**Scenario:** Application resources begin reconciliation even though a lower-level platform component is not yet ready.

**Question:** How would you inspect dependency declarations and health assessment, and what readiness signal should gate the dependent reconciliation?

### Q16.6 [S] — HelmRelease Controls
**How do a Flux `HelmRelease` chart source, values references, install/upgrade remediation, drift detection, dependencies, tests, timeout, and suspension work together?**
- Explain where Helm behavior and Flux controller behavior overlap and where they differ.

### Q16.7 [S] (Scenario) — HelmRelease Retry Loop
**Scenario:** A bad values change causes repeated failed install or upgrade attempts.

**Question:** How would you stop unsafe retries, inspect release/controller status, revert desired state, choose remediation, and verify recovery?

### Q16.8 [L] (Scenario) — Multi-Tenant Flux Layout
**Scenario:** Teams share a Flux control plane but require separate repository permissions, namespaces, and secret scopes.

**Question:** How would you organize sources, service accounts, Kustomizations, HelmReleases, reference permissions, and ownership so one tenant cannot control another tenant's resources?

### Q16.9 [L] (Scenario) — Flux Release Validation
**Scenario:** A chart installs successfully in a test cluster but fails in production because of cluster-specific CRDs, policies, capacity, or values.

**Question:** What pre-promotion validation, dependency health checks, rollback evidence, and environment-specific tests would you require?

### Q16.10 [A] (Scenario) — Source and Reconciliation Governance
**Scenario:** Multiple teams operate Flux sources and reconciliations across a regulated fleet.

**Question:** How would you govern credentials, source provenance, revision pinning, dependency ordering, pruning, manual intervention, and audit evidence?

---
## 17. Terraform Fundamentals & State

### Q17.1 [J] — HCL, Providers & Resources
**What are HCL, providers, resources, data sources, variables, locals, and outputs in Terraform?**

### Q17.2 [M] — Plan & Apply
**What happens during `terraform init`, `validate`, `plan`, and `apply`, and what kinds of problems can each step detect?**
- Distinguish syntax/type validation, provider planning, policy checks, API operations, and post-apply verification.

### Q17.3 [S] — State & Resource Identity
**Why does Terraform maintain state, how does it map configuration addresses to real objects, and what can go wrong if state is lost or stale?**
- Explain the one-to-one binding expectation and why a configuration rename does not necessarily rename the underlying cloud object.

### Q17.4 [S] — Remote State & Locking
**How do remote state, access controls, backups, encryption, and state locking support safe collaboration?**
- Explain that locking depends on backend support and is not a substitute for clear pipeline ownership or least-privilege access.

### Q17.5 [S] — Saved Plans & Review
**When should a pipeline create and apply a saved plan, and what must be considered about its freshness, integrity, access, and sensitive contents?**
- Explain why a stale plan may be unsafe and why plan files should be treated as sensitive artifacts.

### Q17.6 [S] — Drift & Reconciliation
**How does Terraform detect drift, and how should a team decide whether to change configuration, accept a legitimate external change, or restore the declared configuration?**
- Distinguish refresh/observation from applying a plan that changes real infrastructure.

### Q17.7 [S] (Scenario) — Resource Rename Plans Destruction
**Scenario:** A Terraform resource block is renamed, and the plan proposes destroying and recreating a production database.

**Question:** How would you determine whether this is a state-address refactor and preserve the existing object safely?
- Discuss `moved` blocks, state operations, backups, plan review, and how you would verify the intended identity transition.

### Q17.8 [S] (Scenario) — Concurrent Applies
**Scenario:** Two pipelines attempt to modify the same state at the same time.

**Question:** How would backend locking, pipeline serialization, cancellation handling, and apply identity prevent unsafe concurrent writes?

### Q17.9 [S] (Scenario) — Partial Apply Failure
**Scenario:** An apply creates several resources, then fails before all dependent resources finish.

**Question:** How would you inspect the state and actual infrastructure, refresh and plan the next operation, and avoid blindly rerunning or manually editing state?

### Q17.10 [S] — State Refactoring & Import
**How do `import`, `moved`, and `removed` blocks support resource adoption and refactoring, and when are CLI state operations still relevant?**
- Explain how removing a resource from state differs from destroying the real object.

### Q17.11 [S] (Scenario) — Stale Lock
**Scenario:** A pipeline crashed and a lock remains, but you cannot immediately prove whether another apply is still running.

**Question:** What evidence and recovery steps are required before considering a force-unlock?
- Explain why force-unlocking an active operation can create concurrent writers and corrupt state.

### Q17.12 [S] — Sensitive Values
**What does Terraform's `sensitive` marking redact, and what additional controls are required for state files, saved plans, logs, and backend access?**
- Distinguish hiding CLI output from preventing a value from being stored in state.

### Q17.13 [S] (Scenario) — Secret in State
**Scenario:** A secret was removed from the configuration, but it remains in Terraform state and a saved plan artifact.

**Question:** How would you rotate it, remove unnecessary copies where possible, secure retained history, and prevent future exposure?

### Q17.14 [L] (Scenario) — State and Pipeline Operating Model
**Scenario:** Multiple teams provision shared and application-owned infrastructure through different pipelines.

**Question:** How would you set state boundaries, ownership, backend controls, apply identity, plan review, break-glass procedures, and recovery drills?

### Q17.15 [A] (Scenario) — Enterprise Terraform Governance
**Scenario:** The organization has many state files, providers, cloud accounts, and teams with different criticality.

**Question:** What baseline controls and risk-tiered exceptions would you establish, and how would you measure whether they reduce destructive changes and recovery time?

---

## 18. Terraform Language, Modules & Delivery

### Q18.1 [S] — Expressions & Collections
**How do Terraform expressions, type constraints, collection transformations, conditionals, and dynamic blocks work, and when do dynamic blocks reduce rather than increase clarity?**

### Q18.2 [S] — `count` vs `for_each`
**How do `count` and `for_each` differ in resource identity, and why can list reordering cause unintended changes when `count` is used?**
- Discuss stable keys, address changes, migration strategy, and how to read the resulting plan.

### Q18.3 [S] — Dependency Graph
**How does Terraform infer dependencies from references, when is `depends_on` warranted, and how can unnecessary explicit dependencies reduce concurrency?**
- Explain unknown values during planning and why dependency ordering should represent a real requirement.

### Q18.4 [S] — Provider Configuration & Pinning
**How do required-provider constraints, provider aliases, and `.terraform.lock.hcl` work together?**
- Distinguish allowed version ranges from the selected provider version recorded in the lock file.

### Q18.5 [S] — Lifecycle Meta-Arguments
**How do `create_before_destroy`, `prevent_destroy`, `ignore_changes`, preconditions, and postconditions affect a Terraform lifecycle?**
- Explain limitations: lifecycle controls are not substitutes for backups, provider-aware migration, and destructive-plan review.

### Q18.6 [S] — Module Contracts
**What makes a Terraform module's input and output contract stable, testable, and useful to consumers?**
- Discuss composition, sensible defaults, optional features, provider ownership, semantic versioning, and avoiding unbounded configuration surfaces.

### Q18.7 [S] (Scenario) — Universal Module Request
**Scenario:** Leadership wants one generic module for every application, database, network, and cluster resource.

**Question:** How would you balance reuse with provider-specific needs and avoid creating a module that is difficult to understand or safely evolve?

### Q18.8 [S] — Environment Configuration
**How should module code, environment-specific values, state boundaries, and provider configurations be organized across development, staging, and production?**
- Compare Terraform workspaces with separate configurations or directories, considering access boundaries and blast radius rather than prescribing one layout universally.

### Q18.9 [S] — Module & Provider Testing
**What should formatting, validation, static analysis, plan assertions, native Terraform tests, integration tests, upgrade tests, and destruction/cleanup tests verify?**

### Q18.10 [S] (Scenario) — Provider Upgrade Changes Defaults
**Scenario:** A provider upgrade changes defaults or diff behavior across many resources.

**Question:** How would constraints, lock files, representative plans, staged rollout, regression tests, and rollback of the provider version reduce risk?

### Q18.11 [S] — Identity & Infrastructure Secrets
**How should CI obtain cloud credentials, and why are workload identity federation and short-lived credentials generally preferable to long-lived secrets?**
- Consider the trust relationship, token audience, permissions, audit evidence, and resources that cannot yet use federated identity.

### Q18.12 [S] (Scenario) — Secret Across Delivery Systems
**Scenario:** A secret was removed from Git but may remain in Terraform state, saved plan files, Flux source artifacts, rendered manifests, and running Pods.

**Question:** How would you identify exposure paths, rotate the credential, remove avoidable copies, and close the design gap?

### Q18.13 [L] (Scenario) — Module Portfolio
**Scenario:** Multiple teams publish modules with different quality, versioning, provider requirements, and support expectations.

**Question:** How would you define module ownership, compatibility, release process, tests, deprecation, and emergency patch policy?

### Q18.14 [A] (Scenario) — Infrastructure Delivery Governance
**Scenario:** Terraform changes affect shared networking, identity, cluster foundations, and application-specific services.

**Question:** How would you apply risk-based plan policies, separate duties, federated identity, state isolation, provider controls, and audit requirements without making routine delivery unnecessarily slow?

---

## 19. Kubernetes Application Debugging

### Q19.1 [S] — A Repeatable Diagnostic Sequence
**When a Kubernetes workload is unhealthy, what sequence of checks helps you identify the failing layer before changing configuration?**
- Start with desired/live workload state, events, Pod conditions, container state, current and previous logs, scheduling, dependencies, network path, and recent changes.
- Explain how you preserve evidence before restarting or deleting resources.

### Q19.2 [S] — Failure States
**How would you distinguish and investigate `Pending`, `CrashLoopBackOff`, `ImagePullBackOff`, `ErrImagePull`, `OOMKilled`, readiness failure, eviction, and `Unschedulable`?**
- Explain that some labels describe a Pod phase while others describe a container waiting reason or termination reason.

### Q19.3 [S] — Diagnostic Access
**When would you use `kubectl describe`, logs with `--previous`, `exec`, ephemeral debug containers, port forwarding, or temporary diagnostic Pods?**
- Consider production access controls, minimal images without shells, sensitive output, and the risk of changing the system while diagnosing it.

### Q19.4 [S] — Network Triage
**How would you isolate whether a failed request is caused by DNS, routing, NetworkPolicy, TLS, Service configuration, application listening port, or a downstream dependency?**
- Describe tests from the caller's network context and correlate them with Service/EndpointSlice state and controller logs.

### Q19.5 [S] (Scenario) — CrashLoopBackOff
**Scenario:** A container exits repeatedly, but the current logs show little information.

**Question:** What would you inspect next, and how would you distinguish an application crash from probe failure, OOM termination, bad command/arguments, unavailable configuration, or dependency failure?
- Include previous-container logs, exit code/reason, events, mounted files, runtime arguments, resource limits, and recent rollout changes.

### Q19.6 [S] (Scenario) — Pending Despite Healthy Nodes
**Scenario:** A Pod remains Pending even though nodes are Ready and average cluster utilization is low.

**Question:** How would you identify the exact scheduling constraint and decide whether to change the Pod or add capacity?

### Q19.7 [L] (Scenario) — Repeated Production Incident
**Scenario:** A Kubernetes incident has occurred three times, each time resolved by manually restarting a workload.

**Question:** How would you lead the investigation from mitigation through evidence collection, root-cause analysis, corrective action, and prevention?
- Separate a proximate trigger from the underlying design weakness and define how the fix will be verified.

### Q19.8 [A] (Scenario) — Enterprise Troubleshooting Standards
**Scenario:** Teams use inconsistent diagnostics and often delete Pods before collecting evidence.

**Question:** What access model, runbooks, telemetry, incident records, and learning loop would you establish, and which outcomes would demonstrate improvement?

---

## 20. .NET on Kubernetes

### Q20.1 [S] — ASP.NET Core Health Endpoints
**How would you design ASP.NET Core health endpoints for startup, readiness, and liveness, and how should they map to Kubernetes probes?**
- Explain why the correct health semantics depend on the application and why calling every downstream dependency from every probe can amplify an outage.

### Q20.2 [S] — Graceful Shutdown
**How do Kubernetes termination, `SIGTERM`, the .NET Generic Host, Kestrel, cancellation tokens, and the Pod termination grace period interact?**
- Consider draining active HTTP requests, stopping background work, cancellation timeouts, and the difference between best-effort shutdown and guaranteed completion.

### Q20.3 [S] — Configuration & Secret Reload
**How does ASP.NET Core load configuration from environment variables and mounted files, and what is required for options and open connections to observe a rotated secret?**
- Distinguish file updates, provider reload behavior, `IOptions<T>` versus reload-capable options patterns, and connection-pool credential refresh.

### Q20.4 [S] — Data Protection Keys
**Why does ASP.NET Core Data Protection key persistence matter in a replicated deployment, and how would you protect and rotate shared key material?**
- Consider cookies or tokens protected by one replica and later read by another, encryption at rest, access scope, and key lifetime.

### Q20.5 [S] — Logs, Metrics & Traces
**How would you configure `ILogger`, OpenTelemetry, and correlation metadata so application logs and traces can be joined to a Pod, image, and deployment revision?**

### Q20.6 [S] — EF Core Schema Migrations
**Why can running EF Core migrations independently from every application replica be unsafe, and what are the alternatives?**
- Discuss controlled migration jobs, serialization, expand/contract changes, readiness gates, and compatibility between old and new application versions.

### Q20.7 [S] — Background Services
**How should a .NET `BackgroundService` respond to cancellation and termination while processing a message or job?**
- Consider idempotency, lock/lease renewal, visibility timeout, checkpoints, bounded shutdown, and recovery after forced termination.

### Q20.8 [S] — Container Memory Behavior
**How would you investigate .NET GC and allocation behavior when Kubernetes memory limits or CPU limits change?**
- Compare runtime counters, GC heap/committed memory, container/cgroup usage, peak RSS, throttling, and `OOMKilled` evidence; avoid drawing conclusions from a single metric.

### Q20.9 [S] (Scenario) — Cookies Fail Across Replicas
**Scenario:** Users experience intermittent authentication-cookie failures after requests start landing on different replicas.

**Question:** How would you investigate Data Protection key-ring persistence, application identity, key protection, and rollout history?

### Q20.10 [S] (Scenario) — Requests Lost During Rollout
**Scenario:** Kestrel logs show interrupted requests when Kubernetes terminates Pods during deployment.

**Question:** How would you coordinate readiness, endpoint removal, connection draining, .NET host shutdown, worker cancellation, and the termination grace period?

### Q20.11 [L] (Scenario) — .NET Workload Baseline
**Scenario:** The platform team supports HTTP APIs and background workers built on multiple .NET versions.

**Question:** What would you standardize for probes, configuration, secret rotation, graceful shutdown, resource sizing, Data Protection, migrations, and telemetry?

---

## 21. Platform Engineering, Multi-Cluster & Governance

### Q21.1 [S] — Golden Paths
**What is a golden-path service template, and how can it improve delivery without forcing every team into an identical architecture?**
- Identify which defaults should be opinionated, which capabilities should be composable, and how a team requests an exception.

### Q21.2 [S] — Self-Service Platform
**Which platform capabilities let application teams provision environments and deploy safely without waiting on a central team for every change?**
- Consider service templates, namespace onboarding, workload identity, secret delivery, standard charts, GitOps promotion, observability, and support boundaries.

### Q21.3 [S] — Cluster Fleet Architecture
**How would you decide between shared and dedicated clusters, and how would you manage fleet inventory, cluster registration, regional overlays, and lifecycle?**
- Consider trust boundaries, failure domains, regulatory constraints, utilization, operational burden, and differences that are intentional rather than drift.

### Q21.4 [S] — Repository Architecture
**How would you organize application source, chart/module source, cluster configuration, and environment desired-state repositories?**
- Compare monorepo and multi-repository patterns in terms of ownership, promotion, access, change coupling, discoverability, and rollback.

### Q21.5 [S] — Identity & Access Boundaries
**How would you separate identities and privileges used by developers, CI, Terraform, Flux controllers, Kubernetes workloads, and cluster administrators?**
- Include short-lived credentials, least privilege, break-glass access, and auditability.

### Q21.6 [S] — Platform Metrics
**How would you measure platform performance across delivery speed, reliability, security, cost, developer experience, and adoption?**
- Distinguish activity metrics from outcomes and explain how to avoid optimizing one metric at the expense of service reliability or developer autonomy.

### Q21.7 [S] (Scenario) — Central Team Is a Bottleneck
**Scenario:** Terraform can provision infrastructure reliably, but application teams wait several days for a central platform team to deploy a routine service change.

**Question:** What self-service, guardrail, documentation, ownership, or automation capabilities are missing, and how would you safely transfer responsibility?

### Q21.8 [S] (Scenario) — Shared Baseline Breaks the Fleet
**Scenario:** A shared Flux baseline is promoted to every cluster and a faulty change breaks workloads across regions.

**Question:** How would rollout waves, canary clusters, policy validation, pause conditions, and rollback reduce blast radius?
- Discuss the trade-off between fleet consistency and controlled variance.

### Q21.9 [S] (Scenario) — Unclear Repository Ownership
**Scenario:** Application teams can change Terraform foundations, Helm charts, and production GitOps manifests without clear ownership or approval boundaries.

**Question:** How would you redesign repository permissions, CODEOWNERS/reviews, separation of duties, and emergency changes while avoiding unnecessary approval bottlenecks?

### Q21.10 [L] (Scenario) — Platform Operating Model
**Scenario:** A platform spans infrastructure teams, runtime teams, security, SRE, and product teams.

**Question:** How would you define the platform's product boundary, supported interfaces, service ownership, support model, exception process, and roadmap?
- Explain which outcomes would prove that the platform creates value instead of merely adding another layer of tools.

### Q21.11 [L] (Scenario) — Multi-Region Migration
**Scenario:** Legacy services must move to a standardized multi-cluster platform while retaining service availability and meeting different data-residency requirements.

**Question:** How would you assess workload readiness, choose rehost/replatform/refactor paths, sequence migration waves, manage coexistence, and prove rollback/recovery?

### Q21.12 [L] (Scenario) — Kubernetes vs Managed Hosting
**Scenario:** A small team proposes Kubernetes for a new workload, citing portability as the main benefit.

**Question:** What evidence would you require before choosing Kubernetes over simpler managed hosting or a platform-as-a-service option?
- Compare workload needs, operational maturity, compliance, portability requirements, time-to-market, reliability, and total lifecycle cost.

### Q21.13 [L] (Scenario) — Shared Cluster Noisy Neighbor
**Scenario:** One tenant repeatedly consumes shared capacity and degrades other teams' workloads.

**Question:** How would you combine requests, limits, quota, priority, node pools, cost attribution, workload scheduling, and tenant communication to control the problem?

### Q21.14 [L] (Scenario) — Control-Plane Ownership Model
**Scenario:** Terraform manages cloud and cluster foundations, Flux manages cluster configuration, Helm packages applications, and Kubernetes controllers manage runtime state—but ownership overlaps at namespace and add-on boundaries.

**Question:** How would you map resource ownership, automate conflict detection, and migrate existing resources to clear ownership with minimal disruption?

### Q21.15 [A] (Scenario) — Enterprise Platform Strategy
**Scenario:** An enterprise has acquired new business units, each with different cloud providers, delivery practices, compliance obligations, and platform maturity.

**Question:** What should be standardized across the enterprise, what should remain intentionally different, and how would you govern migration, exceptions, cost, risk, reliability, and developer experience over time?

---

## 22. Reliability, Performance & Disaster Recovery

### Q22.1 [S] — Failure-Mode Analysis
**How would you perform failure-mode analysis for a Kubernetes platform, and how would you prioritize scenarios by likelihood, impact, detectability, and recovery cost?**

### Q22.2 [S] — Failure Domains
**How do node, zone, region, control-plane, registry, Git, identity, DNS, and network failures affect workload availability and recovery?**
- Identify hidden shared dependencies that can defeat an otherwise redundant design.

### Q22.3 [S] — Upgrade Reliability
**How would you sequence Kubernetes, node images, CNI/DNS/ingress add-ons, CRDs/operators, Helm charts, Flux, Terraform providers, and application upgrades?**
- Consider version-skew support, compatibility matrices, maintenance windows, rollback limitations, and staged validation.

### Q22.4 [S] — Registry & Git Outage
**If Git or an OCI registry becomes unavailable while a cluster is healthy, what continues running and which deployment or recovery operations become impaired?**
- Discuss already-running containers, cached images, source artifact availability, controller behavior, and the need to test recovery from the outage.

### Q22.5 [S] — Observability & SLOs
**How would you choose platform and application SLIs/SLOs and correlate telemetry with image digest, chart version, Git revision, Terraform run, and reconciliation status?**
- Balance diagnostic value against telemetry volume, cardinality, retention, and sensitive-data exposure.

### Q22.6 [S] (Scenario) — Hidden Single Point of Failure
**Scenario:** A multi-zone platform fails when one shared outbound network component or identity service becomes unavailable.

**Question:** How would you identify hidden single points of failure and decide which dependencies need redundancy, fallback behavior, or reduced reliance?

### Q22.7 [S] (Scenario) — Slow Image Pulls
**Scenario:** New Pods take several minutes to start because large images are pulled from a distant registry during a rollout.

**Question:** How would you measure image-pull contribution to recovery time and improve image size, registry locality, caching, capacity buffer, and deployment pacing?

### Q22.8 [S] — Disaster Recovery Architecture
**How would you combine Terraform rebuilds, Git/OCI configuration recovery, cluster bootstrap, secret/key recovery, persistent-data restore, and external dependency restoration into a tested disaster-recovery plan?**
- Define recovery order and ownership as well as recovery time objective (RTO) and recovery point objective (RPO).

### Q22.9 [S] (Scenario) — Rebuild After Regional Loss
**Scenario:** A region is unavailable, and the recovery region has infrastructure definitions but stale secrets, incomplete data backups, and unverified cluster bootstrap.

**Question:** How would you recover safely, verify data integrity, redirect traffic, and prove the target RTO/RPO?

### Q22.10 [L] (Scenario) — Reliability Test Program
**Scenario:** The platform passes ordinary deployment tests but has never exercised node drain, zone loss, registry outage, secret rotation failure, or GitOps controller recovery.

**Question:** How would you build a staged resilience-testing program, define abort criteria, and convert findings into owned remediation work?

### Q22.11 [A] (Scenario) — Enterprise Recovery Governance
**Scenario:** Business services have different criticality, regulatory requirements, data durability needs, and recovery budgets.

**Question:** How would you tier RTO/RPO requirements, establish evidence and testing cadence, manage exceptions, and measure actual recovery readiness?

---

## 23. Anti-Patterns & Common Failure States

### Q23.1 [J] — Mutable Image Tags
**Why can deploying a mutable image tag such as `latest` reduce reproducibility, and when could a moving tag still be acceptable in a non-production workflow?**

### Q23.2 [M] — Unreviewed Production Changes
**Why can a manual production `kubectl` change become an anti-pattern in a GitOps environment, and how should break-glass changes be handled instead?**

### Q23.3 [M] — Committed Secrets
**Why is removing a secret from the latest Git commit insufficient after exposure, and what response should follow?**

### Q23.4 [M] — Missing Resource Requirements
**What risks result from missing or unrealistic resource requests and limits, and why is the right policy workload-dependent rather than one universal CPU/memory ratio?**

### Q23.5 [S] — Probe Misuse
**Why can using a liveness probe as readiness, or using an expensive downstream check for liveness, worsen an incident?**

### Q23.6 [S] — Over-Generalized Charts & Modules
**What warning signs indicate that a shared Helm chart or Terraform module has become too generic, tightly coupled, or hard to upgrade?**

### Q23.7 [S] — Competing Reconcilers
**What symptoms suggest that multiple tools own the same resource, and how would you safely remove conflicting ownership?**

### Q23.8 [S] — Coupled Delivery Pipelines
**Why can coupling every application deployment to a full infrastructure apply increase risk or slow delivery, and when is an explicit infrastructure dependency necessary?**

### Q23.9 [S] — Unsafe Assumptions About Availability
**Why are the absence of a PodDisruptionBudget, topology spread constraint, anti-affinity rule, health endpoint, or Terraform `prevent_destroy` setting not automatically defects in every workload?**
- Ask what failure mode the control is meant to prevent, what other control already exists, and what evidence supports the decision.

### Q23.10 [L] (Scenario) — Prioritizing Anti-Pattern Remediation
**Scenario:** An audit finds mutable tags, broad RBAC, missing resource requests, manual deployments, untested backups, and duplicated resource ownership across many teams.

**Question:** How would you prioritize remediation by exploitability, blast radius, business impact, change risk, and time to reduce exposure?
- Define measurable exit criteria and avoid relying solely on a compliance checklist.

---

## 24. Code Reading & Debugging

For each snippet, ask the candidate to identify what can be concluded from the snippet, what depends on surrounding configuration, how to prove the issue, and what change would address the demonstrated risk. Do not assume an omitted field is automatically a defect if the snippet is intentionally incomplete.

### Q24.1 [S] (Code) — Pod Resources & Image Identity
**What operational risks exist in this Pod spec, and which are definite versus context-dependent?**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: sample
spec:
  containers:
    - name: app
      image: example.invalid/myapp:latest
```

- Discuss mutable tag identity and missing resource requirements; explain the consequences without assuming the Pod must fail to schedule.

### Q24.2 [S] (Code) — Probe Semantics
**What failure modes might result from this probe design, and what additional context is needed before changing it?**

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: http
  initialDelaySeconds: 5
  periodSeconds: 5
```

- Consider whether `/health` exists, application startup time, readiness requirements, and whether the endpoint detects a truly unrecoverable process condition.

### Q24.3 [S] (Code) — Kubernetes Secret Encoding
**What does this Secret manifest reveal, and what security protections cannot be inferred from it?**

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-credentials
type: Opaque
data:
  password: c2VjcmV0MTIz
```

- Discuss base64 encoding, Git exposure, RBAC, encryption-at-rest configuration, audit access, and rotation. Do not treat base64 as encryption.

### Q24.4 [S] (Code) — Pod Security Context
**Which security controls are unspecified here, and how would you choose suitable settings for the application?**

```yaml
securityContext: {}
```

- Consider `runAsNonRoot`, `allowPrivilegeEscalation`, capabilities, seccomp, writable paths, and compatibility requirements.

### Q24.5 [S] (Code) — Resource Requirements in Helm
**What risks does this chart fragment leave unresolved, and how would a chart make resource requirements explicit without hard-coding one size for every workload?**

```yaml
# templates/deployment.yaml
resources: {}
```

- Consider safe defaults, schema validation, environment-specific values, and policy enforcement.

### Q24.6 [S] (Code) — Flux Pruning
**What lifecycle behavior follows from this Flux configuration, and what else must be checked before changing it?**

```yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: app
  namespace: flux-system
spec:
  interval: 5m
  path: ./clusters/prod/app
  prune: false
  sourceRef:
    kind: GitRepository
    name: platform
```

- Explain orphan risk when resources are removed from the source; do not assume that enabling prune is always safe without checking inventory and ownership.

### Q24.7 [S] (Code) — Terraform Instance Identity
**Why might this resource declaration lead to unexpected replacements when the input list changes, and what alternative could preserve stable identity?**

```hcl
resource "aws_instance" "web" {
  count = length(var.instances)
  # Instance arguments omitted for focus
}
```

- Discuss index-based addresses and when a map/set with stable `for_each` keys is preferable.

### Q24.8 [S] (Code) — Provider Version Selection
**What version-management information is missing from this configuration, and how would the pipeline make provider selection reproducible?**

```hcl
terraform {
  required_providers {
    aws = {
      source = "hashicorp/aws"
    }
  }
}
```

- Discuss version constraints and the committed dependency lock file; explain their different purposes.

### Q24.9 [S] (Code) — Terraform Sensitive Output
**What does the output expose, and what would marking it sensitive change or fail to change?**

```hcl
output "db_password" {
  value = aws_db_instance.main.password
}
```

- Explain output redaction versus state/plan storage and access control. Prefer secret references or write-only/ephemeral mechanisms when supported by the resource and Terraform version.

### Q24.10 [S] (Code) — .NET HTTP Client Lifetime
**What risk can arise from constructing an `HttpClient` per call, and what alternatives suit a long-running ASP.NET Core service?**

```csharp
public async Task CallAsync(Uri uri)
{
    using var client = new HttpClient();
    using var response = await client.GetAsync(uri);
    response.EnsureSuccessStatusCode();
}
```

- Consider connection reuse, DNS refresh behavior, `IHttpClientFactory`, and whether a long-lived client with an appropriate handler lifetime is suitable.

### Q24.11 [S] (Code) — Missing Cancellation
**What lifecycle and resource-management consideration is omitted here, and how should the calling API expose cancellation?**

```csharp
public Task<Data?> GetDataAsync(Uri uri)
{
    return _httpClient.GetFromJsonAsync<Data>(uri);
}
```

- Discuss `CancellationToken`, request timeouts, disposal of owned resources, and how a caller should handle non-success responses and deserialization failure.

### Q24.12 [S] (Code) — EF Core Migration at Startup
**Why can migration logic in each application replica be risky, and how would you design schema changes for rolling deployments?**

```csharp
public void Configure(IApplicationBuilder app)
{
    using var scope = app.ApplicationServices.CreateScope();
    var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    db.Database.Migrate();
}
```

- Consider concurrent startup, permissions, migration locking, deployment ordering, expand/contract strategy, and controlled migration jobs.

### Q24.13 [S] (Code) — Data Protection Persistence
**What cross-replica behavior should be verified in this setup, and how would shared key storage be protected?**

```csharp
services.AddDataProtection();
```

- Explain that actual key persistence depends on the hosting environment; test whether replicas share a durable key ring and compatible application identity.

### Q24.14 [S] (Code) — Terraform Backend Assumptions
**What should an interviewer ask before judging the backend configuration below as suitable or unsuitable?**

```hcl
terraform {
  backend "local" {}
}
```

- Discuss collaboration, durability, access control, automation, and locking needs. A local backend can be reasonable for isolated experimentation but is usually unsuitable for shared production state.

### Q24.15 [S] (Code) — Missing Deletion Safeguard
**What risk does this resource declaration present, and why is adding `prevent_destroy` alone not a complete safety strategy?**

```hcl
resource "aws_db_instance" "main" {
  # Database settings omitted for focus
}
```

- Discuss data classification, backups, restore evidence, protected plans, lifecycle constraints, and provider-specific deletion safeguards.

---

## 25. Scenario-Based Interviews

Use these as long-form 20–40 minute interview conversations. Ask the candidate to state assumptions, prioritize mitigation, explain evidence, compare alternatives, and identify how they would prove that the fix worked. Avoid expecting a single memorized answer where context matters.

### Q25.1 [S] (Scenario) — Production Pod Crash Loop
**Scenario:** A service enters `CrashLoopBackOff` shortly after a release. The current logs are inconclusive and the restart count is increasing.

**Question:** Lead the diagnosis and mitigation from first evidence to verified recovery.
- What would you inspect before restarting or deleting the Pod?
- How would you distinguish an application crash, probe failure, OOM termination, bad configuration, missing dependency, and image/command issue?
- What follow-up change would prevent recurrence without merely suppressing the symptom?

### Q25.2 [S] (Scenario) — Pending Workload
**Scenario:** A critical Pod remains Pending during a traffic increase, although nodes are Ready and average CPU utilization is low.

**Question:** Determine whether the blocker is scheduling constraints, capacity shape, quota, storage, or autoscaler behavior and choose a safe response.
- Which events, requests, taints, affinity, topology constraints, PVC events, and allocatable values would you inspect?
- How would you distinguish a genuine capacity shortage from a constraint that prevents an otherwise feasible placement?

### Q25.3 [S] (Scenario) — Memory Incident
**Scenario:** A .NET container is repeatedly OOMKilled despite dashboards showing normal average memory.

**Question:** Build a diagnosis using peaks, GC/runtime behavior, container limits, node signals, and workload timing; then define a verification plan for the fix.

### Q25.4 [S] (Scenario) — Service Returns 503
**Scenario:** Pods appear Running, but users receive 503 responses through an Ingress or Gateway.

**Question:** Trace the request path and identify the evidence needed at each layer, from the public route through Service endpoints to application readiness and dependency health.

### Q25.5 [S] (Scenario) — Rolling Update Stalls
**Scenario:** A Deployment has old and new replicas, but rollout status never completes.

**Question:** Diagnose readiness, surge/unavailable settings, resource quota, placement, image pull time, and application startup; recommend a safe mitigation and regression test.

### Q25.6 [S] (Scenario) — Autoscaling Overloads the Database
**Scenario:** HPA increases API replicas during a spike, causing connection exhaustion and a wider outage.

**Question:** Redesign scaling and backpressure so additional compute does not overload the limiting downstream resource.
- Include connection-pool sizing, concurrency limits, queueing, load shedding, and a load test that proves the change.

### Q25.7 [S] (Scenario) — Slow Image Delivery
**Scenario:** A release is approved, but image pulls take several minutes and rollout capacity falls below the service's availability objective.

**Question:** Quantify pull versus startup time, improve artifact size and registry locality, and define a capacity strategy that does not depend on an unverified cache assumption.

### Q25.8 [S] (Scenario) — Helm Upgrade Breaks a Workload
**Scenario:** A new chart renders valid manifests but changes an immutable field or a stateful workload property.

**Question:** Decide whether to revise the chart, stage a replacement, or migrate the workload; include data protection, Helm ownership, outage tolerance, and rollback constraints.

### Q25.9 [S] (Scenario) — Database Migration Blocks Rollback
**Scenario:** A release's database migration completed, but the application release must be rolled back due to elevated errors.

**Question:** How would you recover service without assuming the schema can be reverted automatically?
- Discuss compatibility windows, expand/contract migrations, feature flags, forward fixes, and criteria for a data-restoring rollback.

### Q25.10 [S] (Scenario) — Flux Reverts Incident Fix
**Scenario:** An emergency `kubectl` change restores service, but Flux later reverts it and the incident returns.

**Question:** Establish a break-glass workflow, make the desired-state correction auditable, and verify convergence without leaving reconciliation suspended indefinitely.

### Q25.11 [S] (Scenario) — Flux Applies an Old Revision
**Scenario:** The source reports Ready, but the application reconciliation reports an unexpected or stale revision.

**Question:** Trace source artifact revision, path, interval, dependency state, controller status, and live object metadata to find the cause and prove that the intended commit is active.

### Q25.12 [S] (Scenario) — Unexpected GitOps Pruning
**Scenario:** A source refactor unexpectedly deletes a production resource managed by Flux.

**Question:** Recover the resource if possible, reconstruct how it entered the prunable inventory, and introduce review and staged validation that reduce future accidental deletion.

### Q25.13 [S] (Scenario) — HelmRelease Reconciliation Loop
**Scenario:** A bad values change causes repeated HelmRelease failures and retries.

**Question:** Choose between reverting Git, suspending reconciliation temporarily, changing remediation behavior, and recovering the Helm release; define the safe order and post-recovery checks.

### Q25.14 [S] (Scenario) — Git Credential Expiry
**Scenario:** A Flux source credential expires across several production clusters while existing workloads remain up.

**Question:** Restore source synchronization, assess the risk of stale desired state, and improve credential expiry alerting, rotation, and blast-radius controls.

### Q25.15 [S] (Scenario) — Terraform Plans Database Recreation
**Scenario:** A harmless-looking refactor causes Terraform to plan replacement of a production database.

**Question:** Verify resource identity and provider diff behavior, use a safe address migration if appropriate, and establish the evidence required before any destructive change can proceed.

### Q25.16 [S] (Scenario) — Terraform Partial Apply
**Scenario:** A Terraform apply failed halfway through and a dependent system is only partially provisioned.

**Question:** Reconstruct actual versus recorded state, create the next safe plan, and determine whether manual recovery, import, replacement, or a controlled retry is required.

### Q25.17 [S] (Scenario) — Suspected Stale Terraform Lock
**Scenario:** A state lock remains after a pipeline crash, and a second pipeline is waiting to apply.

**Question:** How would you prove whether the original writer has stopped, protect state, recover the lock safely if appropriate, and prevent a repeat?

### Q25.18 [S] (Scenario) — Secret Exposure Across Tooling
**Scenario:** A secret was deleted from Git but may persist in history, Flux artifacts, rendered manifests, Terraform state, saved plans, logs, and active workloads.

**Question:** Prioritize containment and rotation, identify copies and consumers, and redesign secret delivery to avoid repeated exposure.

### Q25.19 [S] (Scenario) — Compromised Pod Egress
**Scenario:** A compromised application Pod can contact arbitrary external hosts and reach a cloud metadata endpoint.

**Question:** Contain the incident while preserving evidence, then redesign egress, workload identity, metadata protections, RBAC, and runtime detection.
- State which controls depend on the CNI/cloud implementation and how you would test that they really block the path.

### Q25.20 [S] (Scenario) — Mutable Image Tag After Approval
**Scenario:** Production pulls different image bytes under a tag that passed testing earlier.

**Question:** Rebuild the release chain around immutable identity and verified provenance, and explain how the platform will reject an unapproved artifact at deployment time.

### Q25.21 [S] (Scenario) — Authentication Fails Across Replicas
**Scenario:** ASP.NET Core authentication cookies fail intermittently after a scale-out or rolling deployment.

**Question:** Investigate Data Protection key persistence, application discriminator, storage permissions, rollout timing, and key-ring recovery; define a regression test across replicas.

### Q25.22 [S] (Scenario) — Requests Dropped During Termination
**Scenario:** Users report aborted requests and workers report duplicate messages during rollouts and node drains.

**Question:** Coordinate readiness, endpoint draining, Kestrel/host shutdown, background cancellation, visibility leases, idempotency, and termination grace period, and verify behavior with an actual drain test.

### Q25.23 [S] (Scenario) — Kubernetes Proposed for Portability
**Scenario:** A small team proposes Kubernetes mainly to avoid vendor lock-in, without a clear need for orchestration features.

**Question:** Compare Kubernetes with managed hosting alternatives using measurable requirements, operational maturity, exit cost, reliability, security, and total cost; recommend a decision and revisit criteria.

### Q25.24 [S] (Scenario) — Shared Cluster for All Tenants
**Scenario:** Development, production, and several tenants share one cluster, but one tenant's incident can affect everyone.

**Question:** Select the appropriate boundaries—namespace, node pool, cluster, account, region—based on threat model, reliability, compliance, cost, and team operating capacity.

### Q25.25 [S] (Scenario) — Platform Team Is a Deployment Bottleneck
**Scenario:** Infrastructure is automated but app teams still wait days for the platform team to deploy and make routine configuration changes.

**Question:** Design a self-service path with clear ownership, composable templates, automated checks, production promotion, and support boundaries; define metrics that show whether the bottleneck improved.

### Q25.26 [S] (Scenario) — Shared Baseline Causes Fleet-Wide Failure
**Scenario:** A platform configuration change is reconciled across every cluster and breaks an important shared component.

**Question:** Design progressive fleet delivery, test clusters, rollout waves, health gates, pause/rollback decisions, and regional variance controls.

### Q25.27 [S] (Scenario) — Stateful Migration by Default
**Scenario:** Leadership mandates that all stateful services move into Kubernetes for platform consistency.

**Question:** Challenge the mandate using service-level objectives, operator maturity, backup/restore evidence, data durability, performance, team skills, managed alternatives, and migration cost; define a decision framework.

### Q25.28 [S] (Scenario) — Universal Chart and Module
**Scenario:** Leadership requests one Helm chart and one Terraform module for every application type to maximize standardization.

**Question:** Define a useful common baseline without creating an abstraction that hides critical differences; explain compatibility, versioning, opt-outs, and exception retirement.

### Q25.29 [L] (Scenario) — Legacy Migration with Limited Downtime
**Scenario:** A legacy service must move to the platform while remaining deployable and meeting a strict downtime budget.

**Question:** Plan discovery, rehost/replatform/refactor decisions, data migration, coexistence, traffic cutover, rollback, ownership transfer, and measurable readiness gates.

### Q25.30 [L] (Scenario) — Multi-Region Regulated Platform
**Scenario:** A regulated enterprise needs multiple regions, tenant separation, data residency, shared baselines, and disaster recovery.

**Question:** Design fleet inventory, identity and secrets, policy, regional desired state, staged promotion, data recovery, evidence retention, and tested failover with explicit RTO/RPO targets.

### Q25.31 [L] (Scenario) — Delivery Operating Model Across Teams
**Scenario:** Teams disagree over who owns infrastructure, cluster add-ons, Helm charts, production GitOps manifests, application releases, and incident response.

**Question:** Define the control-plane ownership matrix, repository layout, promotion boundaries, review rules, break-glass process, and metrics for both control and developer autonomy.

### Q25.32 [A] (Scenario) — Enterprise Platform Governance
**Scenario:** An enterprise must govern Kubernetes, Helm, Flux, and Terraform across many teams, legacy systems, acquisitions, and regulatory obligations.

**Question:** What standards would you enforce, what would remain a recommendation, how would exceptions work, and how would you measure outcomes without creating a slow central approval bureaucracy?

### Q25.33 [A] (Scenario) — Choosing the Delivery Platform
**Scenario:** An organization is choosing between Kubernetes-native delivery and simpler managed hosting for a new portfolio of workloads.

**Question:** Define the decision criteria and evidence, compare viable alternatives, sequence adoption, identify reversal/exit costs, and define metrics that will show whether the decision was successful.

### Q25.34 [A] (Scenario) — Global Combined Delivery Model
**Scenario:** Terraform, Helm, Flux, and Kubernetes must support a global enterprise with multiple clouds, clusters, regions, and regulatory boundaries.

**Question:** Design resource ownership, identity and secret boundaries, immutable artifact promotion, policy enforcement, controlled rollout, disaster recovery, auditability, and outcome measurement. Explain the trade-offs and how you would evolve the model safely.
