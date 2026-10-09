# CI/CD and DevOps — Complete Interview Questions

Practical questions only. No repetition. Levels: **J** Junior · **M** Mid · **S** Senior · **L** Lead · **A** Architect. Follow-ups indented where they naturally occur in a real interview.

---

## 1. Prerequisites & Git Fundamentals

- **(J)** What is Git?
  - What is a commit?
- **(J)** What is a branch?
  - What is a merge?
- **(J)** What is a tag?
  - What is a pull request?
- **(M)** What is the difference between merge and rebase?
  - When would you use each?
- **(M)** What is a conflict?
  - How would you resolve one?
- **(S)** What is a commit graph?
  - How does it affect branching strategy?
- **(S)** What is a protected branch?
  - Why does it matter?
- **(L)** How would you design a Git workflow for a large team?
  - What would you standardize?
- **(A)** How would you govern source control across an enterprise?

---

## 2. Software Development Lifecycle Basics

- **(J)** What is a software development lifecycle?
  - What are its phases?
- **(M)** What is the difference between waterfall and agile?
  - How does DevOps relate?
- **(M)** What is a build?
  - What is a release?
  - What is a deployment?
- **(S)** What is the difference between continuous integration and continuous delivery?
- **(S)** What is continuous deployment?
  - How does it differ from continuous delivery?
- **(S)** What is the relationship between CI/CD and DevOps?
- **(L)** How would you map a development lifecycle for a new team?
- **(A)** How would you govern lifecycle across an enterprise?

---

## 3. DevOps Fundamentals

- **(J)** What is DevOps?
  - What problem does it solve?
- **(J)** What is shared ownership?
  - Why does it matter?
- **(M)** What is automation?
  - Why is it central to DevOps?
- **(M)** What is fast feedback?
  - How would you achieve it?
- **(S)** What is continuous improvement?
  - How would you measure it?
- **(S)** What is blameless learning?
  - Why is it important?
- **(S)** Is DevOps a tool or a job title?
  - What is it actually?
- **(S)** A company buys a CI/CD tool and calls it DevOps transformation.
  - How would you evaluate that?
- **(L)** How would you introduce DevOps to an organization?
  - What would you do first?
- **(A)** How would you govern DevOps across an enterprise?

---

## 4. Continuous Integration

- **(J)** What is Continuous Integration?
  - Why is it important?
- **(M)** What is frequent integration?
  - How often is "frequent"?
- **(M)** What is automated build?
  - What is automated test?
- **(S)** What is fast failure feedback?
  - How would you design it?
- **(S)** What does "keeping the main branch releasable" mean?
  - How would you enforce it?
- **(S)** A team merges to main once a month.
  - What problems does this cause?
- **(S)** Developers wait 90 minutes for CI feedback and batch changes.
  - How would you redesign the feedback stages?
- **(L)** How would you implement CI for a large team?
- **(A)** How would you govern CI across an enterprise?

---

## 5. Continuous Delivery vs Continuous Deployment

- **(J)** What is Continuous Delivery?
  - What is Continuous Deployment?
- **(M)** What is deployable on demand?
  - What is manual production approval?
- **(M)** What is automatic production release?
- **(S)** When would you choose Continuous Delivery over Continuous Deployment?
  - What factors matter?
- **(S)** A team wants automatic production deployment for every commit.
  - Which test quality, observability, rollback, and risk conditions must exist first?
- **(S)** A regulated system requires approvals.
  - How would you automate evidence and use risk-based gates?
- **(L)** How would you choose between CD and CD for a product?
- **(A)** How would you govern deployment autonomy across an enterprise?

---

## 6. Basic CI/CD Pipeline

- **(J)** What are the stages of a CI/CD pipeline?
- **(M)** What is source checkout?
  - What is dependency restore?
- **(M)** What is compile or build?
  - What are automated tests?
- **(S)** What is package?
  - What is publish artifact?
- **(S)** What is deploy?
  - What is verify?
- **(S)** A pipeline has no verification stage.
  - What risks exist?
- **(S)** A deployment reports success, but the wrong artifact is running.
  - How would you establish artifact identity and commit-to-deployment traceability?
- **(L)** How would you design a pipeline?
  - What stages would you include?
- **(A)** How would you govern pipeline design across an enterprise?

---

## 7. Pipeline Concepts

- **(J)** What is a workflow?
  - What is a pipeline?
- **(J)** What is a stage?
  - What is a job?
  - What is a step?
- **(M)** What is a task?
  - What is an agent?
  - What is a runner?
- **(M)** What is a trigger?
  - What is an artifact?
- **(S)** What is an environment?
  - How does it differ from a stage?
- **(S)** What is the difference between a stage, job, and step?
  - Why does it matter?
- **(S)** A pipeline has no environment separation.
  - What risks exist?
- **(L)** How would you design pipeline concepts for a platform?
- **(A)** How would you govern pipeline structure across an enterprise?

---

## 8. Pipeline as Code

- **(J)** What is pipeline as code?
  - Why is it important?
- **(M)** What is version-controlled YAML?
  - Why review pipeline changes?
- **(S)** What is reproducible execution?
  - How would you achieve it?
- **(S)** A team edits pipelines only in the UI.
  - What problems does this create?
- **(S)** A central YAML template is copied and modified by every team.
  - How would you provide reusable workflows without blocking local needs?
- **(L)** How would you migrate to pipeline as code?
- **(A)** How would you govern pipeline as code across an enterprise?

---

## 9. Source Control Workflow

- **(J)** What is pull-request validation?
  - Why is it important?
- **(M)** What is branch protection?
  - What are required checks?
- **(M)** What is trunk-based development?
  - What are short-lived branches?
- **(S)** What is the difference between trunk-based development and GitFlow?
  - When would you use each?
- **(S)** A company uses GitFlow with long-lived branches but needs daily releases.
  - What branching model and migration would you recommend?
- **(S)** A team has no branch protection.
  - What risks exist?
- **(L)** How would you design a source control workflow?
- **(A)** How would you govern source control across an enterprise?

---

## 10. Build Fundamentals

- **(J)** What is a clean build?
  - What is a repeatable build?
- **(M)** What is build versioning?
  - How would you version a build?
- **(S)** What does "build once, promote the same artifact" mean?
  - Why is it important?
- **(S)** What is build failure visibility?
  - How would you improve it?
- **(S)** A .NET solution builds locally but fails in CI because a different SDK is selected.
  - How would you make the toolchain deterministic?
