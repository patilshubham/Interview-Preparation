# Kubernetes, Helm, Flux GitOps, and Terraform — Complete Interview Questions

Practical questions only. No repetition. Levels: **J** Junior · **M** Mid · **S** Senior · **L** Lead · **A** Architect. Follow-ups indented where they naturally occur in a real interview.

---

## 1. Prerequisites & Fundamentals

- **(J)** What is a Linux process?
  - What is a signal?
- **(J)** What is a container?
  - How does it differ from a virtual machine?
- **(J)** What is an image?
  - What is a registry?
- **(J)** What is HTTP?
  - What is DNS?
  - What is TLS?
- **(M)** What is YAML?
  - How does it differ from JSON?
- **(M)** What is Git?
  - What is a commit?
  - What is a branch?
- **(S)** What is infrastructure as code?
  - Why is it important?
- **(S)** What is an immutable artifact?
  - Why does immutability matter?
- **(S)** What is observability?
  - What are logs, metrics, and traces?
- **(S)** What is a health check?
  - Why is it important?

---

## 2. Combined Delivery Model

- **(J)** What is Git as source of truth?
  - Why does it matter?
- **(J)** What is Terraform used for?
  - What is Helm used for?
- **(J)** What is Flux used for?
  - What is Kubernetes used for?
- **(M)** How do these tools divide responsibility?
  - What owns what?
- **(M)** What happens when two tools manage the same resource?
  - Why is it a problem?
- **(S)** A team uses Terraform to manage Kubernetes resources that Flux also manages.
  - How would you resolve the ownership conflict?
- **(S)** A team wants one tool to do everything.
  - What problems does this create?
- **(L)** How would you define tool ownership boundaries for a platform?
- **(A)** How would you govern tool ownership across an enterprise?

---

## 3. Kubernetes Purpose & Architecture

- **(J)** What is Kubernetes?
  - What problem does it solve?
- **(J)** What is a cluster?
  - What is a node?
- **(J)** What is a control plane?
  - What is a worker node?
- **(M)** What is the API server?
  - What is etcd?
- **(M)** What is the scheduler?
  - What is the controller manager?
- **(S)** What is kubelet?
  - What is the container runtime?
- **(S)** What is declarative desired state?
  - How does self-healing work?
- **(S)** A cluster node becomes unhealthy.
  - How does Kubernetes respond?
- **(L)** How would you design a Kubernetes cluster for a workload?
- **(A)** How would you govern Kubernetes across an enterprise?

---

## 4. Core Kubernetes Objects

- **(J)** What is a Pod?
  - What is a container?
- **(J)** What is a ReplicaSet?
  - What is a Deployment?
- **(J)** What is a Service?
  - What is a ConfigMap?
- **(M)** What is a Secret?
  - What is a Namespace?
- **(M)** What is a ServiceAccount?
  - What is an Ingress?
- **(S)** What is a Job?
  - What is a CronJob?
- **(S)** What is a DaemonSet?
  - When would you use one?
- **(S)** What is a StatefulSet?
  - How does it differ from a Deployment?
- **(L)** How would you choose the correct workload controller?
- **(A)** How would you standardize workload patterns across an enterprise?

---

## 5. Object Metadata & Selection

- **(J)** What is a name?
  - What is a namespace?
- **(J)** What is a label?
  - What is a selector?
- **(M)** What is an annotation?
  - How does it differ from a label?
- **(M)** What is an owner reference?
  - How does garbage collection work?
- **(S)** A Service has no endpoints.
  - Which labels, selectors, and readiness assumptions would you verify?
- **(S)** A resource is accidentally deleted but should have been protected.
  - How would owner references and finalizers affect the outcome?
- **(L)** How would you design a labeling and annotation strategy?
- **(A)** How would you govern metadata standards across an enterprise?

---

## 6. Pods

- **(J)** What is a Pod?
  - Why is it ephemeral?
- **(J)** What is an init container?
  - How does it differ from a regular container?
- **(M)** What is a sidecar?
  - When would you use one?
- **(M)** What is restart behavior?
  - What is the restart policy?
- **(S)** What is a shared network namespace?
  - How does it affect communication?
- **(S)** A Pod has multiple containers that need to share data.
  - How would you design the volume sharing?
- **(L)** How would you design a Pod for a production workload?
- **(A)** How would you govern Pod design across an enterprise?

---

## 7. Deployments

- **(J)** What is a Deployment?
  - What is a desired replica count?
- **(M)** What is a ReplicaSet?
  - How does it relate to a Deployment?
- **(M)** What is a rolling update?
  - How does it work?
- **(S)** What is rollout status?
  - How would you check it?
- **(S)** What is a rollback?
  - How does it work?
- **(S)** A rollout stalls with old and new Pods both present.
  - How would surge, unavailable capacity, readiness, quota, and scheduling constraints explain it?
- **(S)** A Deployment is running, but its Service has no endpoints.
  - Which labels, selectors, readiness, and namespace assumptions would you verify?
- **(L)** How would you design a Deployment for a production workload?
- **(A)** How would you standardize Deployments across an enterprise?

---

## 8. Services

- **(J)** What is a Service?
  - What is a ClusterIP?
- **(J)** What is a NodePort?
  - What is a LoadBalancer?
- **(M)** What is a headless Service?
  - When would you use one?
- **(M)** What is a stable virtual IP?
  - How does it work?
- **(S)** What is label-based endpoint selection?
  - How does it work?
- **(S)** A Service resolves in one namespace but not another.
  - How would Kubernetes DNS names and Network Policies affect the diagnosis?
- **(S)** An application works through port forwarding but returns 503 through Ingress.
  - Which Service port, target port, readiness, route, and controller logs would you inspect?
- **(L)** How would you design Service networking for a workload?
- **(A)** How would you govern Service design across an enterprise?

---

## 9. Configuration & Secrets

- **(J)** What is a ConfigMap?
  - What is a Secret?
- **(J)** What is an environment variable?
  - What is a mounted file?
- **(M)** How do ConfigMaps and Secrets differ?
  - When would you use each?
- **(M)** What is configuration reload behavior?
  - How does it work?
- **(S)** What is an immutable configuration?
  - Why is it important?
- **(S)** A configuration change is visible in a ConfigMap but not in the running process.
  - Which mount, environment-variable, reload, and rollout behavior matters?
- **(S)** A secret is removed from Git history but remains in running Pods.
  - How would you rotate and clean up?
- **(L)** How would you design configuration and secret delivery?
- **(A)** How would you govern secrets across an enterprise?

---

## 10. Health Probes

- **(J)** What is a startup probe?
  - What is a readiness probe?
  - What is a liveness probe?
- **(M)** How do they differ?
  - What happens when each fails?
- **(M)** What is a safe failure threshold?
  - How would you set one?
- **(S)** What is probe independence?
  - Why does it matter?
- **(S)** A liveness probe restarts a slow-starting application continuously.
  - How should startup, readiness, and liveness probes differ?
- **(S)** Health probes call a slow downstream service and make all replicas unready during its outage.
  - How should liveness, readiness, and degradation be designed?
- **(L)** How would you design health probes for a workload?
- **(A)** How would you standardize probe design across an enterprise?

---

## 11. Resource Management

- **(J)** What is a CPU request?
  - What is a CPU limit?
- **(J)** What is a memory request?
  - What is a memory limit?
- **(M)** What is scheduling capacity?
  - How do requests affect it?
- **(M)** What is throttling?
  - When does it occur?
- **(S)** What is out-of-memory termination?
  - How does it work?
- **(S)** What are Quality of Service classes?
  - How are they determined?
- **(S)** A container is repeatedly OOMKilled while average memory looks normal.
  - Which peak usage, limit, runtime, and workload behavior would you investigate?
- **(S)** Pods are CPU-throttled despite unused node capacity.
  - How would CPU limits and runtime behavior explain this?
- **(L)** How would you design resource management for a workload?
- **(A)** How would you govern resource standards across an enterprise?

---

## 12. Basic Networking

- **(J)** What is a Pod IP?
  - What is Service DNS?
- **(M)** What is in-cluster communication?
  - How does it work?
- **(M)** What is an Ingress?
  - How does it route traffic?
- **(S)** What is a Network Policy?
  - How does it work?
- **(S)** A Pod can reach some services but not others.
  - How would Network Policies and DNS affect the diagnosis?
- **(L)** How would you design networking for a Kubernetes workload?
- **(A)** How would you govern networking across an enterprise?

---

## 13. Basic Storage

- **(J)** What is an ephemeral volume?
  - What is a PersistentVolume?
- **(M)** What is a PersistentVolumeClaim?
  - What is a StorageClass?
- **(M)** What is dynamic provisioning?
  - How does it work?
- **(S)** What are access modes?
  - How do they differ?
- **(S)** What is a reclaim policy?
  - Why does it matter?
- **(S)** A stateful workload is moved into Kubernetes.
  - Which data, recovery, operator, and managed-service trade-offs would you challenge?
- **(L)** How would you design storage for a Kubernetes workload?
- **(A)** How would you govern storage across an enterprise?

---

## 14. Git Fundamentals for Delivery

- **(J)** What is a small commit?
  - Why does it matter?
- **(J)** What is a pull request?
  - What is a protected branch?
- **(M)** What is a tag?
  - What is a release?
- **(M)** What is a revert?
  - How does it differ from a rollback?
- **(S)** What is an auditable rollback?
  - How would you implement it?
- **(S)** A generated credential is committed to Git.
  - How would you contain and prevent recurrence?
- **(L)** How would you design a Git workflow for a platform?
- **(A)** How would you govern source control across an enterprise?

---

## 15. Helm Fundamentals

- **(J)** What is a Helm chart?
  - What is a release?
- **(J)** What is `Chart.yaml`?
  - What is `values.yaml`?
- **(M)** What is a template?
  - What is a values override?
- **(M)** What is a chart repository?
  - What is an OCI registry?
- **(S)** What is install?
  - What is upgrade?
  - What is rollback?
  - What is uninstall?
- **(S)** What is a Helm hook?
  - When would you use one?
- **(S)** A Helm upgrade renders valid YAML but fails because a Deployment field is immutable.
  - How would you identify and safely migrate the resource?
- **(S)** A value intended as a string is rendered as a boolean or number.
  - How would schema validation and quoting prevent the failure?
- **(L)** How would you design a Helm chart for a production workload?
- **(A)** How would you govern Helm across an enterprise?

---

## 16. GitOps Fundamentals

- **(J)** What is GitOps?
  - What is declarative configuration?
- **(J)** What is versioned history?
  - Why is it important?
- **(M)** What is pull-based deployment?
  - How does it differ from push-based?
- **(M)** What is automated reconciliation?
  - How does it work?
- **(S)** What is drift detection?
  - How does it work?
- **(S)** What is desired state versus live state?
  - Why does it matter?
- **(S)** An engineer fixes production with `kubectl`, but Flux immediately reverts the change.
  - What is the correct emergency-change workflow?
- **(L)** How would you design a GitOps workflow?
- **(A)** How would you govern GitOps across an enterprise?

---

## 17. Flux Fundamentals

- **(J)** What is Flux bootstrap?
  - What is a source controller?
- **(J)** What is a Kustomize controller?
  - What is a Helm controller?
- **(M)** What is a notification controller?
  - What does it do?
