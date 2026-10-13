# CI/CD and DevOps — Interview Question Bank

**Purpose:** A curated interview question bank covering source control, DevOps practices, continuous integration and delivery, pipeline design, build and artifact management, deployment safety, infrastructure as code, security, reliability, platform engineering, and enterprise delivery governance. Questions progress from foundational understanding to senior, lead, and architect-level judgment. They emphasize real engineering decisions and production outcomes rather than definition-only recall.

**How to use:** Difficulty markers describe the expected depth: **[J]** Junior · **[M]** Mid-level · **[S]** Senior · **[L]** Lead · **[A]** Architect. Scenario questions test diagnosis, trade-offs, implementation, and verification. Code-reading questions ask the candidate to inspect the supplied fragment; snippets are illustrative excerpts, not always complete standalone pipelines. Docker, Kubernetes, cloud-provider, and .NET runtime questions are limited to their delivery implications because those subjects may have separate preparation banks.

> **Interviewer guidance:** Ask the main question first. Use the bullets selectively according to the candidate's answer; they are prompts for depth, not a checklist that every candidate must exhaust. Strong answers explain assumptions, constraints, risks, evidence, and how success would be measured.

## Table of Contents

1. [Git Fundamentals & Source Control Workflow](#1-git-fundamentals--source-control-workflow)
2. [Software Development Lifecycle & DevOps Fundamentals](#2-software-development-lifecycle--devops-fundamentals)
3. [Continuous Integration](#3-continuous-integration)
4. [Continuous Delivery vs Continuous Deployment](#4-continuous-delivery-vs-continuous-deployment)
5. [Pipeline Concepts & Pipeline as Code](#5-pipeline-concepts--pipeline-as-code)
6. [Build & Artifact Fundamentals](#6-build--artifact-fundamentals)
7. [Environments & Configuration](#7-environments--configuration)
8. [Deployment Strategies & Release Safety](#8-deployment-strategies--release-safety)
9. [GitHub Actions & Azure Pipelines](#9-github-actions--azure-pipelines)
10. [Build Efficiency, Quality & Test Strategy](#10-build-efficiency-quality--test-strategy)
11. [Database Delivery & Zero-Downtime Migrations](#11-database-delivery--zero-downtime-migrations)
12. [Container Delivery & Infrastructure as Code](#12-container-delivery--infrastructure-as-code)
13. [Configuration, Secrets & CI/CD Security](#13-configuration-secrets--cicd-security)
14. [Observability, Operational Practices & Reliability](#14-observability-operational-practices--reliability)
15. [Scalable Pipeline Architecture & Reproducible Builds](#15-scalable-pipeline-architecture--reproducible-builds)
16. [Progressive Delivery & Zero-Downtime Delivery](#16-progressive-delivery--zero-downtime-delivery)
17. [GitOps & Container Orchestrator Delivery](#17-gitops--container-orchestrator-delivery)
18. [Supply-Chain Security & Secretless Delivery](#18-supply-chain-security--secretless-delivery)
19. [Environment Strategy, .NET Delivery & Pipeline Troubleshooting](#19-environment-strategy-net-delivery--pipeline-troubleshooting)
20. [Platform Engineering, Value Stream & Governance](#20-platform-engineering-value-stream--governance)
21. [Cost Engineering & Operational Excellence](#21-cost-engineering--operational-excellence)
22. [Modernization, Operating Model & Enterprise Architecture](#22-modernization-operating-model--enterprise-architecture)
23. [Code Reading & Debugging](#23-code-reading--debugging)
24. [Scenario-Based Interviews](#24-scenario-based-interviews)

---

## 1. Git Fundamentals & Source Control Workflow

### Q1.1 [J] — Commits and Repository History

**What does Git record in a commit, and how is a commit different from a working-tree change?**

- Explain the role of the snapshot, parent commit(s), commit metadata, and commit identifier.
- Distinguish the working tree, staging area, and committed history.

### Q1.2 [J–M] — Branches, Tags, Merges, and Pull Requests

**How do branches, tags, merges, and pull requests serve different purposes in a team's workflow?**

- Distinguish Git primitives from collaboration features supplied by hosting platforms.
- Explain when a tag is useful for identifying a release and why a tag alone does not prove an artifact was built from that release.

### Q1.3 [M] — Merge vs. Rebase

**How do merge and rebase differ in the resulting commit history, and when would you choose each?**

- Explain how rebasing changes commit identities and why rebasing shared history can disrupt collaborators.
- Discuss conflict handling, audit requirements, and the needs of a release or maintenance branch.

### Q1.4 [M] — Resolving Conflicts Safely

**Describe how you would resolve a merge or rebase conflict and verify that the resulting change is correct.**

- How would you distinguish a textual conflict from a semantic conflict that Git cannot detect?
- Which tests or reviews should happen before the change is integrated?

### Q1.5 [S] — Trunk-Based Development vs. GitFlow

**Compare trunk-based development and GitFlow. What delivery context would make one a better fit than the other?**

- Consider branch lifetime, integration frequency, release cadence, release branches, feature flags, and team coordination.
- Explain why short-lived branches do not remove the need for testing, review, or release controls.

### Q1.6 [S] — Pull-Request Validation and Branch Protection

**Design a practical protection policy for a production-bound default branch. Which controls are essential, and which depend on risk?**

- Consider required checks, review rules, ownership rules, bypass permissions, signed commits where appropriate, and emergency procedures.
- How would you avoid turning flaky or irrelevant checks into incentives to bypass controls?

### Q1.7 [S] (Scenario) — Moving Away from Long-Lived Branches

**Scenario:** A team uses long-lived feature and integration branches, merges to the main branch about once a month, and now needs reliable daily releases.

**Question:** How would you change the workflow without freezing feature delivery?

- What would you pilot first, and how would you keep unfinished features safe behind flags or other controls?
- How would you handle release branches, hotfixes, and teams that cannot yet integrate daily?
- Which measures would show that integration risk is decreasing?

### Q1.8 [L/A] (Scenario) — Enterprise Source-Control Standards

**Scenario:** An organization has hundreds of repositories with different branch rules, review practices, and exception processes.

**Question:** What baseline controls would you standardize, what would remain team-owned, and how would you govern exceptions?

- How would you make compliance observable without forcing every repository into an identical workflow?
- How would you measure adoption and control effectiveness rather than merely counting configured settings?

---

## 2. Software Development Lifecycle & DevOps Fundamentals

### Q2.1 [J] — Software Delivery Lifecycle

**What are the major activities in a software delivery lifecycle, and how can feedback from production influence earlier stages?**

- Include planning, development, integration, verification, release, operation, and learning without assuming every organization uses identical phase names.

### Q2.2 [M] — Agile, Waterfall, and DevOps

**How are Agile, waterfall, and DevOps related, and why are they not interchangeable terms?**

- Discuss delivery cadence, organizational collaboration, feedback loops, and operational responsibility.
- Explain why a team can use an Agile process without having effective DevOps practices.

### Q2.3 [M] — Build, Release, and Deployment

**Distinguish a build, a release, and a deployment using a concrete example.**

- Explain how a change can be deployed without being exposed to all users, and how a release can be controlled independently of deployment.

### Q2.4 [M] — DevOps as an Operating Approach

**What problems is DevOps intended to address beyond automating deployment?**

- Discuss shared ownership, fast feedback, reliable operations, reduced handoffs, and continuous improvement.
- Explain why buying a CI/CD product by itself does not constitute a DevOps transformation.

### Q2.5 [S] — Shared Ownership and Team Boundaries

**How should responsibilities be divided among product teams, platform engineering, security, and SRE without creating gaps or duplicate approvals?**

- What does “you build it, you run it” mean in practice, and where does it require supporting platform capabilities?
- How would you handle services whose risk or regulatory needs justify additional controls?

### Q2.6 [S] — Feedback and Continuous Improvement

**How would you identify the biggest constraint in a delivery lifecycle and decide which improvement to make first?**

- Consider wait time, handoffs, batch size, defect escape, rework, and production impact.
- How would you validate that an intervention improved outcomes instead of shifting the bottleneck elsewhere?

### Q2.7 [L/A] (Scenario) — DevOps Transformation

**Scenario:** Leadership has purchased a new pipeline tool, but releases remain slow, operations teams are overloaded, and teams still hand work across several queues.

**Question:** How would you diagnose the operating model and sequence a transformation while keeping products shippable?

- What would you learn from value-stream mapping and interviews before selecting tools?
- Which pilot, ownership changes, capabilities, and outcome measures would you establish first?
- How would you avoid turning the transformation into a compliance checklist or tool migration alone?

---

## 3. Continuous Integration

### Q3.1 [J] — CI Fundamentals

**What is continuous integration, and what engineering practices make it effective?**

- Explain frequent integration, automated verification, and early feedback.
- Why does a pipeline that builds only occasionally not provide the same benefits?

### Q3.2 [M] — Integration Frequency and Main-Branch Health

**How frequently should a team integrate changes, and what factors determine whether the main branch remains releasable?**

- Discuss change size, test reliability, feature flags, dependency changes, and team coordination rather than prescribing one universal interval.

### Q3.3 [S] — Fast, Risk-Ordered Feedback

**How would you design CI stages so developers get useful feedback quickly without omitting important checks?**

- Which checks belong on a pull request, after merge, nightly, or before release?
- How would you measure queue time separately from execution time?

### Q3.4 [S] (Scenario) — Slow CI Feedback

**Scenario:** CI takes 90 minutes, developers batch changes, merge conflicts are increasing, and some developers bypass failing checks.

**Question:** How would you find the primary causes and shorten feedback while preserving meaningful quality gates?

- What pipeline timing, test-duration, cache, runner, and failure data would you inspect first?
- How would you confirm that parallelization or selective testing has not reduced coverage of relevant dependencies?

### Q3.5 [L/A] — CI Standards Across Teams

**How would you define an enterprise CI baseline that works across different languages and repository structures?**

- Which controls should be mandatory, which should be templates or recommendations, and how would exceptions be reviewed?
- How would you measure lead time, reliability, and developer friction while avoiding metric gaming?

---

## 4. Continuous Delivery vs Continuous Deployment

### Q4.1 [J–M] — Delivery vs. Deployment

**What is the difference between continuous delivery and continuous deployment?**

- Explain that continuous delivery aims to keep changes deployable and ready for release, while continuous deployment automatically releases qualifying changes to production.
- Explain why a manual production approval can exist in a continuous-delivery pipeline without making the process “not CI/CD.”

### Q4.2 [M] — Deployable on Demand

**What must be true for a team to deploy a change on demand with confidence?**

- Discuss automated tests, artifact integrity, configuration management, observable health, recovery options, and operational ownership.
- Why does a successful build not prove that a production release is safe?

### Q4.3 [S] — Choosing a Release Model

**Which product, operational, regulatory, and organizational factors influence whether continuous delivery or continuous deployment is appropriate?**

- Consider user impact, blast radius, release reversibility, confidence in verification, and evidence requirements.
- Avoid assuming that every service should automate production release at the same pace.

### Q4.4 [S] (Scenario) — Automatic Production Deployment

**Scenario:** A team wants every commit that passes CI to be deployed automatically to production, but it has limited service-level monitoring and no tested rollback path.

**Question:** How would you assess readiness and identify the gaps that must be addressed?

- Which quality, security, observability, recovery, and ownership conditions are gating issues?
- What incremental rollout plan would reduce risk without treating manual approval as a substitute for quality?

### Q4.5 [L/A] (Scenario) — Regulated Delivery

**Scenario:** A regulated product requires evidence of authorization and change history, while business stakeholders want frequent releases.

**Question:** How would you automate evidence collection and design risk-based approvals that meet the actual control requirements?

- Which controls must be preventive, and which can be detective or evidenced after execution?
- How would you manage emergency changes, exceptions, and periodic review without making routine releases unnecessarily manual?

---

## 5. Pipeline Concepts & Pipeline as Code

### Q5.1 [J] — Pipeline Building Blocks

**What are a pipeline, workflow, stage, job, step, task, runner/agent, trigger, and artifact?**

- Explain the concepts in a tool-neutral way and note that vendor terminology and execution semantics differ.

### Q5.2 [M] — Typical Pipeline Flow

**Walk through a typical pipeline from source checkout to post-deployment verification. What is the purpose of each stage?**

- Include dependency restore, compilation, tests, package creation, artifact publication, deployment, and verification where applicable.
- Explain why building and testing a package is distinct from deploying it.

### Q5.3 [M] — Triggers and Conditions

**How do push, pull-request, path-filter, scheduled, manual, tag, and release triggers differ?**

- What risks arise if path filters omit a shared library or generated dependency that affects the changed project?
- How would you prevent overlapping runs from deploying stale commits out of order?

### Q5.4 [S] — Pipeline as Code

**Why should pipelines be defined and reviewed as code, and what risks remain even when the YAML is version-controlled?**

- Discuss review, change history, testing templates, permissions, secret exposure, policy enforcement, and break-glass changes.

### Q5.5 [S] — Dependencies, Parallelism, and Cancellation

**How would you model stage/job dependencies, conditions, outputs, matrix builds, parallel jobs, timeouts, retries, concurrency, and cancellation of superseded runs?**

- Which operations are safe to retry, and how can retries amplify outages or duplicate side effects?
- How would you ensure that deployment jobs do not run out of order or race over shared environments?

### Q5.6 [S] (Scenario) — Reusable Pipeline Templates

**Scenario:** Teams copied a central YAML template and modified their copies until the organization no longer has a consistent security baseline.

**Question:** How would you introduce reusable templates or workflows while preserving safe extension points?

- How would you version templates, roll out breaking changes, and test compatibility?
- What belongs in a centrally enforced template versus repository-specific configuration?

### Q5.7 [S] (Scenario) — Pipeline Reports the Wrong Deployment

**Scenario:** The deployment job succeeds, but the running service uses an older artifact than the pipeline claims to have released.

**Question:** How would you trace the source commit, build, artifact, deployment request, and running workload to find where identity was lost?

- What commit SHA, immutable artifact digest, release metadata, and runtime deployment annotations would you correlate?
- What controls would prevent a rebuild, mutable tag, or concurrent run from silently changing what is deployed?

### Q5.8 [L/A] — Pipeline Governance

**How would you govern pipeline definitions across an enterprise without forcing every team into a single monolithic pipeline?**

- Discuss baseline controls, reusable building blocks, policy checks, ownership, supported extension points, exception expiry, and compliance evidence.
- How would you measure successful adoption and reduce the burden of maintaining shared templates?

---

## 6. Build & Artifact Fundamentals

### Q6.1 [J–M] — Clean, Repeatable, and Reproducible Builds

**How do clean builds, repeatable builds, deterministic builds, and reproducible builds differ?**

- Explain the role of pinned toolchains, dependency resolution, generated inputs, timestamps, environment settings, and external downloads.
- Why can two legitimate builds differ in bytes even when their source commit is the same?

### Q6.2 [M] — Build and Release Versioning

**How would you version build outputs so that engineers can identify a package, trace it to source, and distinguish a pre-release from a production release?**

- Discuss semantic versioning where it fits, commit-based identifiers, build numbers, prerelease labels, and release notes.
- Why should a version label not be treated as proof of artifact integrity?

### Q6.3 [S] — Build Once, Promote the Same Artifact

**What does “build once, promote the same artifact” mean, and what problem does it prevent?**

- Explain how environment-specific configuration can vary without rebuilding the application artifact.
- What should happen when a defect is found in the artifact after it has already been promoted?

### Q6.4 [M] — Artifact and Package Registries

**What is the difference between a build artifact, a package registry, and a container registry, and what properties should a release repository provide?**

- Discuss immutability, access control, retention, availability, metadata, and vulnerability remediation.

### Q6.5 [S] — Dependency and Toolchain Determinism

**How would you keep the build toolchain and dependency graph predictable across developer machines and CI runners?**

- Discuss SDK/runtime distinctions, lock files, package-source policy, version pinning, and controlled upgrades.
- How would you balance deterministic builds with timely patch adoption?

### Q6.6 [S] (Scenario) — Local Build Passes, CI Build Fails

**Scenario:** A .NET solution builds on developers' machines but fails in CI after the hosted runner image changes.

**Question:** How would you isolate SDK selection, target framework, installed workloads, restore sources, environment differences, and build-command differences?

- Which version and diagnostic outputs would you capture before changing the pipeline?
- How would you pin the required toolchain while still applying approved updates?

### Q6.7 [S] (Scenario) — Lost Build Traceability

**Scenario:** A production package cannot be tied confidently to a source commit, dependency set, or pipeline execution.

**Question:** What metadata and controls would you add to establish end-to-end provenance?

- How would you connect commit, build identity, dependency inventory, artifact digest, approval, and deployment?
- Which evidence must be retained to support incident response and audit requirements?

### Q6.8 [L/A] — Enterprise Artifact Management

**How would you design artifact naming, immutability, retention, replication, promotion, and access policies across a multi-team platform?**

- How would you handle emergency withdrawals, vulnerable artifacts, legal retention, and regulated workloads?
- Which measures would expose storage bottlenecks or gaps in traceability?

---

## 7. Environments & Configuration

### Q7.1 [J–M] — Environment Purpose

**What purposes do development, test, integration, staging, preview, and production environments serve, and why might an organization need fewer or different environments?**

- Discuss test isolation, production-like confidence, shared-environment bottlenecks, and cost.

### Q7.2 [M] — Configuration vs. Code

**How should an application separate deployable code from environment-specific configuration?**

- Distinguish ordinary configuration from secrets and from values that should be compiled into a client-side application.
- Explain how configuration changes are reviewed, validated, versioned, and traced.

### Q7.3 [S] — Environment Drift

**What is environment drift, how can it invalidate test confidence, and how would you detect and reduce it?**

- Consider configuration, permissions, service versions, network rules, data, and infrastructure.
- Which differences should be eliminated and which are legitimate environment-specific settings?

### Q7.4 [S] — Secrets and Runtime Configuration

**How would you supply secrets and configuration to an application without exposing them in source control, logs, images, build artifacts, or diagnostic output?**

- Discuss secret managers, access scope, rotation, startup validation, and safe failure behavior.
- Why are environment variables a transport mechanism rather than a complete secret-management solution?

### Q7.5 [S] — Preview and Ephemeral Environments

**When are ephemeral preview environments preferable to shared integration environments, service virtualization, or a combination of these approaches?**

- Consider provisioning latency, dependency fidelity, test-data privacy, cleanup, cost, and reproducibility.

### Q7.6 [S] (Scenario) — Shared Environment Bottleneck

**Scenario:** Developers wait several days for a shared test environment, while parallel teams frequently overwrite one another's configuration.

**Question:** How would you relieve the bottleneck and keep integration coverage credible?

- Which workloads need ephemeral isolation, shared integration, or service virtualization?
- How would you manage seed data, cleanup, access, and costs?

### Q7.7 [L/A] — Environment Strategy and Governance

**How would you define environment standards across teams while allowing for different service architectures and risk profiles?**

- Address production-like validation, data classification, environment access, drift detection, and expiry of temporary environments.
- How would you measure reliability and cost rather than only counting environments?

---

## 8. Deployment Strategies & Release Safety

### Q8.1 [J–M] — Deployment Strategy Basics

**Compare recreate, rolling, blue-green, and canary deployments. What are their main operational trade-offs?**

- Discuss downtime, capacity, traffic control, mixed-version operation, rollback complexity, and cost.
- Why does the deployment platform's support for a strategy not guarantee application-level safety?

### Q8.2 [S] — Rollback vs. Roll Forward

**How do you decide whether to roll back, roll forward, disable a feature, or mitigate through configuration?**

- Consider reversibility, data changes, compatibility, time to recovery, and impact on users.
- What must be verified before an automated recovery action is allowed to run?

### Q8.3 [S] — Feature Flags and Release Separation

**How do feature flags separate deployment from release, and what risks arise when flags are not governed?**

- Discuss flag ownership, default behavior, evaluation failures, security-sensitive flags, cleanup criteria, and testing combinations.

### Q8.4 [S] — Post-Deployment Verification

**What should post-deployment verification check beyond whether the deployment command returned success?**

- Include readiness, smoke tests, service-level indicators, downstream dependencies, background work, and customer-segment impact.
- How should a release gate react when telemetry is delayed, unavailable, or noisy?

### Q8.5 [S] (Scenario) — Deployment Frequency Rises, Incidents Rise Too

**Scenario:** Deployment frequency has improved, but customer incidents and emergency fixes have increased.

**Question:** How would you decide whether the cause is inadequate tests, poor rollout control, configuration drift, risky change size, weak observability, or a different factor?

- Which delivery-performance metrics and service-level indicators would you correlate?
- What would you change first, and how would you determine whether the intervention improved both throughput and stability?

### Q8.6 [S] (Scenario) — Release Fails for One Cohort

**Scenario:** A canary appears healthy in aggregate, but failures increase for one region, tenant type, or customer segment.

**Question:** How would you detect cohort-specific impact and decide whether to pause, roll back, or continue the rollout?

- Which dimensions should be used without creating misleading or high-cardinality telemetry?
- How would you test the rollout policy before relying on it in production?

### Q8.7 [L/A] — Release Safety Standards

**How would you define a release-safety baseline across many services without requiring identical deployment strategies?**

- Consider change risk, health gates, recovery paths, feature-flag policy, blast-radius limits, and emergency procedures.
- How would you handle teams whose rollback is unsafe because changes affect persistent state?

---

## 9. GitHub Actions & Azure Pipelines

### Q9.1 [M–S] — GitHub Actions Structure

**Explain events, workflows, jobs, steps, runners, environments, secrets, and reusable workflows in GitHub Actions.**

- How do job dependencies and workflow permissions affect the execution and security model?
- What is the difference between using a reusable workflow and composing a local composite action?

### Q9.2 [S] — Hosted vs. Self-Hosted Runners

**How would you choose between hosted and self-hosted runners for a production delivery platform?**

- Consider isolation, network access, software requirements, maintenance, cost, scaling, and data sensitivity.
- How would you prevent a job processing untrusted pull-request content from compromising later or privileged jobs?

### Q9.3 [S] — Third-Party Actions and Permissions

**How would you manage the supply-chain risk of third-party GitHub Actions and workflow permissions?**

- Discuss pinning actions to verified full-length commit SHAs, reviewing updates, minimizing `GITHUB_TOKEN` permissions, and restricting secrets.
- What monitoring and response steps would you take if a relied-upon action were compromised?

### Q9.4 [S] — GitHub Actions Environments and OIDC

**How do protected environments and OpenID Connect (OIDC) authentication help secure production deployment from GitHub Actions?**

- Discuss trust conditions, repository/branch/environment claims, audience, token lifetime, cloud-side role scope, and separation of build and deployment privileges.
- Why is OIDC not automatically secure if trust conditions are too broad?

### Q9.5 [M–S] — Azure Pipelines Structure

**Explain stages, jobs, steps, tasks, agents, deployment jobs, environments, variable groups, and YAML templates in Azure Pipelines.**

- How do conditions, dependencies, output variables, and deployment strategies affect pipeline behavior?

### Q9.6 [S] — Azure Service Connections

**How would you secure an Azure Pipelines service connection used to deploy to production?**

- Discuss workload identity federation where supported, least-privilege permissions, pipeline authorization, checks, secret rotation where needed, and auditability.
- Why is broad contributor or administrator access often excessive?

### Q9.7 [S] (Scenario) — Production Service Connection Over-Privileged

**Scenario:** A shared service connection lets many pipelines modify production resources with broad contributor permissions.

**Question:** How would you reduce permissions and separate deployment authority without breaking legitimate release workflows?

- How would you discover actual resource actions and map them to the minimum roles needed?
- How would you test the change, identify bypasses, and prove the final access model?

### Q9.8 [L/A] — Tool-Specific Platform Governance

**How would you govern GitHub Actions and Azure Pipelines across an enterprise that uses both platforms?**

- Which policy outcomes can be standardized tool-neutrally, and which require platform-specific controls?
- How would you manage reusable pipeline components, runner/agent fleets, migrations, exceptions, and evidence of compliance?

---

## 10. Build Efficiency, Quality & Test Strategy

### Q10.1 [M] — Dependency and Build Caching

**How do dependency caches, build caches, container-layer caches, and published artifacts differ?**

- What belongs in a cache key, and which inputs must invalidate a cached result?
- Why must cache misses or cache eviction affect performance rather than build correctness?

### Q10.2 [S] — Incremental and Selective Builds

**How would you design incremental or selective builds for a monorepo while ensuring that shared dependencies and generated inputs are handled correctly?**

- Discuss dependency graphs, changed-file detection, cache hit rate, and verification of the selection logic.
- When is a full build still necessary?

### Q10.3 [S] — Test Portfolio and Feedback Timing

**How would you decide which unit, component, integration, contract, end-to-end, performance, and security tests run at each point in the delivery lifecycle?**

- How do cost, defect-detection ability, flakiness, environment dependence, and production risk influence placement?
- What evidence would justify moving a test earlier or later?

### Q10.4 [S] — Coverage and Quality Gates

**How should code coverage, static analysis, formatting checks, compiler warnings, and security findings influence CI gates?**

- What can coverage percentage tell you, and what can it not establish about test quality?
- How would you introduce stricter rules in a legacy codebase without hiding or normalizing existing debt?

### Q10.5 [S] — NuGet Dependency Management

**How would you use package lock files, centrally managed NuGet versions, package-source policies, and dependency-update automation in a .NET solution?**

- How do pinned versions and approved updates affect reproducibility and security patching?
- How would you diagnose a restore that behaves differently across local and CI environments?

### Q10.6 [S] — Test Isolation and Flakiness

**What causes flaky tests, and how would you distinguish a test defect from a product defect or a constrained CI environment?**

- Consider shared state, time assumptions, nondeterministic ordering, parallelism, resource limits, external dependencies, and test-data collisions.
- When is a retry useful diagnostically, and when does it merely hide a real failure?

### Q10.7 [S] (Scenario) — End-to-End Test Suite Is Too Slow

**Scenario:** End-to-end tests take three hours and intermittently fail, delaying small changes across the team.

**Question:** How would you rebalance the test strategy without discarding tests that protect important user journeys?

- Which tests could move to smaller, more isolated layers, and which require a real integrated environment?
- How would you track flakiness, escaped defects, feedback time, and confidence after the change?

### Q10.8 [S] (Scenario) — A Stale Cache Appears to Deliver an Old Dependency

**Scenario:** A release appears to contain an older dependency after a pipeline cache was restored.

**Question:** How would you determine whether the cause is cache-key design, lock-file drift, restore configuration, artifact mix-up, or another source of nondeterminism?

- What evidence would prove which dependency graph was restored and packaged?
- How would you fix the root cause while preserving safe cache acceleration?

### Q10.9 [S] — Build Performance Diagnosis

**How would you diagnose a sudden increase in build time after a repository restructure?**

- Separate queue time, dependency restore, compilation, tests, packaging, image creation, and publication.
- Which measurements would tell you whether the improvement came from caching, selective work, parallelism, or faster infrastructure?

### Q10.10 [S] — Timeouts and Retries

**How should pipeline timeouts, retries, cancellation, and cleanup be designed for jobs with different failure modes?**

- Why should retries normally use bounded attempts and appropriate backoff, and why do not all failures deserve retrying?
- How do idempotency and safe cleanup influence recovery from interrupted jobs?

### Q10.11 [L] — Build and Test Standards Across Teams

**How would you standardize build quality and test reporting across teams without imposing one test pyramid or toolchain on every application?**

- Which baseline gates would you enforce, and how would teams propose justified exceptions?
- How would you measure build reliability, useful feedback speed, escaped defects, and maintenance cost?

### Q10.12 [L/A] (Scenario) — Enterprise Build Efficiency

**Scenario:** CI spend is rising, the longest pipelines are unreliable, and teams disagree about whether to increase runner capacity or redesign tests and builds.

**Question:** How would you prioritize the work using evidence and define a sustainable improvement plan?

- How would you distinguish capacity saturation from avoidable pipeline work?
- Which service-level targets and cost measures would you track over time?

---

## 11. Database Delivery & Zero-Downtime Migrations

### Q11.1 [M–S] — Versioned Schema Changes

**How should database schema changes be versioned, reviewed, tested, and executed through a delivery pipeline?**

- Discuss ownership, ordering, permissions, execution identity, migration history, and failure recovery.
- Which changes are safe to run automatically and which need extra review or operational preparation?

### Q11.2 [S] — Expand-and-Contract

**Explain the expand-and-contract approach to a database migration and why it supports deployments where old and new application versions overlap.**

- Discuss adding compatible structures, dual-read/write or backfill approaches where necessary, cutover, verification, and later removal.
- What conditions make a migration unsafe to reverse?

### Q11.3 [S] (Scenario) — Mixed-Version Schema Incompatibility

**Scenario:** During a rolling deployment, the new application expects a column or schema shape that old instances cannot use, so requests fail while both versions are running.

**Question:** How would you redesign the schema and application rollout sequence to support mixed-version operation?

- How would you test compatibility with both application versions and the actual data volume?
- What is the rollback or roll-forward strategy if the backfill or cutover fails?

### Q11.4 [S] — Long-Running Migrations and Backfills

**How would you deliver a migration that requires a large backfill or takes hours to complete?**

- Separate schema change, backfill, validation, cutover, and cleanup where feasible.
- Discuss batching, locking, throttling, resumability, monitoring, and protection against partial progress.

### Q11.5 [S] — Backup and Recovery Validation

**What is the difference between having a database backup and having a tested recovery capability?**

- How would you validate restore procedures, recovery objectives, consistency, and application compatibility?
- When might point-in-time recovery or forward repair be preferable to restoring an old backup?

### Q11.6 [S] — Migration Ownership and Pipeline Boundaries

**Who should own database migrations when application code and data platform capabilities are owned by different teams?**

- Discuss schema ownership, least privilege, pipeline sequencing, operational windows, and escalation.
- How would you prevent a shared database from becoming a release bottleneck?

### Q11.7 [L/A] — Database Delivery Standards

**How would you define enterprise standards for schema compatibility, migration execution, backup verification, data privacy, and recovery?**

- What should be mandatory for every stateful service, and what depends on data criticality or regulatory obligations?
- How would you verify that a stated zero-downtime objective is actually achieved?

---

## 12. Container Delivery & Infrastructure as Code

### Q12.1 [M–S] — Container Build and Promotion

**How should a container image be built, tagged, scanned, stored, and promoted across environments?**

- Discuss multi-stage builds, minimal build context, non-root execution where practical, immutable digests, and image provenance.
- Why is a mutable tag such as `latest` insufficient as the only deployment identity?

### Q12.2 [S] — Image Vulnerability Management

**How would you respond when a critical vulnerability is discovered in an image already deployed to production?**

- Identify affected images and workloads, assess exploitability and exposure, produce a patched build, verify it, and coordinate deployment.
- How would you manage exceptions when no fixed base image or dependency is available?

### Q12.3 [S] — Declarative Infrastructure and IaC Tools

**What problems do Infrastructure as Code tools such as Terraform, Bicep, and cloud-native templates solve, and how would you choose among them?**

- Consider provider coverage, state model, team expertise, ecosystem, portability, and lifecycle ownership.
- Why is tool popularity alone a weak reason to adopt a new infrastructure platform?

### Q12.4 [S] — Terraform Plan, Apply, and State

**Explain the roles of `terraform plan`, `terraform apply`, state, providers, and modules in a collaborative infrastructure workflow.**

- Why is shared remote state often important for team use, and what security and recovery controls should protect it?
- State locking depends on backend capabilities; how would you verify the locking behavior of the selected backend?

### Q12.5 [S] — Drift and Destructive Changes

**How would you detect infrastructure drift and safely review or apply a plan that replaces or destroys critical resources?**

- Discuss scheduled plans, plan review, policy as code, approvals based on risk, backups, and controlled execution identity.
- Why should a pipeline not blindly apply a stale plan after the infrastructure or inputs have changed?

### Q12.6 [S] (Scenario) — Coordinated Infrastructure and Application Changes

**Scenario:** An application release depends on a network or infrastructure change, but the two pipelines can deploy independently and in the wrong order.

**Question:** How would you sequence the changes and design compatibility so partial completion does not leave the service unusable?

- Would you decouple the changes, use staged compatibility, or coordinate them tightly? Why?
- How would you test partial failure and recovery?

### Q12.7 [S] — IaC Modules and Policy

**How would you design reusable infrastructure modules and policy-as-code controls for multiple teams or cloud environments?**

- Discuss module versioning, safe defaults, extension points, state boundaries, policy testing, and upgrade paths.

### Q12.8 [L] — Container Platform Baseline

**What container build and deployment capabilities should a platform provide as a paved road, and where should services be allowed to deviate?**

- Consider image policy, build provenance, resource configuration, health checks, runtime permissions, and patch cadence.

### Q12.9 [L] — Infrastructure Platform Governance

**How would you govern IaC repositories, remote state, modules, provider upgrades, policy checks, and production applies across an enterprise?**

- How would you balance central visibility with separate ownership and blast-radius boundaries?
- What exception and state-recovery processes would be required?

### Q12.10 [A] (Scenario) — IaC Change With High Blast Radius

**Scenario:** A shared infrastructure module update proposes replacements across several production environments, and the change is needed for a security fix.

**Question:** How would you evaluate, stage, authorize, deploy, and verify the update while controlling blast radius?

- Which plan outputs, canary environments, policy checks, recovery options, and owner approvals are appropriate?
- How would you prove all affected environments received the intended safe version?

---

## 13. Configuration, Secrets & CI/CD Security

### Q13.1 [M–S] — Secret Management Fundamentals

**How do environment variables, a secret manager, short-lived credentials, and secret rotation fit into a secure delivery model?**

- Discuss access scope, time limits, audit trails, redaction, and avoiding exposure in logs, artifacts, command arguments, and crash reports.
- What would you do if a secret was accidentally committed or emitted in CI logs?

### Q13.2 [S] — Least Privilege and Workload Identity

**Why are short-lived workload identities generally preferable to static cloud credentials, and what must be configured for federation to be trustworthy?**

- Discuss the identity of the workflow, repository or branch constraints, audience, target role permissions, token lifetime, and separation of build and deploy authority.
- How would you handle a legacy target that cannot use workload identity?

### Q13.3 [S] (Scenario) — Credential Compromise

**Scenario:** A cloud credential is committed to source control and has been used by CI for production deployments.

**Question:** How would you contain the incident, determine exposure, restore safe delivery, and prevent recurrence?

- Which credentials and derived sessions must be revoked or rotated, and which logs should be examined?
- Why is deleting the value from the latest commit insufficient?
- How would you move to scoped, short-lived identity and verify that old paths are no longer usable?

### Q13.4 [S] — Untrusted Pull Requests

**How should CI execute contributions from forks or other untrusted sources when the repository also has privileged workflows and secrets?**

- Discuss separate workflow permissions, secret availability, runner isolation, artifact trust, and privileged follow-up jobs.
- How could a workflow be exploited even if the secret value is not printed directly?

### Q13.5 [S] — DevSecOps Gates

**How would you select and place secret scanning, SAST, dependency scanning, container scanning, license checks, and infrastructure policy checks in the delivery lifecycle?**

- Which findings should block a change, and how should severity, exploitability, reachability, and compensating controls affect decisions?
- How would you stop exception lists from becoming permanent blind spots?

### Q13.6 [S] — CI/CD Threat Modeling

**What are the main trust boundaries and attack paths in a software delivery pipeline, and how would you threat-model them?**

- Consider source control, dependency sources, third-party actions, build runners, artifact registries, deployment identities, and production environments.
- How would you prioritize controls by attacker capability and impact?

### Q13.7 [L] (Scenario) — Secretless Delivery Migration

**Scenario:** A platform has dozens of pipelines using long-lived credentials, and a subset of legacy targets cannot support federation.

**Question:** How would you plan a staged migration to secretless or short-lived delivery identities without disrupting releases?

- How would you classify targets, define temporary compensating controls, and track exceptions with owners and expiry dates?
- Which security outcomes would demonstrate that the migration reduced risk?

### Q13.8 [A] — Enterprise CI/CD Security Governance

**How would you define and measure an enterprise CI/CD security baseline across source, build, artifact, and deployment stages?**

- Distinguish hard requirements from risk-based recommendations and temporary exceptions.
- How would you test that the controls prevent real attack paths rather than merely reporting policy configuration?

---

## 14. Observability, Operational Practices & Reliability

### Q14.1 [M–S] — Release Observability

**Which logs, metrics, traces, deployment annotations, and release metadata help explain whether a change affected production behavior?**

- How would you correlate a user-facing incident with the exact deployed artifact and change set?
- What sensitive data must not be placed in telemetry labels or deployment metadata?

### Q14.2 [S] — Health Gates and SLOs

**How should service-level indicators, service-level objectives, error budgets, and deployment health gates influence release decisions?**

- Explain how a gate can use latency, errors, saturation, and business indicators where relevant.
- How would you avoid false confidence caused by aggregate metrics, delayed data, or low traffic?

### Q14.3 [S] — Incident and Post-Incident Learning

**How should runbooks, incident command, escalation, change records, and blameless post-incident reviews work together?**

- What makes an action item measurable and more useful than assigning blame?
- How should a team feed operational findings back into pipeline design and testing?

### Q14.4 [S] (Scenario) — Deployment Succeeds but User Impact Worsens

**Scenario:** The deployment command succeeds and basic smoke tests pass, yet user-facing errors increase as traffic grows.

**Question:** How would you investigate the release, decide whether to halt or reverse it, and improve post-deployment verification?

- How would you distinguish application defects from capacity, dependency, and configuration issues?
- What cohort-based telemetry and rollback/roll-forward safeguards would you add?

### Q14.5 [S] — Pipeline Reliability

**How would you define reliability targets for CI/CD itself, including runner availability, registry access, artifact retrieval, queue time, and successful recovery from partial failure?**

- Which dependencies require redundancy or a degraded operating mode?
- How would you design retries and resumability without repeating unsafe deployment side effects?

### Q14.6 [S] (Scenario) — CI/CD Unavailable During an Incident

**Scenario:** The CI/CD control plane is unavailable during a production incident, and the usual pipeline cannot create or deploy a fix.

**Question:** What business-continuity and break-glass capabilities should exist, and how would you prevent the emergency path from becoming an uncontrolled back door?

- How would operators verify the artifact, identity, authorization, and change history used in an emergency?
- How would you rehearse, audit, and retire emergency access?

### Q14.7 [L/A] — Operational Governance

**How would you standardize delivery observability, incident response, pipeline SLOs, recovery exercises, and release evidence across many teams?**

- What should be centrally defined and what should remain service-specific?
- How would you measure operational readiness and learning rather than simply the existence of runbooks?

---

## 15. Scalable Pipeline Architecture & Reproducible Builds

### Q15.1 [S] — Reusable Workflows and Extension Points

**How would you design shared pipeline templates or libraries that provide consistent defaults while allowing repositories to extend them safely?**

- Discuss versioning, compatibility, testing, adoption, deprecation, and governance of overrides.
- How would you avoid both uncontrolled duplication and an overly rigid central pipeline?

### Q15.2 [S] — Monorepos and Multi-Repository Dependencies

**How would you coordinate builds and releases in a monorepo or across repositories with independently versioned dependencies?**

- Discuss dependency graphs, changed-component detection, contract tests, release order, and consumers of shared libraries.
- How would you handle a change that affects a dependency not obvious from file paths alone?

### Q15.3 [S] — Fan-Out, Fan-In, and Dynamic Environments

**When are fan-out/fan-in stages and dynamically created environments useful, and what coordination problems do they introduce?**

- Consider concurrency limits, cleanup, result aggregation, isolation, and partial failure.

### Q15.4 [S] — Reproducible and Isolated Builds

**What controls help make builds reproducible and reduce exposure to compromised dependencies or build infrastructure?**

- Discuss pinned toolchains, lock files, trusted package sources, controlled network access, isolated builders, and provenance metadata.
- How would you handle a required tool that is normally downloaded at build time?

### Q15.5 [S] — Remote Caches and Cache Poisoning

**How would you design a remote build cache, and how would you protect its integrity across branches, repositories, and trust levels?**

- Which outputs are safe to cache, and how would you determine whether a cache entry can be reused?
- How would you prevent untrusted jobs from poisoning caches consumed by privileged release builds?

### Q15.6 [S] (Scenario) — Hundreds of Projects in a Monorepo

**Scenario:** A monorepo contains hundreds of projects, and every pull request rebuilds and retests the full repository.

**Question:** How would you introduce selective verification without missing transitive dependencies or cross-project breakage?

- How would you validate dependency-graph accuracy and periodically compare selective results with full builds?
- Which changes should trigger a full verification run?

### Q15.7 [L] — Pipeline Platform Architecture

**How would you design a scalable pipeline platform for multiple technology stacks, high concurrency, reliable artifact storage, and controlled production access?**

- Discuss service boundaries, template lifecycle, runner pools, secrets, identities, observability, availability, and disaster recovery.
- How would you avoid turning the platform team into an approval bottleneck?

### Q15.8 [A] — Build Integrity Strategy

**How would you establish an enterprise standard for reproducible builds, cache trust, source-to-artifact provenance, and verified promotion?**

- Which requirements should be universal, and which depend on software criticality or threat model?
- How would you produce evidence that the controls are effective over time?

---

## 16. Progressive Delivery & Zero-Downtime Delivery

### Q16.1 [S] — Canary and Metric-Based Promotion

**How does a traffic-based canary differ from a release promoted by health metrics, and how should the two be combined?**

- Discuss rollout steps, minimum observation windows, comparison baselines, cohort metrics, and automatic pause/abort conditions.
- What should happen when telemetry is unavailable or statistically inconclusive?

### Q16.2 [S] — Feature Flags and Kill Switches

**How would you distinguish a release flag, an experiment, and a kill switch, and what lifecycle controls should apply to each?**

- Consider access control, safe defaults, auditability, ownership, removal, and interactions between flags.

### Q16.3 [S] — Mixed-Version Compatibility

**What application, API, data, and messaging compatibility is required when old and new versions run simultaneously during a rolling deployment?**

- Discuss backward-compatible contract evolution, graceful shutdown, connection draining, and long-running work.
- Which stateful workloads may not fit a standard rolling-deployment pattern?

### Q16.4 [S] (Scenario) — Shutdown Drops Requests

**Scenario:** A container ignores `SIGTERM` or exits before in-flight requests have completed, causing errors during rolling deployments.

**Question:** How would you coordinate readiness, endpoint removal, draining, graceful shutdown, and the platform's termination deadline?

- What logs and tests would demonstrate that shutdown is correct under load?
- How would you account for background jobs and message consumers as well as HTTP requests?

### Q16.5 [S] (Scenario) — Schema Change Breaks Mixed Versions

**Scenario:** A rolling release introduces a database schema change that the previous application version cannot use.

**Question:** How would you redesign the migration using compatible intermediate states, backfill, cutover, and cleanup?

- How would you recover if the new version must be rolled back after the data has changed?

### Q16.6 [L] — Zero-Downtime Delivery Architecture

**How would you assess and design for zero-downtime delivery across services with APIs, databases, queues, scheduled jobs, and long-running workflows?**

- Where is “zero downtime” an objective rather than a guarantee, and how would you define acceptable interruption?
- How would you test failover, draining, state compatibility, and release rollback under realistic conditions?

### Q16.7 [A] — Progressive Delivery Governance

**How would you define guardrails for canarying, automated promotion, feature flags, kill switches, and rollback across teams with different risk profiles?**

- How would you ensure the rollout policy is itself tested, observable, and auditable?
- Which exceptions require explicit risk ownership and expiry?

---

## 17. GitOps & Container Orchestrator Delivery

### Q17.1 [M–S] — GitOps and Reconciliation

**What distinguishes GitOps from a pipeline that simply runs deployment commands from source control?**

- Discuss declarative desired state, versioned changes, reconciliation, drift, and the trust boundary of the deployment controller.
- What should happen when the live environment differs from the declared state?

### Q17.2 [S] — Pull-Based vs. Push-Based Deployment

**When is pull-based GitOps preferable to push-based deployment, and what operational or security trade-offs does it introduce?**

- Consider network boundaries, controller permissions, auditability, secret delivery, promotion, and emergency changes.

### Q17.3 [S] — Secrets in GitOps

**How would you deliver secrets securely in a GitOps model without treating encryption at rest in Git as the only control?**

- Discuss external secret stores, decryption authority, key management, rotation, and controller permissions.

### Q17.4 [S] — Health Probes and Resource Controls

**How do readiness, liveness, and startup probes differ, and how can incorrect probe design cause outages?**

- How do resource requests and limits, rollout settings, and graceful shutdown interact with delivery safety?
- Which failure signals should lead to restart, traffic removal, or rollout abort?

### Q17.5 [S] (Scenario) — Restart Loop After a Probe Is Added

**Scenario:** A workload enters a restart loop after a liveness check is introduced; application logs show slow startup and occasional downstream timeouts.

**Question:** How would you distinguish an invalid probe from a genuine application or dependency problem and restore safe operation?

- What should startup, readiness, and liveness checks represent separately?
- How would you validate the fix under cold start and dependency degradation?

### Q17.6 [S] — Diagnosing a Failed Rollout

**How would you investigate a failed orchestrator rollout from the deployment object through events, container state, logs, probes, resource constraints, and dependencies?**

- How would you tell whether the failure is in scheduling, image retrieval, configuration, health, capacity, or application behavior?
- What evidence would you preserve before restarting or replacing resources?

### Q17.7 [L/A] — GitOps Platform Governance

**How would you design GitOps repository boundaries, promotion flows, cluster access, drift policy, secret integration, and emergency procedures across multiple environments?**

- What belongs in application repositories versus environment/configuration repositories?
- How would you prevent environment drift and ensure that emergency changes are reconciled back into the declared source of truth?

---

## 18. Supply-Chain Security & Secretless Delivery

### Q18.1 [S] — SBOMs and Artifact Signing

**What are a Software Bill of Materials (SBOM), artifact signature, build provenance, and attestation, and what different questions does each help answer?**

- How would you bind an artifact to its source, builder, dependencies, and build process?
- Why does generating an SBOM or signature alone not prove that an artifact is trustworthy?

### Q18.2 [S] — Dependency and Action Pinning

**What should be pinned in a delivery pipeline, and how do pinning, update automation, signature verification, and vulnerability scanning complement one another?**

- Discuss dependencies, toolchains, container images, and CI actions.
- What operational cost comes with immutable references, and how would you keep updates timely?

### Q18.3 [S] — SLSA and Trusted Build Systems

**What problem is SLSA intended to address, and how would build provenance and trusted builders strengthen the source-to-production chain?**

- Explain how the required assurance should be selected based on the threat model and applicable framework version.
- How would a deployment system verify claims instead of merely storing attestations?

### Q18.4 [S] — Admission and Deployment Verification

**How could an organization verify artifact identity, provenance, signatures, and policy compliance before allowing deployment?**

- What should happen when evidence is missing, invalid, or references an untrusted builder?
- How would you manage emergency exceptions without permanently weakening admission policy?

### Q18.5 [S] (Scenario) — Third-Party Build Component Compromise

**Scenario:** A third-party pipeline action or build dependency is suspected of being compromised and may have run in privileged jobs.

**Question:** How would you identify exposure, contain affected pipelines, assess artifacts already produced, and rebuild trust in the release chain?

- Which credentials, runners, cache entries, artifacts, and deployments require investigation?
- What evidence would support resuming normal delivery?

### Q18.6 [L] — Secretless Delivery and Trust Boundaries

**How would you architect secretless delivery using short-lived federation while keeping build, publish, and production-deploy permissions separate?**

- How would you scope trust to the intended organization, repository, branch, environment, or workflow identity?
- What compensating controls are suitable for legacy targets that need a static credential?

### Q18.7 [A] — Enterprise Supply-Chain Policy

**How would you design risk-tiered supply-chain requirements for source, dependencies, builders, artifact registries, signing, provenance, and deployment verification?**

- How would you measure coverage and enforcement across different build systems?
- How would you respond to a newly discovered compromise affecting already released software?

---

## 19. Environment Strategy, .NET Delivery & Pipeline Troubleshooting

### Q19.1 [S] — SDK and Runtime Selection in .NET

**How do the .NET SDK, target framework, and runtime differ, and how would you make the intended build toolchain consistent across local development and CI?**

- Discuss `global.json`, its SDK selection and roll-forward policy, installed SDKs, and the CI task/container image used to provision the SDK.
- How would you distinguish SDK selection errors from runtime deployment errors?

### Q19.2 [S] — Framework-Dependent vs. Self-Contained Publishing

**How do framework-dependent and self-contained .NET deployments differ, and what are their effects on patching, artifact size, runtime availability, and operations?**

- Explain that the deployment choice does not by itself establish whether an application is trimmed or ahead-of-time compiled.

### Q19.3 [S] — Trimming, Native AOT, and Package Signing

**What additional validation is needed when a .NET application is trimmed or published with Native AOT, and what does NuGet package signing establish?**

- Consider reflection and dynamic-code assumptions, trimming/AOT warnings, platform compatibility, startup behavior, and representative tests.
- Distinguish package authenticity/integrity from vulnerability status or correctness.

### Q19.4 [S] — EF Core Migration Delivery

**How would you package and run Entity Framework Core database migrations in CI/CD, including an EF Core migration bundle when appropriate?**

- Discuss credential scope, deployment identity, migration ordering, compatibility with old and new application versions, and audit evidence.
- What risks remain when migration execution is separated from application startup?

### Q19.5 [S] — Runtime and OS Compatibility

**How would you choose and validate target runtime, operating system, architecture, and container base image for a .NET service?**

- How would you test patch updates and compatibility without assuming that a successful compile proves production compatibility?

### Q19.6 [S] — Structured Pipeline Diagnosis

**A pipeline fails intermittently or only in CI. What diagnostic sequence would you follow before changing configuration or increasing resources?**

- Separate queueing, source checkout, toolchain, restore/network, compilation, tests, packaging, publication, and deployment.
- What logs, environment metadata, exit codes, resource metrics, and reproduction steps would you capture?

### Q19.7 [S] (Scenario) — Private NuGet Restore Fails on Hosted Runners

**Scenario:** A private NuGet restore works on developer machines but fails on hosted runners with intermittent authentication, proxy, or certificate errors.

**Question:** How would you isolate identity, package-source configuration, network/DNS, proxy, TLS/certificate trust, and rate-limit causes?

- How would you validate the fix without printing credentials or permanently broadening access?

### Q19.8 [S] (Scenario) — Runner Resource Exhaustion

**Scenario:** CI runners run out of disk space during container builds, or a job hangs after test completion.

**Question:** How would you determine whether the cause is workspace growth, image layers, caches, artifact retention, memory pressure, leaked processes, open handles, or incomplete asynchronous work?

- Which cleanup policies, job timeouts, runner isolation, and resource metrics would you implement?

### Q19.9 [S] — Common Pipeline Failure Modes

**How would you diagnose a flaky test, incorrect cache result, artifact mismatch, network failure, orphaned process, or stuck job without resorting to “rerun until green”?**

- What evidence should be kept from failed jobs, and when should the pipeline quarantine a flaky test or stop the release?
- How would you prioritize fixes by repeat frequency and impact?

### Q19.10 [L/A] — Enterprise Environment and Troubleshooting Standards

**How would you establish supported .NET toolchains, runner images, environment lifecycles, data-privacy rules, and troubleshooting practices across many teams?**

- How would teams request exceptions and test upgrades before broad rollout?
- Which measures would demonstrate fewer unexplained failures and faster recovery?

---

## 20. Platform Engineering, Value Stream & Governance

### Q20.1 [M–S] — Internal Developer Platform

**What is an internal developer platform, and how is it different from a collection of scripts or a central team that performs deployments for product teams?**

- Discuss self-service capabilities, supported workflows, documentation, ownership, product thinking, and developer feedback.

### Q20.2 [S] — Paved Roads and Escape Hatches

**What should a paved road standardize, and when should a team be allowed to take an alternative path?**

- How would you make the safe path easier than a bespoke solution without making exceptions impossible?
- How should exceptions be documented, owned, reviewed, and retired?

### Q20.3 [S] — Multi-Account and Multi-Region Delivery

**How would you design promotion and deployment to multiple cloud accounts, subscriptions, regions, or tenants while preserving isolation?**

- Discuss identity boundaries, artifact reuse, regional rollout order, data residency, blast radius, and tenant-specific verification.
- How would partial regional failure affect the release plan?

### Q20.4 [S] — Value-Stream and DORA Metrics

**Which delivery-performance metrics would you use to diagnose a value stream, and what limitations must be considered when interpreting them?**

- Include change lead time, deployment frequency, change fail rate, failed deployment recovery time, and deployment rework rate where applicable.
- Why should metrics be interpreted at the service/team level and in context rather than used as simplistic individual targets?

### Q20.5 [S] (Scenario) — Central Team Is a Release Bottleneck

**Scenario:** Every production release and pipeline change requires a ticket to a central DevOps team, creating delays and unclear ownership.

**Question:** How would you move toward self-service delivery with automated guardrails while preserving necessary control over high-risk changes?

- Which tasks can become reusable capabilities, policies, or delegated permissions?
- How would you measure reduced waiting, improved reliability, and developer experience?

### Q20.6 [S] — Policy as Code and Audit Evidence

**How would you use policy as code, approval records, identity logs, artifact provenance, and tamper-resistant evidence to meet compliance obligations?**

- Which controls should be enforced automatically, and which genuinely need human judgment?
- How would you manage emergency changes and evidence gaps?

### Q20.7 [L] — Platform Product Strategy

**How would you prioritize an internal platform roadmap when teams want different tools, faster onboarding, greater control, and fewer operational responsibilities?**

- Discuss user research, adoption friction, service ownership, paved-road coverage, support model, and total cost.
- How would you distinguish a capability that creates value from one that merely adds abstraction?

### Q20.8 [L/A] — Governance Without Excessive Centralization

**How would you determine what to enforce centrally, what to provide as a reusable default, and what to leave to product teams?**

- Consider security invariants, regulated workloads, technology lifecycle, ADRs, risk ownership, and exception governance.
- How would you measure the effectiveness and cost of governance?

### Q20.9 [A] (Scenario) — Measuring a DevOps Transformation

**Scenario:** Leadership asks whether a multi-year delivery transformation succeeded, but each team reports different metrics and several teams have improved local pipeline speed while customer outcomes have not changed.

**Question:** How would you assess delivery performance, reliability, security, cost, and developer experience and decide what to change next?

- How would you establish a baseline, account for service context, and avoid gaming?
- What leading indicators and outcome measures would you report to executives and engineering teams?

---

## 21. Cost Engineering & Operational Excellence

### Q21.1 [S] — CI/CD Cost Drivers

**What are the main cost drivers in CI/CD, and how would you allocate them to teams or services in a way that encourages responsible use?**

- Consider runner utilization, queueing, cache and artifact storage, container builds, observability, preview environments, and idle resources.
- How would you distinguish cost reduction from merely shifting work or risk elsewhere?

### Q21.2 [S] (Scenario) — Costs Grow Faster Than Delivery Volume

**Scenario:** CI runner and artifact-storage costs are increasing faster than the number of changes released.

**Question:** How would you identify the dominant cost drivers and prioritize optimizations without weakening the delivery controls?

- Which measurements would you collect before increasing runner capacity or deleting caches?
- How would you confirm both cost and developer feedback improved?

### Q21.3 [S] — Build vs. Buy

**How would you decide whether to build a CI/CD capability in-house, adopt a managed service, or extend an existing platform?**

- Include total cost of ownership, reliability, security, integration, skills, portability, and the burden of ongoing maintenance.

### Q21.4 [S] — Reducing Toil

**How do you identify recurring operational toil and decide whether to automate, simplify, eliminate, or intentionally retain a manual step?**

- How would you ensure automation has appropriate observability, idempotency, access control, and recovery behavior?

### Q21.5 [S] — Game Days and Recovery Exercises

**What is the purpose of a game day or recovery exercise, and how would you design one for a delivery platform?**

- Test a specific failure hypothesis, define safety limits, capture findings, and verify follow-up actions.
- How would you avoid exercises that prove only that a scripted happy path works?

### Q21.6 [L/A] — Operational Excellence Program

**How would you prioritize reliability, toil reduction, cost efficiency, and recovery improvements across a platform?**

- What signals would determine whether to optimize a pipeline, add capacity, redesign a dependency, or accept the current cost?
- How would you measure sustained improvement after an initial project ends?

---

## 22. Modernization, Operating Model & Enterprise Architecture

### Q22.1 [S] — Incremental Pipeline Modernization

**How would you migrate manual deployments or classic UI-managed pipelines to pipeline as code without stopping releases?**

- Discuss discovery, parallel validation, rollback to the existing process during transition, audit preservation, and incremental cutover.
- What evidence would allow you to retire the legacy path safely?

### Q22.2 [S] — Delivery Modernization Roadmap

**How would you sequence improvements when a legacy team releases monthly, relies on static credentials, has weak tests, and has limited observability?**

- What dependencies among source control, automated build, test, identity, deployment, and monitoring determine the sequence?
- How would you make progress without attempting a high-risk big-bang migration?

### Q22.3 [S] — Product-Aligned Ownership and Conway's Law

**How can team boundaries, incentives, and service ownership influence delivery architecture, and how would you apply Conway's Law carefully?**

- Discuss build/run responsibility, platform and SRE support, security partnership, handoffs, and shared services.
- What evidence would indicate that an organizational boundary is creating an architectural bottleneck?

### Q22.4 [S] — Standardizing a Fragmented Tool Landscape

**How would you rationalize multiple CI/CD products and security models across an enterprise without forcing every team to migrate at once?**

- Compare capability gaps, lifecycle cost, integrations, risk, and migration cost before selecting a target state.
- How would you preserve releases, knowledge, evidence, and support during coexistence?

### Q22.5 [S] — Deployment Platform Selection

**How would you decide among virtual machines, containers, managed application platforms, serverless services, and Kubernetes for a workload?**

- Consider workload characteristics, operational skills, scaling needs, portability requirements, security, cost, and platform complexity.
- Why is adopting Kubernetes solely to standardize deployment an insufficient decision rationale?

### Q22.6 [S] — Enterprise Resilience and Recovery

**How would you design continuity for the source repository, CI/CD control plane, artifact registry, signing keys, deployment identities, and production release path?**

- Which recovery time and recovery point objectives apply to each dependency?
- How would you prove that artifacts, source, credentials, and emergency procedures remain available during a regional or provider outage?

### Q22.7 [S] — Cloud and Environment Boundaries

**How would you design account/subscription isolation, network boundaries, identity boundaries, multi-region operation, and ephemeral environments for a delivery platform?**

- Which boundaries reduce blast radius, and where can duplicated infrastructure introduce operational risk?
- How should application configuration and data-residency requirements influence release ordering?

### Q22.8 [L] — Enterprise CI/CD Architecture

**Design a reference CI/CD architecture for a large enterprise with multiple stacks, high deployment frequency, regulated workloads, and both cloud and legacy targets.**

- Cover source control, reusable workflows, build isolation, artifact storage, workload identity, policy enforcement, environments, observability, and recovery.
- What should be a centrally operated platform service and what should remain owned by product teams?

### Q22.9 [L] — Adoption and Technology Lifecycle

**How would you version and evolve an internal delivery “paved road” so that it supports framework upgrades instead of blocking them?**

- Discuss support windows, backward compatibility, canary adoption, migration tooling, deprecation, and exception expiry.
- How would you handle teams unable to upgrade on the same schedule?

### Q22.10 [A] (Scenario) — Post-Acquisition Integration

**Scenario:** An acquired organization uses different repositories, cloud providers, identity systems, release processes, and regulatory controls. Immediate consolidation would create delivery risk.

**Question:** How would you define a target architecture and sequence integration according to risk, value, and operational readiness?

- Which security and audit controls must be unified early, and which tools can coexist temporarily?
- How would you measure progress, preserve autonomy where justified, and decide when legacy platforms can be retired?

---

## 23. Code Reading & Debugging

For each question, explain the behavior, identify the relevant risk, propose a proportionate correction, and describe how you would verify it. The snippets are intentionally small excerpts; assume the surrounding pipeline configuration must also be inspected. Do not assume every omission is a defect in every context.

### Q23.1 [S] (Code) — .NET SDK Selection

**What toolchain risk does this step introduce, and what additional repository or pipeline configuration would you inspect?**

```yaml
- task: UseDotNet@2
  inputs:
    packageType: sdk
    version: '10.x'
```

- Explain the difference between selecting a major/minor SDK line and pinning a precise SDK with a defined roll-forward policy.
- What should match across the repository's SDK policy and the runner's installed SDKs?

### Q23.2 [S] (Code) — Mutable GitHub Action Reference

**What integrity and reproducibility risk is present, and how would you update the workflow safely?**

```yaml
steps:
  - uses: actions/checkout@main
```

- How would you pin the action, verify that the referenced commit belongs to the intended repository, and keep it updated?
- Why is pinning not a replacement for reviewing permissions and the action's code?

### Q23.3 [S] (Code) — Hard-Coded Secret

**What is wrong with this configuration, and what steps would be required if the value had already been used?**

```yaml
env:
  DB_PASSWORD: secret123
```

- Distinguish removing a secret from source from revoking or rotating the credential.
- Where else might this value have been persisted or exposed?

### Q23.4 [S] (Code) — Mutable Container Tag

**What identity and traceability gaps exist in this build-and-deploy pattern?**

```yaml
steps:
  - script: docker build -t myapp:latest .
  - script: kubectl set image deployment/myapp myapp=myapp:latest
```

- How would you bind the image to a commit, immutable digest, build metadata, and deployment record?
- How would you ensure later environments promote the same image rather than resolving a changed tag?

### Q23.5 [S] (Code) — Deployment Without Verification

**What does this step prove, and what does it fail to prove about service health?**

```yaml
- script: kubectl apply -f deployment.yaml
```

- How would you wait for the intended rollout and verify readiness and service-level behavior?
- What should happen on timeout, partial rollout, or a failure visible only after traffic increases?

### Q23.6 [S] (Code) — Unguarded Terraform Apply

**What controls might be missing from this infrastructure deployment step, and under what circumstances could automated apply still be reasonable?**

```yaml
- script: terraform apply -auto-approve
```

- Discuss plan review, policy checks, freshness of the plan, execution identity, blast radius, locking, and recovery.
- Why should the answer depend on the environment and preceding controls rather than treating the flag as universally forbidden?

### Q23.7 [S] (Code) — Shared Terraform Local State

**What collaboration, recovery, and confidentiality risks could this backend create for a team-managed production environment?**

```hcl
terraform {
  backend "local" {}
}
```

- Explain when a local backend may be acceptable and what a shared remote backend can add.
- How would you protect state, verify locking support, and plan state recovery?

### Q23.8 [S] (Code) — Non-Idempotent Deployment Step

**Why could this script fail on a retry, and how would you make recovery safe?**

```yaml
- script: |
    kubectl create namespace myapp
    kubectl apply -f deployment.yaml
```

- Discuss declarative reconciliation, handling existing resources, partial completion, and verification after retry.
- Which commands or operations have side effects that cannot be safely repeated without additional checks?

### Q23.9 [S] (Code) — Retry Without Backoff

**What failure pattern can this retry policy create, and how would you design a safer policy?**

```yaml
retryCount: 5
# No backoff or failure classification shown
```

- Consider transient versus permanent errors, exponential backoff, jitter, deadlines, and retry budgets.
- How could retries multiply load on a failing service or repeat an operation that already succeeded?

### Q23.10 [S] (Code) — Shared Test Database

**What isolation problems can arise when parallel tests share a database, and how would you address them?**

```yaml
- script: dotnet test
# Tests use the same mutable database instance
```

- Discuss per-test or per-suite data isolation, cleanup, transaction boundaries, test ordering, and parallel execution.
- How would you distinguish a genuine shared-state test defect from an environment-capacity issue?

### Q23.11 [S] (Code) — Overly Broad Path Filtering

**What could this trigger strategy miss, and how would you validate its dependency assumptions?**

```yaml
on:
  pull_request:
    paths:
      - 'src/service-a/**'
```

- Consider shared libraries, pipeline templates, lock files, code generation, and infrastructure changes.
- How would you test that every relevant change triggers the necessary checks?

### Q23.12 [S] (Code) — Package Restore Reproducibility

**What additional configuration would you inspect before concluding that this build is reproducible?**

```yaml
steps:
  - script: npm install
  - script: npm test
  - script: npm run build
```

- Discuss lock-file usage, package-manager version, configured registries, integrity checks, and pinned toolchains.
- Why is a lock file necessary but not sufficient for a trustworthy build?

### Q23.13 [S] (Code) — Production Permissions

**What security risk should be investigated in this deployment identity, and how would you reduce it without breaking the release?**

```yaml
# Shared service connection can modify all production resources.
```

- How would you discover the exact actions needed and scope permissions to the target resources?
- What audit and emergency-access controls should remain?

### Q23.14 [S] (Code) — Deployment Concurrency

**What race conditions could occur if multiple runs deploy to the same environment at once?**

```yaml
# No concurrency or environment lock configured.
# Two commits may deploy in parallel.
```

- Discuss commit ordering, superseded runs, shared migrations, and environment locks.
- How would you ensure the final running version is the intended one even when an earlier run finishes late?

### Q23.15 [S] (Code) — Resource Exhaustion and Cleanup

**What could cause this pipeline to exhaust runner disk space over time, and what would you measure before changing cleanup behavior?**

```yaml
steps:
  - script: docker build -t myapp:test .
  - script: dotnet test
# Workspace, image, and temporary-output cleanup not shown
```

- Consider Docker layers, workspace reuse, caches, test results, artifacts, and runner lifecycle.
- How would you avoid deleting evidence needed for diagnosis or removing a cache that is safe and valuable?

### Q23.16 [S] (Code) — Release Metadata and Evidence

**What evidence is missing if a pipeline only reports that the deployment stage succeeded?**

```yaml
- stage: DeployProduction
  jobs:
    - deployment: Deploy
      strategy:
        runOnce:
          deploy:
            steps:
              - script: ./deploy.sh
```

- What artifact digest, environment, authorization, deployment result, and health information should be recorded?
- How would you preserve evidence when deployment partially succeeds or the pipeline agent disappears?

---

## 24. Scenario-Based Interviews

These scenarios are intended for a 20–40 minute discussion. They combine multiple areas, but each has a distinct primary assessment goal; use earlier section questions for focused follow-up rather than repeating every subtopic here.

### Q24.1 [S] (Scenario) — Release Regression Under Load

**Scenario:** A new release passes unit tests and smoke tests, but errors and latency climb after traffic increases. One customer segment is affected more than others.

**Question:** Lead the investigation and decide whether to pause, roll back, roll forward, or mitigate with configuration or a feature flag.

- What telemetry and release metadata would you inspect first?
- How would you identify the affected cohort and limit blast radius?
- What prevention and verification changes would follow the incident?

### Q24.2 [S] (Scenario) — Intermittent CI Failure

**Scenario:** A test passes locally but fails intermittently in CI; retries often make the pipeline green, so the team has begun to ignore failures.

**Question:** How would you isolate the cause and decide how the pipeline should behave while the defect is investigated?

- How would you test for shared state, timing, resource pressure, dependency instability, and environment drift?
- What evidence would justify quarantining a test temporarily, and how would you prevent quarantine from becoming permanent?

### Q24.3 [S] (Scenario) — Database Change Blocks Rollback

**Scenario:** A release includes a destructive schema migration. The new application version fails in production, but restoring the old application version does not restore compatibility with the changed database.

**Question:** How would you recover the service and redesign the delivery approach for future schema changes?

- Which data recovery, forward repair, and compatibility options are available?
- How would expand-and-contract, backfills, and mixed-version tests alter the risk?

### Q24.4 [S] (Scenario) — Suspected Supply-Chain Compromise

**Scenario:** A third-party build action is suspected of compromise. It ran in workflows that could access deployment credentials, and some artifacts from that period are already in production.

**Question:** How would you establish scope, contain the threat, assess released artifacts, and restore confidence in the pipeline?

- Which credentials, runner images, caches, artifacts, signatures, attestations, and deployments require investigation?
- What evidence would be required before restoring normal release activity?

### Q24.5 [S] (Scenario) — Wrong Artifact in Production

**Scenario:** A pipeline says release 2.4.7 is deployed, but runtime evidence indicates that some instances are still running a different image or package.

**Question:** Trace the release from commit through build, storage, promotion, deployment, and runtime reconciliation; explain how you would correct the inconsistency.

- How would immutable identifiers and deployment annotations distinguish a stale process from an incorrect pipeline record?
- What concurrency, mutable-tag, caching, or promotion behavior might explain the discrepancy?

### Q24.6 [S/L] (Scenario) — Multi-Region Release

**Scenario:** A service must be released to several regions with separate identities and data-residency requirements. One region becomes unhealthy after the first wave.

**Question:** Design a safe promotion sequence and explain how to handle partial regional success.

- Which health criteria, rollout order, regional isolation, and stop conditions would you use?
- How would you avoid rebuilding different artifacts for different regions while allowing legitimate configuration differences?
- How would you test the recovery and audit the final state?

### Q24.7 [L] (Scenario) — Platform Team Is a Bottleneck

**Scenario:** All application teams need the central DevOps team to modify pipelines, create environments, and approve every production deployment. Delivery lead time has increased as adoption has grown.

**Question:** Redesign ownership and platform self-service while retaining effective security and operational guardrails.

- Which capabilities should become automated services or reusable templates?
- Which production actions require central control, team ownership, or risk-based approval?
- What metrics would demonstrate that the new model improved throughput without degrading reliability?

### Q24.8 [L] (Scenario) — CI/CD Costs and Reliability

**Scenario:** Pipeline execution is increasingly expensive, queues are long, and teams respond by requesting larger runners. Build time varies widely across repositories.

**Question:** Build a diagnosis and investment plan that balances developer feedback, infrastructure capacity, test confidence, and operating cost.

- How would you separate queue time from execution time and identify dominant work?
- Which selective-build, cache, test-design, runner-scaling, and retention changes would you evaluate?
- How would you protect cache integrity and prove the changes preserve correctness?

### Q24.9 [L/A] (Scenario) — Choosing a Deployment Platform

**Scenario:** Leadership proposes Kubernetes as the standard deployment platform, while some workloads run reliably on VMs or managed application services and the operations team is already stretched.

**Question:** Evaluate the proposal against workload needs, operational capability, cost, security, portability, and long-term ownership.

- What evidence would justify adopting Kubernetes, and what evidence would argue against it?
- How would you compare total cost of ownership, not just infrastructure spend?
- How would you pilot and measure the decision before a broad migration?

### Q24.10 [L/A] (Scenario) — Regulated Delivery at High Frequency

**Scenario:** A regulated service must release more frequently, retain evidence of who authorized each change, and support emergency remediation without weakening controls.

**Question:** Design a delivery and evidence model that makes routine release low-friction and makes exceptions explicit and auditable.

- Which checks, identities, approval records, artifact attestations, and release metadata should be captured automatically?
- Which changes need human risk judgment, and which can be authorized through policy?
- How would you test evidence completeness and emergency recovery?

### Q24.11 [L/A] (Scenario) — Modernization Without a Big-Bang Cutover

**Scenario:** A legacy service deploys monthly through manual steps, uses long-lived credentials, has limited tests, and cannot tolerate a prolonged release freeze.

**Question:** Define an incremental modernization plan that improves delivery safety while the existing service remains operational.

- What sequence would you use for source control, automated build, test, artifact traceability, identity, deployment, and observability?
- How would you validate each new capability before relying on it in production?
- What conditions would allow you to retire the legacy path?

### Q24.12 [A] (Scenario) — Enterprise CI/CD Architecture and Governance

**Scenario:** An enterprise has many teams, several technology stacks, different cloud environments, legacy deployment targets, and varying regulatory obligations. Existing standards are either bypassed or slow delivery excessively.

**Question:** Propose a target operating model and reference architecture that balances standardization, team autonomy, supply-chain trust, and operational resilience.

- Which controls should be universal, risk-tiered, or left to product teams?
- How would you support reusable workflows, independent artifact promotion, short-lived deployment identities, policy as code, observability, and emergency recovery?
- What adoption, exception, and outcome measures would tell you whether the model is succeeding?