- **(S)** Build time doubles after a repository restructure.
  - How would you inspect dependency restore, cache keys, build context, and changed-file detection?
- **(L)** How would you design a build process?
- **(A)** How would you govern builds across an enterprise?

---

## 11. Artifact Fundamentals

- **(J)** What is an artifact?
  - Why is it important?
- **(M)** What is an immutable artifact?
  - Why is immutability important?
- **(M)** What is an artifact repository?
  - What is a package registry?
  - What is a container registry?
- **(S)** What is a versioned release?
  - How would you version artifacts?
- **(S)** Why should the same artifact be promoted across environments?
- **(S)** A deployment reports success, but the wrong artifact is running.
  - How would you establish artifact identity and commit-to-deployment traceability?
- **(L)** How would you design artifact management?
- **(A)** How would you govern artifacts across an enterprise?

---

## 12. Environment Fundamentals

- **(J)** What is an environment?
  - What are common environments?
- **(M)** What is configuration separated from code?
  - Why does it matter?
- **(M)** What are environment-specific values?
  - How would you manage them?
- **(S)** What is a secret?
  - How does it differ from ordinary configuration?
- **(S)** What is Twelve-Factor App?
  - How does it apply?
- **(S)** Production configuration differs from staging even though the same artifact is used.
  - How would you find and prevent environment drift?
- **(L)** How would you design environment strategy?
- **(A)** How would you govern environments across an enterprise?

---

## 13. Basic Deployment Strategies

- **(J)** What is a recreate deployment?
  - What is a rolling deployment?
- **(M)** What is manual approval?
  - What is verification?
- **(S)** What is rollback?
  - When would you use it?
- **(S)** A rolling deployment fails because the new application expects a schema that old instances cannot use.
  - How would you redesign the migration sequence?
- **(S)** A rollback restores application code but cannot reverse a destructive database migration.
  - What release strategy should have been used?
- **(L)** How would you choose a deployment strategy?
- **(A)** How would you govern deployment strategies across an enterprise?

---

## 14. Basic .NET Pipeline

- **(S)** What should a .NET CI pipeline do before publishing?
- **(S)** What is `dotnet restore`?
  - What is `dotnet build`?
  - What is `dotnet test`?
  - What is `dotnet publish`?
- **(S)** How does `global.json` improve SDK consistency?
- **(S)** Why use Release configuration in CI?
- **(S)** How do framework-dependent and self-contained deployments differ?
- **(S)** How would you publish a NuGet package?
- **(S)** What extra checks are needed for trimmed or Native AOT applications?
- **(S)** A .NET solution builds locally but fails in CI because a different SDK is selected.
  - How would you make the toolchain deterministic?
- **(L)** How would you design a .NET pipeline?
- **(A)** How would you standardize .NET pipelines across an enterprise?

---

## 15. Basic Operational Feedback

- **(S)** What is deployment status?
  - How would you surface it?
- **(S)** What are application logs?
  - How would you collect them?
- **(S)** What is a health check?
  - How does it work?
- **(S)** What are basic metrics?
  - What are alerts?
- **(S)** A deployment reports success, but user-facing errors increase.
  - What feedback would you add?
- **(L)** How would you design operational feedback?
- **(A)** How would you govern operational feedback across an enterprise?

---

## 16. Pipeline Design (Intermediate)

- **(S)** What are stage dependencies?
  - What are job dependencies?
- **(S)** What are conditions?
  - How would you use them?
- **(S)** What are variables?
  - What are parameters?
- **(S)** What are outputs between jobs?
- **(S)** What are parallel jobs?
  - What are matrix builds?
- **(S)** What are timeouts?
  - What are retry policies?
- **(S)** What is concurrency?
  - What is cancellation of superseded runs?
- **(S)** A pipeline has no stage dependencies.
  - What problems does this cause?
- **(L)** How would you design a pipeline?
  - What would you optimize?
- **(A)** How would you govern pipeline design across an enterprise?

---

## 17. Pipeline Triggers

- **(S)** What is a push trigger?
  - What is a pull-request trigger?
- **(S)** What are path filters?
  - When would you use them?
- **(S)** What is a scheduled run?
  - What is a manual run?
- **(S)** What is a tag trigger?
  - What is a release trigger?
- **(S)** A pipeline runs on every push but should only run on changed paths.
  - How would you configure it?
- **(S)** A pipeline must run nightly.
  - How would you schedule it?
- **(L)** How would you design trigger strategy?
- **(A)** How would you govern triggers across an enterprise?

---

## 18. GitHub Actions

- **(S)** What is a workflow?
  - What is an event?
  - What is a job?
  - What is a step?
- **(S)** What is a hosted runner?
  - What is a self-hosted runner?
- **(S)** What is a marketplace action?
  - Why should actions be version-pinned?
- **(S)** What are environments?
  - What are approvals?
  - What are variables?
  - What are secrets?
- **(S)** What are reusable workflows?
- **(S)** What is OpenID Connect?
  - How does it eliminate static cloud credentials?
- **(S)** A popular third-party action is compromised.
  - How would version pinning, provenance, and runner isolation reduce exposure?
- **(L)** How would you design GitHub Actions for a platform?
- **(A)** How would you govern GitHub Actions across an enterprise?

---

## 19. Azure Pipelines

- **(S)** What is a stage?
  - What is a job?
  - What is a step?
  - What is a task?
- **(S)** What is a Microsoft-hosted agent?
  - What is a self-hosted agent?
- **(S)** What is a service connection?
  - How would you secure it?
- **(S)** What are variable groups?
  - What are secure files?
- **(S)** What are environments?
  - What are approvals?
  - What are checks?
- **(S)** What are YAML templates?
- **(S)** A service connection has contributor access to production.
  - What risks exist?
- **(L)** How would you design Azure Pipelines for a platform?
- **(A)** How would you govern Azure Pipelines across an enterprise?

---

## 20. Build Efficiency

- **(S)** What is dependency caching?
  - How does it work?
- **(S)** What is artifact reuse?
- **(S)** What is an incremental build?
- **(S)** What is parallel test execution?
- **(S)** What is a cache key?
  - How would you design one?
- **(S)** What is cache invalidation?
- **(S)** What is the difference between a cache and an artifact?
- **(S)** Build time doubles after a repository restructure.
  - How would you inspect dependency restore, cache keys, build context, and changed-file detection?
- **(S)** A stale cache causes an old dependency to appear in a release.
  - How would you correct cache invalidation without disabling useful caching?