- **(M)** What is a `GitRepository`?
  - What is a `Kustomization`?
  - What is a `HelmRelease`?
- **(S)** A `GitRepository` is ready, but its `Kustomization` applies an old revision.
  - Which artifact, path, interval, and dependency state would you inspect?
- **(S)** A Flux `Kustomization` prunes a production resource unexpectedly.
  - How should ownership, path boundaries, and review prevent this?
- **(L)** How would you design Flux for a platform?
- **(A)** How would you govern Flux across an enterprise?

---

## 18. Terraform Fundamentals

- **(J)** What is declarative infrastructure?
  - What is HCL?
- **(J)** What is a provider?
  - What is a resource?
- **(M)** What is a data source?
  - What is a variable?
  - What is a local value?
  - What is an output?
- **(M)** What is plan?
  - What is apply?
- **(S)** What is state?
  - Why does Terraform need it?
- **(S)** What is remote state?
  - What is state locking?
- **(S)** Terraform plans to recreate a production database after a resource rename.
  - How would a moved block preserve identity?
- **(S)** Two pipelines attempt to apply the same state concurrently.
  - How should remote locking and pipeline ownership prevent corruption?
- **(L)** How would you design a Terraform workflow?
- **(A)** How would you govern Terraform across an enterprise?

---

## 19. Terraform Workflow

- **(J)** What is `terraform init`?
  - What is `terraform plan`?
- **(M)** What is `terraform apply`?
  - What is `terraform fmt`?
  - What is `terraform validate`?
- **(M)** What is a saved plan?
  - Why would you use one?
- **(S)** What is plan review?
  - How would you implement it?
- **(S)** What is drift detection?
  - How does it work?
- **(S)** A partial apply creates some resources and then fails.
  - How would you inspect state, refresh reality, and produce the next safe plan?
- **(L)** How would you design a Terraform delivery pipeline?
- **(A)** How would you govern Terraform delivery across an enterprise?

---

## 20. Common Anti-Patterns

- **(J)** What is a mutable `latest` image tag?
  - Why is it problematic?
- **(J)** What is a manual production change?
  - Why is it an anti-pattern?
- **(M)** What is a secret committed to Git?
  - How would you prevent it?
- **(M)** What is a missing resource request?
  - What problems does it cause?
- **(S)** What is a liveness probe used as readiness?
  - Why is it dangerous?
- **(S)** What is one giant Helm chart for unrelated systems?
  - What problems does it create?
- **(S)** What is Terraform and Flux managing the same resource?
  - How would you resolve it?
- **(S)** What is coupling application deployments to infrastructure applies?
  - Why is it an anti-pattern?
- **(L)** How would you eliminate anti-patterns from a platform?
- **(A)** How would you govern against anti-patterns across an enterprise?

---

## 21. Kubernetes Reconciliation

- **(S)** What is spec versus status?
  - How does it work?
- **(S)** What is a controller?
  - How does it work?
- **(S)** What is eventual convergence?
  - Why does it matter?
- **(S)** What is resource generation?
  - What is observed generation?
- **(S)** What is a finalizer?
  - When would you use one?
- **(S)** What is a declarative update?
  - How does it differ from an imperative one?
- **(S)** A controller is not reconciling a resource.
  - How would you diagnose?
- **(L)** How would you design a custom controller?
- **(A)** How would you govern controllers across an enterprise?

---

## 22. Workload Controllers

- **(S)** What is a Deployment for?
  - What is a StatefulSet for?
- **(S)** What is a DaemonSet for?
  - When would you use one?
- **(S)** What is a Job for?
  - What is a CronJob for?
- **(S)** How do you choose the correct controller?
  - What factors matter?
- **(S)** A workload needs stable identity and storage.
  - Which controller would you use?
- **(S)** A workload needs to run on every node.
  - Which controller would you use?
- **(L)** How would you design workload controllers for a platform?
- **(A)** How would you govern workload controllers across an enterprise?

---

## 23. Pod Lifecycle

- **(S)** What is Pending?
  - What is Running?
- **(S)** What is Succeeded?
  - What is Failed?
- **(S)** What is ContainerWaiting?
  - What is ContainerRunning?
  - What is ContainerTerminated?
- **(S)** What is graceful termination?
  - How does it work?
- **(S)** What is a `preStop` hook?
  - When would you use one?
- **(S)** What is a termination grace period?
  - How would you configure it?
- **(S)** A Pod is healthy until its node is drained.
  - Which disruption budget, replica placement, and termination behavior determine availability?
- **(L)** How would you design Pod lifecycle management?
- **(A)** How would you govern Pod lifecycle across an enterprise?

---

## 24. Scheduling

- **(S)** What is a resource request?
  - How does it affect scheduling?
- **(S)** What is a node selector?
  - What is node affinity?
- **(S)** What is pod affinity?
  - What is pod anti-affinity?
- **(S)** What is a taint?
  - What is a toleration?
- **(S)** What is a topology spread constraint?
  - How does it work?
- **(S)** What is a priority class?
  - When would you use one?
- **(S)** A Pod remains Pending although cluster nodes appear healthy.
  - How would requests, affinity, taints, volume binding, and quotas explain it?
- **(L)** How would you design scheduling for a workload?
- **(A)** How would you govern scheduling across an enterprise?

---

## 25. Availability Controls

- **(S)** What is a multiple replica strategy?
  - Why is it important?
- **(S)** What is a PodDisruptionBudget?
  - How does it work?
- **(S)** What is anti-affinity across failure domains?
  - How does it improve availability?
- **(S)** What is a readiness gate?
  - How does it work?
- **(S)** What is a rolling-update surge?
  - What is unavailable capacity?
- **(S)** What is graceful connection draining?
  - How does it work?
- **(S)** A deployment is running, but its Service has no endpoints.
  - Which labels, selectors, readiness, and namespace assumptions would you verify?
- **(L)** How would you design availability controls for a workload?
- **(A)** How would you govern availability across an enterprise?

---

## 26. Autoscaling

- **(S)** What is Horizontal Pod Autoscaler?
  - How does it work?
- **(S)** What is CPU-based scaling?
  - What is memory-based scaling?
  - What is custom-metric scaling?
- **(S)** What is cluster autoscaling?
  - How does it interact with HPA?
- **(S)** What is KEDA?
  - How does event-driven scaling work?
- **(S)** What is scaling stabilization?
  - Why is it important?
- **(S)** What are downstream-capacity limits?
  - How would you protect them?
- **(S)** HPA does not scale because CPU requests are missing.
  - Why are requests part of utilization calculation?
- **(S)** HPA creates more Pods, but a database connection limit causes a larger outage.
  - How would downstream-aware capacity limits change the policy?
- **(L)** How would you design autoscaling for a workload?
- **(A)** How would you govern autoscaling across an enterprise?

---

## 27. Networking (Intermediate & Advanced)

- **(S)** What is Container Network Interface?
  - How does it work?
- **(S)** What is kube-proxy?
  - What is service routing?
- **(S)** What is CoreDNS?
  - How does it work?
- **(S)** What is an EndpointSlice?
  - How does it work?
- **(S)** What is an Ingress controller?
  - What does it do?
- **(S)** What is Gateway API?
  - How does it differ from Ingress?
- **(S)** What is a Network Policy?
  - What is ingress and egress?
- **(S)** What is TLS termination?
  - Where should it occur?
- **(S)** An application works through port forwarding but returns 503 through Ingress.
  - Which Service port, target port, readiness, route, and controller logs would you inspect?
- **(L)** How would you design advanced networking for a Kubernetes workload?
- **(A)** How would you govern networking across an enterprise?

---

## 28. Storage (Intermediate & Advanced)

- **(S)** What is dynamic provisioning?
  - How does it work?
- **(S)** What are access modes?
  - How do they differ?
- **(S)** What is a reclaim policy?
  - Why does it matter?
- **(S)** What is volume expansion?
  - How does it work?
- **(S)** What is a StatefulSet volume claim?
  - How does it work?
- **(S)** What is backup and restore responsibility?
  - Who owns it?
- **(S)** A stateful workload is moved into Kubernetes.
  - Which data, recovery, operator, and managed-service trade-offs would you challenge?
- **(L)** How would you design storage for a stateful workload?
- **(A)** How would you govern storage across an enterprise?

---

## 29. Configuration & Secret Delivery

- **(S)** What is environment-specific value?
  - How would you manage it?
- **(S)** What is immutable configuration?
  - Why is it important?
- **(S)** What is an external secret store?
  - How does it work?
- **(S)** What is Secret Store CSI Driver?
  - How does it work?
- **(S)** What is workload identity?
  - How does it work?
- **(S)** What is triggering rollout on configuration change?
  - How would you implement it?
- **(S)** What is secret rotation?
  - How would you automate it?
- **(S)** A secret mounted as a file rotates, but the .NET options object remains stale.
  - How should configuration reload and connection renewal work?
- **(L)** How would you design configuration and secret delivery?
- **(A)** How would you govern secrets across an enterprise?

---

## 30. Kubernetes Security

- **(S)** What is a ServiceAccount?
  - What is an RBAC Role?
  - What is a ClusterRole?
- **(S)** What is a RoleBinding?
  - What is a ClusterRoleBinding?
- **(S)** What is a security context?
  - How does it work?
- **(S)** What is running as non-root?
  - Why is it important?
- **(S)** What is a read-only root filesystem?
  - Why is it important?
- **(S)** What are Linux capabilities?
  - How would you limit them?
- **(S)** What is Pod Security Standards?
  - How does it work?
- **(S)** A Pod uses the default ServiceAccount and can read unrelated secrets.
  - Which RBAC and service-account changes are required?
- **(S)** A container runs as root with a writable filesystem and broad capabilities.
  - Which security-context controls would you introduce?
- **(L)** How would you design Kubernetes security for a workload?
- **(A)** How would you govern Kubernetes security across an enterprise?

---

## 31. Application Debugging

- **(S)** What is workload status?
  - How would you check it?
- **(S)** What are events?
  - How would you use them?
- **(S)** What are container logs?
  - What are previous-container logs?
- **(S)** What is resource description?
  - How would you use it?
- **(S)** What is a shell?
  - What is a debug container?
- **(S)** What is port forwarding?
  - How does it work?
- **(S)** What are Service endpoints?
  - How would you check them?
- **(S)** What are DNS and network checks?
  - How would you perform them?
- **(S)** A Pod is in `CrashLoopBackOff`.
  - Which status, events, current logs, previous logs, command, and dependency evidence would you inspect?
- **(L)** How would you troubleshoot a Kubernetes workload?
- **(A)** How would you govern troubleshooting across an enterprise?

---

## 32. Common Failure States

- **(S)** What is `Pending`?
  - How would you diagnose?
- **(S)** What is `CrashLoopBackOff`?
  - How would you diagnose?
- **(S)** What is `ImagePullBackOff`?
  - How would you diagnose?
- **(S)** What is `ErrImagePull`?
  - How would you diagnose?
- **(S)** What is `OOMKilled`?
  - How would you diagnose?
- **(S)** What is a failed readiness probe?
  - How would you diagnose?
- **(S)** What is eviction?
  - How would you diagnose?
- **(S)** What is an unschedulable Pod?
  - How would you diagnose?
- **(S)** A Pod remains Pending although cluster nodes appear healthy.
  - How would requests, affinity, taints, volume binding, and quotas explain it?
