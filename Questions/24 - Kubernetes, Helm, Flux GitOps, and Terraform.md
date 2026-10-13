# Kubernetes, Helm, Flux GitOps & Terraform — Interview Question Bank

**Purpose:** A curated, interview-ready question bank covering Kubernetes, Helm, Flux GitOps, Terraform, and the combined delivery model for software engineers, senior engineers, technical leads, and software architects. Questions are organized by topic, progress from fundamentals to architect-level reasoning, and include realistic scenario-based questions with structured follow-ups. Main questions are independently understandable; follow-ups explore depth, trade-offs, failure modes, and production implications.

**How to use:** Levels indicate the depth of reasoning expected — [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Questions marked **(Scenario)** describe a realistic engineering situation. Questions marked **(Code)** include a snippet to read and critique. Short alternatives are optional, more conversational ways to open the same topic. This bank focuses on Kubernetes, Helm, Flux, and Terraform as a combined delivery platform; AWS, Azure, Docker, CI/CD, and OS fundamentals have separate banks, though cross-references are noted where useful.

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

**Q1.1 [J]** What is a Linux process, and what is a signal?

**Q1.2 [J]** What is a container, and how does it differ from a virtual machine?

**Q1.3 [J]** What is an image, and what is a registry?

**Q1.4 [J]** What is HTTP, what is DNS, and what is TLS?

**Q1.5 [M]** What is YAML, and how does it differ from JSON?

**Q1.6 [M]** What is Git, what is a commit, and what is a branch?

**Q1.7 [S]** What is infrastructure as code, and why is it important?

**Q1.8 [S]** What is an immutable artifact, and why does immutability matter?

**Q1.9 [S]** What is observability, and what are logs, metrics, and traces?

**Q1.10 [S]** What is a health check, and why is it important?

**Q1.11 [J]** What is Kubernetes, and what problem does it solve?

**Q1.12 [J]** What is a cluster, and what is a node?

**Q1.13 [J]** What is a control plane, and what is a worker node?

**Q1.14 [M]** What is the API server, and what is etcd?

**Q1.15 [M]** What is the scheduler, and what is the controller manager?

**Q1.16 [S]** What is kubelet, and what is the container runtime?

**Q1.17 [S]** What is declarative desired state, and how does self-healing work?

**Q1.18 [S] (Scenario)** A cluster node becomes unhealthy.

Follow-up questions:

- **Q1.18.1:** How does Kubernetes respond?
- **Q1.18.2:** Which controllers participate in the response?

**Q1.19 [L] (Scenario)** You are designing a Kubernetes cluster for a workload.

Follow-up questions:

- **Q1.19.1:** What would you standardize for cluster topology, node pools, and isolation?
- **Q1.19.2:** How would you handle multi-tenancy?

**Q1.20 [A] (Scenario)** You are governing Kubernetes across an enterprise.

Follow-up questions:

- **Q1.20.1:** What governance would you put in place?
- **Q1.20.2:** How would you measure effectiveness?

---

## 2. Combined Delivery Model & Tool Ownership

**Q2.1 [J]** What is Git as source of truth, and why does it matter?

**Q2.2 [J]** What is Terraform used for, and what is Helm used for?

**Q2.3 [J]** What is Flux used for, and what is Kubernetes used for?

**Q2.4 [M]** How do these tools divide responsibility, and what owns what?

**Q2.5 [M]** What happens when two tools manage the same resource, and why is it a problem?

**Q2.6 [S] (Scenario)** A team uses Terraform to manage Kubernetes resources that Flux also manages.

Follow-up questions:

- **Q2.6.1:** How would you resolve the ownership conflict?
- **Q2.6.2:** What would you change to prevent recurrence?

**Q2.7 [S] (Scenario)** A team wants one tool to do everything.

Follow-up questions:

- **Q2.7.1:** What problems does this create?
- **Q2.7.2:** What would you recommend instead?

**Q2.8 [S]** What does Terraform provision, what does Flux reconcile, what does Helm define, and what does Git record?

**Q2.9 [S]** What is one authoritative reconciler per resource, and why is it important?

**Q2.10 [L] (Scenario)** You are defining tool ownership boundaries for a platform.

Follow-up questions:

- **Q2.10.1:** What would you standardize across teams?
- **Q2.10.2:** How would you handle teams that need to deviate?

**Q2.11 [L] (Scenario)** You are defining control-plane ownership across a platform.

Follow-up questions:

- **Q2.11.1:** What does each tool control, and what does it not?
- **Q2.11.2:** How would you detect ownership conflicts?

**Q2.12 [A] (Scenario)** You are governing tool ownership across an enterprise.

Follow-up questions:

- **Q2.12.1:** What governance would you put in place?
- **Q2.12.2:** How would you measure compliance?

---

## 3. Kubernetes Architecture & Reconciliation

**Q3.1 [S]** What is spec versus status, and how does it work?

**Q3.2 [S]** What is a controller, and how does it work?

**Q3.3 [S]** What is eventual convergence, and why does it matter?

**Q3.4 [S]** What is resource generation, and what is observed generation?

**Q3.5 [S]** What is a finalizer, and when would you use one?

**Q3.6 [S]** What is a declarative update, and how does it differ from an imperative one?

**Q3.7 [S] (Scenario)** A controller is not reconciling a resource.

Follow-up questions:

- **Q3.7.1:** How would you diagnose?
- **Q3.7.2:** What evidence would you collect first?

**Q3.8 [S]** What is API persistence in etcd, and how does it work?

**Q3.9 [S]** What is optimistic concurrency, and what is a resource version?

**Q3.10 [S]** What is a watch-based controller, and how does it work?

**Q3.11 [S]** What is leader election, and how does it work?

**Q3.12 [S]** What is the admission chain, and how does it work?

**Q3.13 [S]** What is API discovery, and how does it work?

**Q3.14 [S]** What is a Custom Resource Definition, and what is an operator?

**Q3.15 [S] (Scenario)** A CRD upgrade is incompatible with existing custom resources.

Follow-up questions:

- **Q3.15.1:** Which ordering and compatibility checks are needed?
- **Q3.15.2:** What would you change?

**Q3.16 [L] (Scenario)** You are designing a custom controller or operator.

Follow-up questions:

- **Q3.16.1:** What reconciliation model would you use?
- **Q3.16.2:** How would you test the controller?

**Q3.17 [A] (Scenario)** You are governing CRDs and operators across an enterprise.

Follow-up questions:

- **Q3.17.1:** What governance would you put in place?
- **Q3.17.2:** How would you handle lifecycle and deprecation?

---

## 4. Core Kubernetes Objects & Metadata

**Q4.1 [J]** What is a Pod, and what is a container?

**Q4.2 [J]** What is a ReplicaSet, and what is a Deployment?

**Q4.3 [J]** What is a Service, and what is a ConfigMap?

**Q4.4 [M]** What is a Secret, and what is a Namespace?

**Q4.5 [M]** What is a ServiceAccount, and what is an Ingress?

**Q4.6 [S]** What is a Job, what is a CronJob, and what is a DaemonSet?

**Q4.7 [S]** What is a StatefulSet, and how does it differ from a Deployment?

**Q4.8 [J]** What is a name, what is a namespace, what is a label, and what is a selector?

**Q4.9 [M]** What is an annotation, and how does it differ from a label?

**Q4.10 [M]** What is an owner reference, and how does garbage collection work?

**Q4.11 [S] (Scenario)** A Service has no endpoints.

Follow-up questions:

- **Q4.11.1:** Which labels, selectors, and readiness assumptions would you verify?
- **Q4.11.2:** What would you change?

**Q4.12 [S] (Scenario)** A resource is accidentally deleted but should have been protected.

Follow-up questions:

- **Q4.12.1:** How would owner references and finalizers affect the outcome?
- **Q4.12.2:** What would you change to prevent recurrence?

**Q4.13 [L] (Scenario)** You are choosing the correct workload controller for a workload.

Follow-up questions:

- **Q4.13.1:** What factors drive the choice?
- **Q4.13.2:** How would you handle workloads that span multiple controllers?

**Q4.14 [L] (Scenario)** You are designing a labeling and annotation strategy.

Follow-up questions:

- **Q4.14.1:** What would you standardize?
- **Q4.14.2:** How would you enforce the standard?

**Q4.15 [A] (Scenario)** You are standardizing workload patterns across an enterprise.

Follow-up questions:

- **Q4.15.1:** What would you enforce, and what would you recommend?
- **Q4.15.2:** How would you handle teams with unusual needs?

**Q4.16 [A] (Scenario)** You are governing metadata standards across an enterprise.

Follow-up questions:

- **Q4.16.1:** What governance would you put in place?
- **Q4.16.2:** How would you detect drift?

---

## 5. Pods & Lifecycle

**Q5.1 [J]** What is a Pod, and why is it ephemeral?

**Q5.2 [J]** What is an init container, and how does it differ from a regular container?

**Q5.3 [M]** What is a sidecar, and when would you use one?

**Q5.4 [M]** What is restart behavior, and what is the restart policy?

**Q5.5 [S]** What is a shared network namespace, and how does it affect communication?

**Q5.6 [S] (Scenario)** A Pod has multiple containers that need to share data.

Follow-up questions:

- **Q5.6.1:** How would you design the volume sharing?
- **Q5.6.2:** What trade-offs would you consider?

**Q5.7 [S]** What is Pending, Running, Succeeded, Failed, ContainerWaiting, ContainerRunning, and ContainerTerminated?

**Q5.8 [S]** What is graceful termination, and how does it work?

**Q5.9 [S]** What is a `preStop` hook, and when would you use one?

**Q5.10 [S]** What is a termination grace period, and how would you configure it?

**Q5.11 [S] (Scenario)** A Pod is healthy until its node is drained.

Follow-up questions:

- **Q5.11.1:** Which disruption budget, replica placement, and termination behavior determine availability?
- **Q5.11.2:** What would you fix?

**Q5.12 [L] (Scenario)** You are designing a Pod for a production workload.

Follow-up questions:

- **Q5.12.1:** What container composition, probes, and lifecycle settings would you standardize?
- **Q5.12.2:** How would you handle sidecar justification?

**Q5.13 [L] (Scenario)** You are designing Pod lifecycle management.

Follow-up questions:

- **Q5.13.1:** What would you standardize for termination and disruption?
- **Q5.13.2:** How would you test lifecycle behavior?

**Q5.14 [A] (Scenario)** You are governing Pod design across an enterprise.

Follow-up questions:

- **Q5.14.1:** What standards would you set?
- **Q5.14.2:** How would you handle teams that resist?

**Q5.15 [A] (Scenario)** You are governing Pod lifecycle across an enterprise.

Follow-up questions:

- **Q5.15.1:** What would you enforce, and what would you recommend?
- **Q5.15.2:** How would you measure effectiveness?

---

## 6. Deployments, Services & Networking

**Q6.1 [J]** What is a Deployment, and what is a desired replica count?

**Q6.2 [M]** What is a ReplicaSet, and how does it relate to a Deployment?

**Q6.3 [M]** What is a rolling update, and how does it work?

**Q6.4 [S]** What is rollout status, and how would you check it?

**Q6.5 [S]** What is a rollback, and how does it work?

**Q6.6 [S] (Scenario)** A rollout stalls with old and new Pods both present.

Follow-up questions:

- **Q6.6.1:** How would surge, unavailable capacity, readiness, quota, and scheduling constraints explain it?
- **Q6.6.2:** What would you change?

**Q6.7 [S] (Scenario)** A Deployment is running, but its Service has no endpoints.

Follow-up questions:

- **Q6.7.1:** Which labels, selectors, readiness, and namespace assumptions would you verify?
- **Q6.7.2:** What would you fix?

**Q6.8 [J]** What is a Service, what is a ClusterIP, a NodePort, and a LoadBalancer?

**Q6.9 [M]** What is a headless Service, and when would you use one?

**Q6.10 [M]** What is a stable virtual IP, and how does it work?

**Q6.11 [S]** What is label-based endpoint selection, and how does it work?

**Q6.12 [S] (Scenario)** A Service resolves in one namespace but not another.

Follow-up questions:

- **Q6.12.1:** How would Kubernetes DNS names and Network Policies affect the diagnosis?
- **Q6.12.2:** What would you change?

**Q6.13 [S] (Scenario)** An application works through port forwarding but returns 503 through Ingress.

Follow-up questions:

- **Q6.13.1:** Which Service port, target port, readiness, route, and controller logs would you inspect?
- **Q6.13.2:** What would you fix?

**Q6.14 [J]** What is a Pod IP, and what is Service DNS?

**Q6.15 [M]** What is in-cluster communication, and how does it work?

**Q6.16 [M]** What is an Ingress, and how does it route traffic?

**Q6.17 [S]** What is a Network Policy, and how does it work?

**Q6.18 [S] (Scenario)** A Pod can reach some services but not others.

Follow-up questions:

- **Q6.18.1:** How would Network Policies and DNS affect the diagnosis?
- **Q6.18.2:** What would you fix?

**Q6.19 [S]** What is Container Network Interface, kube-proxy, CoreDNS, EndpointSlice, and an Ingress controller?

**Q6.20 [S]** What is Gateway API, and how does it differ from Ingress?

**Q6.21 [S]** What is east-west traffic, north-south traffic, default-deny Network Policy, DNS caching, and DNS failure?

**Q6.22 [S]** What is service mesh adoption criteria, and when would you use one?

**Q6.23 [L] (Scenario)** You are designing Service networking for a workload.

Follow-up questions:

- **Q6.23.1:** What would you standardize?
- **Q6.23.2:** How would you handle teams with unusual needs?

**Q6.24 [L] (Scenario)** You are designing advanced networking for a Kubernetes workload.

Follow-up questions:

- **Q6.24.1:** What topology, policy, and DNS design would you standardize?
- **Q6.24.2:** How would you test the design?

**Q6.25 [A] (Scenario)** You are governing networking across an enterprise.

Follow-up questions:

- **Q6.25.1:** What governance would you put in place?
- **Q6.25.2:** How would you measure compliance?

**Q6.26 [A] (Scenario)** You are governing Service design across an enterprise.

Follow-up questions:

- **Q6.26.1:** What standards would you set?
- **Q6.26.2:** How would you handle teams that resist?

---

## 7. Configuration, Secrets & Health Probes

**Q7.1 [J]** What is a ConfigMap, and what is a Secret?

**Q7.2 [J]** What is an environment variable, and what is a mounted file?

**Q7.3 [M]** How do ConfigMaps and Secrets differ, and when would you use each?

**Q7.4 [M]** What is configuration reload behavior, and how does it work?

**Q7.5 [S]** What is immutable configuration, and why is it important?

**Q7.6 [S] (Scenario)** A configuration change is visible in a ConfigMap but not in the running process.

Follow-up questions:

- **Q7.6.1:** Which mount, environment-variable, reload, and rollout behavior matters?
- **Q7.6.2:** What would you change?

**Q7.7 [S] (Scenario)** A secret is removed from Git history but remains in running Pods.

Follow-up questions:

- **Q7.7.1:** How would you rotate and clean up?
- **Q7.7.2:** What would you change?

**Q7.8 [S]** What is an external secret store, Secret Store CSI Driver, workload identity, trigger-rollout-on-config-change, and secret rotation?

**Q7.9 [S] (Scenario)** A secret mounted as a file rotates, but the .NET options object remains stale.

Follow-up questions:

- **Q7.9.1:** How should configuration reload and connection renewal work?
- **Q7.9.2:** What would you fix?

**Q7.10 [J]** What is a startup probe, a readiness probe, and a liveness probe?

**Q7.11 [M]** How do they differ, and what happens when each fails?

**Q7.12 [M]** What is a safe failure threshold, and how would you set one?

**Q7.13 [S]** What is probe independence, and why does it matter?

**Q7.14 [S] (Scenario)** A liveness probe restarts a slow-starting application continuously.

Follow-up questions:

- **Q7.14.1:** How should startup, readiness, and liveness probes differ?
- **Q7.14.2:** What would you fix?

**Q7.15 [S] (Scenario)** Health probes call a slow downstream service and make all replicas unready during its outage.

Follow-up questions:

- **Q7.15.1:** How should liveness, readiness, and degradation be designed?
- **Q7.15.2:** What would you change?

**Q7.16 [L] (Scenario)** You are designing configuration and secret delivery.

Follow-up questions:

- **Q7.16.1:** What would you standardize for configuration, secrets, and rotation?
- **Q7.16.2:** How would you handle teams with different approaches?

**Q7.17 [L] (Scenario)** You are designing health probes for a workload.

Follow-up questions:

- **Q7.17.1:** What would you standardize for probe timing and independence?
- **Q7.17.2:** How would you test the probes?

**Q7.18 [A] (Scenario)** You are governing secrets across an enterprise.

Follow-up questions:

- **Q7.18.1:** What governance would you put in place?
- **Q7.18.2:** How would you handle regulated workloads?

**Q7.19 [A] (Scenario)** You are standardizing probe design across an enterprise.

Follow-up questions:

- **Q7.19.1:** What would you enforce, and what would you recommend?
- **Q7.19.2:** How would you measure effectiveness?

---

## 8. Resource Management & Scheduling

**Q8.1 [J]** What is a CPU request, and what is a CPU limit?

**Q8.2 [J]** What is a memory request, and what is a memory limit?

**Q8.3 [M]** What is scheduling capacity, and how do requests affect it?

**Q8.4 [M]** What is throttling, and when does it occur?

**Q8.5 [S]** What is out-of-memory termination, and how does it work?

**Q8.6 [S]** What are Quality of Service classes, and how are they determined?

**Q8.7 [S] (Scenario)** A container is repeatedly OOMKilled while average memory looks normal.

Follow-up questions:

- **Q8.7.1:** Which peak usage, limit, runtime, and workload behavior would you investigate?
- **Q8.7.2:** What would you fix?

**Q8.8 [S] (Scenario)** Pods are CPU-throttled despite unused node capacity.

Follow-up questions:

- **Q8.8.1:** How would CPU limits and runtime behavior explain this?
- **Q8.8.2:** What would you change?

**Q8.9 [S]** What is CPU throttling, memory working set, OOM selection, ephemeral-storage limits, node pressure, and eviction?

**Q8.10 [S]** What are container runtime signals, and how do they work?

**Q8.11 [S] (Scenario)** .NET reports the wrong memory behavior after container limits change.

Follow-up questions:

- **Q8.11.1:** Which runtime and Kubernetes memory metrics would you compare?
- **Q8.11.2:** What would you change?

**Q8.12 [S]** What is a resource request, and how does it affect scheduling?

**Q8.13 [S]** What is a node selector, node affinity, pod affinity, and pod anti-affinity?

**Q8.14 [S]** What is a taint, and what is a toleration?

**Q8.15 [S]** What is a topology spread constraint, and how does it work?

**Q8.16 [S]** What is a priority class, and when would you use one?

**Q8.17 [S] (Scenario)** A Pod remains Pending although cluster nodes appear healthy.

Follow-up questions:

- **Q8.17.1:** How would requests, affinity, taints, volume binding, and quotas explain it?
- **Q8.17.2:** What would you change?

**Q8.18 [S]** What is topology-aware placement, hard affinity, preferred affinity, disruption and autoscaler interaction, dedicated node pools, Spot or preemptible nodes, GPU or specialized nodes, and scheduler-extender or custom-scheduler trade-offs?

**Q8.19 [S] (Scenario)** One tenant consumes most shared cluster capacity.

Follow-up questions:

- **Q8.19.1:** Which quotas, priorities, node pools, or dedicated boundaries would you use?
- **Q8.19.2:** What would you change?

**Q8.20 [L] (Scenario)** You are designing resource management for a workload.

Follow-up questions:

- **Q8.20.1:** What request and limit standards would you set?
- **Q8.20.2:** How would you handle runtime-specific behavior?

**Q8.21 [L] (Scenario)** You are designing advanced scheduling for a workload.

Follow-up questions:

- **Q8.21.1:** What placement rules would you standardize?
- **Q8.21.2:** How would you handle multi-tenant clusters?

**Q8.22 [A] (Scenario)** You are governing resource standards across an enterprise.

Follow-up questions:

- **Q8.22.1:** What governance would you put in place?
- **Q8.22.2:** How would you measure compliance?

**Q8.23 [A] (Scenario)** You are governing scheduling across an enterprise.

Follow-up questions:

- **Q8.23.1:** What would you standardize?
- **Q8.23.2:** How would you handle teams with different needs?

---

## 9. Storage & Stateful Workloads

**Q9.1 [J]** What is an ephemeral volume, and what is a PersistentVolume?

**Q9.2 [M]** What is a PersistentVolumeClaim, and what is a StorageClass?

**Q9.3 [M]** What is dynamic provisioning, and how does it work?

**Q9.4 [S]** What are access modes, and how do they differ?

**Q9.5 [S]** What is a reclaim policy, and why does it matter?

**Q9.6 [S]** What is volume expansion, and how does it work?

**Q9.7 [S]** What is a StatefulSet volume claim, and how does it work?

**Q9.8 [S]** What is backup and restore responsibility, and who owns it?

**Q9.9 [S] (Scenario)** A stateful workload is moved into Kubernetes.

Follow-up questions:

- **Q9.9.1:** Which data, recovery, operator, and managed-service trade-offs would you challenge?
- **Q9.9.2:** What would you recommend?

**Q9.10 [L] (Scenario)** You are designing storage for a Kubernetes workload.

Follow-up questions:

- **Q9.10.1:** What provisioner, class, and access mode would you standardize?
- **Q9.10.2:** How would you handle backup and restore?

**Q9.11 [L] (Scenario)** You are designing storage for a stateful workload.

Follow-up questions:

- **Q9.11.1:** How would you handle data, recovery, and operator concerns?
- **Q9.11.2:** How would you test the design?

**Q9.12 [A] (Scenario)** You are governing storage across an enterprise.

Follow-up questions:

- **Q9.12.1:** What governance would you put in place?
- **Q9.12.2:** How would you handle regulated workloads?

---

## 10. Kubernetes Security, Multi-Tenancy & Supply Chain

**Q10.1 [S]** What is a ServiceAccount, an RBAC Role, a ClusterRole, a RoleBinding, and a ClusterRoleBinding?

**Q10.2 [S]** What is a security context, and how does it work?

**Q10.3 [S]** What is running as non-root, and why is it important?

**Q10.4 [S]** What is a read-only root filesystem, and why is it important?

**Q10.5 [S]** What are Linux capabilities, and how would you limit them?

**Q10.6 [S]** What is Pod Security Standards, and how does it work?

**Q10.7 [S] (Scenario)** A Pod uses the default ServiceAccount and can read unrelated secrets.

Follow-up questions:

- **Q10.7.1:** Which RBAC and service-account changes are required?
- **Q10.7.2:** What would you fix?

**Q10.8 [S] (Scenario)** A container runs as root with a writable filesystem and broad capabilities.

Follow-up questions:

- **Q10.8.1:** Which security-context controls would you introduce?
- **Q10.8.2:** What would you change?

**Q10.9 [S]** What is a namespace boundary, an RBAC boundary, Network Policy isolation, ResourceQuota, and LimitRange?

**Q10.10 [S]** What is Pod Security admission, dedicated node boundaries, dedicated cluster boundaries, soft multitenancy, and hard multitenancy?

**Q10.11 [S] (Scenario)** A platform uses one cluster for every environment and tenant.

Follow-up questions:

- **Q10.11.1:** Which isolation, blast-radius, and cost factors determine whether to split it?
- **Q10.11.2:** What would you recommend?

**Q10.12 [S]** What is a minimal base image, a non-root container, image vulnerability scanning, image signing and verification, a Software Bill of Materials, registry trust, admission policies, and build provenance?

**Q10.13 [S] (Scenario)** An image tag is mutated after approval, so production runs unreviewed code.

Follow-up questions:

- **Q10.13.1:** How would digests, signing, and admission verification prevent this?
- **Q10.13.2:** What would you implement?

**Q10.14 [S]** What is admission validation, built-in validating admission policies, OPA Gatekeeper, Kyverno, required labels and ownership, approved registries, resource and security requirements, audit mode, and enforce mode?

**Q10.15 [S] (Scenario)** An admission policy blocks an urgent deployment in production but not staging.

Follow-up questions:

- **Q10.15.1:** How should policy versions and audit-to-enforce rollout work?
- **Q10.15.2:** What would you change?

**Q10.16 [L] (Scenario)** You are designing Kubernetes security for a workload.

Follow-up questions:

- **Q10.16.1:** What RBAC, security context, and admission controls would you standardize?
- **Q10.16.2:** How would you test them?

**Q10.17 [L] (Scenario)** You are designing multi-tenancy for a platform.

Follow-up questions:

- **Q10.17.1:** What isolation boundaries would you define?
- **Q10.17.2:** How would you sequence adoption?

**Q10.18 [L] (Scenario)** You are designing supply-chain security for Kubernetes.

Follow-up questions:

- **Q10.18.1:** What controls would you standardize?
- **Q10.18.2:** How would you measure effectiveness?

**Q10.19 [L] (Scenario)** You are designing policy as code for a platform.

Follow-up questions:

- **Q10.19.1:** What policies would you standardize?
- **Q10.19.2:** How would you roll them out?

**Q10.20 [A] (Scenario)** You are governing Kubernetes security across an enterprise.

Follow-up questions:

- **Q10.20.1:** What governance would you put in place?
- **Q10.20.2:** How would you handle regulated workloads?

**Q10.21 [A] (Scenario)** You are governing multi-tenancy across an enterprise.

Follow-up questions:

- **Q10.21.1:** What would you standardize?
- **Q10.21.2:** How would you handle teams that resist?

**Q10.22 [A] (Scenario)** You are governing supply-chain security across an enterprise.

Follow-up questions:

- **Q10.22.1:** What standards would you set?
- **Q10.22.2:** How would you measure compliance?

**Q10.23 [A] (Scenario)** You are governing policy across an enterprise.

Follow-up questions:

- **Q10.23.1:** What governance would you put in place?
- **Q10.23.2:** How would you handle exceptions?

---

## 11. Autoscaling & Availability

**Q11.1 [S]** What is Horizontal Pod Autoscaler, and how does it work?

**Q11.2 [S]** What is CPU-based scaling, memory-based scaling, and custom-metric scaling?

**Q11.3 [S]** What is cluster autoscaling, and how does it interact with HPA?

**Q11.4 [S]** What is KEDA, and how does event-driven scaling work?

**Q11.5 [S]** What is scaling stabilization, and why is it important?

**Q11.6 [S]** What are downstream-capacity limits, and how would you protect them?

**Q11.7 [S] (Scenario)** HPA does not scale because CPU requests are missing.

Follow-up questions:

- **Q11.7.1:** Why are requests part of utilization calculation?
- **Q11.7.2:** What would you fix?

**Q11.8 [S] (Scenario)** HPA creates more Pods, but a database connection limit causes a larger outage.

Follow-up questions:

- **Q11.8.1:** How would downstream-aware capacity limits change the policy?
- **Q11.8.2:** What would you change?

**Q11.9 [S]** What is HPA metric lag, requests as utilization denominator, scale-up and scale-down behavior, KEDA queue-based scaling, Vertical Pod Autoscaler, cluster autoscaler bin packing, and cold-start and capacity-buffer strategy?

**Q11.10 [S] (Scenario)** Cluster autoscaling adds nodes too slowly for a traffic spike.

Follow-up questions:

- **Q11.10.1:** Which minimum capacity, overprovisioning, and startup optimizations would you consider?
- **Q11.10.2:** What would you change?

**Q11.11 [S] (Scenario)** Event-driven workers scale from queue depth but process duplicate messages during scale-in.

Follow-up questions:

- **Q11.11.1:** Which shutdown and idempotency controls are required?
- **Q11.11.2:** What would you fix?

**Q11.12 [S]** What is a multiple replica strategy, a PodDisruptionBudget, anti-affinity across failure domains, a readiness gate, rolling-update surge, unavailable capacity, and graceful connection draining?

**Q11.13 [L] (Scenario)** You are designing autoscaling for a workload.

Follow-up questions:

- **Q11.13.1:** What metrics and stabilization would you standardize?
- **Q11.13.2:** How would you protect downstream capacity?

**Q11.14 [L] (Scenario)** You are designing advanced autoscaling for a workload.

Follow-up questions:

- **Q11.14.1:** How would you handle HPA, cluster autoscaling, and KEDA together?
- **Q11.14.2:** How would you test the design?

**Q11.15 [L] (Scenario)** You are designing availability controls for a workload.

Follow-up questions:

- **Q11.15.1:** What PodDisruptionBudget, anti-affinity, and drain behavior would you standardize?
- **Q11.15.2:** How would you test availability?

**Q11.16 [A] (Scenario)** You are governing autoscaling across an enterprise.

Follow-up questions:

- **Q11.16.1:** What governance would you put in place?
- **Q11.16.2:** How would you handle teams that resist?

**Q11.17 [A] (Scenario)** You are governing availability across an enterprise.

Follow-up questions:

- **Q11.17.1:** What standards would you set?
- **Q11.17.2:** How would you measure effectiveness?

---

## 12. Helm Fundamentals

**Q12.1 [J]** What is a Helm chart, and what is a release?

**Q12.2 [J]** What is `Chart.yaml`, and what is `values.yaml`?

**Q12.3 [M]** What is a template, and what is a values override?

**Q12.4 [M]** What is a chart repository, and what is an OCI registry?

**Q12.5 [S]** What is install, upgrade, rollback, and uninstall?

**Q12.6 [S]** What is a Helm hook, and when would you use one?

**Q12.7 [S] (Scenario)** A Helm upgrade renders valid YAML but fails because a Deployment field is immutable.

Follow-up questions:

- **Q12.7.1:** How would you identify and safely migrate the resource?
- **Q12.7.2:** What would you fix?

**Q12.8 [S] (Scenario)** A value intended as a string is rendered as a boolean or number.

Follow-up questions:

- **Q12.8.1:** How would schema validation and quoting prevent the failure?
- **Q12.8.2:** What would you change?

**Q12.9 [L] (Scenario)** You are designing a Helm chart for a production workload.

Follow-up questions:

- **Q12.9.1:** What chart structure, defaults, and schema would you standardize?
- **Q12.9.2:** How would you handle environment overrides?

**Q12.10 [L] (Scenario)** You are authoring a Helm chart for a platform.

Follow-up questions:

- **Q12.10.1:** What values contract and templates would you standardize?
- **Q12.10.2:** How would you handle teams with unusual needs?

**Q12.11 [A] (Scenario)** You are governing Helm across an enterprise.

Follow-up questions:

- **Q12.11.1:** What governance would you put in place?
- **Q12.11.2:** How would you measure compliance?

---

## 13. Helm Chart Authoring & Values Design

**Q13.1 [S]** What is a template value, and how does it work?

**Q13.2 [S]** What are built-in objects, and how would you use them?

**Q13.3 [S]** What are functions and pipelines, and how do they work?

**Q13.4 [S]** What are named templates and helpers?

**Q13.5 [S]** What are conditional resources, and how would you implement them?

**Q13.6 [S]** What are loops, and how would you use them?

**Q13.7 [S]** What are whitespace and quoting, and why do they matter?

**Q13.8 [S]** What is a release namespace, and what is a release name?

**Q13.9 [S] (Scenario)** Teams cannot understand a chart with deeply nested conditionals.

Follow-up questions:

- **Q13.9.1:** When should templates be simplified or split?
- **Q13.9.2:** What would you change?

**Q13.10 [S]** What is a public values contract, safe defaults, environment overrides, a values schema, excessive templating, embedded secrets, and backward-compatible value changes?

**Q13.11 [S] (Scenario)** A chart upgrade changes defaults and silently alters production.

Follow-up questions:

- **Q13.11.1:** How should values contracts and versioning protect consumers?
- **Q13.11.2:** What would you change?

**Q13.12 [S]** What is a library chart, chart dependencies, global values trade-offs, template namespace collisions, deterministic rendering, CRD lifecycle limitations, hook ordering and cleanup, and release ownership metadata?

**Q13.13 [S] (Scenario)** Two charts create the same cluster-scoped resource and claim ownership.

Follow-up questions:

- **Q13.13.1:** Where should that resource be managed?
- **Q13.13.2:** What would you change?

**Q13.14 [S]** What are immutable-field changes, stateful workload upgrades, database migration ordering, pre-upgrade hooks, post-upgrade hooks, atomic rollback limitations, value-contract compatibility, and stored release-state recovery?

**Q13.15 [S] (Scenario)** A rollback restores Kubernetes manifests but cannot reverse a database migration.

Follow-up questions:

- **Q13.15.1:** How should release and schema strategy change?
- **Q13.15.2:** What would you change?

**Q13.16 [L] (Scenario)** You are designing a Helm values contract.

Follow-up questions:

- **Q13.16.1:** What would you standardize?
- **Q13.16.2:** How would you enforce it?

**Q13.17 [L] (Scenario)** You are designing advanced Helm charts.

Follow-up questions:

- **Q13.17.1:** How would you handle library charts, dependencies, and CRDs?
- **Q13.17.2:** How would you test the charts?

**Q13.18 [L] (Scenario)** You are designing safe Helm upgrades.

Follow-up questions:

- **Q13.18.1:** How would you handle immutable fields, migrations, and rollback?
- **Q13.18.2:** How would you test the upgrade paths?

**Q13.19 [A] (Scenario)** You are governing Helm values across an enterprise.

Follow-up questions:

- **Q13.19.1:** What governance would you put in place?
- **Q13.19.2:** How would you measure compliance?

**Q13.20 [A] (Scenario)** You are governing Helm upgrades across an enterprise.

Follow-up questions:

- **Q13.20.1:** What standards would you set?
- **Q13.20.2:** How would you handle teams that resist?

---

## 14. Helm Release Lifecycle & Testing

**Q14.1 [S]** What is an upgrade strategy, and how would you choose one?

**Q14.2 [S]** What is an atomic upgrade, and how does it work?

**Q14.3 [S]** What is wait and timeout, and how do they work?

**Q14.4 [S]** What are rollback limits, and how would you configure them?

**Q14.5 [S]** What are hooks, and how do they work?

**Q14.6 [S]** What is release history, and how would you use it?

**Q14.7 [S]** What is Custom Resource Definition handling, and why is it problematic?

**Q14.8 [S] (Scenario)** A pre-upgrade hook Job fails and remains in the cluster.

Follow-up questions:

- **Q14.8.1:** How should hook policy, diagnostics, and cleanup work?
- **Q14.8.2:** What would you fix?

**Q14.9 [S]** What is linting, local template rendering, Kubernetes schema validation, values-schema validation, chart unit tests, ephemeral-cluster installation, and upgrade-path testing?

**Q14.10 [S] (Scenario)** A chart upgrade is incompatible with existing custom resources.

Follow-up questions:

- **Q14.10.1:** Which ordering and compatibility checks are needed?
- **Q14.10.2:** What would you change?

**Q14.11 [L] (Scenario)** You are designing a Helm release lifecycle.

Follow-up questions:

- **Q14.11.1:** What upgrade strategy, hooks, and rollback policy would you standardize?
- **Q14.11.2:** How would you handle stateful workloads?

**Q14.12 [L] (Scenario)** You are testing Helm charts.

Follow-up questions:

- **Q14.12.1:** What would you test and how?
- **Q14.12.2:** How would you catch upgrade-path regressions?

**Q14.13 [A] (Scenario)** You are governing Helm releases across an enterprise.

Follow-up questions:

- **Q14.13.1:** What governance would you put in place?
- **Q14.13.2:** How would you measure effectiveness?

**Q14.14 [A] (Scenario)** You are governing Helm testing across an enterprise.

Follow-up questions:

- **Q14.14.1:** What standards would you set?
- **Q14.14.2:** How would you handle teams that resist?

---

## 15. GitOps Fundamentals & Flux

**Q15.1 [J]** What is GitOps, and what is declarative configuration?

**Q15.2 [J]** What is versioned history, and why is it important?

**Q15.3 [M]** What is pull-based deployment, and how does it differ from push-based?

**Q15.4 [M]** What is automated reconciliation, and how does it work?

**Q15.5 [S]** What is drift detection, and how does it work?

**Q15.6 [S]** What is desired state versus live state, and why does it matter?

**Q15.7 [S] (Scenario)** An engineer fixes production with `kubectl`, but Flux immediately reverts the change.

Follow-up questions:

- **Q15.7.1:** What is the correct emergency-change workflow?
- **Q15.7.2:** What would you change?

**Q15.8 [J]** What is Flux bootstrap, and what is a source controller?

**Q15.9 [J]** What is a Kustomize controller, and what is a Helm controller?

**Q15.10 [M]** What is a notification controller, and what does it do?

**Q15.11 [M]** What is a `GitRepository`, a `Kustomization`, and a `HelmRelease`?

**Q15.12 [S] (Scenario)** A `GitRepository` is ready, but its `Kustomization` applies an old revision.

Follow-up questions:

- **Q15.12.1:** Which artifact, path, interval, and dependency state would you inspect?
- **Q15.12.2:** What would you fix?

**Q15.13 [S] (Scenario)** A Flux `Kustomization` prunes a production resource unexpectedly.

Follow-up questions:

- **Q15.13.1:** How should ownership, path boundaries, and review prevent this?
- **Q15.13.2:** What would you change?

**Q15.14 [S]** What is source artifact production, dependency ordering, server-side apply ownership, inventory and pruning, health assessment, backoff and retry, reconciliation intervals, and manual changes and drift correction?

**Q15.15 [S]** What are controller service accounts, namespace-scoped reconciliation, source authentication, cross-namespace reference restrictions, SOPS-encrypted secrets, external secret management, repository and path ownership, and tenant onboarding?

**Q15.16 [S] (Scenario)** An encrypted secret can be decrypted by more tenants than intended.

Follow-up questions:

- **Q15.16.1:** Which repository, key, and controller-service-account boundaries are wrong?
- **Q15.16.2:** What would you fix?

**Q15.17 [S]** What is image repository scanning, image policy, update automation, SemVer policy, digest policy, Git commit ownership, promotion and approval boundaries, and uncontrolled production update avoidance?

**Q15.18 [S] (Scenario)** Image automation updates production faster than teams can verify staging.

Follow-up questions:

- **Q15.18.1:** How should policy and promotion boundaries change?
- **Q15.18.2:** What would you change?

**Q15.19 [S]** What are declarative canary resources, metrics-based promotion, traffic shifting, automated rollback, feature flags, Git state versus runtime rollout state, and failure diagnostics?

**Q15.20 [S] (Scenario)** A canary looks healthy overall but fails for one customer segment.

Follow-up questions:

- **Q15.20.1:** Which cohort metrics and rollout controls are needed?
- **Q15.20.2:** What would you change?

**Q15.21 [L] (Scenario)** You are designing a GitOps workflow.

Follow-up questions:

- **Q15.21.1:** What repository structure, reconciliation, and promotion would you standardize?
- **Q15.21.2:** How would you handle emergency changes?

**Q15.22 [L] (Scenario)** You are designing Flux for a platform.

Follow-up questions:

- **Q15.22.1:** What controllers, sources, and tenancy would you standardize?
- **Q15.22.2:** How would you handle teams with unusual needs?

**Q15.23 [L] (Scenario)** You are designing Flux reconciliation for a platform.

Follow-up questions:

- **Q15.23.1:** How would you handle dependency ordering, pruning, and health?
- **Q15.23.2:** How would you test the design?

**Q15.24 [L] (Scenario)** You are designing Flux security and tenancy.

Follow-up questions:

- **Q15.24.1:** How would you handle service accounts, secrets, and path ownership?
- **Q15.24.2:** How would you sequence adoption?

**Q15.25 [L] (Scenario)** You are designing Flux image automation.

Follow-up questions:

- **Q15.25.1:** How would you handle image policy, promotion, and approvals?
- **Q15.25.2:** How would you test the design?

**Q15.26 [L] (Scenario)** You are designing progressive delivery with GitOps.

Follow-up questions:

- **Q15.26.1:** How would you handle canary, metrics, and rollback?
- **Q15.26.2:** How would you handle cohort-level failures?

**Q15.27 [A] (Scenario)** You are governing GitOps across an enterprise.

Follow-up questions:

- **Q15.27.1:** What governance would you put in place?
- **Q15.27.2:** How would you measure effectiveness?

**Q15.28 [A] (Scenario)** You are governing Flux across an enterprise.

Follow-up questions:

- **Q15.28.1:** What standards would you set?
- **Q15.28.2:** How would you handle teams that resist?

**Q15.29 [A] (Scenario)** You are governing Flux reconciliation across an enterprise.

Follow-up questions:

- **Q15.29.1:** What governance would you put in place?
- **Q15.29.2:** How would you handle regulated workloads?

**Q15.30 [A] (Scenario)** You are governing Flux security across an enterprise.

Follow-up questions:

- **Q15.30.1:** What would you enforce, and what would you recommend?
- **Q15.30.2:** How would you measure effectiveness?

**Q15.31 [A] (Scenario)** You are governing image automation across an enterprise.

Follow-up questions:

- **Q15.31.1:** What standards would you set?
- **Q15.31.2:** How would you handle teams that resist?

**Q15.32 [A] (Scenario)** You are governing progressive delivery across an enterprise.

Follow-up questions:

- **Q15.32.1:** What governance would you put in place?
- **Q15.32.2:** How would you handle regulated workloads?

---

## 16. Flux Sources, Kustomizations & Helm Releases

**Q16.1 [S]** What is a `GitRepository`, an `OCIRepository`, and a `HelmRepository`?

**Q16.2 [S]** What is a source interval, and how does it work?

**Q16.3 [S]** What is authentication, and how would you configure it?

**Q16.4 [S]** What is an artifact revision, and how does it work?

**Q16.5 [S]** What is source readiness, and how would you check it?

**Q16.6 [S] (Scenario)** A Git deploy key expires and all reconciliation stops.

Follow-up questions:

- **Q16.6.1:** Which alerts, credential rotation, and source redundancy should exist?
- **Q16.6.2:** What would you implement?

**Q16.7 [S]** What is a path, pruning, health checks, dependencies, wait and timeout, variable substitution, suspend and resume, and manual reconciliation?

**Q16.8 [S] (Scenario)** A lower-level platform `Kustomization` is unhealthy, but application reconciliation starts anyway.

Follow-up questions:

- **Q16.8.1:** How should dependencies and health checks be modeled?
- **Q16.8.2:** What would you change?

**Q16.9 [S]** What is a chart source, values and values references, install remediation, upgrade remediation, drift detection, release dependencies, test behavior, rollback behavior, suspend, and reconcile?

**Q16.10 [S] (Scenario)** A `HelmRelease` repeatedly fails and retries after a bad value change.

Follow-up questions:

- **Q16.10.1:** How would remediation, suspend, rollback, and Git revert be used?
- **Q16.10.2:** What would you fix?

**Q16.11 [L] (Scenario)** You are designing Flux sources for a platform.

Follow-up questions:

- **Q16.11.1:** What authentication, intervals, and redundancy would you standardize?
- **Q16.11.2:** How would you test sources?

**Q16.12 [L] (Scenario)** You are designing Flux Kustomizations for a platform.

Follow-up questions:

- **Q16.12.1:** How would you handle paths, pruning, health checks, and dependencies?
- **Q16.12.2:** How would you avoid accidental production changes?

**Q16.13 [L] (Scenario)** You are designing Flux Helm releases for a platform.

Follow-up questions:

- **Q16.13.1:** How would you handle remediation, values references, and dependencies?
- **Q16.13.2:** How would you test releases?

**Q16.14 [A] (Scenario)** You are governing Flux sources across an enterprise.

Follow-up questions:

- **Q16.14.1:** What governance would you put in place?
- **Q16.14.2:** How would you handle regulated workloads?

**Q16.15 [A] (Scenario)** You are governing Flux Kustomizations across an enterprise.

Follow-up questions:

- **Q16.15.1:** What standards would you set?
- **Q16.15.2:** How would you handle teams that resist?

**Q16.16 [A] (Scenario)** You are governing Flux Helm releases across an enterprise.

Follow-up questions:

- **Q16.16.1:** What would you enforce, and what would you recommend?
- **Q16.16.2:** How would you measure effectiveness?

---

## 17. Terraform Fundamentals & State

**Q17.1 [J]** What is declarative infrastructure, and what is HCL?

**Q17.2 [J]** What is a provider, and what is a resource?

**Q17.3 [M]** What is a data source, a variable, a local value, and an output?

**Q17.4 [M]** What is plan, and what is apply?

**Q17.5 [S]** What is state, and why does Terraform need it?

**Q17.6 [S]** What is remote state, and what is state locking?

**Q17.7 [S] (Scenario)** Terraform plans to recreate a production database after a resource rename.

Follow-up questions:

- **Q17.7.1:** How would a moved block preserve identity?
- **Q17.7.2:** What would you change?

**Q17.8 [S] (Scenario)** Two pipelines attempt to apply the same state concurrently.

Follow-up questions:

- **Q17.8.1:** How should remote locking and pipeline ownership prevent corruption?
- **Q17.8.2:** What would you fix?

**Q17.9 [J]** What is `terraform init`, `terraform plan`, `terraform apply`, `terraform fmt`, and `terraform validate`?

**Q17.10 [M]** What is a saved plan, and why would you use one?

**Q17.11 [S]** What is plan review, and how would you implement it?

**Q17.12 [S]** What is drift detection, and how does it work?

**Q17.13 [S] (Scenario)** A partial apply creates some resources and then fails.

Follow-up questions:

- **Q17.13.1:** How would you inspect state, refresh reality, and produce the next safe plan?
- **Q17.13.2:** What would you change?

**Q17.14 [S]** What is refresh, desired configuration, prior state, provider reads and diffs, the dependency graph, replacement, in-place update, unknown values, sensitive values, and partial-apply implications?

**Q17.15 [S] (Scenario)** A partial apply creates some resources and then fails.

Follow-up questions:

- **Q17.15.1:** How would you inspect state, refresh reality, and produce the next safe plan?
- **Q17.15.2:** What would you change?

**Q17.16 [S]** What is an import block, a moved block, a removed block, state recovery, state locking failure, provider replacement, refactoring without resource recreation, and routine manual state edit avoidance?

**Q17.17 [S] (Scenario)** A resource was changed manually and the next plan wants to revert it.

Follow-up questions:

- **Q17.17.1:** How would you decide whether configuration or reality is authoritative?
- **Q17.17.2:** What would you change?

**Q17.18 [S] (Scenario)** A secret marked sensitive appears in the remote state.

Follow-up questions:

- **Q17.18.1:** What does the `sensitive` flag protect, and what storage controls are still required?
- **Q17.18.2:** What would you change?

**Q17.19 [S] (Scenario)** An engineer deletes a cloud resource outside Terraform during an incident.

Follow-up questions:

- **Q17.19.1:** How would refresh, import, replacement, and recovery decisions proceed?
- **Q17.19.2:** What would you do?

**Q17.20 [L] (Scenario)** You are designing a Terraform workflow.

Follow-up questions:

- **Q17.20.1:** What state, workspace, and identity boundaries would you standardize?
- **Q17.20.2:** How would you handle teams with unusual needs?

**Q17.21 [L] (Scenario)** You are designing a Terraform delivery pipeline.

Follow-up questions:

- **Q17.21.1:** How would you handle plan review, apply identity, and drift detection?
- **Q17.21.2:** How would you sequence adoption?

**Q17.22 [L] (Scenario)** You are designing Terraform planning for a platform.

Follow-up questions:

- **Q17.22.1:** How would you handle refresh, unknown values, and partial applies?
- **Q17.22.2:** How would you test the plan?

**Q17.23 [L] (Scenario)** You are designing advanced Terraform state operations.

Follow-up questions:

- **Q17.23.1:** How would you handle import, move, remove, and state recovery?
- **Q17.23.2:** How would you test state operations?

**Q17.24 [L] (Scenario)** You are designing Terraform state management.

Follow-up questions:

- **Q17.24.1:** How would you handle remote state, locking, and backups?
- **Q17.24.2:** How would you handle sensitive contents?

**Q17.25 [L] (Scenario)** You are designing Terraform lifecycle and safety.

Follow-up questions:

- **Q17.25.1:** How would you handle `create_before_destroy`, `prevent_destroy`, preconditions, and postconditions?
- **Q17.25.2:** How would you enforce destructive-plan review?

**Q17.26 [A] (Scenario)** You are governing Terraform across an enterprise.

Follow-up questions:

- **Q17.26.1:** What governance would you put in place?
- **Q17.26.2:** How would you measure compliance?

**Q17.27 [A] (Scenario)** You are governing Terraform delivery across an enterprise.

Follow-up questions:

- **Q17.27.1:** What standards would you set?
- **Q17.27.2:** How would you handle teams that resist?

**Q17.28 [A] (Scenario)** You are governing Terraform state across an enterprise.

Follow-up questions:

- **Q17.28.1:** What would you enforce, and what would you recommend?
- **Q17.28.2:** How would you handle regulated workloads?

**Q17.29 [A] (Scenario)** You are governing Terraform lifecycle across an enterprise.

Follow-up questions:

- **Q17.29.1:** What governance would you put in place?
- **Q17.29.2:** How would you measure effectiveness?

---

## 18. Terraform Language, Modules & Delivery

**Q18.1 [S]** What are expressions and collections?

**Q18.2 [S]** What is `for_each`, what is `count`, and how do they differ?

**Q18.3 [S]** What are dynamic blocks, and when would you use them?

**Q18.4 [S]** What are provider aliases, and how do they work?

**Q18.5 [S]** What are lifecycle settings, and how do they work?

**Q18.6 [S]** What are data sources, and how do they work?

**Q18.7 [S]** What are outputs between layers, and how do they work?

**Q18.8 [S] (Scenario)** Changing `count` order causes unrelated resources to be replaced.

Follow-up questions:

- **Q18.8.1:** When would stable `for_each` keys be safer?
- **Q18.8.2:** What would you fix?

**Q18.9 [S]** What are references, implicit dependencies, explicit dependencies, parallel creation, unknown values at plan time, and unnecessary `depends_on`?

**Q18.10 [S] (Scenario)** A module has unnecessary dependencies that slow down applies.

Follow-up questions:

- **Q18.10.1:** How would you analyze and fix the graph?
- **Q18.10.2:** What would you change?

**Q18.11 [S]** What is an input contract, an output contract, composition, versioning, reusable modules, workload-specific modules, deeply nested modules, and provider configuration ownership?

**Q18.12 [S] (Scenario)** Leadership wants one universal Terraform module for all services.

Follow-up questions:

- **Q18.12.1:** How would you balance standardization against unusable abstraction?
- **Q18.12.2:** What would you recommend?

**Q18.13 [S]** What is a stable module contract, composition over deep abstraction, environment configuration outside modules, version constraints, a provider lock file, upgrade testing, module deprecation, and universal module avoidance?

**Q18.14 [S] (Scenario)** Leadership wants one universal Terraform module for all services.

Follow-up questions:

- **Q18.14.1:** How would you balance standardization against unusable abstraction?
- **Q18.14.2:** What would you recommend?

**Q18.15 [S]** What is static validation, plan assertions, native Terraform tests, policy tests, ephemeral integration tests, idempotency, upgrade tests, and destruction and cleanup tests?

**Q18.16 [S] (Scenario)** A provider upgrade changes defaults across many resources.

Follow-up questions:

- **Q18.16.1:** How should lock files, constraints, plans, and staged upgrades work?
- **Q18.16.2:** What would you change?

**Q18.17 [S]** What is remote state encryption, backend access controls, CI workload identity federation, short-lived cloud credentials, sensitive output limitations, secret references instead of secret values, and state-access auditing?

**Q18.18 [S] (Scenario)** A secret is removed from Git history but remains in Flux artifacts and Terraform state.

Follow-up questions:

- **Q18.18.1:** Which systems require rotation and cleanup?
- **Q18.18.2:** What would you do?

**Q18.19 [L] (Scenario)** You are designing Terraform configurations for a platform.

Follow-up questions:

- **Q18.19.1:** What would you standardize for expressions, collections, and lifecycle?
- **Q18.19.2:** How would you handle teams with different needs?

**Q18.20 [L] (Scenario)** You are designing Terraform modules for a platform.

Follow-up questions:

- **Q18.20.1:** What module contracts, composition, and versioning would you standardize?
- **Q18.20.2:** How would you handle teams with unusual modules?

**Q18.21 [L] (Scenario)** You are designing Terraform module architecture.

Follow-up questions:

- **Q18.21.1:** How would you handle contracts, composition, and versioning?
- **Q18.21.2:** How would you test modules?

**Q18.22 [L] (Scenario)** You are testing Terraform code.

Follow-up questions:

- **Q18.22.1:** What would you test and how?
- **Q18.22.2:** How would you catch provider upgrade regressions?

**Q18.23 [L] (Scenario)** You are designing infrastructure secrets and identity.

Follow-up questions:

- **Q18.23.1:** How would you handle state encryption, workload identity, and secret references?
- **Q18.23.2:** How would you handle legacy systems?

**Q18.24 [A] (Scenario)** You are governing Terraform configurations across an enterprise.

Follow-up questions:

- **Q18.24.1:** What governance would you put in place?
- **Q18.24.2:** How would you measure compliance?

**Q18.25 [A] (Scenario)** You are governing Terraform modules across an enterprise.

Follow-up questions:

- **Q18.25.1:** What standards would you set?
- **Q18.25.2:** How would you handle teams that resist?

**Q18.26 [A] (Scenario)** You are governing Terraform testing across an enterprise.

Follow-up questions:

- **Q18.26.1:** What would you enforce, and what would you recommend?
- **Q18.26.2:** How would you handle regulated workloads?

**Q18.27 [A] (Scenario)** You are governing secrets across an enterprise.

Follow-up questions:

- **Q18.27.1:** What governance would you put in place?
- **Q18.27.2:** How would you measure effectiveness?

---

## 19. Kubernetes Application Debugging

**Q19.1 [S]** What is workload status, and how would you check it?

**Q19.2 [S]** What are events, and how would you use them?

**Q19.3 [S]** What are container logs, and what are previous-container logs?

**Q19.4 [S]** What is resource description, and how would you use it?

**Q19.5 [S]** What is a shell, and what is a debug container?

**Q19.6 [S]** What is port forwarding, and how does it work?

**Q19.7 [S]** What are Service endpoints, and how would you check them?

**Q19.8 [S]** What are DNS and network checks, and how would you perform them?

**Q19.9 [S] (Scenario)** A Pod is in `CrashLoopBackOff`.

Follow-up questions:

- **Q19.9.1:** Which status, events, current logs, previous logs, command, and dependency evidence would you inspect?
- **Q19.9.2:** What would you fix?

**Q19.10 [S]** What is `Pending`, `CrashLoopBackOff`, `ImagePullBackOff`, `ErrImagePull`, `OOMKilled`, a failed readiness probe, eviction, and an unschedulable Pod?

**Q19.11 [S] (Scenario)** A Pod remains Pending although cluster nodes appear healthy.

Follow-up questions:

- **Q19.11.1:** How would requests, affinity, taints, volume binding, and quotas explain it?
- **Q19.11.2:** What would you change?

**Q19.12 [L] (Scenario)** You are troubleshooting a Kubernetes workload.

Follow-up questions:

- **Q19.12.1:** How would you organize the investigation?
- **Q19.12.2:** How would you prevent recurrence?

**Q19.13 [L] (Scenario)** You are troubleshooting common Kubernetes failures.

Follow-up questions:

- **Q19.13.1:** How would you approach each failure state?
- **Q19.13.2:** How would you standardize diagnostics across teams?

**Q19.14 [A] (Scenario)** You are governing troubleshooting across an enterprise.

Follow-up questions:

- **Q19.14.1:** What governance would you put in place?
- **Q19.14.2:** How would you measure effectiveness?

**Q19.15 [A] (Scenario)** You are governing failure handling across an enterprise.

Follow-up questions:

- **Q19.15.1:** What standards would you set?
- **Q19.15.2:** How would you handle teams that resist?

---

## 20. .NET on Kubernetes

**Q20.1 [S]** What is an ASP.NET Core health-check endpoint, and how does it work?

**Q20.2 [S]** What is Kestrel graceful shutdown, and how does it work?

**Q20.3 [S]** What is configuration from environment and mounted files, and how does it work?

**Q20.4 [S]** What is secret-provider integration, and how does it work?

**Q20.5 [S]** What is Data Protection key persistence, and why is it important?

**Q20.6 [S]** What is `ILogger` output to standard streams, and how does it work?

**Q20.7 [S]** What is OpenTelemetry export, and how does it work?

**Q20.8 [S]** What is an EF Core migration Job, and how does it work?

**Q20.9 [S]** What is background worker concurrency, and what is idempotency?

**Q20.10 [S] (Scenario)** An ASP.NET Core Pod becomes ready before migrations or required dependencies are usable.

Follow-up questions:

- **Q20.10.1:** What should readiness verify without creating cascading failure?
- **Q20.10.2:** What would you fix?

**Q20.11 [S] (Scenario)** Data Protection keys are local to each replica, causing authentication-cookie failures.

Follow-up questions:

- **Q20.11.1:** Where should key material be persisted and protected?
- **Q20.11.2:** What would you change?

**Q20.12 [S] (Scenario)** Kestrel drops requests when Pods terminate during rollout.

Follow-up questions:

- **Q20.12.1:** How should readiness removal, grace period, and application shutdown coordinate?
- **Q20.12.2:** What would you fix?

**Q20.13 [S] (Scenario)** An EF Core migration runs from every replica at startup and deadlocks deployment.

Follow-up questions:

- **Q20.13.1:** Why is a controlled migration Job safer?
- **Q20.13.2:** What would you change?

**Q20.14 [S] (Scenario)** A `BackgroundService` receives `SIGTERM` while processing a message.

Follow-up questions:

- **Q20.14.1:** How should cancellation, lock renewal, and idempotency interact?
- **Q20.14.2:** What would you fix?

**Q20.15 [S] (Scenario)** .NET reports the wrong memory behavior after container limits change.

Follow-up questions:

- **Q20.15.1:** Which runtime and Kubernetes memory metrics would you compare?
- **Q20.15.2:** What would you change?

**Q20.16 [S] (Scenario)** Health probes call a slow downstream service and make all replicas unready during its outage.

Follow-up questions:

- **Q20.16.1:** How should liveness, readiness, and degradation be designed?
- **Q20.16.2:** What would you fix?

**Q20.17 [S] (Scenario)** A secret mounted as a file rotates, but the .NET options object remains stale.

Follow-up questions:

- **Q20.17.1:** How should configuration reload and connection renewal work?
- **Q20.17.2:** What would you change?

**Q20.18 [L] (Scenario)** You are designing a .NET application for Kubernetes.

Follow-up questions:

- **Q20.18.1:** What health checks, configuration, Data Protection, and observability patterns would you standardize?
- **Q20.18.2:** How would you handle migrations?

**Q20.19 [A] (Scenario)** You are standardizing .NET on Kubernetes across an enterprise.

Follow-up questions:

- **Q20.19.1:** What would you enforce, and what would you recommend?
- **Q20.19.2:** How would you handle teams that resist?

---

## 21. Platform Engineering, Multi-Cluster & Governance

**Q21.1 [S]** What is a golden-path service template, and how would you design it?

**Q21.2 [S]** What is a standard Helm contract, and how would you define it?

**Q21.3 [S]** What is namespace provisioning, and how would you implement it?

**Q21.4 [S]** What is workload identity, and how does it work?

**Q21.5 [S]** What is secret delivery, and how would you implement it?

**Q21.6 [S]** What are observability defaults, and how would you define them?

**Q21.7 [S]** What are self-service environments, and how would you implement them?

**Q21.8 [S]** What are escape hatches with ownership, and how would you design them?

**Q21.9 [S] (Scenario)** Terraform provisions infrastructure reliably, but application teams wait days for a central team to deploy.

Follow-up questions:

- **Q21.9.1:** Which self-service platform capabilities are missing?
- **Q21.9.2:** What would you recommend?

**Q21.10 [S]** What is a fleet inventory, cluster registration, shared baselines, cluster overlays, tenant configuration, staged promotion, regional variance, and failure containment?

**Q21.11 [S] (Scenario)** Flux makes every cluster consistent, but a faulty shared baseline breaks all of them.

Follow-up questions:

- **Q21.11.1:** How would fleet rollout waves limit blast radius?
- **Q21.11.2:** What would you change?

**Q21.12 [S]** What is a cloud account or subscription boundary, a network foundation, cluster provisioning with Terraform, Flux bootstrap and tenancy, Helm and Kustomize standards, identity and secrets and policy services, central observability, and developer self-service?

**Q21.13 [S] (Scenario)** A platform must support multiple teams with different needs.

Follow-up questions:

- **Q21.13.1:** How would you design the architecture?
- **Q21.13.2:** How would you handle exceptions?

**Q21.14 [S]** What are shared clusters, dedicated clusters, environment separation, region and failure-domain placements, tenant isolation requirements, fleet size and operational overhead, cluster lifecycle, and workload placement policy?

**Q21.15 [S] (Scenario)** A platform uses one cluster for every environment and tenant.

Follow-up questions:

- **Q21.15.1:** Which isolation, blast-radius, and cost factors determine whether to split it?
- **Q21.15.2:** What would you recommend?

**Q21.16 [S]** What is an application source repository, a Helm chart repository, an infrastructure module repository, a cluster configuration repository, an environment desired state repository, promotion boundaries, and ownership and access control?

**Q21.17 [S] (Scenario)** Application teams can edit Terraform, Helm, and production GitOps configuration without clear boundaries.

Follow-up questions:

- **Q21.17.1:** How would ownership and approvals be redesigned?
- **Q21.17.2:** What would you do?

**Q21.18 [S]** What does Terraform control, what does Flux control, what do Kubernetes controllers control, what does Helm define, what does CI build and verify, and what does it not control?

**Q21.19 [S] (Scenario)** Terraform and Flux both manage one Kubernetes namespace and continuously overwrite each other.

Follow-up questions:

- **Q21.19.1:** How should ownership be separated?
- **Q21.19.2:** What would you change?

**Q21.20 [S] (Scenario)** A team wants one tool to do everything.

Follow-up questions:

- **Q21.20.1:** What problems does this create?
- **Q21.20.2:** What would you recommend?

**Q21.21 [S]** What is a `CODEOWNERS`, what are signed commits, and how do they work?

**Q21.22 [S]** What is a repository and directory ownership, a pull-request approval boundary, a promotion strategy, an emergency change process, a drift policy, controller ownership, and audit and compliance evidence?

**Q21.23 [S] (Scenario)** Application teams can edit Terraform, Helm, and production GitOps configuration without clear boundaries.

Follow-up questions:

- **Q21.23.1:** How would ownership and approvals be redesigned?
- **Q21.23.2:** What would you do?

**Q21.24 [L] (Scenario)** You are building a platform.

Follow-up questions:

- **Q21.24.1:** What would the platform provide, and what would it require?
- **Q21.24.2:** How would you balance standardization against team autonomy?

**Q21.25 [L] (Scenario)** You are designing multi-cluster GitOps.

Follow-up questions:

- **Q21.25.1:** How would you handle fleet inventory, shared baselines, and promotion?
- **Q21.25.2:** How would you handle regional variance?

**Q21.26 [L] (Scenario)** You are designing a GitOps operating model.

Follow-up questions:

- **Q21.26.1:** How would you handle repository ownership, promotion, and emergency changes?
- **Q21.26.2:** How would you measure effectiveness?

**Q21.27 [L] (Scenario)** You are designing a Terraform operating model.

Follow-up questions:

- **Q21.27.1:** How would you handle state boundaries, module ownership, and identity?
- **Q21.27.2:** How would you handle break-glass operations?

**Q21.28 [L] (Scenario)** You are designing a control-plane ownership model.

Follow-up questions:

- **Q21.28.1:** How would you define what each tool controls and how conflicts are avoided?
- **Q21.28.2:** How would you detect and resolve conflicts?

**Q21.29 [L] (Scenario)** You are designing a repository architecture.

Follow-up questions:

- **Q21.29.1:** How would you structure source, module, config, and environment repositories?
- **Q21.29.2:** How would you handle promotion boundaries?

**Q21.30 [L] (Scenario)** You are designing delivery governance.

Follow-up questions:

- **Q21.30.1:** How would you handle PR policy, separation of duties, conformance, and evidence?
- **Q21.30.2:** How would you move from manual gates to guardrails?

**Q21.31 [L] (Scenario)** You are measuring platform success.

Follow-up questions:

- **Q21.31.1:** Which delivery, reliability, security, cost, and developer-experience outcomes would you measure?
- **Q21.31.2:** How would you report them?

**Q21.32 [L] (Scenario)** You are designing platform architecture.

Follow-up questions:

- **Q21.32.1:** What account, network, cluster, and identity foundations would you design?
- **Q21.32.2:** How would you sequence adoption?

**Q21.33 [L] (Scenario)** You are designing cluster strategy.

Follow-up questions:

- **Q21.33.1:** How would you handle shared versus dedicated clusters, environments, and tenants?
- **Q21.33.2:** How would you handle cluster lifecycle?

**Q21.34 [L] (Scenario)** You are designing repository architecture.

Follow-up questions:

- **Q21.34.1:** How would you handle application, chart, module, cluster, and environment repositories?
- **Q21.34.2:** How would you handle ownership?

**Q21.35 [L] (Scenario)** You are designing control-plane ownership.

Follow-up questions:

- **Q21.35.1:** How would you define what each tool controls?
- **Q21.35.2:** How would you handle conflicts?

**Q21.36 [L] (Scenario)** You are designing multi-cluster GitOps.

Follow-up questions:

- **Q21.36.1:** How would you handle fleet inventory, baselines, and promotion waves?
- **Q21.36.2:** How would you limit blast radius?

**Q21.37 [L] (Scenario)** You are designing security architecture for a platform.

Follow-up questions:

- **Q21.37.1:** How would you handle federated identity, private access, signing, and admission?
- **Q21.37.2:** How would you test the design?

**Q21.38 [L] (Scenario)** You are designing reliability architecture for a platform.

Follow-up questions:

- **Q21.38.1:** How would you handle control-plane failure, worker failure, zone loss, and region loss?
- **Q21.38.2:** How would you test recovery?

**Q21.39 [L] (Scenario)** You are designing delivery governance.

Follow-up questions:

- **Q21.39.1:** How would you handle pull-request policy, separation of duties, and conformance?
- **Q21.39.2:** How would you handle emergency patching?

**Q21.40 [L] (Scenario)** You are designing cost architecture for a platform.

Follow-up questions:

- **Q21.40.1:** How would you handle utilization, autoscaling, Spot capacity, and observability cost?
- **Q21.40.2:** How would you measure cost efficiency?

**Q21.41 [L] (Scenario)** You are planning a migration to a new platform.

Follow-up questions:

- **Q21.41.1:** How would you handle container readiness, waves, coexistence, and rollback?
- **Q21.41.2:** How would you sequence the migration?

**Q21.42 [L] (Scenario)** You are defining architecture outcomes.

Follow-up questions:

- **Q21.42.1:** How would you measure autonomy, reproducibility, security, availability, recovery, developer experience, cost, and complexity?
- **Q21.42.2:** How would you report them?

**Q21.43 [L] (Scenario)** You are evaluating platform suitability.

Follow-up questions:

- **Q21.43.1:** When would you choose Kubernetes versus simpler managed hosting?
- **Q21.43.2:** What evidence would you require?

**Q21.44 [L] (Scenario)** You are designing workload architecture.

Follow-up questions:

- **Q21.44.1:** How would you handle stateless services, stateful placement, and event-driven scaling?
- **Q21.44.2:** How would you handle sidecar and service mesh justification?

**Q21.45 [L] (Scenario)** You are designing resource governance.

Follow-up questions:

- **Q21.45.1:** How would you handle requests, limits, quotas, priorities, and cost attribution?
- **Q21.45.2:** How would you handle noisy neighbors?

**Q21.46 [L] (Scenario)** You are designing deployment architecture.

Follow-up questions:

- **Q21.46.1:** How would you handle immutable images, versioned charts, GitOps, and progressive delivery?
- **Q21.46.2:** How would you handle database migrations and rollback?

**Q21.47 [L] (Scenario)** You are designing platform metrics.

Follow-up questions:

- **Q21.47.1:** How would you measure deployment lead time, change failure rate, reconciliation success, and availability?
- **Q21.47.2:** How would you measure platform adoption?

**Q21.48 [L] (Scenario)** You are designing platform architecture.

Follow-up questions:

- **Q21.48.1:** How would you handle account boundaries, network foundations, and cluster provisioning?
- **Q21.48.2:** How would you handle identity, secrets, and policy?

**Q21.49 [L] (Scenario)** You are designing cluster strategy.

Follow-up questions:

- **Q21.49.1:** How would you handle shared clusters, environments, and tenants?
- **Q21.49.2:** How would you handle cluster lifecycle?

**Q21.50 [L] (Scenario)** You are designing repository architecture.

Follow-up questions:

- **Q21.50.1:** How would you handle source, chart, module, cluster, and environment repositories?
- **Q21.50.2:** How would you handle ownership?

**Q21.51 [A] (Scenario)** You are governing platform engineering across an enterprise.

Follow-up questions:

- **Q21.51.1:** What governance would you put in place?
- **Q21.51.2:** How would you measure effectiveness?

**Q21.52 [A] (Scenario)** You are governing multi-cluster GitOps across an enterprise.

Follow-up questions:

- **Q21.52.1:** What standards would you set?
- **Q21.52.2:** How would you handle teams that resist?

**Q21.53 [A] (Scenario)** You are governing a GitOps operating model across an enterprise.

Follow-up questions:

- **Q21.53.1:** What would you enforce, and what would you recommend?
- **Q21.53.2:** How would you handle regulated workloads?

**Q21.54 [A] (Scenario)** You are governing a Terraform operating model across an enterprise.

Follow-up questions:

- **Q21.54.1:** What governance would you put in place?
- **Q21.54.2:** How would you measure compliance?

**Q21.55 [A] (Scenario)** You are governing platform architecture across an enterprise.

Follow-up questions:

- **Q21.55.1:** What would you standardize?
- **Q21.55.2:** How would you handle acquisitions?

**Q21.56 [A] (Scenario)** You are governing cluster strategy across an enterprise.

Follow-up questions:

- **Q21.56.1:** What governance would you put in place?
- **Q21.56.2:** How would you handle teams that resist?

**Q21.57 [A] (Scenario)** You are governing repository architecture across an enterprise.

Follow-up questions:

- **Q21.57.1:** What standards would you set?
- **Q21.57.2:** How would you measure effectiveness?

**Q21.58 [A] (Scenario)** You are governing control-plane ownership across an enterprise.

Follow-up questions:

- **Q21.58.1:** What would you enforce, and what would you recommend?
- **Q21.58.2:** How would you handle teams that resist?

**Q21.59 [A] (Scenario)** You are governing security architecture across an enterprise.

Follow-up questions:

- **Q21.59.1:** What governance would you put in place?
- **Q21.59.2:** How would you handle regulated workloads?

**Q21.60 [A] (Scenario)** You are governing reliability architecture across an enterprise.

Follow-up questions:

- **Q21.60.1:** What standards would you set?
- **Q21.60.2:** How would you measure effectiveness?

**Q21.61 [A] (Scenario)** You are governing delivery across an enterprise.

Follow-up questions:

- **Q21.61.1:** What would you enforce, and what would you recommend?
- **Q21.61.2:** How would you handle teams that resist?

**Q21.62 [A] (Scenario)** You are governing cost across an enterprise.

Follow-up questions:

- **Q21.62.1:** What governance would you put in place?
- **Q21.62.2:** How would you measure effectiveness?

**Q21.63 [A] (Scenario)** You are governing migration across an enterprise.

Follow-up questions:

- **Q21.63.1:** What standards would you set?
- **Q21.63.2:** How would you handle teams that cannot move at the same pace?

**Q21.64 [A] (Scenario)** You are governing architecture outcomes across an enterprise.

Follow-up questions:

- **Q21.64.1:** What would you standardize, and what would you leave to teams?
- **Q21.64.2:** How would you handle regulated workloads?

**Q21.65 [A] (Scenario)** You are governing platform strategy across an enterprise.

Follow-up questions:

- **Q21.65.1:** What governance would you put in place?
- **Q21.65.2:** How would you measure effectiveness?

**Q21.66 [A] (Scenario)** You are governing workload architecture across an enterprise.

Follow-up questions:

- **Q21.66.1:** What standards would you set?
- **Q21.66.2:** How would you handle teams that resist?

**Q21.67 [A] (Scenario)** You are governing resource usage across an enterprise.

Follow-up questions:

- **Q21.67.1:** What would you enforce, and what would you recommend?
- **Q21.67.2:** How would you handle regulated workloads?

**Q21.68 [A] (Scenario)** You are governing deployment across an enterprise.

Follow-up questions:

- **Q21.68.1:** What governance would you put in place?
- **Q21.68.2:** How would you measure effectiveness?

**Q21.69 [A] (Scenario)** You are governing platform metrics across an enterprise.

Follow-up questions:

- **Q21.69.1:** What standards would you set?
- **Q21.69.2:** How would you handle teams that resist?

**Q21.70 [A] (Scenario)** You are governing platform architecture across an enterprise.

Follow-up questions:

- **Q21.70.1:** What would you standardize?
- **Q21.70.2:** How would you handle acquisitions?

**Q21.71 [A] (Scenario)** You are governing cluster strategy across an enterprise.

Follow-up questions:

- **Q21.71.1:** What governance would you put in place?
- **Q21.71.2:** How would you handle teams that resist?

**Q21.72 [A] (Scenario)** You are governing repository architecture across an enterprise.

Follow-up questions:

- **Q21.72.1:** What standards would you set?
- **Q21.72.2:** How would you measure effectiveness?

**Q21.73 [A] (Scenario)** You are governing control-plane ownership across an enterprise.

Follow-up questions:

- **Q21.73.1:** What would you enforce, and what would you recommend?
- **Q21.73.2:** How would you handle teams that resist?

**Q21.74 [A] (Scenario)** You are governing security architecture across an enterprise.

Follow-up questions:

- **Q21.74.1:** What governance would you put in place?
- **Q21.74.2:** How would you handle regulated workloads?

**Q21.75 [A] (Scenario)** You are governing reliability architecture across an enterprise.

Follow-up questions:

- **Q21.75.1:** What standards would you set?
- **Q21.75.2:** How would you measure effectiveness?

**Q21.76 [A] (Scenario)** You are governing delivery across an enterprise.

Follow-up questions:

- **Q21.76.1:** What would you enforce, and what would you recommend?
- **Q21.76.2:** How would you handle teams that resist?

**Q21.77 [A] (Scenario)** You are governing cost across an enterprise.

Follow-up questions:

- **Q21.77.1:** What governance would you put in place?
- **Q21.77.2:** How would you measure effectiveness?

**Q21.78 [A] (Scenario)** You are governing migration across an enterprise.

Follow-up questions:

- **Q21.78.1:** What standards would you set?
- **Q21.78.2:** How would you handle teams that cannot move at the same pace?

**Q21.79 [A] (Scenario)** You are governing architecture outcomes across an enterprise.

Follow-up questions:

- **Q21.79.1:** What would you standardize, and what would you leave to teams?
- **Q21.79.2:** How would you handle regulated workloads?

**Q21.80 [A] (Scenario)** You are governing platform strategy across an enterprise.

Follow-up questions:

- **Q21.80.1:** What governance would you put in place?
- **Q21.80.2:** How would you measure effectiveness?

**Q21.81 [A] (Scenario)** You are governing workload architecture across an enterprise.

Follow-up questions:

- **Q21.81.1:** What standards would you set?
- **Q21.81.2:** How would you handle teams that resist?

**Q21.82 [A] (Scenario)** You are governing resource usage across an enterprise.

Follow-up questions:

- **Q21.82.1:** What would you enforce, and what would you recommend?
- **Q21.82.2:** How would you handle regulated workloads?

**Q21.83 [A] (Scenario)** You are governing deployment across an enterprise.

Follow-up questions:

- **Q21.83.1:** What governance would you put in place?
- **Q21.83.2:** How would you measure effectiveness?

**Q21.84 [A] (Scenario)** You are governing platform metrics across an enterprise.

Follow-up questions:

- **Q21.84.1:** What standards would you set?
- **Q21.84.2:** How would you handle teams that resist?

---

## 22. Reliability, Performance & Disaster Recovery

**Q22.1 [S]** What is failure-mode analysis, and how would you perform it?

**Q22.2 [S]** What are zone and node disruptions, and how would you handle them?

**Q22.3 [S]** What is cluster upgrade behavior, and how does it work?

**Q22.4 [S]** What is dependency degradation, and how would you handle it?

**Q22.5 [S]** What is registry and Git outage, and how would you handle it?

**Q22.6 [S]** What is reconciliation recovery, and how does it work?

**Q22.7 [S]** What are backup and restore exercises, and how would you perform them?

**Q22.8 [S]** What are game days, and how would you run them?

**Q22.9 [S] (Scenario)** A Multi-AZ cluster still fails because every component depends on one NAT Gateway.

Follow-up questions:

- **Q22.9.1:** How would you find hidden single points of failure?
- **Q22.9.2:** What would you fix?

**Q22.10 [S]** What are cluster and node metrics, workload metrics, Kubernetes events, application logs and traces, deployment revision metadata, reconciliation metrics, Terraform run audit, and user-journey service-level objectives?

**Q22.11 [S] (Scenario)** Cluster logs are available, but no deployment or image revision is attached.

Follow-up questions:

- **Q22.11.1:** Which metadata is needed for incident correlation?
- **Q22.11.2:** What would you implement?

**Q22.12 [S]** What are requests based on measured usage, limits and throttling impact, Pod density, startup and image-pull time, Ingress and service latency, autoscaling lag, load testing before policy tuning, and capacity and quota planning?

**Q22.13 [S] (Scenario)** An image takes several minutes to pull during rollout.

Follow-up questions:

- **Q22.13.1:** How would image size, registry locality, and node caching affect recovery?
- **Q22.13.2:** What would you change?

**Q22.14 [S]** What is rebuilding cluster infrastructure from Terraform, restoring GitOps state from Git or OCI, persistent-data backup and restore, Terraform state backup, registry availability, secret and key recovery, recovery-order testing, and RTO and RPO?

**Q22.15 [S] (Scenario)** A Git or OCI registry outage occurs while the cluster is healthy.

Follow-up questions:

- **Q22.15.1:** Which workloads continue, and which recovery operations are affected?
- **Q22.15.2:** What would you change?

**Q22.16 [L] (Scenario)** You are designing reliability engineering for a platform.

Follow-up questions:

- **Q22.16.1:** How would you handle failure modes, disruptions, and upgrades?
- **Q22.16.2:** How would you test recovery?

**Q22.17 [L] (Scenario)** You are designing observability for a platform.

Follow-up questions:

- **Q22.17.1:** What telemetry, metadata, and SLOs would you standardize?
- **Q22.17.2:** How would you balance cost against diagnostic value?

**Q22.18 [L] (Scenario)** You are designing performance and capacity for a platform.

Follow-up questions:

- **Q22.18.1:** How would you handle requests, limits, density, and autoscaling lag?
- **Q22.18.2:** How would you test capacity?

**Q22.19 [L] (Scenario)** You are designing disaster recovery for a platform.

Follow-up questions:

- **Q22.19.1:** How would you handle cluster rebuild, state restore, and data recovery?
- **Q22.19.2:** How would you test recovery?

**Q22.20 [L] (Scenario)** You are designing an upgrade strategy.

Follow-up questions:

- **Q22.20.1:** How would you handle Kubernetes, add-ons, CRDs, Helm, Flux, and Terraform upgrades?
- **Q22.20.2:** How would you sequence validation?

**Q22.21 [A] (Scenario)** You are governing reliability across an enterprise.

Follow-up questions:

- **Q22.21.1:** What governance would you put in place?
- **Q22.21.2:** How would you measure effectiveness?

**Q22.22 [A] (Scenario)** You are governing observability across an enterprise.

Follow-up questions:

- **Q22.22.1:** What standards would you set?
- **Q22.22.2:** How would you handle regulated workloads?

**Q22.23 [A] (Scenario)** You are governing performance across an enterprise.

Follow-up questions:

- **Q22.23.1:** What would you enforce, and what would you recommend?
- **Q22.23.2:** How would you handle teams that resist?

**Q22.24 [A] (Scenario)** You are governing disaster recovery across an enterprise.

Follow-up questions:

- **Q22.24.1:** What governance would you put in place?
- **Q22.24.2:** How would you measure effectiveness?

**Q22.25 [A] (Scenario)** You are governing upgrades across an enterprise.

Follow-up questions:

- **Q22.25.1:** What standards would you set?
- **Q22.25.2:** How would you handle teams that resist?

---

## 23. Anti-Patterns & Common Failure States

**Q23.1 [J]** What is a mutable `latest` image tag, and why is it problematic?

**Q23.2 [J]** What is a manual production change, and why is it an anti-pattern?

**Q23.3 [M]** What is a secret committed to Git, and how would you prevent it?

**Q23.4 [M]** What is a missing resource request, and what problems does it cause?

**Q23.5 [S]** What is a liveness probe used as readiness, and why is it dangerous?

**Q23.6 [S]** What is one giant Helm chart for unrelated systems, and what problems does it create?

**Q23.7 [S] (Scenario)** Terraform and Flux manage the same resource.

Follow-up questions:

- **Q23.7.1:** How would you resolve it?
- **Q23.7.2:** What would you change to prevent recurrence?

**Q23.8 [S]** What is coupling application deployments to infrastructure applies, and why is it an anti-pattern?

**Q23.9 [S]** What is `Pending`, `CrashLoopBackOff`, `ImagePullBackOff`, `ErrImagePull`, `OOMKilled`, a failed readiness probe, eviction, and an unschedulable Pod?

**Q23.10 [S] (Scenario)** A Pod remains Pending although cluster nodes appear healthy.

Follow-up questions:

- **Q23.10.1:** How would requests, affinity, taints, volume binding, and quotas explain it?
- **Q23.10.2:** What would you change?

**Q23.11 [L] (Scenario)** You are eliminating anti-patterns from a platform.

Follow-up questions:

- **Q23.11.1:** How would you prioritize what to fix?
- **Q23.11.2:** How would you measure improvement?

**Q23.12 [A] (Scenario)** You are governing against anti-patterns across an enterprise.

Follow-up questions:

- **Q23.12.1:** What governance would you put in place?
- **Q23.12.2:** How would you handle teams that resist?

---

## 24. Code Reading & Debugging

For each snippet: state what the code does, identify what is wrong or risky, and propose the fix.

**Q24.1 [S] (Code)** What is wrong with this Pod spec?

```yaml
apiVersion: v1
kind: Pod
spec:
  containers:
    - name: app
      image: myapp:latest
      # No resources
```

Follow-up questions:

- **Q24.1.1:** What scheduling and quality-of-service risks exist?

**Q24.2 [S] (Code)** What is wrong with this image reference?

```yaml
image: myapp:latest
```

Follow-up questions:

- **Q24.2.1:** What reproducibility and rollback risk exists?

**Q24.3 [S] (Code)** What is wrong with this probe configuration?

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 80
  initialDelaySeconds: 5
# No readiness probe
```

Follow-up questions:

- **Q24.3.1:** What failure mode does this create?

**Q24.4 [S] (Code)** What is wrong with this probe configuration?

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 80
  initialDelaySeconds: 5
  periodSeconds: 5
# No startupProbe
```

Follow-up questions:

- **Q24.4.1:** What failure mode does this create?

**Q24.5 [S] (Code)** What is wrong with this Secret?

```yaml
apiVersion: v1
kind: Secret
data:
  password: c2VjcmV0MTIz
```

Follow-up questions:

- **Q24.5.1:** What access and lifecycle risk exists?

**Q24.6 [S] (Code)** What is missing from this Deployment?

```yaml
# No PodDisruptionBudget configured
```

Follow-up questions:

- **Q24.6.1:** What availability risk exists?

**Q24.7 [S] (Code)** What is missing from this Deployment?

```yaml
# No topologySpreadConstraints
```

Follow-up questions:

- **Q24.7.1:** What failure-domain risk exists?

**Q24.8 [S] (Code)** What is missing from this Deployment?

```yaml
# No podAntiAffinity
```

Follow-up questions:

- **Q24.8.1:** What co-location risk exists?

**Q24.9 [S] (Code)** What is missing from this namespace?

```yaml
# No NetworkPolicy configured
```

Follow-up questions:

- **Q24.9.1:** What lateral-movement risk exists?

**Q24.10 [S] (Code)** What is wrong with this security context?

```yaml
securityContext: {}
```

Follow-up questions:

- **Q24.10.1:** What privileges are left open?

**Q24.11 [S] (Code)** What is wrong with this security context?

```yaml
securityContext:
  readOnlyRootFilesystem: false
```

Follow-up questions:

- **Q24.11.1:** What persistence risk exists?

**Q24.12 [S] (Code)** What is wrong with this security context?

```yaml
securityContext:
  runAsNonRoot: false
```

Follow-up questions:

- **Q24.12.1:** What privilege risk exists?

**Q24.13 [S] (Code)** What is wrong with this chart?

```yaml
# No values.schema.json
```

Follow-up questions:

- **Q24.13.1:** What validation risk exists?

**Q24.14 [S] (Code)** What is wrong with this chart?

```yaml
# values.yaml
password: secret123
```

Follow-up questions:

- **Q24.14.1:** Where is the secret exposed?

**Q24.15 [S] (Code)** What is wrong with this chart?

```yaml
# templates/deployment.yaml
resources: {}
```

Follow-up questions:

- **Q24.15.1:** What scheduling and runtime risk exists?

**Q24.16 [S] (Code)** What is wrong with this Flux Kustomization?

```yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
spec:
  prune: false
```

Follow-up questions:

- **Q24.16.1:** What orphan-resource risk exists?

**Q24.17 [S] (Code)** What is wrong with this Flux Kustomization?

```yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
spec:
  # No healthChecks
```

Follow-up questions:

- **Q24.17.1:** What dependency risk exists?

**Q24.18 [S] (Code)** What is wrong with this Flux Kustomization?

```yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
spec:
  # No dependsOn
```

Follow-up questions:

- **Q24.18.1:** What ordering risk exists?

**Q24.19 [S] (Code)** What is wrong with this Terraform backend?

```hcl
terraform {
  backend "local" {}
}
```

Follow-up questions:

- **Q24.19.1:** What state-management risk exists?

**Q24.20 [S] (Code)** What is wrong with this Terraform backend?

```hcl
terraform {
  backend "azurerm" {}
}
# No state locking configuration
```

Follow-up questions:

- **Q24.20.1:** What concurrency risk exists?

**Q24.21 [S] (Code)** What is wrong with this resource?

```hcl
resource "aws_instance" "web" {
  count = length(var.instances)
  # ...
}
```

Follow-up questions:

- **Q24.21.1:** What replacement risk exists when order changes?

**Q24.22 [S] (Code)** What is wrong with this provider configuration?

```hcl
terraform {
  required_providers {
    aws = {
      source = "hashicorp/aws"
    }
  }
}
```

Follow-up questions:

- **Q24.22.1:** What upgrade risk exists?

**Q24.23 [S] (Code)** What is wrong with this database resource?

```hcl
resource "aws_db_instance" "main" {
  # No prevent_destroy
}
```

Follow-up questions:

- **Q24.23.1:** What deletion risk exists?

**Q24.24 [S] (Code)** What is wrong with this output?

```hcl
output "db_password" {
  value = aws_db_instance.main.password
}
# No sensitive = true
```

Follow-up questions:

- **Q24.24.1:** Where is the secret exposed?

**Q24.25 [S] (Code)** What is wrong with this .NET startup?

```csharp
public static void Main(string[] args)
{
    var host = Host.CreateDefaultBuilder(args).Build();
    host.Run();
}
```

Follow-up questions:

- **Q24.25.1:** What graceful-shutdown risk exists?

**Q24.26 [S] (Code)** What is missing from this .NET application?

```csharp
app.MapGet("/", () => "Hello");
// No /health endpoint
```

Follow-up questions:

- **Q24.26.1:** What orchestration risk exists?

**Q24.27 [S] (Code)** What is wrong with this HTTP client usage?

```csharp
public async Task CallAsync()
{
    using var client = new HttpClient();
    await client.GetAsync(url);
}
```

Follow-up questions:

- **Q24.27.1:** What connection risk exists?

**Q24.28 [S] (Code)** What is wrong with this call?

```csharp
public async Task<Data> GetDataAsync()
{
    return await _httpClient.GetFromJsonAsync<Data>(url);
}
```

Follow-up questions:

- **Q24.28.1:** What lifecycle control is missing?

**Q24.29 [S] (Code)** What is wrong with this EF Core usage?

```csharp
public void Configure(IApplicationBuilder app)
{
    using var scope = app.ApplicationServices.CreateScope();
    var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    db.Database.Migrate();
}
```

Follow-up questions:

- **Q24.29.1:** What deadlock risk exists across replicas?

**Q24.30 [S] (Code)** What is wrong with this Data Protection setup?

```csharp
services.AddDataProtection();
// No persistence configured
```

Follow-up questions:

- **Q24.30.1:** What authentication risk exists across replicas?

---

## 25. Scenario-Based Interviews

Long-form scenarios for a 20–40 minute interview conversation. Each opens with a realistic situation; follow-ups explore diagnosis, trade-offs, and prevention.

**Q25.1 [S] (Scenario)** A Pod is in `CrashLoopBackOff`.

*Short alternative (optional):* "Tell me how you've debugged a Pod that keeps crashing."

Follow-up questions:

- **Q25.1.1:** Which status, events, current logs, previous logs, command, and dependency evidence would you inspect?
- **Q25.1.2:** What would you fix?
- **Q25.1.3:** How would you prevent recurrence?

**Q25.2 [S] (Scenario)** A Pod remains `Pending` although cluster nodes appear healthy.

Follow-up questions:

- **Q25.2.1:** How would requests, affinity, taints, volume binding, and quotas explain it?
- **Q25.2.2:** What would you change?
- **Q25.2.3:** How would you prevent recurrence?

**Q25.3 [S] (Scenario)** A container is repeatedly `OOMKilled` while average memory looks normal.

Follow-up questions:

- **Q25.3.1:** Which peak usage, limit, runtime, and workload behavior would you investigate?
- **Q25.3.2:** What would you fix?
- **Q25.3.3:** How would you prevent recurrence?

**Q25.4 [S] (Scenario)** A deployment is running, but its Service has no endpoints.

Follow-up questions:

- **Q25.4.1:** Which labels, selectors, readiness, and namespace assumptions would you verify?
- **Q25.4.2:** What would you fix?
- **Q25.4.3:** How would you prevent recurrence?

**Q25.5 [S] (Scenario)** An application works through port forwarding but returns 503 through Ingress.

Follow-up questions:

- **Q25.5.1:** Which Service port, target port, readiness, route, and controller logs would you inspect?
- **Q25.5.2:** What would you fix?
- **Q25.5.3:** How would you prevent recurrence?

**Q25.6 [S] (Scenario)** A rollout stalls with old and new Pods both present.

Follow-up questions:

- **Q25.6.1:** How would surge, unavailable capacity, readiness, quota, and scheduling constraints explain it?
- **Q25.6.2:** What would you change?
- **Q25.6.3:** How would you prevent recurrence?

**Q25.7 [S] (Scenario)** HPA creates more Pods, but a database connection limit causes a larger outage.

Follow-up questions:

- **Q25.7.1:** How would downstream-aware capacity limits change the policy?
- **Q25.7.2:** What would you fix?
- **Q25.7.3:** How would you prevent recurrence?

**Q25.8 [S] (Scenario)** An image takes several minutes to pull during rollout.

Follow-up questions:

- **Q25.8.1:** How would image size, registry locality, and node caching affect recovery?
- **Q25.8.2:** What would you change?
- **Q25.8.3:** How would you prevent recurrence?

**Q25.9 [S] (Scenario)** A Helm upgrade renders valid YAML but fails because a Deployment field is immutable.

Follow-up questions:

- **Q25.9.1:** How would you identify and safely migrate the resource?
- **Q25.9.2:** What would you fix?
- **Q25.9.3:** How would you prevent recurrence?

**Q25.10 [S] (Scenario)** A rollback restores Kubernetes manifests but cannot reverse a database migration.

Follow-up questions:

- **Q25.10.1:** How should release and schema strategy change?
- **Q25.10.2:** What would you change?
- **Q25.10.3:** How would you prevent recurrence?

**Q25.11 [S] (Scenario)** An engineer fixes production with `kubectl`, but Flux immediately reverts the change.

Follow-up questions:

- **Q25.11.1:** What is the correct emergency-change workflow?
- **Q25.11.2:** What would you change?
- **Q25.11.3:** How would you prevent recurrence?

**Q25.12 [S] (Scenario)** A `GitRepository` is ready, but its `Kustomization` applies an old revision.

Follow-up questions:

- **Q25.12.1:** Which artifact, path, interval, and dependency state would you inspect?
- **Q25.12.2:** What would you fix?
- **Q25.12.3:** How would you prevent recurrence?

**Q25.13 [S] (Scenario)** A Flux `Kustomization` prunes a production resource unexpectedly.

Follow-up questions:

- **Q25.13.1:** How should ownership, path boundaries, and review prevent this?
- **Q25.13.2:** What would you change?
- **Q25.13.3:** How would you prevent recurrence?

**Q25.14 [S] (Scenario)** A `HelmRelease` repeatedly fails and retries after a bad value change.

Follow-up questions:

- **Q25.14.1:** How would remediation, suspend, rollback, and Git revert be used?
- **Q25.14.2:** What would you fix?
- **Q25.14.3:** How would you prevent recurrence?

**Q25.15 [S] (Scenario)** A Git deploy key expires and all reconciliation stops.

Follow-up questions:

- **Q25.15.1:** Which alerts, credential rotation, and source redundancy should exist?
- **Q25.15.2:** What would you implement?
- **Q25.15.3:** How would you prevent recurrence?

**Q25.16 [S] (Scenario)** Terraform plans to recreate a production database after a resource rename.

Follow-up questions:

- **Q25.16.1:** How would a moved block preserve identity?
- **Q25.16.2:** What would you fix?
- **Q25.16.3:** How would you prevent recurrence?

**Q25.17 [S] (Scenario)** A state lock remains after a crashed process.

Follow-up questions:

- **Q25.17.1:** What evidence is required before force-unlocking it?
- **Q25.17.2:** What would you do?
- **Q25.17.3:** How would you prevent recurrence?

**Q25.18 [S] (Scenario)** A partial apply creates some resources and then fails.

Follow-up questions:

- **Q25.18.1:** How would you inspect state, refresh reality, and produce the next safe plan?
- **Q25.18.2:** What would you change?
- **Q25.18.3:** How would you prevent recurrence?

**Q25.19 [S] (Scenario)** Terraform and Flux both manage one Kubernetes namespace and continuously overwrite each other.

Follow-up questions:

- **Q25.19.1:** How should ownership be separated?
- **Q25.19.2:** What would you fix?
- **Q25.19.3:** How would you prevent recurrence?

**Q25.20 [S] (Scenario)** A secret is removed from Git history but remains in Flux artifacts and Terraform state.

Follow-up questions:

- **Q25.20.1:** Which systems require rotation and cleanup?
- **Q25.20.2:** What would you do?
- **Q25.20.3:** How would you prevent recurrence?

**Q25.21 [S] (Scenario)** A compromised application reaches arbitrary external hosts and cloud metadata.

Follow-up questions:

- **Q25.21.1:** Which network, workload-identity, and egress controls would contain it?
- **Q25.21.2:** What would you change?
- **Q25.21.3:** How would you prevent recurrence?

**Q25.22 [S] (Scenario)** An image tag is mutated after approval, so production runs unreviewed code.

Follow-up questions:

- **Q25.22.1:** How would digests, signing, and admission verification prevent this?
- **Q25.22.2:** What would you implement?
- **Q25.22.3:** How would you prevent recurrence?

**Q25.23 [S] (Scenario)** Data Protection keys are local to each replica, causing authentication-cookie failures.

Follow-up questions:

- **Q25.23.1:** Where should key material be persisted and protected?
- **Q25.23.2:** What would you fix?
- **Q25.23.3:** How would you prevent recurrence?

**Q25.24 [S] (Scenario)** Kestrel drops requests when Pods terminate during rollout.

Follow-up questions:

- **Q25.24.1:** How should readiness removal, grace period, and application shutdown coordinate?
- **Q25.24.2:** What would you fix?
- **Q25.24.3:** How would you prevent recurrence?

**Q25.25 [S] (Scenario)** An EF Core migration runs from every replica at startup and deadlocks deployment.

Follow-up questions:

- **Q25.25.1:** Why is a controlled migration Job safer?
- **Q25.25.2:** What would you change?
- **Q25.25.3:** How would you prevent recurrence?

**Q25.26 [S] (Scenario)** A small team wants Kubernetes mainly for portability.

Follow-up questions:

- **Q25.26.1:** Which operational capabilities and simpler alternatives should be evaluated first?
- **Q25.26.2:** What would you recommend?
- **Q25.26.3:** What would you consider for the long term?

**Q25.27 [S] (Scenario)** A platform uses one cluster for every environment and tenant.

Follow-up questions:

- **Q25.27.1:** Which isolation, blast-radius, and cost factors determine whether to split it?
- **Q25.27.2:** What would you recommend?
- **Q25.27.3:** How would you sequence the change?

**Q25.28 [S] (Scenario)** Application teams can edit Terraform, Helm, and production GitOps configuration without clear boundaries.

Follow-up questions:

- **Q25.28.1:** How would ownership and approvals be redesigned?
- **Q25.28.2:** What would you do?
- **Q25.28.3:** How would you measure progress?

**Q25.29 [S] (Scenario)** A multi-cluster estate has copied configuration that drifts by region.

Follow-up questions:

- **Q25.29.1:** How would bases, overlays, policy, and staged promotion work?
- **Q25.29.2:** What would you change?
- **Q25.29.3:** How would you prevent recurrence?

**Q25.30 [S] (Scenario)** Terraform provisions infrastructure reliably, but application teams wait days for a central team to deploy.

Follow-up questions:

- **Q25.30.1:** Which self-service platform capabilities are missing?
- **Q25.30.2:** What would you recommend?
- **Q25.30.3:** How would you measure improvement?

**Q25.31 [S] (Scenario)** Flux makes every cluster consistent, but a faulty shared baseline breaks all of them.

Follow-up questions:

- **Q25.31.1:** How would fleet rollout waves limit blast radius?
- **Q25.31.2:** What would you change?
- **Q25.31.3:** How would you prevent recurrence?

**Q25.32 [S] (Scenario)** Stateful systems are being moved into Kubernetes by default.

Follow-up questions:

- **Q25.32.1:** Which data, recovery, operator, and managed-service trade-offs would you challenge?
- **Q25.32.2:** What would you recommend?
- **Q25.32.3:** How would you sequence adoption?

**Q25.33 [S] (Scenario)** Leadership wants one universal Helm chart and Terraform module for all services.

Follow-up questions:

- **Q25.33.1:** How would you balance standardization against unusable abstraction?
- **Q25.33.2:** What would you recommend?
- **Q25.33.3:** How would you govern exceptions?

**Q25.34 [S] (Scenario)** Leadership asks whether the platform succeeded.

Follow-up questions:

- **Q25.34.1:** Which delivery, reliability, security, cost, and developer-experience outcomes would you measure?
- **Q25.34.2:** What would you recommend?
- **Q25.34.3:** How would you report them?

**Q25.35 [L] (Scenario)** A legacy application must move to Kubernetes without a long outage.

Follow-up questions:

- **Q25.35.1:** How would rehost, replatform, and incremental refactoring be sequenced?
- **Q25.35.2:** How would you keep the system shippable throughout?
- **Q25.35.3:** How would you measure progress?

**Q25.36 [L] (Scenario)** You are designing a multi-cluster, multi-region platform for a regulated enterprise.

Follow-up questions:

- **Q25.36.1:** How would you handle fleet inventory, baselines, promotion, and blast radius?
- **Q25.36.2:** How would you handle data residency and disaster recovery?
- **Q25.36.3:** How would you measure success?

**Q25.37 [L] (Scenario)** You are designing a platform operating model across many teams.

Follow-up questions:

- **Q25.37.1:** How would you define control-plane ownership, repository structure, and promotion boundaries?
- **Q25.37.2:** How would you balance standardization against team autonomy?
- **Q25.37.3:** How would you measure effectiveness?

**Q25.38 [A] (Scenario)** You are governing Kubernetes, Helm, Flux, and Terraform across an enterprise with many teams, legacy systems, and regulatory obligations.

Follow-up questions:

- **Q25.38.1:** What would you standardize, and what would you leave to teams?
- **Q25.38.2:** How would you handle regulated workloads?
- **Q25.38.3:** How would you measure whether the standards are succeeding?
- **Q25.38.4:** How would you evolve the standards over time without breaking teams?

**Q25.39 [A] (Scenario)** You are choosing between Kubernetes-native platforms and simpler managed hosting for a new workload.

Follow-up questions:

- **Q25.39.1:** What evidence would you require?
- **Q25.39.2:** What alternatives would you evaluate?
- **Q25.39.3:** How would you sequence adoption if Kubernetes is chosen?
- **Q25.39.4:** How would you measure whether the choice was right?

**Q25.40 [A] (Scenario)** You are designing the combined delivery model across a global enterprise with multiple clouds, clusters, and regulatory boundaries.

Follow-up questions:

- **Q25.40.1:** How would you divide responsibility between Terraform, Helm, Flux, and Kubernetes?
- **Q25.40.2:** How would you handle multi-region, multi-cloud, and data residency?
- **Q25.40.3:** How would you handle failover, disaster recovery, and compliance?
- **Q25.40.4:** How would you measure the model's effectiveness?

---

*End of question bank.*