- **(L)** How would you optimize build efficiency?
- **(A)** How would you govern build efficiency across an enterprise?

---

## 21. .NET Build Quality

- **(S)** What is a locked dependency?
  - What is centrally managed NuGet?
- **(S)** What is a deterministic build?
- **(S)** What are compiler warnings as quality gates?
- **(S)** What are unit tests?
  - What are integration tests?
- **(S)** What is code coverage?
  - How would you use it?
- **(S)** What is test-result publishing?
- **(S)** What is static analysis?
  - What is formatting check?
- **(S)** A team disables warnings to make CI pass.
  - What risks exist?
- **(L)** How would you improve .NET build quality?
- **(A)** How would you govern .NET build quality across an enterprise?

---

## 22. Test Strategy in Pipelines

- **(S)** Which tests should run on pull requests?
  - Which tests should run later?
- **(S)** What are integration tests?
  - What are component tests?
- **(S)** What are end-to-end tests?
- **(S)** What is test isolation?
- **(S)** What is a flaky test?
  - How would you handle one?
- **(S)** What is test data ownership?
  - What is environment ownership?
- **(S)** End-to-end tests take three hours and frequently fail.
  - How would you rebalance the test strategy and quality gates?
- **(S)** A pipeline intermittently fails tests that always pass locally.
  - How would you distinguish test pollution, timing, resource limits, and environment differences?
- **(L)** How would you design a test strategy?
- **(A)** How would you govern testing across an enterprise?

---

## 23. Release & Artifact Management

- **(S)** What is semantic versioning?
- **(S)** What is a commit-based version?
  - What is a release version?
- **(S)** What are release notes?
- **(S)** What is artifact retention?
- **(S)** What is promotion across environments?
- **(S)** What is traceability from commit to deployment?
- **(S)** A release has no traceability.
  - What risks exist?
- **(L)** How would you design release management?
- **(A)** How would you govern releases across an enterprise?

---

## 24. Deployment Strategies (Intermediate)

- **(S)** What is a rolling deployment?
  - What is blue-green?
- **(S)** What is canary?
  - How does it work?
- **(S)** What is a feature flag?
  - How does it separate deployment from release?
- **(S)** What is rollback?
  - What is roll forward?
- **(S)** What are post-deployment smoke tests?
- **(S)** A canary looks healthy overall but fails for one customer segment.
  - Which cohort metrics and rollout controls are needed?
- **(S)** A feature flag disables a release problem but remains permanently in the codebase.
  - How would you govern flag ownership and removal?
- **(L)** How would you choose a deployment strategy?
- **(A)** How would you govern deployment strategies across an enterprise?

---

## 25. Database Delivery

- **(S)** What is a version-controlled migration?
- **(S)** What is a backward-compatible schema change?
- **(S)** What is application and migration sequencing?
- **(S)** Who owns migrations?
- **(S)** What are backup and recovery considerations?
- **(S)** A deployment passes smoke tests but error rate rises gradually as traffic increases.
  - How would progressive delivery and health gates catch this?
- **(S)** A rolling deployment fails because the new application expects a schema that old instances cannot use.
  - How would you redesign the migration sequence?
- **(S)** A database migration takes hours.
  - How would you separate online schema changes, backfill, verification, and cleanup?
- **(S)** How do you perform a zero-downtime database migration?
- **(L)** How would you design database delivery?
- **(A)** How would you govern database delivery across an enterprise?

---

## 26. Container Delivery

- **(S)** What is a multi-stage Docker build?
  - Why is it useful?
- **(S)** What is image tagging?
  - What is an image digest?
- **(S)** What is a container registry?
- **(S)** What is vulnerability scanning?
- **(S)** What is promoting the same image across environments?
- **(S)** What are health and readiness checks?
- **(S)** Why are image digests safer than mutable tags?
- **(S)** An image scan finds a critical vulnerability after the image reaches production.
  - How would you rebuild, verify, deploy, and prove remediation?
- **(L)** How would you design container delivery?
- **(A)** How would you govern container delivery across an enterprise?

---

## 27. Infrastructure as Code

- **(S)** What is declarative infrastructure?
- **(S)** What is Terraform?
  - What is Bicep?
  - What is a cloud-native template?
- **(S)** What is plan?
  - What is apply?
- **(S)** What is state management?
  - Why does Terraform require state locking?
- **(S)** What is a module?
- **(S)** What is drift detection?
- **(S)** How should destructive infrastructure changes be controlled?
- **(S)** Infrastructure changes and application changes require coordinated deployment.
  - How would you structure pipeline dependencies and compatibility?
- **(L)** How would you design Infrastructure as Code?
- **(A)** How would you govern Infrastructure as Code across an enterprise?

---

## 28. Configuration & Secrets

- **(S)** What is an environment variable?
- **(S)** What is a secret manager?
- **(S)** What is a short-lived credential?
- **(S)** What is secret rotation?
- **(S)** How would you avoid secrets in logs and artifacts?
- **(S)** A cloud credential is committed to the repository and used by CI.
  - What containment, rotation, history, and identity changes are required?
- **(S)** A team requests permanent production administrator credentials for deployment.
  - How would you replace them with least-privilege short-lived identity?
- **(S)** Why are short-lived workload identities preferable to static credentials?
- **(L)** How would you design configuration and secret management?
- **(A)** How would you govern secrets across an enterprise?

---

## 29. CI/CD Security

- **(S)** What is least-privilege runner identity?
- **(S)** What is a protected environment?
- **(S)** What is dependency scanning?
- **(S)** What is static application security testing?
- **(S)** What is container scanning?
- **(S)** What is secret scanning?
- **(S)** What is approval for sensitive changes?
- **(S)** A pull request from an external contributor can access repository secrets.
  - How would you isolate untrusted workflow execution?
- **(S)** What is DevSecOps?
  - How does it apply?
- **(L)** How would you design CI/CD security?
- **(A)** How would you govern CI/CD security across an enterprise?

---

## 30. Observability & Feedback

- **(S)** What are deployment annotations?
- **(S)** What are logs?
  - What are metrics?
  - What are traces?
- **(S)** What is release health?
- **(S)** What are alerts tied to user impact?
- **(S)** How would you link incidents to deployments?
- **(S)** A deployment reports success, but user-facing errors increase.
  - What feedback would you add?
- **(L)** How would you design observability for delivery?
- **(A)** How would you govern observability across an enterprise?

---

## 31. Operational Practices