- **(L)** How would you troubleshoot common Kubernetes failures?
- **(A)** How would you govern failure handling across an enterprise?

---

## 33. Helm Chart Authoring

- **(S)** What is a template value?
  - How does it work?
- **(S)** What are built-in objects?
  - How would you use them?
- **(S)** What are functions and pipelines?
  - How do they work?
- **(S)** What are named templates?
  - What are helpers?
- **(S)** What are conditional resources?
  - How would you implement them?
- **(S)** What are loops?
  - How would you use them?
- **(S)** What are whitespace and quoting?
  - Why do they matter?
- **(S)** What is a release namespace?
  - What is a release name?
- **(S)** Teams cannot understand a chart with deeply nested conditionals.
  - When should templates be simplified or split?
- **(L)** How would you author a Helm chart for a platform?
- **(A)** How would you govern Helm charts across an enterprise?

---

## 34. Helm Values Design

- **(S)** What is a public values contract?
  - Why is it important?
- **(S)** What are safe defaults?
  - How would you design them?
- **(S)** What are environment overrides?
  - How would you manage them?
- **(S)** What is a values schema?
  - How does it work?
- **(S)** What is excessive templating?
  - Why is it problematic?
- **(S)** What are embedded secrets?
  - How would you avoid them?
- **(S)** What are backward-compatible value changes?
  - How would you implement them?
- **(S)** A chart upgrade changes defaults and silently alters production.
  - How should values contracts and versioning protect consumers?
- **(L)** How would you design a Helm values contract?
- **(A)** How would you govern Helm values across an enterprise?

---

## 35. Helm Release Lifecycle

- **(S)** What is an upgrade strategy?
  - How would you choose one?
- **(S)** What is an atomic upgrade?
  - How does it work?
- **(S)** What is wait and timeout?
  - How do they work?
- **(S)** What are rollback limits?
  - How would you configure them?
- **(S)** What are hooks?
  - How do they work?
- **(S)** What is release history?
  - How would you use it?
- **(S)** What is Custom Resource Definition handling?
  - Why is it problematic?
- **(S)** A rollback restores Kubernetes manifests but cannot reverse a database migration.
  - How should release and schema strategy change?
- **(S)** A pre-upgrade hook Job fails and remains in the cluster.
  - How should hook policy, diagnostics, and cleanup work?
- **(L)** How would you design a Helm release lifecycle?
- **(A)** How would you govern Helm releases across an enterprise?

---

## 36. Helm Testing & Validation

- **(S)** What is linting?
  - How would you use it?
- **(S)** What is local template rendering?
  - How does it work?
- **(S)** What is Kubernetes schema validation?
  - How does it work?
- **(S)** What is values-schema validation?
  - How does it work?
- **(S)** What are chart unit tests?
  - When would you use them?
- **(S)** What is ephemeral-cluster installation?
  - How does it work?
- **(S)** What is upgrade-path testing?
  - Why is it important?
- **(S)** A chart upgrade is incompatible with existing custom resources.
  - Which ordering and compatibility checks are needed?
- **(L)** How would you test Helm charts?
- **(A)** How would you govern Helm testing across an enterprise?

---

## 37. Git Repository Design

- **(S)** What is an application source repository?
  - What is an infrastructure repository?
- **(S)** What is an environment configuration repository?
  - How do they differ?
- **(S)** What is a monorepo?
  - What are multiple repositories?
- **(S)** What is directory-based environment configuration?
  - How does it work?
- **(S)** What is pull-request ownership?
  - How would you implement it?
- **(S)** What is `CODEOWNERS`?
  - How does it work?
- **(S)** What are signed commits?
  - Why are they important?
- **(S)** Application teams can edit Terraform, Helm, and production GitOps configuration without clear boundaries.
  - How would ownership and approvals be redesigned?
- **(L)** How would you design a Git repository structure for a platform?
- **(A)** How would you govern repository structure across an enterprise?

---

## 38. Kustomize with Flux

- **(S)** What are base resources?
  - What are overlays?
- **(S)** What are strategic merge patches?
  - What are JSON patches?
- **(S)** What are image overrides?
  - How do they work?
- **(S)** What are name and label transformations?
  - How do they work?
- **(S)** What is duplicated environment manifest avoidance?
  - How would you implement it?
- **(S)** A multi-cluster estate has copied configuration that drifts by region.
  - How would bases, overlays, policy, and staged promotion work?
- **(L)** How would you design Kustomize overlays for a platform?
- **(A)** How would you govern Kustomize across an enterprise?

---

## 39. Flux Sources

- **(S)** What is a `GitRepository`?
  - What is an `OCIRepository`?
  - What is a `HelmRepository`?
- **(S)** What is a source interval?
  - How does it work?
- **(S)** What is authentication?
  - How would you configure it?
- **(S)** What is an artifact revision?
  - How does it work?
- **(S)** What is source readiness?
  - How would you check it?
- **(S)** A Git deploy key expires and all reconciliation stops.
  - Which alerts, credential rotation, and source redundancy should exist?
- **(L)** How would you design Flux sources for a platform?
- **(A)** How would you govern Flux sources across an enterprise?

---

## 40. Flux Kustomizations

- **(S)** What is a path?
  - How does it work?
- **(S)** What is pruning?
  - How does it work?
- **(S)** What are health checks?
  - How do they work?
- **(S)** What are dependencies?
  - How do they work?
- **(S)** What is wait and timeout?
  - How do they work?
- **(S)** What is variable substitution?
  - How does it work?
- **(S)** What is suspend?
  - What is resume?
  - What is manual reconciliation?
- **(S)** A lower-level platform `Kustomization` is unhealthy, but application reconciliation starts anyway.
  - How should dependencies and health checks be modeled?
- **(L)** How would you design Flux Kustomizations for a platform?
- **(A)** How would you govern Flux Kustomizations across an enterprise?

---

## 41. Flux Helm Releases

- **(S)** What is a chart source?
  - How does it work?
- **(S)** What are values and values references?
  - How do they work?
- **(S)** What is install remediation?
  - What is upgrade remediation?
- **(S)** What is drift detection?
  - How does it work?
- **(S)** What are release dependencies?
  - How do they work?
- **(S)** What is test behavior?
  - What is rollback behavior?
- **(S)** What is suspend?
  - What is reconcile?
- **(S)** A `HelmRelease` repeatedly fails and retries after a bad value change.
  - How would remediation, suspend, rollback, and Git revert be used?
- **(L)** How would you design Flux Helm releases for a platform?
- **(A)** How would you govern Flux Helm releases across an enterprise?

---

## 42. GitOps Promotion

- **(S)** What is a pull request between environment configurations?
  - How does it work?
- **(S)** What is image digest?
  - What is immutable tag update?
- **(S)** What is automated image policy?
  - How does it work?
- **(S)** What is staging verification?
  - How would you implement it?
- **(S)** What is production approval?
  - How would you implement it?
- **(S)** What is revert-based rollback?
  - How does it work?
- **(S)** Image automation updates production faster than teams can verify staging.
  - How should policy and promotion boundaries change?
- **(L)** How would you design a GitOps promotion workflow?
- **(A)** How would you govern GitOps promotion across an enterprise?

---

## 43. Terraform Dependency Graph

- **(S)** What are references?
  - How do they create dependencies?
- **(S)** What are implicit dependencies?
  - What are explicit dependencies?
- **(S)** What is parallel creation?
  - How does it work?
- **(S)** What are unknown values at plan time?
  - How do they affect planning?
- **(S)** What is unnecessary `depends_on`?
  - Why is it problematic?
- **(S)** A module has unnecessary dependencies that slow down applies.
  - How would you analyze and fix the graph?
- **(L)** How would you design a Terraform dependency graph?
- **(A)** How would you govern Terraform dependencies across an enterprise?

---

## 44. Terraform State

- **(S)** What is a resource address?
  - How does it work?
- **(S)** What is a remote backend?
  - Why is it important?
- **(S)** What is locking?
  - How does it work?
- **(S)** What are sensitive contents?
  - How would you protect them?
- **(S)** What is state backup?
  - What is state recovery?
- **(S)** What is drift?
  - How would you detect it?
- **(S)** What is importing existing resources?
  - How does it work?
- **(S)** What is moving resource addresses?
  - How does it work?
- **(S)** A resource was changed manually and the next plan wants to revert it.
  - How would you decide whether configuration or reality is authoritative?
- **(S)** A secret marked sensitive appears in the remote state.
  - What does the `sensitive` flag protect, and what storage controls are still required?
- **(S)** An engineer deletes a cloud resource outside Terraform during an incident.
  - How would refresh, import, replacement, and recovery decisions proceed?
- **(L)** How would you design Terraform state management?
- **(A)** How would you govern Terraform state across an enterprise?

---

## 45. Terraform Language & Resources

- **(S)** What are expressions?
  - What are collections?
- **(S)** What is `for_each`?
  - What is `count`?
  - How do they differ?
- **(S)** What are dynamic blocks?
  - When would you use them?
- **(S)** What are provider aliases?
  - How do they work?
- **(S)** What are lifecycle settings?
  - How do they work?
- **(S)** What are data sources?
  - How do they work?
- **(S)** What are outputs between layers?
  - How do they work?
- **(S)** Changing `count` order causes unrelated resources to be replaced.
  - When would stable `for_each` keys be safer?
- **(L)** How would you design Terraform configurations for a platform?
- **(A)** How would you govern Terraform configurations across an enterprise?

---

## 46. Terraform Modules

- **(S)** What is an input contract?
  - What is an output contract?
- **(S)** What is composition?
  - How does it work?
- **(S)** What is versioning?
  - How would you version modules?
- **(S)** What are reusable modules?
  - What are workload-specific modules?
- **(S)** What are deeply nested modules?
  - Why are they problematic?
- **(S)** What is provider configuration ownership?
  - Why does it matter?
- **(S)** Leadership wants one universal Terraform module for all services.
  - How would you balance standardization against unusable abstraction?
- **(L)** How would you design Terraform modules for a platform?
- **(A)** How would you govern Terraform modules across an enterprise?

---

## 47. Terraform Delivery

- **(S)** What is format?
  - What is validate?
  - What is lint?
- **(S)** What is a saved plan?
  - Why would you use one?
- **(S)** What is pull-request plan review?
  - How would you implement it?
- **(S)** What is separate plan and apply identity?
  - Why is it important?
- **(S)** What is a protected apply environment?
  - How would you implement it?
- **(S)** What are policy checks?
  - How do they work?
- **(S)** What is drift detection?
  - How does it work?
- **(S)** What is no local production apply?
  - Why is it important?
- **(S)** A provider upgrade changes defaults across many resources.
  - How should lock files, constraints, plans, and staged upgrades work?
- **(S)** A state lock remains after a crashed process.
  - What evidence is required before force-unlocking it?
- **(L)** How would you design Terraform delivery for a platform?
- **(A)** How would you govern Terraform delivery across an enterprise?

---

## 48. Tool Ownership Boundary

- **(S)** What does Terraform provision?
  - What does Flux reconcile?
- **(S)** What does Helm define?
  - What does Git record?
- **(S)** What is one authoritative reconciler per resource?
  - Why is it important?
- **(S)** Terraform and Flux both manage one Kubernetes namespace and continuously overwrite each other.
  - How should ownership be separated?
- **(S)** A team wants one tool to do everything.
  - What problems does this create?