- **(S)** What is a runbook?
- **(S)** What is incident response?
- **(S)** What is a post-incident review?
- **(S)** What is a change record?
- **(S)** What does a blameless post-incident review aim to achieve?
- **(S)** CI/CD is unavailable during a production incident.
  - Which artifacts, access paths, and break-glass procedures should remain available?
- **(L)** How would you design operational practices?
- **(A)** How would you govern operations across an enterprise?

---

## 32. Scalable Pipeline Architecture

- **(S)** What are reusable templates?
  - What are reusable workflows?
- **(S)** What are organization-wide pipeline libraries?
- **(S)** What are repository-specific extension points?
- **(S)** What is monorepo selective build?
- **(S)** What is multi-repository dependency coordination?
- **(S)** What are fan-out and fan-in stages?
- **(S)** What are dynamic environments?
- **(S)** A monorepo contains hundreds of projects.
  - How would you avoid rebuilding and testing everything for every change?
- **(L)** How would you design scalable pipeline architecture?
- **(A)** How would you govern pipeline architecture across an enterprise?

---

## 33. Reproducible & Hermetic Builds

- **(S)** What is a pinned toolchain?
  - What is a pinned dependency?
- **(S)** What is an isolated build environment?
- **(S)** What is a deterministic output?
- **(S)** What are network access controls during builds?
- **(S)** What is provenance metadata?
- **(S)** A pipeline downloads tools from the internet during every build.
  - How would you improve integrity and reproducibility?
- **(L)** How would you achieve reproducible builds?
- **(A)** How would you govern build reproducibility across an enterprise?

---

## 34. Advanced Caching

- **(S)** What is a remote build cache?
- **(S)** What is a layer cache?
  - What is a package cache?
- **(S)** What is cache poisoning?
  - How would you prevent it?
- **(S)** What is cache isolation?
- **(S)** How would you measure cache effectiveness?
- **(S)** A stale cache causes an old dependency to appear in a release.
  - How would you correct cache invalidation without disabling useful caching?
- **(L)** How would you design advanced caching?
- **(A)** How would you govern caching across an enterprise?

---

## 35. Progressive Delivery

- **(S)** What is a traffic-based canary?
- **(S)** What is metric-based promotion?
- **(S)** What is automated rollback?
- **(S)** What is a feature flag?
  - What is a kill switch?
- **(S)** What is an experiment?
  - What is a cohort?
- **(S)** What is the difference between deployment and release?
- **(S)** A canary looks healthy overall but fails for one customer segment.
  - Which cohort metrics and rollout controls are needed?
- **(L)** How would you design progressive delivery?
- **(A)** How would you govern progressive delivery across an enterprise?

---

## 36. Zero-Downtime Delivery

- **(S)** What is a backward-compatible application change?
- **(S)** What is expand-and-contract?
- **(S)** What is mixed-version compatibility?
- **(S)** What is connection draining?
- **(S)** What is graceful shutdown?
- **(S)** What are stateful workload constraints?
- **(S)** An application ignores `SIGTERM`, causing dropped requests during rolling deployments.
  - How would you coordinate readiness, draining, and shutdown?
- **(S)** A rolling deployment fails because the new application expects a schema that old instances cannot use.
  - How would you redesign the migration sequence?
- **(L)** How would you design zero-downtime delivery?
- **(A)** How would you govern zero-downtime delivery across an enterprise?

---

## 37. GitOps

- **(S)** What is GitOps?
- **(S)** What is desired state in Git?
- **(S)** What is reconciliation?
- **(S)** What is pull-based deployment?
- **(S)** What is drift detection?
  - What is drift correction?
- **(S)** What is Git history as deployment audit?
- **(S)** What are secret-handling challenges?
- **(S)** When is GitOps preferable to push-based deployment?
- **(L)** How would you design GitOps?
- **(A)** How would you govern GitOps across an enterprise?

---

## 38. Container Orchestrator Delivery

- **(S)** What is a declarative workload definition?
- **(S)** What is a readiness probe?
  - What is a liveness probe?
  - What is a startup probe?
- **(S)** What are resource requests?
  - What are resource limits?
- **(S)** What are rolling-update controls?
- **(S)** What is Helm?
- **(S)** How would you diagnose a failed rollout?
- **(S)** A deployment enters a restart loop after a health check is added.
  - How would you distinguish an incorrect check from an unhealthy application?
- **(L)** How would you design container orchestrator delivery?
- **(A)** How would you govern orchestrator delivery across an enterprise?

---

## 39. Advanced Infrastructure as Code

- **(S)** What is remote state?
  - What is state locking?
- **(S)** What is state recovery?
- **(S)** What is module versioning?
- **(S)** What is policy as code?
- **(S)** What is plan review?
- **(S)** What is drift remediation?
- **(S)** What is destructive-change protection?
- **(S)** Infrastructure changes and application changes require coordinated deployment.
  - How would you structure pipeline dependencies and compatibility?
- **(L)** How would you design advanced Infrastructure as Code?
- **(A)** How would you govern IaC across an enterprise?

---

## 40. Software Supply-Chain Security

- **(S)** What is a software bill of materials?
- **(S)** What is artifact signing?
- **(S)** What is build provenance?
  - What is an attestation?
- **(S)** What is dependency pinning?
  - What is action pinning?
- **(S)** What is a trusted builder?
- **(S)** What is admission verification?
- **(S)** What is SLSA?
- **(S)** A popular third-party pipeline action is compromised.
  - How would version pinning, provenance, and runner isolation reduce exposure?
- **(S)** Build artifacts can be modified after publication.
  - Which immutability, signing, and verification controls are missing?
- **(L)** How would you design supply-chain security?
- **(A)** How would you govern supply-chain security across an enterprise?

---

## 41. Identity & Secretless Delivery

- **(S)** What is workload identity federation?
- **(S)** What is OpenID Connect from CI?
- **(S)** What is a short-lived token?
- **(S)** How would you eliminate static cloud credentials?
- **(S)** What is separation of build and deployment identities?
- **(S)** A team requests permanent production administrator credentials for deployment.
  - How would you replace them with least-privilege short-lived identity?
- **(L)** How would you design secretless delivery?
- **(A)** How would you govern identity across an enterprise?

---

## 42. Reliability Engineering in Delivery

- **(S)** What is a deployment SLO?
- **(S)** What is an error budget?
- **(S)** What is change-failure rate?
- **(S)** What is an automated health gate?
- **(S)** What is failure-domain-aware rollout?
- **(S)** What is a disaster-recovery deployment test?
- **(S)** Deployment frequency improves while incidents also increase.
  - Which DORA, SLO, test, and rollout signals would guide corrective action?
- **(L)** How would you design reliability in delivery?
- **(A)** How would you govern reliability across an enterprise?

---

## 43. Environment Strategy

- **(S)** What is an ephemeral preview environment?
- **(S)** What is a production-like integration environment?
- **(S)** What is environment drift?
- **(S)** What is test-data privacy?
- **(S)** What is cost and cleanup automation?
- **(S)** Developers wait days for a shared test environment.
  - Would you use ephemeral environments, service virtualization, or both?
- **(L)** How would you design environment strategy?
- **(A)** How would you govern environments across an enterprise?

---

## 44. Advanced .NET Delivery

- **(S)** What is SDK pinning?
  - How does `global.json` help?
- **(S)** What is framework-dependent publishing?
  - What is self-contained publishing?
- **(S)** What is trimming?
  - What is Native AOT?
- **(S)** What is NuGet package signing?
- **(S)** What is an EF Core migration bundle?
- **(S)** What is runtime and OS compatibility testing?
- **(S)** What extra checks are needed for trimmed or Native AOT applications?
- **(L)** How would you design advanced .NET delivery?
- **(A)** How would you govern .NET delivery across an enterprise?

---

## 45. Pipeline Troubleshooting

- **(S)** What does "works locally but fails in CI" mean?
  - How would you diagnose it?
- **(S)** What is runner image drift?
  - What is toolchain drift?
- **(S)** What is a flaky test?
  - How would you handle it?
- **(S)** What is a stale cache?
  - What is an incorrect cache?
- **(S)** What is an artifact mismatch?
- **(S)** What is runner disk exhaustion?
  - What is runner memory exhaustion?
- **(S)** What are network, DNS, proxy, and certificate failures?
- **(S)** What are hung jobs?
  - What are orphaned processes?
- **(S)** A pipeline intermittently fails tests that always pass locally.
  - How would you distinguish test pollution, timing, resource limits, and environment differences?
- **(L)** How would you troubleshoot a pipeline?
- **(A)** How would you govern pipeline troubleshooting across an enterprise?

---

## 46. Platform Engineering

- **(S)** What is an internal developer platform?
- **(S)** What is a paved road?
  - What are escape hatches?
- **(S)** What is self-service project creation?
  - What is self-service environment creation?
- **(S)** What are standard delivery capabilities?
- **(S)** What is product thinking for developer experience?
- **(S)** A central DevOps team is a bottleneck for all production releases.
  - How would you redesign ownership and platform self-service?
- **(L)** How would you build a platform?
- **(A)** How would you govern platform engineering across an enterprise?

---

## 47. Delivery Architecture

- **(S)** What is central standards?
  - What is team autonomy?
- **(S)** What are reusable capabilities?
  - How would you avoid pipeline lock-in?
- **(S)** What is multi-account deployment?
  - What is multi-subscription deployment?
- **(S)** What are regional release strategies?
  - What are tenant-aware release strategies?
- **(S)** A company must deploy to several cloud accounts and regions with strong isolation.
  - How would you design identities, promotion, and controls?
- **(L)** How would you design delivery architecture?
- **(A)** How would you govern delivery architecture across an enterprise?

---

## 48. Value-Stream Optimization

- **(S)** What is lead time for changes?
- **(S)** What is deployment frequency?
- **(S)** What is change-failure rate?
- **(S)** What is failed-deployment recovery time?
- **(S)** What is queue time?
  - What is handoff analysis?
- **(S)** What are the DORA metrics?
  - How do they relate to business outcomes?
- **(S)** A team has high deployment frequency but also high incident rate.
  - How would you diagnose?
- **(L)** How would you optimize the value stream?
- **(A)** How would you govern value-stream optimization across an enterprise?

---

## 49. Pipeline Reliability

- **(S)** What is a CI/CD SLO?
- **(S)** What is runner capacity?
  - What is runner availability?
- **(S)** What is registry resilience?
  - What is artifact-store resilience?
- **(S)** What are safe retries?
  - What are idempotent pipeline steps?
- **(S)** How would you recover from partial deployment failure?
- **(S)** A self-hosted agent becomes unavailable halfway through a deployment.
  - How would pipeline idempotency and resumability affect recovery?
- **(L)** How would you design pipeline reliability?
- **(A)** How would you govern pipeline reliability across an enterprise?

---

## 50. Governance & Compliance

- **(S)** What is policy as code?
- **(S)** What is separation of duties?
- **(S)** What is evidence collection?
- **(S)** What is a tamper-resistant audit trail?
- **(S)** What are risk-based approvals?
- **(S)** What is an emergency-change process?
- **(S)** Compliance requires proof of who approved and deployed each release.
  - How would you collect evidence without making delivery entirely manual?
- **(L)** How would you design governance?
- **(A)** How would you govern compliance across an enterprise?

---

## 51. Release Safety

- **(S)** What is automated verification?
- **(S)** What is progressive exposure?
- **(S)** What is fast rollback?
  - What is fast roll forward?
- **(S)** What is database compatibility?
  - What is message-contract compatibility?
- **(S)** What is feature-flag lifecycle management?
- **(S)** A release must be stopped worldwide after a critical vulnerability is found.
  - How would you identify every deployed artifact and coordinate remediation?
- **(L)** How would you design release safety?
- **(A)** How would you govern release safety across an enterprise?

---

## 52. Security Engineering (Senior)

- **(S)** What is CI/CD threat modeling?
- **(S)** What is untrusted pull-request isolation?
- **(S)** What is runner compromise response?
  - What is credential compromise response?
- **(S)** What is artifact integrity from source to production?
- **(S)** What is dependency patch strategy?
  - What is base-image patch strategy?
- **(S)** A cloud credential is committed to the repository and used by CI.
  - What containment, rotation, history, and identity changes are required?
- **(L)** How would you engineer CI/CD security?
- **(A)** How would you govern security across an enterprise?

---

## 53. Cost Engineering

- **(S)** What is runner utilization?
- **(S)** What is cache cost?
  - What is artifact storage cost?
- **(S)** What is preview-environment cost?
- **(S)** What is observability cost?
- **(S)** What is build-versus-buy?
- **(S)** CI runner costs are increasing faster than traffic.
  - How would you diagnose and optimize?