- **(L)** How would you define tool ownership boundaries?
- **(A)** How would you govern tool ownership across an enterprise?

---

## 49. .NET Application Concerns

- **(S)** What is an ASP.NET Core health-check endpoint?
  - How does it work?
- **(S)** What is Kestrel graceful shutdown?
  - How does it work?
- **(S)** What is configuration from environment and mounted files?
  - How does it work?
- **(S)** What is secret-provider integration?
  - How does it work?
- **(S)** What is Data Protection key persistence?
  - Why is it important?
- **(S)** What is `ILogger` output to standard streams?
  - How does it work?
- **(S)** What is OpenTelemetry export?
  - How does it work?
- **(S)** What is an EF Core migration Job?
  - How does it work?
- **(S)** What is background worker concurrency?
  - What is idempotency?
- **(S)** An ASP.NET Core Pod becomes ready before migrations or required dependencies are usable.
  - What should readiness verify without creating cascading failure?
- **(S)** Data Protection keys are local to each replica, causing authentication-cookie failures.
  - Where should key material be persisted and protected?
- **(S)** Kestrel drops requests when Pods terminate during rollout.
  - How should readiness removal, grace period, and application shutdown coordinate?
- **(S)** An EF Core migration runs from every replica at startup and deadlocks deployment.
  - Why is a controlled migration Job safer?
- **(S)** A `BackgroundService` receives `SIGTERM` while processing a message.
  - How should cancellation, lock renewal, and idempotency interact?
- **(L)** How would you design a .NET application for Kubernetes?
- **(A)** How would you standardize .NET on Kubernetes across an enterprise?

---

## 50. Advanced Kubernetes Control-Plane Behavior

- **(S)** What is API persistence in etcd?
  - How does it work?
- **(S)** What is optimistic concurrency?
  - What is a resource version?
- **(S)** What is a watch-based controller?
  - How does it work?
- **(S)** What is leader election?
  - How does it work?
- **(S)** What is the admission chain?
  - How does it work?
- **(S)** What is API discovery?
  - How does it work?
- **(S)** What is a Custom Resource Definition?
  - What is an operator?
- **(S)** A CRD upgrade is incompatible with existing custom resources.
  - Which ordering and compatibility checks are needed?
- **(L)** How would you design a custom controller or operator?
- **(A)** How would you govern CRDs and operators across an enterprise?

---

## 51. Resource & Runtime Behavior

- **(S)** What is CPU throttling?
  - How does it work?
- **(S)** What is memory working set?
  - What is OOM selection?
- **(S)** What are Quality of Service classes?
  - How are they determined?
- **(S)** What are ephemeral-storage limits?
  - How do they work?
- **(S)** What is node pressure?
  - What is eviction?
- **(S)** What are container runtime signals?
  - How do they work?
- **(S)** What is .NET runtime behavior under container limits?
  - How does it differ from VM behavior?
- **(S)** .NET reports the wrong memory behavior after container limits change.
  - Which runtime and Kubernetes memory metrics would you compare?
- **(L)** How would you design resource and runtime behavior for a workload?
- **(A)** How would you govern resource behavior across an enterprise?

---

## 52. Advanced Scheduling

- **(S)** What is topology-aware placement?
  - How does it work?
- **(S)** What is hard affinity?
  - What is preferred affinity?
- **(S)** What is disruption and autoscaler interaction?
  - How does it work?
- **(S)** What are dedicated node pools?
  - When would you use them?
- **(S)** What are Spot or preemptible nodes?
  - How would you handle interruption?
- **(S)** What are GPU or specialized nodes?
  - When would you use them?
- **(S)** What are scheduler-extender and custom-scheduler trade-offs?
  - When would you use them?
- **(S)** One tenant consumes most shared cluster capacity.
  - Which quotas, priorities, node pools, or dedicated boundaries would you use?
- **(L)** How would you design advanced scheduling for a workload?
- **(A)** How would you govern scheduling across an enterprise?

---

## 53. Advanced Autoscaling

- **(S)** What is HPA metric lag?
  - How does it affect scaling?
- **(S)** What are requests as utilization denominator?
  - Why does it matter?
- **(S)** What is scale-up behavior?
  - What is scale-down behavior?
- **(S)** What is KEDA queue-based scaling?
  - How does it work?
- **(S)** What is Vertical Pod Autoscaler?
  - What are the trade-offs?
- **(S)** What is cluster autoscaler bin packing?
  - How does it work?
- **(S)** What is cold-start and capacity-buffer strategy?
  - How would you design it?
- **(S)** Cluster autoscaling adds nodes too slowly for a traffic spike.
  - Which minimum capacity, overprovisioning, and startup optimizations would you consider?
- **(S)** Event-driven workers scale from queue depth but process duplicate messages during scale-in.
  - Which shutdown and idempotency controls are required?
- **(L)** How would you design advanced autoscaling for a workload?
- **(A)** How would you govern autoscaling across an enterprise?

---

## 54. Kubernetes Networking Depth

- **(S)** What is Pod-to-Pod routing?
  - How does it work?
- **(S)** What is Service virtual IP implementation?
  - How does it work?
- **(S)** What is source network address translation?
  - How does it work?
- **(S)** What is Ingress versus Gateway API?
  - How do they differ?
- **(S)** What is east-west traffic?
  - What is north-south traffic?
- **(S)** What is Network Policy default deny?
  - How would you implement it?
- **(S)** What is DNS caching?
  - What is DNS failure?
- **(S)** What is service mesh adoption criteria?
  - When would you use one?
- **(S)** An application works through port forwarding but returns 503 through Ingress.
  - Which Service port, target port, readiness, route, and controller logs would you inspect?
- **(L)** How would you design advanced networking for a Kubernetes workload?
- **(A)** How would you govern networking across an enterprise?

---

## 55. Multi-Tenancy & Isolation

- **(S)** What is a namespace boundary?
  - What is an RBAC boundary?
- **(S)** What is Network Policy isolation?
  - How does it work?
- **(S)** What is ResourceQuota?
  - What is LimitRange?
- **(S)** What is Pod Security admission?
  - How does it work?
- **(S)** What are dedicated node boundaries?
  - When would you use them?
- **(S)** What are dedicated cluster boundaries?
  - When would you use them?
- **(S)** What is soft multitenancy?
  - What is hard multitenancy?
- **(S)** A platform uses one cluster for every environment and tenant.
  - Which isolation, blast-radius, and cost factors determine whether to split it?
- **(L)** How would you design multi-tenancy for a platform?
- **(A)** How would you govern multi-tenancy across an enterprise?

---

## 56. Kubernetes Supply-Chain Security

- **(S)** What is a minimal base image?
  - Why is it important?
- **(S)** What is a non-root container?
  - Why is it important?
- **(S)** What is image vulnerability scanning?
  - How does it work?
- **(S)** What is image signing?
  - What is verification?
- **(S)** What is a software bill of materials?
  - How would you generate one?
- **(S)** What is registry trust?
  - How would you establish it?
- **(S)** What are admission policies?
  - How do they work?
- **(S)** What is build provenance?
  - How does it work?
- **(S)** An image tag is mutated after approval, so production runs unreviewed code.
  - How would digests, signing, and admission verification prevent this?
- **(L)** How would you design supply-chain security for Kubernetes?
- **(A)** How would you govern supply-chain security across an enterprise?

---

## 57. Policy as Code

- **(S)** What is admission validation?
  - How does it work?
- **(S)** What are built-in validating admission policies?
  - How do they work?
- **(S)** What is OPA Gatekeeper?
  - What is Kyverno?
- **(S)** What are required labels and ownership?
  - How would you enforce them?
- **(S)** What are approved registries?
  - How would you enforce them?
- **(S)** What are resource and security requirements?
  - How would you enforce them?
- **(S)** What is audit mode?
  - What is enforce mode?
- **(S)** An admission policy blocks an urgent deployment in production but not staging.
  - How should policy versions and audit-to-enforce rollout work?
- **(L)** How would you design policy as code for a platform?
- **(A)** How would you govern policy across an enterprise?

---

## 58. Advanced Helm Design

- **(S)** What is a library chart?
  - When would you use one?
- **(S)** What are chart dependencies?
  - How do they work?
- **(S)** What are global values trade-offs?
  - When would you use them?
- **(S)** What are template namespace collisions?
  - How would you avoid them?
- **(S)** What is deterministic rendering?
  - Why is it important?
- **(S)** What are CRD lifecycle limitations?
  - How would you handle them?
- **(S)** What are hook ordering and cleanup?
  - How do they work?
- **(S)** What is release ownership metadata?
  - How does it work?
- **(S)** Two charts create the same cluster-scoped resource and claim ownership.
  - Where should that resource be managed?
- **(L)** How would you design advanced Helm charts?
- **(A)** How would you govern Helm across an enterprise?

---

## 59. Helm Upgrade Safety

- **(S)** What are immutable-field changes?
  - How would you handle them?
- **(S)** What are stateful workload upgrades?
  - How do they differ?
- **(S)** What is database migration ordering?
  - Why does it matter?
- **(S)** What are pre-upgrade hooks?
  - What are post-upgrade hooks?
- **(S)** What are atomic rollback limitations?
  - When can rollback fail?
- **(S)** What is value-contract compatibility?
  - How would you maintain it?
- **(S)** What is stored release-state recovery?
  - How would you recover?
- **(S)** A rollback restores Kubernetes manifests but cannot reverse a database migration.
  - How should release and schema strategy change?
- **(L)** How would you design safe Helm upgrades?
- **(A)** How would you govern Helm upgrades across an enterprise?

---

## 60. Flux Reconciliation Internals

- **(S)** What is source artifact production?
  - How does it work?
- **(S)** What is dependency ordering?
  - How does it work?
- **(S)** What is server-side apply ownership?
  - How does it work?
- **(S)** What is inventory and pruning?
  - How does it work?
- **(S)** What is health assessment?
  - How does it work?
- **(S)** What is backoff and retry?
  - How does it work?
- **(S)** What are reconciliation intervals?
  - How do they work?
- **(S)** What are manual changes and drift correction?
  - How do they interact?
- **(S)** An engineer fixes production with `kubectl`, but Flux immediately reverts the change.
  - What is the correct emergency-change workflow?
- **(L)** How would you design Flux reconciliation for a platform?
- **(A)** How would you govern Flux reconciliation across an enterprise?

---

## 61. Flux Security & Tenancy

- **(S)** What are controller service accounts?
  - How do they work?
- **(S)** What is namespace-scoped reconciliation?
  - How does it work?
- **(S)** What is source authentication?
  - How does it work?
- **(S)** What are cross-namespace reference restrictions?
  - Why are they important?
- **(S)** What are SOPS-encrypted secrets?
  - How do they work?
- **(S)** What is external secret management?
  - How does it work?
- **(S)** What are repository and path ownership?
  - How would you define them?
- **(S)** What is tenant onboarding?
  - How would you design it?
- **(S)** An encrypted secret can be decrypted by more tenants than intended.
  - Which repository, key, and controller-service-account boundaries are wrong?
- **(L)** How would you design Flux security and tenancy?
- **(A)** How would you govern Flux security across an enterprise?

---

## 62. Flux Image Automation

- **(S)** What is image repository scanning?
  - How does it work?
- **(S)** What is an image policy?
  - How does it work?