- **(L)** How would you engineer cost?
- **(A)** How would you govern cost across an enterprise?

---

## 54. Operational Excellence

- **(S)** How would you analyze a deployment-related incident?
- **(S)** What is a game day?
- **(S)** What is a recovery exercise?
- **(S)** How would you reduce manual and undocumented work?
- **(S)** How would you remove recurring pipeline toil?
- **(S)** Production incidents repeatedly require manual steps.
  - How would you automate safely?
- **(L)** How would you drive operational excellence?
- **(A)** How would you govern operational excellence across an enterprise?

---

## 55. Modernization

- **(S)** How would you migrate classic pipelines to pipeline as code?
- **(S)** How would you migrate manual deployment to automated delivery?
- **(S)** How would you migrate long-lived branches to trunk-based development?
- **(S)** How would you migrate static credentials to workload identity?
- **(S)** How would you adopt incrementally without stopping releases?
- **(S)** A legacy team deploys manually once a month.
  - How would you sequence modernization?
- **(L)** How would you plan a modernization?
- **(A)** How would you govern modernization across an enterprise?

---

## 56. DevOps Operating Model

- **(S)** What is product-aligned team ownership?
- **(S)** What is build-it-run-it responsibility?
- **(S)** What are platform team boundaries?
  - What are security team boundaries?
  - What are SRE team boundaries?
- **(S)** What is Conway's Law?
  - How does it apply?
- **(S)** How would you align incentives with delivery and reliability?
- **(S)** Every team uses a different CI/CD product and security model.
  - How would you consolidate capabilities without stopping delivery?
- **(L)** How would you design a DevOps operating model?
- **(A)** How would you govern the operating model across an enterprise?

---

## 57. Enterprise CI/CD Architecture

- **(S)** What are standard pipeline stages?
  - What are standard controls?
- **(S)** What are shared templates?
  - How would you version them?
- **(S)** What is runner topology?
- **(S)** What is artifact architecture?
  - What is registry architecture?
- **(S)** What is environment promotion model?
- **(S)** What is availability?
  - What is disaster recovery?
- **(S)** Platform standards lag behind framework releases and block upgrades.
  - How would you version the paved road and let teams migrate safely?
- **(L)** How would you design enterprise CI/CD architecture?
- **(A)** How would you govern CI/CD across an enterprise?

---

## 58. Cloud & Environment Architecture

- **(S)** What is account isolation?
  - What is subscription isolation?
- **(S)** What are network boundaries?
  - What are identity boundaries?
- **(S)** What is environment separation?
- **(S)** What is multi-region deployment?
- **(S)** What are ephemeral environments?
- **(S)** A company must deploy to several cloud accounts and regions with strong isolation.
  - How would you design identities, promotion, and controls?
- **(L)** How would you design cloud and environment architecture?
- **(A)** How would you govern cloud architecture across an enterprise?

---

## 59. Deployment-Platform Strategy

- **(S)** What is a virtual machine?
  - What is a container?
  - What is a managed platform?
  - What is serverless?
- **(S)** What are Kubernetes adoption criteria?
- **(S)** What is GitOps suitability?
- **(S)** What is managed CI/CD?
  - What is self-hosted CI/CD?
- **(S)** Kubernetes is proposed mainly to standardize deployment.
  - What workload, skills, cost, and operational evidence would justify it?
- **(L)** How would you choose a deployment platform?
- **(A)** How would you govern platform strategy across an enterprise?

---

## 60. Security Architecture (Senior)

- **(S)** What is the source-to-production trust chain?
- **(S)** What is workload identity?
- **(S)** What is secret management?
  - What is key management?
- **(S)** What are supply-chain controls?
- **(S)** What is privileged production access?
- **(S)** What is compliance evidence?
- **(S)** A regulated system requires approvals, but releases must remain frequent.
  - How would you automate evidence and use risk-based gates?
- **(L)** How would you design security architecture?
- **(A)** How would you govern security across an enterprise?

---

## 61. Observability & SRE Architecture

- **(S)** What are common telemetry standards?
- **(S)** Who owns SLIs?
  - Who owns SLOs?
- **(S)** What are deployment health gates?
- **(S)** What is incident command?
  - What is escalation?
- **(S)** What is release and incident correlation?
- **(S)** A deployment reports success, but user-facing errors increase.
  - What feedback would you add?
- **(L)** How would you design observability architecture?
- **(A)** How would you govern observability across an enterprise?

---

## 62. Data & State Change Architecture

- **(S)** What is a schema compatibility policy?
- **(S)** What is migration execution?
  - Who owns migrations?
- **(S)** What is backup and recovery validation?
- **(S)** What are stateful rollback limitations?
- **(S)** A rollback restores application code but cannot reverse a destructive database migration.
  - What release strategy should have been used?
- **(L)** How would you design data and state change architecture?
- **(A)** How would you govern data changes across an enterprise?

---

## 63. Business Continuity

- **(S)** What is a CI/CD platform outage plan?
- **(S)** What is artifact recovery?
  - What is source recovery?
- **(S)** What is regional deployment failure?
- **(S)** What are break-glass procedures?
- **(S)** What is tested rollback?
  - What is tested rebuild?
- **(S)** CI/CD is unavailable during a production incident.
  - Which artifacts, access paths, and break-glass procedures should remain available?
- **(L)** How would you design business continuity?
- **(A)** How would you govern continuity across an enterprise?

---

## 64. Architecture Governance

- **(S)** What are guardrails?
  - What are manual gates?
  - How do they differ?
- **(S)** What is an architecture decision record?
- **(S)** What is technology lifecycle management?
- **(S)** What is exception ownership?
  - What is risk ownership?
- **(S)** How would you measure delivery outcomes?
- **(S)** A central team approves every pipeline change.
  - How would you move to guardrails?
- **(L)** How would you design architecture governance?
- **(A)** How would you govern architecture across an enterprise?

---

## 65. Transformation Strategy

- **(S)** What is current-state value-stream mapping?
- **(S)** What is bottleneck-first improvement?
- **(S)** What are pilot teams?
  - What is incremental rollout?
- **(S)** What are skills changes?
  - What are ownership changes?
- **(S)** How would you avoid tool-only DevOps transformations?
- **(S)** Leadership asks whether the DevOps transformation succeeded.
  - Which delivery, reliability, security, cost, and developer-experience outcomes would you measure?
- **(L)** How would you plan a transformation?
- **(A)** How would you govern transformation across an enterprise?

---

## 66. Scenario-Based Questions — Pipeline Debugging & Failures

**S1. SDK Selection Mismatch**
A .NET solution builds locally but fails in CI because a different SDK is selected.
- How would you make the toolchain deterministic?
- What would you change?

**S2. Intermittent Test Failure**
A pipeline intermittently fails tests that always pass locally.
- How would you distinguish test pollution, timing, resource limits, and environment differences?
- What would you fix?

**S3. Build Time Doubles**
Build time doubles after a repository restructure.
- How would you inspect dependency restore, cache keys, build context, and changed-file detection?
- What would you change?

**S4. Stale Cache in Release**
A stale cache causes an old dependency to appear in a release.
- How would you correct cache invalidation without disabling useful caching?
- What would you change?

**S5. Runner Disk Exhaustion**
CI runners run out of disk space during Docker builds.
- How would you control layer, artifact, cache, and workspace cleanup?
- What would you change?

**S6. Hung Pipeline After Tests**
A pipeline hangs after tests finish.
- How would you find leaked processes, open handles, or incomplete asynchronous work?
- What would you fix?

**S7. Private NuGet Restore Failure**
A private NuGet restore fails only on hosted runners.
- Which identity, source, proxy, and certificate settings would you inspect?
- What would you change?

**S8. Wrong Artifact Running**
A deployment reports success, but the wrong artifact is running.
- How would you establish artifact identity and commit-to-deployment traceability?
- What would you fix?

**S9. Configuration Drift**
Production configuration differs from staging even though the same artifact is used.
- How would you find and prevent environment drift?
- What would you change?

**S10. Agent Failure Mid-Deployment**
A self-hosted agent becomes unavailable halfway through a deployment.
- How would pipeline idempotency and resumability affect recovery?
- What would you change?

---

## 67. Scenario-Based Questions — Deployment & Production

**S11. Gradual Error Increase**
A deployment passes smoke tests but error rate rises gradually as traffic increases.
- How would progressive delivery and health gates catch this?
- What would you implement?

**S12. Schema Incompatibility**
A rolling deployment fails because the new application expects a schema that old instances cannot use.
- How would you redesign the migration sequence?
- What would you change?

**S13. Irreversible Migration**
A rollback restores application code but cannot reverse a destructive database migration.
- What release strategy should have been used?
- What would you recommend?

**S14. Canary Segment Failure**
A canary looks healthy overall but fails for one customer segment.
- Which cohort metrics and rollout controls are needed?
- What would you change?

**S15. Permanent Feature Flag**
A feature flag disables a release problem but remains permanently in the codebase.
- How would you govern flag ownership and removal?
- What would you change?

**S16. SIGTERM Ignored**
An application ignores `SIGTERM`, causing dropped requests during rolling deployments.
- How would you coordinate readiness, draining, and shutdown?
- What would you fix?

**S17. Health Check Passes, Dependency Times Out**
Health checks pass while a critical downstream dependency is timing out.
- What should deployment verification and application telemetry measure?
- What would you change?

**S18. Session Invalidation on Blue-Green**
A blue-green switch succeeds, but user sessions become invalid.
- Which state, key, and compatibility concerns would you investigate?
- What would you fix?

**S19. Worldwide Release Stop**
A release must be stopped worldwide after a critical vulnerability is found.
- How would you identify every deployed artifact and coordinate remediation?
- What would you do?

---

## 68. Scenario-Based Questions — Security & Supply Chain

**S20. Credential Committed**
A cloud credential is committed to the repository and used by CI.
- What containment, rotation, history, and identity changes are required?
- What would you do?

**S21. External PR Secrets Access**
A pull request from an external contributor can access repository secrets.
- How would you isolate untrusted workflow execution?
- What would you change?

**S22. Compromised Third-Party Action**
A popular third-party pipeline action is compromised.
- How would version pinning, provenance, and runner isolation reduce exposure?
- What would you change?

**S23. Image Vulnerability in Production**
An image scan finds a critical vulnerability after the image reaches production.
- How would you rebuild, verify, deploy, and prove remediation?
- What would you do?

**S24. Internet Downloads During Build**
A pipeline downloads tools from the internet during every build.
- How would you improve integrity and reproducibility?
- What would you change?

**S25. Permanent Production Credentials**
A team requests permanent production administrator credentials for deployment.
- How would you replace them with least-privilege short-lived identity?
- What would you change?

**S26. Modifiable Artifacts**
Build artifacts can be modified after publication.
- Which immutability, signing, and verification controls are missing?
- What would you implement?

**S27. Compliance Evidence**
Compliance requires proof of who approved and deployed each release.
- How would you collect evidence without making delivery entirely manual?
- What would you do?

---

## 69. Scenario-Based Questions — Design & Trade-Offs

**S28. Unique Pipeline Per Service**
A team wants a unique pipeline for every service.
- What should be standardized, and where should teams retain flexibility?
- What would you recommend?

**S29. Monorepo Rebuild Everything**
A monorepo contains hundreds of projects.
- How would you avoid rebuilding and testing everything for every change?
- What would you change?

**S30. Three-Hour E2E Suite**
End-to-end tests take three hours and frequently fail.
- How would you rebalance the test strategy and quality gates?
- What would you change?

**S31. Shared Test Environment Bottleneck**
Developers wait days for a shared test environment.
- Would you use ephemeral environments, service virtualization, or both?
- What would you recommend?

**S32. GitFlow vs Daily Releases**
A company chooses GitFlow with long-lived branches but needs daily releases.
- What branching model and migration would you recommend?
- What would you change?

**S33. Auto-Deploy Every Commit**
A team wants automatic production deployment for every commit.
- Which test quality, observability, rollback, and risk conditions must exist first?
- What would you recommend?

**S34. Coordinated Infra & App Deployment**
Infrastructure changes and application changes require coordinated deployment.
- How would you structure pipeline dependencies and compatibility?
- What would you change?

**S35. Long-Running Migration**
A database migration takes hours.
- How would you separate online schema changes, backfill, verification, and cleanup?
- What would you change?

**S36. Copied Central YAML**
Multiple teams copy a central YAML template and modify it independently.
- How would you provide reusable workflows without blocking local needs?
- What would you change?

---

## 70. Scenario-Based Questions — Senior & Architect

**S37. Fragmented CI/CD Products**
Every team uses a different CI/CD product and security model.
- How would you consolidate capabilities without stopping delivery?
- What would you recommend?