- **(S)** What is update automation?
  - How does it work?
- **(S)** What is SemVer policy?
  - What is digest policy?
- **(S)** What is Git commit ownership?
  - How does it work?
- **(S)** What are promotion and approval boundaries?
  - How would you define them?
- **(S)** What is uncontrolled production update avoidance?
  - How would you implement it?
- **(S)** Image automation updates production faster than teams can verify staging.
  - How should policy and promotion boundaries change?
- **(L)** How would you design Flux image automation?
- **(A)** How would you govern image automation across an enterprise?

---

## 63. Progressive Delivery with GitOps

- **(S)** What are declarative canary resources?
  - How do they work?
- **(S)** What is metrics-based promotion?
  - How does it work?
- **(S)** What is traffic shifting?
  - How does it work?
- **(S)** What is automated rollback?
  - How does it work?
- **(S)** What are feature flags?
  - How do they separate deployment from release?
- **(S)** What is Git state versus runtime rollout state?
  - How do they interact?
- **(S)** What is failure diagnostics?
  - How would you perform it?
- **(S)** A canary looks healthy overall but fails for one customer segment.
  - Which cohort metrics and rollout controls are needed?
- **(L)** How would you design progressive delivery with GitOps?
- **(A)** How would you govern progressive delivery across an enterprise?

---

## 64. Terraform Planning Internals

- **(S)** What is refresh?
  - How does it work?
- **(S)** What is desired configuration?
  - How does it work?
- **(S)** What is prior state?
  - How does it work?
- **(S)** What are provider reads and diffs?
  - How do they work?
- **(S)** What is the dependency graph?
  - How does it work?
- **(S)** What is replacement?
  - What is in-place update?
- **(S)** What are unknown values?
  - What are sensitive values?
- **(S)** What are partial-apply implications?
  - How would you handle them?
- **(S)** A partial apply creates some resources and then fails.
  - How would you inspect state, refresh reality, and produce the next safe plan?
- **(L)** How would you design Terraform planning for a platform?
- **(A)** How would you govern Terraform planning across an enterprise?

---

## 65. Advanced Terraform State Operations

- **(S)** What is an import block?
  - How does it work?
- **(S)** What is a moved block?
  - How does it work?
- **(S)** What is a removed block?
  - How does it work?
- **(S)** What is state recovery?
  - How would you perform it?
- **(S)** What is state locking failure?
  - How would you handle it?
- **(S)** What is provider replacement?
  - How would you handle it?
- **(S)** What is refactoring without resource recreation?
  - How would you do it?
- **(S)** What is routine manual state edit avoidance?
  - Why is it important?
- **(S)** Terraform plans to recreate a production database after a resource rename.
  - How would a moved block preserve identity?
- **(L)** How would you design advanced Terraform state operations?
- **(A)** How would you govern Terraform state across an enterprise?

---

## 66. Terraform Lifecycle & Safety

- **(S)** What is `create_before_destroy`?
  - When would you use it?
- **(S)** What is `prevent_destroy`?
  - When would you use it?
- **(S)** What are `ignore_changes` risks?
  - Why are they dangerous?
- **(S)** What are preconditions?
  - What are postconditions?
- **(S)** What are timeouts?
  - How do they work?
- **(S)** What are provisioners?
  - Why are they a last resort?
- **(S)** What is destructive-plan review?
  - How would you implement it?
- **(S)** What is backup before state operations?
  - Why is it important?
- **(S)** A resource was changed manually and the next plan wants to revert it.
  - How would you decide whether configuration or reality is authoritative?
- **(L)** How would you design Terraform lifecycle and safety?
- **(A)** How would you govern Terraform lifecycle across an enterprise?

---

## 67. Terraform Module Architecture

- **(S)** What is a stable module contract?
  - How would you design one?
- **(S)** What is composition over deep abstraction?
  - Why is it important?
- **(S)** What is environment configuration outside modules?
  - How would you implement it?
- **(S)** What are version constraints?
  - How do they work?
- **(S)** What is a provider lock file?
  - Why is it important?
- **(S)** What is upgrade testing?
  - How would you perform it?
- **(S)** What is module deprecation?
  - How would you handle it?
- **(S)** What is universal module avoidance?
  - Why is it important?
- **(S)** Leadership wants one universal Terraform module for all services.
  - How would you balance standardization against unusable abstraction?
- **(L)** How would you design Terraform module architecture?
- **(A)** How would you govern Terraform modules across an enterprise?

---

## 68. Terraform Testing

- **(S)** What is static validation?
  - How does it work?
- **(S)** What are plan assertions?
  - How do they work?
- **(S)** What are native Terraform tests?
  - How do they work?
- **(S)** What are policy tests?
  - How do they work?
- **(S)** What are ephemeral integration tests?
  - How do they work?
- **(S)** What is idempotency?
  - Why is it important?
- **(S)** What are upgrade tests?
  - How would you perform them?
- **(S)** What are destruction and cleanup tests?
  - How would you perform them?
- **(S)** A provider upgrade changes defaults across many resources.
  - How should lock files, constraints, plans, and staged upgrades work?
- **(L)** How would you test Terraform code?
- **(A)** How would you govern Terraform testing across an enterprise?

---

## 69. Infrastructure Secrets & Identity

- **(S)** What is remote state encryption?
  - How does it work?
- **(S)** What are backend access controls?
  - How do they work?
- **(S)** What is CI workload identity federation?
  - How does it work?
- **(S)** What are short-lived cloud credentials?
  - Why are they preferred?
- **(S)** What are sensitive output limitations?
  - What do they protect?
- **(S)** What are secret references instead of secret values?
  - How would you implement them?
- **(S)** What is state-access auditing?
  - How would you implement it?
- **(S)** A secret is removed from Git history but remains in Flux artifacts and Terraform state.
  - Which systems require rotation and cleanup?
- **(L)** How would you design infrastructure secrets and identity?
- **(A)** How would you govern secrets across an enterprise?

---

## 70. Observability & SLOs

- **(S)** What are cluster and node metrics?
  - How would you collect them?
- **(S)** What are workload metrics?
  - How would you collect them?
- **(S)** What are Kubernetes events?
  - How would you use them?
- **(S)** What are application logs and traces?
  - How would you collect them?
- **(S)** What is deployment revision metadata?
  - Why is it important?
- **(S)** What are reconciliation metrics?
  - How would you collect them?
- **(S)** What is a Terraform run audit?
  - How would you implement it?
- **(S)** What are user-journey service-level objectives?
  - How would you define them?
- **(S)** Cluster logs are available, but no deployment or image revision is attached.
  - Which metadata is needed for incident correlation?
- **(L)** How would you design observability for a platform?
- **(A)** How would you govern observability across an enterprise?

---

## 71. Performance & Capacity

- **(S)** What are requests based on measured usage?
  - Why is it important?
- **(S)** What are limits and throttling impact?
  - How do they interact?
- **(S)** What is Pod density?
  - How does it affect performance?
- **(S)** What is startup and image-pull time?
  - How would you optimize it?
- **(S)** What is Ingress and service latency?
  - How would you optimize it?
- **(S)** What is autoscaling lag?
  - How would you reduce it?
- **(S)** What is load testing before policy tuning?
  - Why is it important?
- **(S)** What is capacity and quota planning?
  - How would you perform it?
- **(S)** An image takes several minutes to pull during rollout.
  - How would image size, registry locality, and node caching affect recovery?
- **(L)** How would you design performance and capacity for a platform?
- **(A)** How would you govern performance across an enterprise?

---

## 72. Disaster Recovery

- **(S)** What is rebuilding cluster infrastructure from Terraform?
  - How does it work?
- **(S)** What is restoring GitOps state from Git or OCI?
  - How does it work?
- **(S)** What is persistent-data backup and restore?
  - How does it work?
- **(S)** What is Terraform state backup?
  - How does it work?
- **(S)** What is registry availability?
  - Why does it matter?
- **(S)** What is secret and key recovery?
  - How does it work?
- **(S)** What is recovery-order testing?
  - How would you perform it?
- **(S)** What are RTO and RPO?
  - How do they drive design?
- **(S)** A Git or OCI registry outage occurs while the cluster is healthy.
  - Which workloads continue, and which recovery operations are affected?
- **(L)** How would you design disaster recovery for a platform?
- **(A)** How would you govern disaster recovery across an enterprise?

---

## 73. Platform Suitability

- **(S)** What is Kubernetes versus simpler managed hosting?
  - When would you choose each?
- **(S)** What is team scale and operational maturity?
  - How does it affect the decision?
- **(S)** What is workload diversity?
  - Why does it matter?
- **(S)** What are portability requirements?
  - How do they affect the decision?
- **(S)** What are reliability requirements?
  - How do they affect the decision?
- **(S)** What is total cost of ownership?
  - How would you evaluate it?
- **(S)** What is exit strategy?
  - Why does it matter?
- **(S)** A small team wants Kubernetes mainly for portability.
  - Which operational capabilities and simpler alternatives should be evaluated first?
- **(L)** How would you evaluate platform suitability?
- **(A)** How would you govern platform strategy across an enterprise?

---

## 74. Workload Architecture

- **(S)** What is a stateless service?
  - Why is it preferred?
- **(S)** What is stateful-service placement?
  - How would you decide?
- **(S)** What are background workloads?
  - What are scheduled workloads?
- **(S)** What is event-driven scaling?
  - How does it work?
- **(S)** What is sidecar justification?
  - When would you use one?
- **(S)** What is service-mesh justification?
  - When would you use one?
- **(S)** What are managed cloud dependencies?
  - How do they affect portability?
- **(S)** Stateful systems are being moved into Kubernetes by default.
  - Which data, recovery, operator, and managed-service trade-offs would you challenge?
- **(L)** How would you design workload architecture for a platform?
- **(A)** How would you govern workload architecture across an enterprise?

---

## 75. Resource Governance

- **(S)** What are request and limit standards?
  - How would you define them?
- **(S)** What are namespace quotas?
  - How do they work?
- **(S)** What are priority and disruption policies?
  - How do they work?
- **(S)** What are autoscaling guardrails?
  - How would you implement them?
- **(S)** What are capacity buffers?
  - How would you size them?
- **(S)** What is cost attribution?
  - How would you implement it?
- **(S)** What are noisy-neighbor controls?
  - How would you implement them?
- **(S)** One tenant consumes most shared cluster capacity.
  - Which quotas, priorities, node pools, or dedicated boundaries would you use?
- **(L)** How would you design resource governance for a platform?
- **(A)** How would you govern resource usage across an enterprise?

---

## 76. Deployment Architecture

- **(S)** What are immutable images?
  - Why are they important?
- **(S)** What are versioned Helm charts?
  - Why are they important?
- **(S)** What is environment configuration?
  - How would you manage it?
- **(S)** What is GitOps reconciliation?
  - How does it work?
- **(S)** What is progressive delivery?
  - How does it work?
- **(S)** What is database migration ownership?
  - Who owns it?
- **(S)** What is rollback?
  - What is roll-forward?
- **(S)** A blue-green release passes health checks but fails real business operations.
  - Which readiness and synthetic checks should control promotion?
- **(L)** How would you design deployment architecture for a platform?
- **(A)** How would you govern deployment across an enterprise?

---

## 77. GitOps Operating Model

- **(S)** What are repository and directory ownership?
  - How would you define them?
- **(S)** What are pull-request approval boundaries?
  - How would you define them?
- **(S)** What is a promotion strategy?
  - How would you design it?
- **(S)** What is an emergency change process?
  - How would you design it?
- **(S)** What is a drift policy?
  - How would you define it?
- **(S)** What is controller ownership?
  - Who owns it?
- **(S)** What is audit and compliance evidence?
  - How would you collect it?
- **(S)** Application teams can edit Terraform, Helm, and production GitOps configuration without clear boundaries.
  - How would ownership and approvals be redesigned?
- **(L)** How would you design a GitOps operating model?
- **(A)** How would you govern GitOps across an enterprise?

---

## 78. Terraform Operating Model

- **(S)** What are state and workspace boundaries?
  - How would you define them?
- **(S)** What is layered infrastructure?
  - How would you design it?
- **(S)** What is module ownership?
  - Who owns it?
- **(S)** What is plan and apply separation?
  - Why is it important?
- **(S)** What are identity and approval boundaries?
  - How would you define them?
- **(S)** What is upgrade cadence?
  - How would you define it?
- **(S)** What are break-glass state operations?
  - How would you design them?
- **(S)** A platform uses one Terraform state for everything.
  - What risks exist?
- **(L)** How would you design a Terraform operating model?
- **(A)** How would you govern Terraform across an enterprise?

---

## 79. Platform Engineering

- **(S)** What is a golden-path service template?
  - How would you design it?
- **(S)** What is a standard Helm contract?
  - How would you define it?
- **(S)** What is namespace provisioning?
  - How would you implement it?
- **(S)** What is workload identity?
  - How does it work?
- **(S)** What is secret delivery?
  - How would you implement it?
- **(S)** What are observability defaults?
  - How would you define them?
- **(S)** What are self-service environments?
  - How would you implement them?
- **(S)** What are escape hatches with ownership?
  - How would you design them?
- **(S)** Terraform provisions infrastructure reliably, but application teams wait days for a central team to deploy.
  - Which self-service platform capabilities are missing?
- **(L)** How would you build a platform?
- **(A)** How would you govern platform engineering across an enterprise?

---

## 80. Reliability Engineering

- **(S)** What is failure-mode analysis?
  - How would you perform it?
- **(S)** What are zone and node disruptions?
  - How would you handle them?
- **(S)** What is cluster upgrade behavior?
  - How does it work?
- **(S)** What is dependency degradation?
  - How would you handle it?
- **(S)** What is registry and Git outage?
  - How would you handle it?
- **(S)** What is reconciliation recovery?
  - How does it work?
- **(S)** What are backup and restore exercises?
  - How would you perform them?
- **(S)** What are game days?
  - How would you run them?
- **(S)** A Multi-AZ cluster still fails because every component depends on one NAT Gateway.
  - How would you find hidden single points of failure?
- **(L)** How would you design reliability engineering for a platform?
- **(A)** How would you govern reliability across an enterprise?

---

## 81. Security Engineering

- **(S)** What is software supply-chain trust?
  - How would you establish it?
- **(S)** What is workload identity?
  - How does it work?
- **(S)** What is least-privilege RBAC?
  - How would you implement it?
- **(S)** What is network segmentation?
  - How would you implement it?
- **(S)** What is Pod security?
  - How would you implement it?
- **(S)** What is secret and key lifecycle?
  - How would you manage it?
- **(S)** What is admission policy?
  - How does it work?
- **(S)** What is runtime detection?
  - What is incident response?
- **(S)** A compromised application reaches arbitrary external hosts and cloud metadata.
  - Which network, workload-identity, and egress controls would contain it?
- **(L)** How would you design security engineering for a platform?
- **(A)** How would you govern security across an enterprise?

---

## 82. Upgrade Strategy

- **(S)** What is Kubernetes version support?
  - How would you plan upgrades?
- **(S)** What is cluster add-on compatibility?
  - How would you verify it?
- **(S)** What is Custom Resource Definition compatibility?
  - How would you verify it?
- **(S)** What is Helm chart and application compatibility?
  - How would you verify it?
- **(S)** What are Flux controller upgrades?
  - How would you perform them?
- **(S)** What are Terraform and provider upgrades?
  - How would you perform them?
- **(S)** What is staged non-production validation?
  - How would you implement it?
- **(S)** What are rollback constraints?
  - How would you handle them?
- **(S)** A provider upgrade changes defaults across many resources.
  - How should lock files, constraints, plans, and staged upgrades work?
- **(L)** How would you design an upgrade strategy?
- **(A)** How would you govern upgrades across an enterprise?

---

## 83. Platform Metrics

- **(S)** What is deployment lead time?
  - How would you measure it?
- **(S)** What is change failure rate?
  - How would you measure it?
- **(S)** What is reconciliation success?
  - How would you measure it?
- **(S)** What is workload availability?
  - How would you measure it?
- **(S)** What is resource efficiency?
  - How would you measure it?
- **(S)** What is platform adoption?
  - How would you measure it?
- **(S)** What is developer wait time?
  - How would you measure it?
- **(S)** What is operational burden?
  - How would you measure it?
- **(S)** Leadership asks whether the platform succeeded.
  - Which delivery, reliability, security, cost, and developer-experience outcomes would you measure?
- **(L)** How would you measure platform success?
- **(A)** How would you govern platform metrics across an enterprise?

---

## 84. Platform Architecture

- **(S)** What are cloud account or subscription boundaries?
  - How would you design them?
- **(S)** What are network foundations?
  - How would you design them?
- **(S)** What is cluster provisioning with Terraform?
  - How does it work?
- **(S)** What is Flux bootstrap and tenancy?
  - How does it work?
- **(S)** What are Helm and Kustomize standards?
  - How would you define them?
- **(S)** What are identity, secrets, and policy services?
  - How would you design them?
- **(S)** What is central observability?
  - How would you implement it?
- **(S)** What is developer self-service?
  - How would you implement it?
- **(S)** A platform must support multiple teams with different needs.
  - How would you design the architecture?
- **(L)** How would you design a platform architecture?
- **(A)** How would you govern platform architecture across an enterprise?

---

## 85. Cluster Strategy

- **(S)** What are shared clusters?
  - What are dedicated clusters?
- **(S)** What is environment separation?
  - How would you implement it?
- **(S)** What are region and failure-domain placements?
  - How would you design them?
- **(S)** What are tenant isolation requirements?
  - How would you meet them?
- **(S)** What is fleet size and operational overhead?
  - How would you balance them?
- **(S)** What is cluster lifecycle?
  - How would you manage it?
- **(S)** What is workload placement policy?
  - How would you define it?
- **(S)** A platform uses one cluster for every environment and tenant.
  - Which isolation, blast-radius, and cost factors determine whether to split it?
- **(L)** How would you design a cluster strategy?
- **(A)** How would you govern cluster strategy across an enterprise?

---

## 86. Repository Architecture

- **(S)** What is an application source repository?
  - What is a Helm chart repository?
- **(S)** What is an infrastructure module repository?
  - What is a cluster configuration repository?
- **(S)** What is an environment desired state repository?
  - How do they relate?
- **(S)** What are promotion boundaries?
  - How would you define them?
- **(S)** What is ownership and access control?
  - How would you implement it?
- **(S)** Application teams can edit Terraform, Helm, and production GitOps configuration without clear boundaries.
  - How would ownership and approvals be redesigned?
- **(L)** How would you design repository architecture?
- **(A)** How would you govern repository architecture across an enterprise?

---

## 87. Control-Plane Ownership

- **(S)** What does Terraform control?
  - What does Flux control?
- **(S)** What do Kubernetes controllers control?
  - What does Helm define?
- **(S)** What does CI build and verify?
  - What does it not control?
- **(S)** What is avoiding multiple writers for one resource?
  - Why is it important?
- **(S)** Terraform and Flux both manage one Kubernetes namespace and continuously overwrite each other.
  - How should ownership be separated?
- **(S)** A team wants one tool to do everything.
  - What problems does this create?
- **(L)** How would you define control-plane ownership?
- **(A)** How would you govern control-plane ownership across an enterprise?

---

## 88. Multi-Cluster GitOps

- **(S)** What is a fleet inventory?
  - How would you maintain it?
- **(S)** What is cluster registration?
  - How does it work?
- **(S)** What are shared baselines?
  - What are cluster overlays?
- **(S)** What is tenant configuration?
  - How would you manage it?
- **(S)** What is staged promotion?
  - How would you implement it?
- **(S)** What is regional variance?
  - How would you handle it?
- **(S)** What is failure containment?
  - How would you design it?
- **(S)** Flux makes every cluster consistent, but a faulty shared baseline breaks all of them.
  - How would fleet rollout waves limit blast radius?
- **(L)** How would you design multi-cluster GitOps?
- **(A)** How would you govern multi-cluster GitOps across an enterprise?

---

## 89. Security Architecture

- **(S)** What is federated human identity?
  - What is federated workload identity?
- **(S)** What is private cluster access?
  - How does it work?
- **(S)** What are signed sources and artifacts?
  - How would you implement them?
- **(S)** What are admission and runtime controls?
  - How do they work?
- **(S)** What is secret-store integration?
  - How does it work?
- **(S)** What is Network Policy?
  - How would you implement it?
- **(S)** What is central audit and detection?
  - How would you implement it?
- **(S)** What is break-glass access?
  - How would you design it?
- **(S)** A regulated system requires approvals, but releases must remain frequent.
  - How would you automate evidence and use risk-based gates?
- **(L)** How would you design security architecture for a platform?
- **(A)** How would you govern security architecture across an enterprise?

---

## 90. Reliability Architecture

- **(S)** What is control-plane failure?
  - What is worker failure?
- **(S)** What is zone loss?
  - What is region loss?
- **(S)** What is Git and registry availability?
  - Why does it matter?
- **(S)** What is controller failure?
  - How would you handle it?
- **(S)** What is data backup and restoration?
  - How would you implement it?
- **(S)** What is cluster rebuild?
  - How would you perform it?
- **(S)** What are failover and recovery exercises?
  - How would you run them?
- **(S)** A regional outage affects a critical application.
  - How would RTO, RPO, data replication, traffic failover, and recovery testing determine the response?
- **(L)** How would you design reliability architecture for a platform?
- **(A)** How would you govern reliability architecture across an enterprise?

---

## 91. Delivery Governance

- **(S)** What is pull-request policy?
  - How would you define it?
- **(S)** What is separation of duties?
  - How would you implement it?
- **(S)** What is automated conformance?
  - How would you implement it?
- **(S)** What is progressive deployment?
  - How would you implement it?
- **(S)** What is emergency patching?
  - How would you handle it?
- **(S)** What is evidence and audit?
  - How would you collect it?
- **(S)** What is exception ownership and expiry?
  - How would you design it?
- **(S)** A central team approves every pipeline change.
  - How would you move to guardrails?
- **(L)** How would you design delivery governance?
- **(A)** How would you govern delivery across an enterprise?

---

## 92. Cost Architecture

- **(S)** What is cluster and node-pool utilization?
  - How would you measure it?
- **(S)** What is shared versus isolated capacity?
  - How would you balance them?
- **(S)** What is requests and limits accuracy?
  - Why does it matter?
- **(S)** What is autoscaling?
  - How does it affect cost?
- **(S)** What is Spot capacity?
  - How would you use it?