**S38. Central DevOps Bottleneck**
A central DevOps team is a bottleneck for all production releases.
- How would you redesign ownership and platform self-service?
- What would you change?

**S39. Multi-Account Multi-Region**
The company must deploy to several cloud accounts and regions with strong isolation.
- How would you design identities, promotion, and controls?
- What would you do?

**S40. Kubernetes for Standardization**
Kubernetes is proposed mainly to standardize deployment.
- What workload, skills, cost, and operational evidence would justify it?
- What would you recommend?

**S41. Regulated Approvals with Frequent Releases**
A regulated system requires approvals, but releases must remain frequent.
- How would you automate evidence and use risk-based gates?
- What would you recommend?

**S42. CI/CD Unavailable During Incident**
CI/CD is unavailable during a production incident.
- Which artifacts, access paths, and break-glass procedures should remain available?
- What would you design?

**S43. Deployment Frequency vs Incidents**
Deployment frequency improves while incidents also increase.
- Which DORA, SLO, test, and rollout signals would guide corrective action?
- What would you do?

**S44. Platform Standards Lag**
Platform standards lag behind framework releases and block upgrades.
- How would you version the paved road and let teams migrate safely?
- What would you change?

**S45. Acquisition Integration**
Acquisition teams use incompatible repositories, clouds, and release processes.
- How would you sequence integration based on risk and value?
- What would you do?

**S46. Measuring DevOps Success**
Leadership asks whether the DevOps transformation succeeded.
- Which delivery, reliability, security, cost, and developer-experience outcomes would you measure?
- What would you recommend?

---

## 71. Code Reading & Debugging

Read each snippet. What is wrong, and how would you fix it?

**(S)** No SDK pinning
```yaml
# No global.json in repository
steps:
  - task: UseDotNet@2
    inputs:
      version: '10.x'
```

**(S)** Hardcoded version
```yaml
variables:
  buildVersion: '1.0.0'
```

**(S)** No cache
```yaml
steps:
  - task: DotNetCoreCLI@2
    inputs:
      command: 'restore'
```

**(S)** Artifact not pinned
```yaml
- uses: actions/checkout@main
```

**(S)** Secret in environment variable
```yaml
env:
  DB_PASSWORD: secret123
```

**(S)** No environment approval
```yaml
- stage: DeployProduction
  jobs:
    - deployment: Deploy
```

**(S)** No rollback plan
```yaml
- stage: DeployProduction
  jobs:
    - deployment: Deploy
      strategy:
        runOnce:
          deploy:
            steps:
              - script: kubectl apply -f k8s/
```

**(S)** No health check
```yaml
- script: kubectl apply -f deployment.yaml
# No wait or verification
```

**(S)** No test isolation
```yaml
- script: dotnet test
  # Tests share database
```

**(S)** No branch protection
```yaml
# No branch protection policy configured
```

**(S)** No artifact promotion
```yaml
# Each environment rebuilds from source
```

**(S)** No provenance
```yaml
- script: docker build -t myapp:latest .
# No commit SHA, no digest
```

**(S)** Insecure service connection
```yaml
# Service connection has contributor access to production
```

**(S)** No secret scanning
```yaml
# No secret scanning configured
```

**(S)** No dependency scanning
```yaml
# No Dependabot or equivalent
```

**(S)** No container scanning
```yaml
# No image scanning configured
```

**(S)** No health gate
```yaml
- script: kubectl set image deployment/myapp myapp=myapp:latest
```

**(S)** No rollback trigger
```yaml
# No automated rollback on failure
```

**(S)** No deployment annotation
```yaml
# No deployment marker in observability
```

**(S)** No environment separation
```yaml
# Same environment used for dev and production
```

**(S)** No concurrency control
```yaml
# Multiple deployments can run simultaneously
```

**(S)** No timeout
```yaml
- script: dotnet test
# No timeout configured
```

**(S)** Retry without backoff
```yaml
retryCount: 5
# No backoff between retries
```

**(S)** No idempotency
```yaml
- script: |
    kubectl create namespace myapp
    kubectl apply -f deployment.yaml
# Fails if namespace already exists
```

**(S)** No cleanup
```yaml
- script: |
    docker build -t myapp:test .
# No cleanup of test artifacts
```

**(S)** No resource limits
```yaml
resources:
  containers:
    - container: myapp
      image: myapp:latest
      # No memory or CPU limits
```

**(S)** No approval for destructive change
```yaml
- script: terraform apply -auto-approve
```

**(S)** No state locking
```yaml
terraform {
  backend "local" {}
}
```

**(S)** No drift detection
```yaml
# No scheduled plan or drift check
```

---

## 72. Real-World Scenario Scripts

**S47. The Slow Pipeline**
CI feedback takes 90 minutes and developers batch changes.
- How would you investigate?
- What would you optimize?
- How would you measure improvement?

**S48. The Flaky Test**
A test fails intermittently in CI but passes locally.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S49. The Failed Deployment**
A deployment fails and must be rolled back.
- How would you recover?
- What would you change?
- How would you prevent recurrence?

**S50. The Secret Leak**
A secret is exposed in the repository.
- How would you contain?
- What would you rotate?
- How would you prevent recurrence?

**S51. The Supply Chain Attack**
A third-party action is compromised.
- How would you detect?
- What would you contain?
- How would you prevent recurrence?

**S52. The Migration Failure**
A database migration fails in production.
- How would you recover?
- What would you change?
- How would you prevent recurrence?

**S53. The Environment Drift**
Staging differs from production.
- How would you detect?
- What would you fix?
- How would you prevent recurrence?

**S54. The Compliance Audit**
Auditors require deployment evidence.
- How would you collect?
- How would you prove?
- How would you automate?

**S55. The Platform Bottleneck**
A central team blocks releases.
- How would you diagnose?
- What would you change?
- How would you measure progress?

**S56. The Cost Problem**
CI/CD costs grow faster than traffic.
- How would you analyze?
- What would you optimize?
- How would you govern?

**S57. The Multi-Region Deployment**
A release must go to multiple regions safely.
- How would you plan?
- What would you change?
- How would you validate?

**S58. The Kubernetes Decision**
The company must choose between VMs, containers, and Kubernetes.
- How would you evaluate?
- What would you recommend?
- What would you consider?

**S59. The Zero-Downtime Migration**
A schema change must happen without downtime.
- How would you design?
- What would you change?
- How would you test?

**S60. The DevOps Transformation**
Leadership wants to transform to DevOps.
- How would you plan?
- What would you do first?
- How would you measure success?

---