- **(S)** What is network and observability cost?
  - How would you control it?
- **(S)** What is showback?
  - What is chargeback?
- **(S)** Monthly cost doubles after a new feature launch.
  - How would tags, cost explorer, service metrics, and unit economics isolate the cause?
- **(L)** How would you design cost architecture for a platform?
- **(A)** How would you govern cost across an enterprise?

---

## 93. Migration Architecture

- **(S)** What is container readiness?
  - How would you assess it?
- **(S)** What is dependency externalization?
  - How would you implement it?
- **(S)** What are initial platform capabilities?
  - How would you define them?
- **(S)** What are workload migration waves?
  - How would you sequence them?
- **(S)** What is coexistence?
  - What is rollback?
- **(S)** What is a stateful workload strategy?
  - How would you design it?
- **(S)** What is decommissioning legacy delivery paths?
  - How would you perform it?
- **(S)** A legacy application must move to Kubernetes without a long outage.
  - How would rehost, replatform, and incremental refactoring be sequenced?
- **(L)** How would you plan a migration?
- **(A)** How would you govern migration across an enterprise?

---

## 94. Architecture Outcomes

- **(S)** What is deployment autonomy?
  - How would you measure it?
- **(S)** What is reproducibility?
  - How would you measure it?
- **(S)** What is security?
  - How would you measure it?
- **(S)** What is availability?
  - How would you measure it?
- **(S)** What is recovery capability?
  - How would you measure it?
- **(S)** What is developer experience?
  - How would you measure it?
- **(S)** What is cost efficiency?
  - How would you measure it?
- **(S)** What is operational complexity?
  - How would you measure it?
- **(S)** How would you measure architecture outcomes?
- **(L)** How would you design for architecture outcomes?
- **(A)** How would you govern architecture outcomes across an enterprise?

---

## 95. Scenario-Based Questions — Kubernetes Workload Troubleshooting

**S1. CrashLoopBackOff**
A Pod is in `CrashLoopBackOff`.
- Which status, events, current logs, previous logs, command, and dependency evidence would you inspect?
- What would you fix?

**S2. Pod Stuck Pending**
A Pod remains `Pending` although cluster nodes appear healthy.
- How would requests, affinity, taints, volume binding, and quotas explain it?
- What would you change?

**S3. OOMKilled with Normal Average Memory**
A container is repeatedly `OOMKilled` while average memory looks normal.
- Which peak usage, limit, runtime, and workload behavior would you investigate?
- What would you fix?

**S4. Service Has No Endpoints**
A deployment is running, but its Service has no endpoints.
- Which labels, selectors, readiness, and namespace assumptions would you verify?
- What would you fix?

**S5. DNS Works in One Namespace But Not Another**
A Service resolves in one namespace but not another.
- How would Kubernetes DNS names and Network Policies affect the diagnosis?
- What would you change?

**S6. Port Forward Works But Ingress Returns 503**
An application works through port forwarding but returns `503` through Ingress.
- Which Service port, target port, readiness, route, and controller logs would you inspect?
- What would you fix?

**S7. Rollout Stalls with Old and New Pods**
A rollout stalls with old and new Pods both present.
- How would surge, unavailable capacity, readiness, quota, and scheduling constraints explain it?
- What would you change?

**S8. Liveness Probe Restarts Slow-Starting App**
A liveness probe restarts a slow-starting application continuously.
- How should startup, readiness, and liveness probes differ?
- What would you fix?

**S9. ConfigMap Change Not Visible**
A configuration change is visible in a ConfigMap but not in the running process.
- Which mount, environment-variable, reload, and rollout behavior matters?
- What would you change?

**S10. Node Drain Causes Downtime**
A Pod is healthy until its node is drained.
- Which disruption budget, replica placement, and termination behavior determine availability?
- What would you fix?

---

## 96. Scenario-Based Questions — Performance & Scaling

**S11. CPU Low But Latency High**
CPU utilization is low, but requests queue and latency rises.
- Which custom metric or downstream bottleneck should drive scaling?
- What would you change?

**S12. HPA Does Not Scale**
HPA does not scale because CPU requests are missing.
- Why are requests part of utilization calculation?
- What would you fix?

**S13. HPA Causes Database Outage**
HPA creates more Pods, but a database connection limit causes a larger outage.
- How would downstream-aware capacity limits change the policy?
- What would you change?

**S14. CPU Throttling Despite Unused Node Capacity**
Pods are CPU-throttled despite unused node capacity.
- How would CPU limits and runtime behavior explain this?
- What would you fix?

**S15. Cluster Autoscaler Too Slow**
Cluster autoscaling adds nodes too slowly for a traffic spike.
- Which minimum capacity, overprovisioning, and startup optimizations would you consider?
- What would you change?

**S16. Duplicate Messages During Scale-In**
Event-driven workers scale from queue depth but process duplicate messages during scale-in.
- Which shutdown and idempotency controls are required?
- What would you fix?

**S17. Image Pull Too Slow**
An image takes several minutes to pull during rollout.
- How would image size, registry locality, and node caching affect recovery?
- What would you change?

**S18. Noisy Neighbor Tenant**
One tenant consumes most shared cluster capacity.
- Which quotas, priorities, node pools, or dedicated boundaries would you use?
- What would you change?

---

## 97. Scenario-Based Questions — Helm Failures & Design

**S19. Helm Upgrade Immutable Field Failure**
A Helm upgrade renders valid YAML but fails because a Deployment field is immutable.
- How would you identify and safely migrate the resource?
- What would you fix?

**S20. Helm Rollback Cannot Reverse Database Migration**
A rollback restores Kubernetes manifests but cannot reverse a database migration.
- How should release and schema strategy change?
- What would you change?

**S21. Value Rendered as Wrong Type**
A value intended as a string is rendered as a boolean or number.
- How would schema validation and quoting prevent the failure?
- What would you fix?

**S22. Two Charts Claim Same Resource**
Two charts create the same cluster-scoped resource and claim ownership.
- Where should that resource be managed?
- What would you change?

**S23. Pre-Upgrade Hook Fails and Remains**
A pre-upgrade hook Job fails and remains in the cluster.
- How should hook policy, diagnostics, and cleanup work?
- What would you fix?

**S24. Chart Too Complex to Understand**
Teams cannot understand a chart with deeply nested conditionals.
- When should templates be simplified or split?
- What would you change?

**S25. Chart Upgrade Silently Alters Production**
A chart upgrade changes defaults and silently alters production.
- How should values contracts and versioning protect consumers?
- What would you fix?

**S26. CRD Upgrade Incompatible**
A Custom Resource Definition upgrade is incompatible with existing custom resources.
- Which ordering and compatibility checks are needed?
- What would you change?

---

## 98. Scenario-Based Questions — Flux & GitOps Failures

**S27. Kubectl Fix Reverted by Flux**
An engineer fixes production with `kubectl`, but Flux immediately reverts the change.
- What is the correct emergency-change workflow?
- What would you change?

**S28. GitRepository Ready But Old Revision Applied**
A `GitRepository` is ready, but its `Kustomization` applies an old revision.
- Which artifact, path, interval, and dependency state would you inspect?
- What would you fix?

**S29. Kustomization Prunes Production Resource**
A Flux `Kustomization` prunes a production resource unexpectedly.
- How should ownership, path boundaries, and review prevent this?
- What would you change?

**S30. HelmRelease Repeatedly Fails**
A `HelmRelease` repeatedly fails and retries after a bad value change.
- How would remediation, suspend, rollback, and Git revert be used?
- What would you fix?

**S31. Lower-Level Kustomization Unhealthy But Apps Start**
A lower-level platform `Kustomization` is unhealthy, but application reconciliation starts anyway.
- How should dependencies and health checks be modeled?
- What would you change?

**S32. Git Deploy Key Expires**
A Git deploy key expires and all reconciliation stops.
- Which alerts, credential rotation, and source redundancy should exist?
- What would you implement?

**S33. Image Automation Too Fast for Staging**
Image automation updates production faster than teams can verify staging.
- How should policy and promotion boundaries change?
- What would you change?

**S34. Encrypted Secret Accessible by Too Many Tenants**
An encrypted secret can be decrypted by more tenants than intended.
- Which repository, key, and controller-service-account boundaries are wrong?
- What would you fix?

**S35. Flux Reports Success But App Broken**
Flux reports success, but users see a broken application.
- Which distinction between resource health and business health matters?
- What would you change?

---

## 99. Scenario-Based Questions — Terraform Failures & State

**S36. Terraform Plans to Recreate Database**
Terraform plans to recreate a production database after a resource rename.
- How would a moved block preserve identity?
- What would you change?

**S37. Concurrent State Apply**
Two pipelines attempt to apply the same state concurrently.
- How should remote locking and pipeline ownership prevent corruption?
- What would you fix?

**S38. Partial Apply Creates Some Resources**
A partial apply creates some resources and then fails.
- How would you inspect state, refresh reality, and produce the next safe plan?
- What would you change?

**S39. Manual Change Conflicts with Terraform**
A resource was changed manually and the next plan wants to revert it.
- How would you decide whether configuration or reality is authoritative?
- What would you change?

**S40. Sensitive Value in Remote State**
A secret marked sensitive appears in the remote state.
- What does the `sensitive` flag protect, and what storage controls are still required?
- What would you change?

**S41. Count Order Causes Replacement**
Changing `count` order causes unrelated resources to be replaced.
- When would stable `for_each` keys be safer?
- What would you fix?

**S42. Provider Upgrade Changes Defaults**
A provider upgrade changes defaults across many resources.
- How should lock files, constraints, plans, and staged upgrades work?
- What would you change?

**S43. State Lock Remains After Crash**
A state lock remains after a crashed process.
- What evidence is required before force-unlocking it?
- What would you do?

**S44. Terraform and Flux Fight Over Namespace**
Terraform and Flux both manage one Kubernetes namespace and continuously overwrite each other.
- How should ownership be separated?
- What would you change?

**S45. Cloud Resource Deleted Outside Terraform**
An engineer deletes a cloud resource outside Terraform during an incident.
- How would refresh, import, replacement, and recovery decisions proceed?
- What would you do?

---

## 100. Scenario-Based Questions — Security & Production Operations

**S46. Default ServiceAccount Can Read Secrets**
A Pod uses the default ServiceAccount and can read unrelated secrets.
- Which RBAC and service-account changes are required?
- What would you fix?

**S47. Compromised App Reaches External Hosts**
A compromised application reaches arbitrary external hosts and cloud metadata.
- Which network, workload-identity, and egress controls would contain it?
- What would you change?

**S48. Image Tag Mutated After Approval**
An image tag is mutated after approval, so production runs unreviewed code.
- How would digests, signing, and admission verification prevent this?
- What would you implement?

**S49. Container Runs as Root**
A container runs as root with a writable filesystem and broad capabilities.
- Which security-context controls would you introduce?
- What would you change?

**S50. Secret Removed from Git But Remains in Artifacts and State**
A secret is removed from Git history but remains in Flux artifacts and Terraform state.
- Which systems require rotation and cleanup?
- What would you do?

**S51. Admission Policy Blocks Urgent Deployment**
An admission policy blocks an urgent deployment in production but not staging.
- How should policy versions and audit-to-enforce rollout work?
- What would you change?

**S52. No Deployment Revision in Logs**
Cluster logs are available, but no deployment or image revision is attached.
- Which metadata is needed for incident correlation?
- What would you implement?

**S53. Git or OCI Registry Outage**
A Git or OCI registry outage occurs while the cluster is healthy.
- Which workloads continue, and which recovery operations are affected?
- What would you change?

---

## 101. Scenario-Based Questions — .NET Application Decisions

**S54. Pod Ready Before Migrations Complete**
An ASP.NET Core Pod becomes ready before migrations or required dependencies are usable.
- What should readiness verify without creating cascading failure?
- What would you fix?

**S55. Data Protection Keys Local to Each Replica**
Data Protection keys are local to each replica, causing authentication-cookie failures.
- Where should key material be persisted and protected?
- What would you change?

**S56. Kestrel Drops Requests During Rollout**
Kestrel drops requests when Pods terminate during rollout.
- How should readiness removal, grace period, and application shutdown coordinate?
- What would you fix?

**S57. EF Core Migration Runs from Every Replica**
An EF Core migration runs from every replica at startup and deadlocks deployment.
- Why is a controlled migration Job safer?
- What would you change?

**S58. BackgroundService Receives SIGTERM Mid-Process**
A `BackgroundService` receives `SIGTERM` while processing a message.
- How should cancellation, lock renewal, and idempotency interact?
- What would you fix?

**S59. Wrong Memory Behavior After Container Limits Change**
.NET reports the wrong memory behavior after container limits change.
- Which runtime and Kubernetes memory metrics would you compare?
- What would you change?

**S60. Health Probes Call Slow Downstream**
Health probes call a slow downstream service and make all replicas unready during its outage.
- How should liveness, readiness, and degradation be designed?
- What would you fix?

**S61. Secret Rotates But Options Object Stale**
A secret mounted as a file rotates, but the .NET options object remains stale.
- How should configuration reload and connection renewal work?
- What would you change?

---

## 102. Scenario-Based Questions — Senior & Architect Decisions

**S62. Kubernetes for Portability**
A small team wants Kubernetes mainly for portability.
- Which operational capabilities and simpler alternatives should be evaluated first?
- What would you recommend?

**S63. One Cluster for Everything**
A platform uses one cluster for every environment and tenant.
- Which isolation, blast-radius, and cost factors determine whether to split it?
- What would you recommend?

**S64. No Clear Ownership Boundaries**
Application teams can edit Terraform, Helm, and production GitOps configuration without clear boundaries.
- How would ownership and approvals be redesigned?
- What would you do?

**S65. Multi-Cluster Configuration Drift**
A multi-cluster estate has copied configuration that drifts by region.
- How would bases, overlays, policy, and staged promotion work?
- What would you change?

**S66. Central Team Bottleneck**
Terraform provisions infrastructure reliably, but application teams wait days for a central team to deploy.
- Which self-service platform capabilities are missing?
- What would you recommend?

**S67. Faulty Shared Baseline Breaks All Clusters**
Flux makes every cluster consistent, but a faulty shared baseline breaks all of them.
- How would fleet rollout waves limit blast radius?
- What would you change?

**S68. Stateful Systems Moved into Kubernetes by Default**
Stateful systems are being moved into Kubernetes by default.
- Which data, recovery, operator, and managed-service trade-offs would you challenge?
- What would you recommend?

**S69. Universal Helm Chart and Terraform Module**
Leadership wants one universal Helm chart and Terraform module for all services.
- How would you balance standardization against unusable abstraction?
- What would you recommend?

**S70. Measuring Platform Success**
Leadership asks whether the platform succeeded.
- Which delivery, reliability, security, cost, and developer-experience outcomes would you measure?
- What would you recommend?

---

## 103. Code Reading & Debugging

Read each snippet. What is wrong, and how would you fix it?

**(S)** No resource requests
```yaml
apiVersion: v1
kind: Pod
spec:
  containers:
    - name: app
      image: myapp:latest
      # No resources
```

**(S)** Latest tag
```yaml
image: myapp:latest
```

**(S)** Liveness probe as readiness
```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 80
  initialDelaySeconds: 5
# No readiness probe
```

**(S)** No startup probe for slow app
```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 80
  initialDelaySeconds: 5
  periodSeconds: 5
# No startupProbe
```

**(S)** Secret in plain YAML
```yaml
apiVersion: v1
kind: Secret
data:
  password: c2VjcmV0MTIz
```

**(S)** No PodDisruptionBudget
```yaml
# No PodDisruptionBudget configured
```

**(S)** No topology spread
```yaml
# No topologySpreadConstraints
```

**(S)** No anti-affinity
```yaml
# No podAntiAffinity
```

**(S)** No Network Policy
```yaml
# No NetworkPolicy configured
```

**(S)** No security context
```yaml
securityContext: {}
```

**(S)** No read-only root filesystem
```yaml
securityContext:
  readOnlyRootFilesystem: false
```

**(S)** No non-root user
```yaml
securityContext:
  runAsNonRoot: false
```

**(S)** Helm chart with no values schema
```yaml
# No values.schema.json
```

**(S)** Helm secret in values
```yaml
# values.yaml
password: secret123
```

**(S)** Helm chart with no resource defaults
```yaml
# templates/deployment.yaml
resources: {}
```

**(S)** Flux Kustomization without pruning
```yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
spec:
  prune: false
```

**(S)** Flux Kustomization without health checks
```yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
spec:
  # No healthChecks
```

**(S)** Flux with no dependency ordering
```yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
spec:
  # No dependsOn
```

**(S)** Terraform local state
```hcl
terraform {
  backend "local" {}
}
```

**(S)** Terraform no locking
```hcl
terraform {
  backend "azurerm" {}
}
# No state locking configuration
```

**(S)** Terraform count with unstable ordering
```hcl
resource "aws_instance" "web" {
  count = length(var.instances)
  # ...
}
```

**(S)** Terraform no version constraints
```hcl
terraform {
  required_providers {
    aws = {
      source = "hashicorp/aws"
    }
  }
}
```

**(S)** Terraform no lifecycle protection
```hcl
resource "aws_db_instance" "main" {
  # No prevent_destroy
}
```

**(S)** Terraform sensitive output
```hcl
output "db_password" {
  value = aws_db_instance.main.password
}
# No sensitive = true
```

**(S)** No graceful shutdown in .NET
```csharp
public static void Main(string[] args)
{
    var host = Host.CreateDefaultBuilder(args).Build();
    host.Run();
}
```

**(S)** No health check endpoint
```csharp
app.MapGet("/", () => "Hello");
// No /health endpoint
```

**(S)** New HttpClient per request
```csharp
public async Task CallAsync()
{
    using var client = new HttpClient();
    await client.GetAsync(url);
}
```

**(S)** No cancellation token
```csharp
public async Task<Data> GetDataAsync()
{
    return await _httpClient.GetFromJsonAsync<Data>(url);
}
```

**(S)** EF Core migration at startup
```csharp
public void Configure(IApplicationBuilder app)
{
    using var scope = app.ApplicationServices.CreateScope();
    var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    db.Database.Migrate();
}
```

**(S)** Static Data Protection keys
```csharp
services.AddDataProtection();
// No persistence configured
```

---

## 104. Real-World Scenario Scripts

**S71. The CrashLoopBackOff**
A Pod is in `CrashLoopBackOff`.
- How would you investigate?
- What would you fix?
- How would you prevent recurrence?

**S72. The Pending Pod**
A Pod remains `Pending` although nodes appear healthy.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S73. The OOMKilled Container**
A container is repeatedly `OOMKilled`.
- How would you investigate?
- What would you change?
- How would you prevent recurrence?

**S74. The Service with No Endpoints**
A Service has no endpoints despite running Pods.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S75. The Ingress 503**
An application works with port forwarding but returns 503 through Ingress.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S76. The Stalled Rollout**
A rollout stalls with old and new Pods both present.
- How would you investigate?
- What would you change?
- How would you prevent recurrence?

**S77. The HPA Database Outage**
HPA scales Pods but exhausts database connections.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S78. The Slow Image Pull**
An image takes minutes to pull during rollout.
- How would you investigate?
- What would you change?
- How would you prevent recurrence?

**S79. The Helm Immutable Field Failure**
A Helm upgrade fails because a Deployment field is immutable.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S80. The Helm Rollback Failure**
A Helm rollback restores manifests but cannot reverse a database migration.
- How would you diagnose?
- What would you change?
- How would you prevent recurrence?

**S81. The Flux Kubectl Revert**
An engineer fixes production with `kubectl`, but Flux reverts it.
- How would you respond?
- What would you change?
- How would you prevent recurrence?

**S82. The Flux Old Revision**
A `GitRepository` is ready but its `Kustomization` applies an old revision.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S83. The Flux Prune Disaster**
A Flux `Kustomization` prunes a production resource unexpectedly.
- How would you recover?
- What would you change?
- How would you prevent recurrence?

**S84. The Flux HelmRelease Failure Loop**
A `HelmRelease` repeatedly fails and retries after a bad value change.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S85. The Git Deploy Key Expiry**
A Git deploy key expires and all reconciliation stops.
- How would you detect?
- What would you implement?
- How would you prevent recurrence?

**S86. The Terraform Database Recreate**
Terraform plans to recreate a production database after a resource rename.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S87. The Terraform State Lock**
A state lock remains after a crashed process.
- How would you diagnose?
- What would you do?
- How would you prevent recurrence?

**S88. The Terraform Partial Apply**
A partial apply creates some resources and then fails.
- How would you recover?
- What would you change?
- How would you prevent recurrence?

**S89. The Terraform and Flux Conflict**
Terraform and Flux both manage one Kubernetes namespace and overwrite each other.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S90. The Secret in Multiple Systems**
A secret is removed from Git but remains in Flux artifacts and Terraform state.
- How would you contain?
- What would you rotate?
- How would you prevent recurrence?

**S91. The Compromised Pod**
A compromised application reaches arbitrary external hosts and cloud metadata.
- How would you contain?
- What would you change?
- How would you prevent recurrence?

**S92. The Image Tag Mutation**
An image tag is mutated after approval, so production runs unreviewed code.
- How would you detect?
- What would you fix?
- How would you prevent recurrence?

**S93. The .NET Data Protection Failure**
Data Protection keys are local to each replica, causing auth-cookie failures.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S94. The .NET Graceful Shutdown Failure**
Kestrel drops requests when Pods terminate during rollout.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S95. The .NET Migration Deadlock**
An EF Core migration runs from every replica at startup and deadlocks deployment.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S96. The Kubernetes for Portability Decision**
A small team wants Kubernetes mainly for portability.
- How would you evaluate?
- What would you recommend?
- What would you consider?

**S97. The One Cluster for Everything Decision**
A platform uses one cluster for every environment and tenant.
- How would you evaluate?
- What would you recommend?
- What would you consider?

**S98. The Universal Chart and Module Decision**
Leadership wants one universal Helm chart and Terraform module for all services.
- How would you evaluate?
- What would you recommend?
- What would you consider?

**S99. The Faulty Shared Baseline**
Flux makes every cluster consistent, but a faulty shared baseline breaks all of them.
- How would you recover?
- What would you change?
- How would you prevent recurrence?

**S100. The Platform Success Measurement**
Leadership asks whether the platform succeeded.
- Which outcomes would you measure?
- How would you measure them?
- How would you report them?