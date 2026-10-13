# CI/CD and DevOps — Interview Question Bank

**Purpose:** A curated, interview-ready question bank covering Git workflows, DevOps culture, continuous integration and delivery, pipeline design, artifacts, deployment strategies, infrastructure as code, supply-chain security, and delivery governance for software engineers, senior engineers, technical leads, and software architects. Questions are organized by topic, progress from fundamentals to architect-level reasoning, and include realistic scenario-based questions with structured follow-ups. Main questions are independently understandable; follow-ups explore depth, trade-offs, failure modes, and production implications.

**How to use:** Levels indicate the depth of reasoning expected — [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Questions marked **(Scenario)** describe a realistic engineering situation. Questions marked **(Code)** include a snippet to read and critique. Short alternatives are optional, more conversational ways to open the same topic. This bank focuses on CI/CD and DevOps practices; Docker, Kubernetes, cloud platforms, and .NET runtime topics have separate banks, though cross-references are noted where useful.

---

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

**Q1.1 [J]** What is Git, and what is a commit?

**Q1.2 [J]** What is a branch, and what is a merge?

**Q1.3 [J]** What is a tag, and what is a pull request?

**Q1.4 [M]** What is the difference between merge and rebase, and when would you use each?

**Q1.5 [M]** What is a conflict, and how would you resolve one?

**Q1.6 [S]** What is a commit graph, and how does it affect branching strategy?

**Q1.7 [S]** What is a protected branch, and why does it matter?

**Q1.8 [J]** What is pull-request validation, and why is it important?

**Q1.9 [M]** What is branch protection, and what are required checks?

**Q1.10 [M]** What is trunk-based development, and what are short-lived branches?

**Q1.11 [S]** What is the difference between trunk-based development and GitFlow, and when would you use each?

**Q1.12 [S] (Scenario)** A company uses GitFlow with long-lived branches but needs daily releases.

- **Q1.12.1:** What branching model and migration would you recommend?
- **Q1.12.2:** How would you sequence the migration without blocking delivery?

**Q1.13 [S] (Scenario)** A team has no branch protection on the main branch.

- **Q1.13.1:** What risks exist?
- **Q1.13.2:** What protections would you put in place first?

**Q1.14 [L] (Scenario)** You are designing a Git workflow for a large team.

- **Q1.14.1:** What would you standardize across teams?
- **Q1.14.2:** How would you handle teams with different release cadences?

**Q1.15 [L] (Scenario)** You are designing a source control workflow for a platform.

- **Q1.15.1:** What branching model, protections, and PR requirements would you standardize?
- **Q1.15.2:** How would you handle repositories with unusual workflows?

**Q1.16 [A] (Scenario)** You are governing source control across an enterprise.

- **Q1.16.1:** What governance would you put in place?
- **Q1.16.2:** How would you measure compliance?

---

## 2. Software Development Lifecycle & DevOps Fundamentals

**Q2.1 [J]** What is a software development lifecycle, and what are its phases?

**Q2.2 [M]** What is the difference between waterfall and agile, and how does DevOps relate?

**Q2.3 [M]** What is a build, what is a release, and what is a deployment?

**Q2.4 [S]** What is the difference between continuous integration and continuous delivery?

**Q2.5 [S]** What is continuous deployment, and how does it differ from continuous delivery?

**Q2.6 [S]** What is the relationship between CI/CD and DevOps?

**Q2.7 [J]** What is DevOps, and what problem does it solve?

**Q2.8 [J]** What is shared ownership, and why does it matter?

**Q2.9 [M]** What is automation, and why is it central to DevOps?

**Q2.10 [M]** What is fast feedback, and how would you achieve it?

**Q2.11 [S]** What is continuous improvement, and how would you measure it?

**Q2.12 [S]** What is blameless learning, and why is it important?

**Q2.13 [S]** Is DevOps a tool or a job title, and what is it actually?

**Q2.14 [S] (Scenario)** A company buys a CI/CD tool and calls it a DevOps transformation.

- **Q2.14.1:** How would you evaluate that?
- **Q2.14.2:** What would you add or change?

**Q2.15 [L] (Scenario)** You are introducing DevOps to an organization.

- **Q2.15.1:** What would you do first?
- **Q2.15.2:** How would you sequence the change without stopping delivery?

**Q2.16 [L] (Scenario)** You are mapping a development lifecycle for a new team.

- **Q2.16.1:** What phases, practices, and controls would you design?
- **Q2.16.2:** How would you measure the lifecycle's effectiveness?

**Q2.17 [A] (Scenario)** You are governing DevOps across an enterprise.

- **Q2.17.1:** What governance would you put in place?
- **Q2.17.2:** How would you handle teams that resist?

**Q2.18 [A] (Scenario)** You are governing lifecycle across an enterprise.

- **Q2.18.1:** What would you standardize, and what would you leave to teams?
- **Q2.18.2:** How would you measure success?

---

## 3. Continuous Integration

**Q3.1 [J]** What is Continuous Integration, and why is it important?

**Q3.2 [M]** What is frequent integration, and how often is "frequent"?

**Q3.3 [M]** What is an automated build, and what is an automated test?

**Q3.4 [S]** What is fast failure feedback, and how would you design it?

**Q3.5 [S]** What does "keeping the main branch releasable" mean, and how would you enforce it?

**Q3.6 [S] (Scenario)** A team merges to main once a month.

- **Q3.6.1:** What problems does this cause?
- **Q3.6.2:** What would you change?

**Q3.7 [S] (Scenario)** Developers wait 90 minutes for CI feedback and batch changes.

- **Q3.7.1:** How would you redesign the feedback stages?
- **Q3.7.2:** What would you measure to confirm the improvement?

**Q3.8 [S] (Scenario)** A team edits pipelines only in the UI.

- **Q3.8.1:** What problems does this create?
- **Q3.8.2:** How would you move to pipeline as code?

**Q3.9 [L] (Scenario)** You are implementing CI for a large team.

- **Q3.9.1:** What stages, checks, and feedback loops would you design?
- **Q3.9.2:** How would you handle teams with different technology stacks?

**Q3.10 [A] (Scenario)** You are governing CI across an enterprise.

- **Q3.10.1:** What would you standardize, and what would you leave local?
- **Q3.10.2:** How would you measure effectiveness?

---

## 4. Continuous Delivery vs Continuous Deployment

**Q4.1 [J]** What is Continuous Delivery, and what is Continuous Deployment?

**Q4.2 [M]** What is deployable on demand, and what is manual production approval?

**Q4.3 [M]** What is automatic production release?

**Q4.4 [S]** When would you choose Continuous Delivery over Continuous Deployment, and what factors matter?

**Q4.5 [S] (Scenario)** A team wants automatic production deployment for every commit.

- **Q4.5.1:** Which test quality, observability, rollback, and risk conditions must exist first?
- **Q4.5.2:** What would you recommend?

**Q4.6 [S] (Scenario)** A regulated system requires approvals.

- **Q4.6.1:** How would you automate evidence and use risk-based gates?
- **Q4.6.2:** What would you change?

**Q4.7 [L] (Scenario)** You are choosing between CD and CD for a product.

- **Q4.7.1:** What factors drive the choice?
- **Q4.7.2:** How would you sequence adoption?

**Q4.8 [L] (Scenario)** You are mapping a delivery lifecycle for a new team.

- **Q4.8.1:** What stages and gates would you design?
- **Q4.8.2:** How would you measure the lifecycle's effectiveness?

**Q4.9 [A] (Scenario)** You are governing deployment autonomy across an enterprise.

- **Q4.9.1:** What governance would you put in place?
- **Q4.9.2:** How would you handle teams that want to move faster than the standard permits?

---

## 5. Pipeline Concepts & Pipeline as Code

**Q5.1 [J]** What are the stages of a CI/CD pipeline?

**Q5.2 [J]** What is a workflow, what is a pipeline, what is a stage, what is a job, and what is a step?

**Q5.3 [M]** What is source checkout, and what is dependency restore?

**Q5.4 [M]** What is compile or build, and what are automated tests?

**Q5.5 [M]** What is a task, an agent, a runner, a trigger, and an artifact?

**Q5.6 [S]** What is package, publish artifact, deploy, and verify?

**Q5.7 [S]** What is an environment, and how does it differ from a stage?

**Q5.8 [S]** What is the difference between a stage, job, and step, and why does it matter?

**Q5.9 [S] (Scenario)** A pipeline has no verification stage.

- **Q5.9.1:** What risks exist?
- **Q5.9.2:** What verification would you add?

**Q5.10 [S] (Scenario)** A deployment reports success, but the wrong artifact is running.

- **Q5.10.1:** How would you establish artifact identity and commit-to-deployment traceability?
- **Q5.10.2:** What would you change in the pipeline?

**Q5.11 [S] (Scenario)** A pipeline has no environment separation.

- **Q5.11.1:** What risks exist?
- **Q5.11.2:** What would you change?

**Q5.12 [J]** What is pipeline as code, and why is it important?

**Q5.13 [M]** What is version-controlled YAML, and why review pipeline changes?

**Q5.14 [S]** What is reproducible execution, and how would you achieve it?

**Q5.15 [S] (Scenario)** A central YAML template is copied and modified by every team.

- **Q5.15.1:** How would you provide reusable workflows without blocking local needs?
- **Q5.15.2:** What would you change?

**Q5.16 [S]** What are stage dependencies, job dependencies, conditions, variables, parameters, outputs between jobs, parallel jobs, matrix builds, timeouts, retry policies, concurrency, and cancellation of superseded runs?

**Q5.17 [S] (Scenario)** A pipeline has no stage dependencies.

- **Q5.17.1:** What problems does this cause?
- **Q5.17.2:** What would you change?

**Q5.18 [S]** What is a push trigger, pull-request trigger, path filter, scheduled run, manual run, tag trigger, and release trigger?

**Q5.19 [S] (Scenario)** A pipeline runs on every push but should only run on changed paths.

- **Q5.19.1:** How would you configure it?
- **Q5.19.2:** What risks exist if you over-filter?

**Q5.20 [S] (Scenario)** A pipeline must run nightly.

- **Q5.20.1:** How would you schedule it?
- **Q5.20.2:** What would you run in the nightly job versus the PR pipeline?

**Q5.21 [L] (Scenario)** You are designing a pipeline for a platform.

- **Q5.21.1:** What stages, dependencies, and controls would you standardize?
- **Q5.21.2:** How would you handle teams with unusual pipeline needs?

**Q5.22 [L] (Scenario)** You are designing trigger strategy across a platform.

- **Q5.22.1:** What would you standardize?
- **Q5.22.2:** How would you handle monorepos and multi-repo dependencies?

**Q5.23 [A] (Scenario)** You are governing pipeline design across an enterprise.

- **Q5.23.1:** What would you enforce, and what would you recommend?
- **Q5.23.2:** How would you measure compliance?

**Q5.24 [A] (Scenario)** You are governing pipeline as code across an enterprise.

- **Q5.24.1:** What governance would you put in place?
- **Q5.24.2:** How would you measure effectiveness?

**Q5.25 [A] (Scenario)** You are governing triggers across an enterprise.

- **Q5.25.1:** What standards would you set?
- **Q5.25.2:** How would you handle teams that resist?

---

## 6. Build & Artifact Fundamentals

**Q6.1 [J]** What is a clean build, and what is a repeatable build?

**Q6.2 [M]** What is build versioning, and how would you version a build?

**Q6.3 [S]** What does "build once, promote the same artifact" mean, and why is it important?

**Q6.4 [S]** What is build failure visibility, and how would you improve it?

**Q6.5 [S] (Scenario)** A .NET solution builds locally but fails in CI because a different SDK is selected.

- **Q6.5.1:** How would you make the toolchain deterministic?
- **Q6.5.2:** What would you change?

**Q6.6 [S] (Scenario)** Build time doubles after a repository restructure.

- **Q6.6.1:** How would you inspect dependency restore, cache keys, build context, and changed-file detection?
- **Q6.6.2:** What would you change?

**Q6.7 [J]** What is an artifact, and why is it important?

**Q6.8 [M]** What is an immutable artifact, and why is immutability important?

**Q6.9 [M]** What is an artifact repository, a package registry, and a container registry?

**Q6.10 [S]** What is a versioned release, and how would you version artifacts?

**Q6.11 [S]** Why should the same artifact be promoted across environments?

**Q6.12 [S]** What is semantic versioning, a commit-based version, and a release version?

**Q6.13 [S]** What are release notes, artifact retention, promotion across environments, and traceability from commit to deployment?

**Q6.14 [S] (Scenario)** A release has no traceability from commit to deployment.

- **Q6.14.1:** What risks exist?
- **Q6.14.2:** What would you add?

**Q6.15 [L] (Scenario)** You are designing a build process.

- **Q6.15.1:** What would you standardize for reproducibility, caching, and visibility?
- **Q6.15.2:** How would you handle teams with different languages?

**Q6.16 [L] (Scenario)** You are designing artifact management across a platform.

- **Q6.16.1:** What would you standardize for versioning, retention, and promotion?
- **Q6.16.2:** How would you handle teams with unusual artifact needs?

**Q6.17 [L] (Scenario)** You are designing release management across a platform.

- **Q6.17.1:** What would you standardize?
- **Q6.17.2:** How would you measure effectiveness?

**Q6.18 [A] (Scenario)** You are governing builds across an enterprise.

- **Q6.18.1:** What governance would you put in place?
- **Q6.18.2:** How would you handle teams that resist?

**Q6.19 [A] (Scenario)** You are governing artifacts across an enterprise.

- **Q6.19.1:** What standards would you set?
- **Q6.19.2:** How would you measure compliance?

**Q6.20 [A] (Scenario)** You are governing releases across an enterprise.

- **Q6.20.1:** What governance would you put in place?
- **Q6.20.2:** How would you handle regulated workloads?

---

## 7. Environments & Configuration

**Q7.1 [J]** What is an environment, and what are common environments?

**Q7.2 [M]** What is configuration separated from code, and why does it matter?

**Q7.3 [M]** What are environment-specific values, and how would you manage them?

**Q7.4 [S]** What is a secret, and how does it differ from ordinary configuration?

**Q7.5 [S]** What is Twelve-Factor App, and how does it apply?

**Q7.6 [S] (Scenario)** Production configuration differs from staging even though the same artifact is used.

- **Q7.6.1:** How would you find and prevent environment drift?
- **Q7.6.2:** What would you change?

**Q7.7 [S] (Scenario)** A deployment passes smoke tests but error rate rises gradually as traffic increases.

- **Q7.7.1:** How would progressive delivery and health gates catch this?
- **Q7.7.2:** What would you implement?

**Q7.8 [J]** What is an environment variable?

**Q7.9 [S]** What is a secret manager, a short-lived credential, and secret rotation?

**Q7.10 [S]** How would you avoid secrets in logs and artifacts?

**Q7.11 [S]** What is a deployment annotation?

**Q7.12 [S] (Scenario)** A self-hosted agent becomes unavailable halfway through a deployment.

- **Q7.12.1:** How would pipeline idempotency and resumability affect recovery?
- **Q7.12.2:** What would you change?

**Q7.13 [S]** What is an ephemeral preview environment, a production-like integration environment, and environment drift?

**Q7.14 [S] (Scenario)** Developers wait days for a shared test environment.

- **Q7.14.1:** Would you use ephemeral environments, service virtualization, or both?
- **Q7.14.2:** What would you recommend?

**Q7.15 [L] (Scenario)** You are designing environment strategy for a platform.

- **Q7.15.1:** What environment types would you provide?
- **Q7.15.2:** How would you keep environments usable and affordable?

**Q7.16 [L] (Scenario)** You are designing configuration and secret management across a platform.

- **Q7.16.1:** What would you standardize for configuration, secrets, and rotation?
- **Q7.16.2:** How would you handle teams that need different approaches?

**Q7.17 [L] (Scenario)** You are designing environment strategy across a platform.

- **Q7.17.1:** What would you standardize, and what would you leave local?
- **Q7.17.2:** How would you handle test-data privacy and cleanup?

**Q7.18 [A] (Scenario)** You are governing environments across an enterprise.

- **Q7.18.1:** What governance would you put in place?
- **Q7.18.2:** How would you handle regulated workloads?

**Q7.19 [A] (Scenario)** You are governing secrets across an enterprise.

- **Q7.19.1:** What standards would you set?
- **Q7.19.2:** How would you measure compliance?

**Q7.20 [A] (Scenario)** You are governing environments across an enterprise.

- **Q7.20.1:** What would you standardize, and what would you leave to teams?
- **Q7.20.2:** How would you handle teams with unusual environment needs?

---

## 8. Deployment Strategies & Release Safety

**Q8.1 [J]** What is a recreate deployment, and what is a rolling deployment?

**Q8.2 [M]** What is manual approval, and what is verification?

**Q8.3 [S]** What is rollback, and when would you use it?

**Q8.4 [S] (Scenario)** A rolling deployment fails because the new application expects a schema that old instances cannot use.

- **Q8.4.1:** How would you redesign the migration sequence?
- **Q8.4.2:** What would you change?

**Q8.5 [S] (Scenario)** A rollback restores application code but cannot reverse a destructive database migration.

- **Q8.5.1:** What release strategy should have been used?
- **Q8.5.2:** What would you recommend?

**Q8.6 [S]** What is a rolling deployment, blue-green, and canary?

**Q8.7 [S]** What is a feature flag, and how does it separate deployment from release?

**Q8.8 [S]** What is rollback, and what is roll forward?

**Q8.9 [S]** What are post-deployment smoke tests?

**Q8.10 [S] (Scenario)** A canary looks healthy overall but fails for one customer segment.

- **Q8.10.1:** Which cohort metrics and rollout controls are needed?
- **Q8.10.2:** What would you change?

**Q8.11 [S] (Scenario)** A feature flag disables a release problem but remains permanently in the codebase.

- **Q8.11.1:** How would you govern flag ownership and removal?
- **Q8.11.2:** What would you change?

**Q8.12 [S]** What is a deployment SLO, an error budget, change-failure rate, an automated health gate, failure-domain-aware rollout, and a disaster-recovery deployment test?

**Q8.13 [S] (Scenario)** Deployment frequency improves while incidents also increase.

- **Q8.13.1:** Which DORA, SLO, test, and rollout signals would guide corrective action?
- **Q8.13.2:** What would you do?

**Q8.14 [S] (Scenario)** A release must be stopped worldwide after a critical vulnerability is found.

- **Q8.14.1:** How would you identify every deployed artifact and coordinate remediation?
- **Q8.14.2:** What would you do?

**Q8.15 [L] (Scenario)** You are choosing a deployment strategy.

- **Q8.15.1:** What factors drive the choice?
- **Q8.15.2:** How would you sequence adoption?

**Q8.16 [L] (Scenario)** You are designing release safety for a platform.

- **Q8.16.1:** What checks, gates, and rollback paths would you standardize?
- **Q8.16.2:** How would you handle teams that want to bypass gates?

**Q8.17 [A] (Scenario)** You are governing deployment strategies across an enterprise.

- **Q8.17.1:** What governance would you put in place?
- **Q8.17.2:** How would you handle teams with different risk profiles?

**Q8.18 [A] (Scenario)** You are governing release safety across an enterprise.

- **Q8.18.1:** What standards would you set?
- **Q8.18.2:** How would you handle regulated workloads?

---

## 9. GitHub Actions & Azure Pipelines

**Q9.1 [S]** What is a GitHub Actions workflow, event, job, and step?

**Q9.2 [S]** What is a hosted runner, and what is a self-hosted runner?

**Q9.3 [S]** What is a marketplace action, and why should actions be version-pinned?

**Q9.4 [S]** What are GitHub Actions environments, approvals, variables, and secrets?

**Q9.5 [S]** What are reusable workflows in GitHub Actions?

**Q9.6 [S]** What is OpenID Connect in GitHub Actions, and how does it eliminate static cloud credentials?

**Q9.7 [S] (Scenario)** A popular third-party GitHub Action is compromised.

- **Q9.7.1:** How would version pinning, provenance, and runner isolation reduce exposure?
- **Q9.7.2:** What would you change?

**Q9.8 [S]** What is an Azure Pipelines stage, job, step, and task?

**Q9.9 [S]** What is a Microsoft-hosted agent, and what is a self-hosted agent?

**Q9.10 [S]** What is a service connection, and how would you secure it?

**Q9.11 [S]** What are variable groups and secure files?

**Q9.12 [S]** What are Azure Pipelines environments, approvals, and checks?

**Q9.13 [S]** What are YAML templates in Azure Pipelines?

**Q9.14 [S] (Scenario)** A service connection has contributor access to production.

- **Q9.13.1:** What risks exist?
- **Q9.13.2:** What would you change?

**Q9.15 [L] (Scenario)** You are designing GitHub Actions for a platform.

- **Q9.15.1:** What would you standardize across workflows?
- **Q9.15.2:** How would you handle teams with unusual workflow needs?

**Q9.16 [L] (Scenario)** You are designing Azure Pipelines for a platform.

- **Q9.16.1:** What would you standardize across pipelines?
- **Q9.16.2:** How would you handle teams with unusual pipeline needs?

**Q9.17 [A] (Scenario)** You are governing GitHub Actions across an enterprise.

- **Q9.17.1:** What would you enforce, and what would you recommend?
- **Q9.17.2:** How would you measure compliance?

**Q9.18 [A] (Scenario)** You are governing Azure Pipelines across an enterprise.

- **Q9.18.1:** What governance would you put in place?
- **Q9.18.2:** How would you handle teams that resist?

---

## 10. Build Efficiency, Quality & Test Strategy

**Q10.1 [S]** What is dependency caching, and how does it work?

**Q10.2 [S]** What is artifact reuse?

**Q10.3 [S]** What is an incremental build?

**Q10.4 [S]** What is parallel test execution?

**Q10.5 [S]** What is a cache key, and how would you design one?

**Q10.6 [S]** What is cache invalidation?

**Q10.7 [S]** What is the difference between a cache and an artifact?

**Q10.8 [S] (Scenario)** Build time doubles after a repository restructure.

- **Q10.8.1:** How would you inspect dependency restore, cache keys, build context, and changed-file detection?
- **Q10.8.2:** What would you change?

**Q10.9 [S] (Scenario)** A stale cache causes an old dependency to appear in a release.

- **Q10.9.1:** How would you correct cache invalidation without disabling useful caching?
- **Q10.9.2:** What would you change?

**Q10.10 [S]** What is a locked dependency, and what is centrally managed NuGet?

**Q10.11 [S]** What is a deterministic build?

**Q10.12 [S]** What are compiler warnings as quality gates?

**Q10.13 [S]** What are unit tests and integration tests?

**Q10.14 [S]** What is code coverage, and how would you use it?

**Q10.15 [S]** What is test-result publishing?

**Q10.16 [S]** What is static analysis, and what is formatting check?

**Q10.17 [S] (Scenario)** A team disables warnings to make CI pass.

- **Q10.17.1:** What risks exist?
- **Q10.17.2:** What would you change?

**Q10.18 [S]** Which tests should run on pull requests, and which should run later?

**Q10.19 [S]** What are integration tests, component tests, and end-to-end tests?

**Q10.20 [S]** What is test isolation?

**Q10.21 [S]** What is a flaky test, and how would you handle one?

**Q10.22 [S]** What is test data ownership, and what is environment ownership?

**Q10.23 [S] (Scenario)** End-to-end tests take three hours and frequently fail.

- **Q10.23.1:** How would you rebalance the test strategy and quality gates?
- **Q10.23.2:** What would you change?

**Q10.24 [S] (Scenario)** A pipeline intermittently fails tests that always pass locally.

- **Q10.24.1:** How would you distinguish test pollution, timing, resource limits, and environment differences?
- **Q10.24.2:** What would you fix?

**Q10.25 [L] (Scenario)** You are optimizing build efficiency for a platform.

- **Q10.25.1:** What would you measure first?
- **Q10.25.2:** What would you change?

**Q10.26 [L] (Scenario)** You are improving .NET build quality across a platform.

- **Q10.26.1:** What would you standardize across quality gates?
- **Q10.26.2:** How would you handle teams that resist?

**Q10.27 [L] (Scenario)** You are designing a test strategy for a platform.

- **Q10.27.1:** How would you balance speed, coverage, and stability?
- **Q10.27.2:** How would you handle flaky tests?

**Q10.28 [A] (Scenario)** You are governing build efficiency across an enterprise.

- **Q10.28.1:** What standards would you set?
- **Q10.28.2:** How would you measure effectiveness?

**Q10.29 [A] (Scenario)** You are governing .NET build quality across an enterprise.

- **Q10.29.1:** What would you enforce, and what would you recommend?
- **Q10.29.2:** How would you handle teams that resist?

**Q10.30 [A] (Scenario)** You are governing testing across an enterprise.

- **Q10.30.1:** What governance would you put in place?
- **Q10.30.2:** How would you measure effectiveness?

---

## 11. Database Delivery & Zero-Downtime Migrations

**Q11.1 [S]** What is a version-controlled migration?

**Q11.2 [S]** What is a backward-compatible schema change?

**Q11.3 [S]** What is application and migration sequencing?

**Q11.4 [S]** Who owns migrations?

**Q11.5 [S]** What are backup and recovery considerations?

**Q11.6 [S] (Scenario)** A deployment passes smoke tests but error rate rises gradually as traffic increases.

- **Q11.6.1:** How would progressive delivery and health gates catch this?
- **Q11.6.2:** What would you implement?

**Q11.7 [S] (Scenario)** A rolling deployment fails because the new application expects a schema that old instances cannot use.

- **Q11.7.1:** How would you redesign the migration sequence?
- **Q11.7.2:** What would you change?

**Q11.8 [S] (Scenario)** A database migration takes hours.

- **Q11.8.1:** How would you separate online schema changes, backfill, verification, and cleanup?
- **Q11.8.2:** What would you change?

**Q11.9 [S]** How do you perform a zero-downtime database migration?

**Q11.10 [S]** What is a schema compatibility policy, migration execution, and who owns migrations?

**Q11.11 [S]** What is backup and recovery validation?

**Q11.12 [S]** What are stateful rollback limitations?

**Q11.13 [S] (Scenario)** A rollback restores application code but cannot reverse a destructive database migration.

- **Q11.13.1:** What release strategy should have been used?
- **Q11.13.2:** What would you recommend?

**Q11.14 [L] (Scenario)** You are designing database delivery for a platform.

- **Q11.14.1:** What standards and sequencing would you require?
- **Q11.14.2:** How would you handle legacy schemas?

**Q11.15 [L] (Scenario)** You are designing data and state change architecture across a platform.

- **Q11.15.1:** How would you handle schema compatibility, migrations, and backups?
- **Q11.15.2:** How would you test the design?

**Q11.16 [L] (Scenario)** You are designing zero-downtime delivery for a platform.

- **Q11.16.1:** How would you handle backward-compatible application changes, expand-and-contract, mixed-version compatibility, and graceful shutdown?
- **Q11.16.2:** What would you change?

**Q11.17 [A] (Scenario)** You are governing database delivery across an enterprise.

- **Q11.17.1:** What governance would you put in place?
- **Q11.17.2:** How would you handle regulated workloads?

**Q11.18 [A] (Scenario)** You are governing data changes across an enterprise.

- **Q11.18.1:** What standards would you set?
- **Q11.18.2:** How would you measure compliance?

**Q11.19 [A] (Scenario)** You are governing zero-downtime delivery across an enterprise.

- **Q11.19.1:** What would you enforce, and what would you recommend?
- **Q11.19.2:** How would you handle teams that resist?

---

## 12. Container Delivery & Infrastructure as Code

**Q12.1 [S]** What is a multi-stage Docker build, and why is it useful?

**Q12.2 [S]** What is image tagging, and what is an image digest?

**Q12.3 [S]** What is a container registry?

**Q12.4 [S]** What is vulnerability scanning?

**Q12.5 [S]** What is promoting the same image across environments?

**Q12.6 [S]** What are health and readiness checks?

**Q12.7 [S]** Why are image digests safer than mutable tags?

**Q12.8 [S] (Scenario)** An image scan finds a critical vulnerability after the image reaches production.

- **Q12.8.1:** How would you rebuild, verify, deploy, and prove remediation?
- **Q12.8.2:** What would you do?

**Q12.9 [S]** What is declarative infrastructure?

**Q12.10 [S]** What is Terraform, what is Bicep, and what is a cloud-native template?

**Q12.11 [S]** What is plan, and what is apply?

**Q12.12 [S]** What is state management, and why does Terraform require state locking?

**Q12.13 [S]** What is a module?

**Q12.14 [S]** What is drift detection?

**Q12.15 [S]** How should destructive infrastructure changes be controlled?

**Q12.16 [S] (Scenario)** Infrastructure changes and application changes require coordinated deployment.

- **Q12.16.1:** How would you structure pipeline dependencies and compatibility?
- **Q12.16.2:** What would you change?

**Q12.17 [S]** What is remote state, state locking, state recovery, module versioning, policy as code, plan review, drift remediation, and destructive-change protection?

**Q12.18 [L] (Scenario)** You are designing container delivery for a platform.

- **Q12.18.1:** What would you standardize for builds, tags, scanning, and promotion?
- **Q12.18.2:** How would you handle teams with unusual container needs?

**Q12.19 [L] (Scenario)** You are designing Infrastructure as Code across a platform.

- **Q12.19.1:** What would you standardize for modules, state, and policy?
- **Q12.19.2:** How would you handle teams with different cloud providers?

**Q12.20 [L] (Scenario)** You are designing advanced Infrastructure as Code across a platform.

- **Q12.20.1:** How would you handle remote state, policy as code, and plan review?
- **Q12.20.2:** What would you change?

**Q12.21 [A] (Scenario)** You are governing container delivery across an enterprise.

- **Q12.21.1:** What governance would you put in place?
- **Q12.21.2:** How would you handle regulated workloads?

**Q12.22 [A] (Scenario)** You are governing Infrastructure as Code across an enterprise.

- **Q12.22.1:** What standards would you set?
- **Q12.22.2:** How would you measure compliance?

---

## 13. Configuration, Secrets & CI/CD Security

**Q13.1 [S]** What is an environment variable, a secret manager, a short-lived credential, and secret rotation?

**Q13.2 [S]** How would you avoid secrets in logs and artifacts?

**Q13.3 [S] (Scenario)** A cloud credential is committed to the repository and used by CI.

- **Q13.3.1:** What containment, rotation, history, and identity changes are required?
- **Q13.3.2:** What would you do?

**Q13.4 [S] (Scenario)** A team requests permanent production administrator credentials for deployment.

- **Q13.4.1:** How would you replace them with least-privilege short-lived identity?
- **Q13.4.2:** What would you change?

**Q13.5 [S]** Why are short-lived workload identities preferable to static credentials?

**Q13.6 [S]** What is least-privilege runner identity, a protected environment, dependency scanning, static application security testing, container scanning, secret scanning, and approval for sensitive changes?

**Q13.7 [S] (Scenario)** A pull request from an external contributor can access repository secrets.

- **Q13.7.1:** How would you isolate untrusted workflow execution?
- **Q13.7.2:** What would you change?

**Q13.8 [S]** What is DevSecOps, and how does it apply?

**Q13.9 [S]** What is CI/CD threat modeling, untrusted pull-request isolation, runner compromise response, credential compromise response, artifact integrity from source to production, dependency patch strategy, and base-image patch strategy?

**Q13.10 [S] (Scenario)** A popular third-party pipeline action is compromised.

- **Q13.10.1:** How would version pinning, provenance, and runner isolation reduce exposure?
- **Q13.10.2:** What would you change?

**Q13.11 [S]** What is workload identity federation, OpenID Connect from CI, a short-lived token, separation of build and deployment identities, and elimination of static cloud credentials?

**Q13.12 [L] (Scenario)** You are designing CI/CD security for a platform.

- **Q13.12.1:** What standards and controls would you require?
- **Q13.12.2:** How would you sequence adoption?

**Q13.13 [L] (Scenario)** You are designing secretless delivery for a platform.

- **Q13.13.1:** How would you eliminate static credentials?
- **Q13.13.2:** How would you handle legacy systems that cannot use workload identity?

**Q13.14 [L] (Scenario)** You are engineering CI/CD security for a platform.

- **Q13.14.1:** How would you handle threat modeling, runner compromise, and supply chain?
- **Q13.14.2:** What would you standardize?

**Q13.15 [A] (Scenario)** You are governing CI/CD security across an enterprise.

- **Q13.15.1:** What governance would you put in place?
- **Q13.15.2:** How would you handle regulated workloads?

**Q13.16 [A] (Scenario)** You are governing identity across an enterprise.

- **Q13.16.1:** What standards would you set?
- **Q13.16.2:** How would you measure compliance?

**Q13.17 [A] (Scenario)** You are governing security across an enterprise.

- **Q13.17.1:** What would you enforce, and what would you recommend?
- **Q13.17.2:** How would you handle teams that resist?

---

## 14. Observability, Operational Practices & Reliability

**Q14.1 [S]** What are deployment annotations?

**Q14.2 [S]** What are logs, metrics, and traces?

**Q14.3 [S]** What is release health?

**Q14.4 [S]** What are alerts tied to user impact?

**Q14.5 [S]** How would you link incidents to deployments?

**Q14.6 [S] (Scenario)** A deployment reports success, but user-facing errors increase.

- **Q14.6.1:** What feedback would you add?
- **Q14.6.2:** What would you change?

**Q14.7 [S]** What is a runbook, incident response, a post-incident review, a change record, and a blameless post-incident review?

**Q14.8 [S] (Scenario)** CI/CD is unavailable during a production incident.

- **Q14.8.1:** Which artifacts, access paths, and break-glass procedures should remain available?
- **Q14.8.2:** What would you design?

**Q14.9 [S]** What are common telemetry standards?

**Q14.10 [S]** Who owns SLIs, and who owns SLOs?

**Q14.11 [S]** What are deployment health gates, incident command, escalation, and release and incident correlation?

**Q14.12 [S] (Scenario)** A deployment reports success, but user-facing errors increase.

- **Q14.12.1:** What feedback would you add?
- **Q14.12.2:** What would you change?

**Q14.13 [S]** What is a CI/CD SLO, runner capacity, runner availability, registry resilience, artifact-store resilience, safe retries, idempotent pipeline steps, and partial deployment failure recovery?

**Q14.14 [S] (Scenario)** A self-hosted agent becomes unavailable halfway through a deployment.

- **Q14.14.1:** How would pipeline idempotency and resumability affect recovery?
- **Q14.14.2:** What would you change?

**Q14.15 [L] (Scenario)** You are designing observability for delivery.

- **Q14.15.1:** What would you standardize across logs, metrics, and traces?
- **Q14.15.2:** How would you link incidents to deployments?

**Q14.16 [L] (Scenario)** You are designing operational practices across a platform.

- **Q14.16.1:** What would you standardize for runbooks, incident response, and change records?
- **Q14.16.2:** How would you handle regulated workloads?

**Q14.17 [L] (Scenario)** You are designing reliability in delivery across a platform.

- **Q14.17.1:** What SLOs, error budgets, and health gates would you standardize?
- **Q14.17.2:** How would you measure effectiveness?

**Q14.18 [L] (Scenario)** You are designing pipeline reliability across a platform.

- **Q14.18.1:** What SLOs, retries, and idempotency would you standardize?
- **Q14.18.2:** How would you handle partial failures?

**Q14.19 [A] (Scenario)** You are governing observability across an enterprise.

- **Q14.19.1:** What would you enforce, and what would you recommend?
- **Q14.19.2:** How would you handle teams that resist?

**Q14.20 [A] (Scenario)** You are governing operations across an enterprise.

- **Q14.20.1:** What governance would you put in place?
- **Q14.20.2:** How would you measure effectiveness?

**Q14.21 [A] (Scenario)** You are governing reliability across an enterprise.

- **Q14.21.1:** What standards would you set?
- **Q14.21.2:** How would you handle teams with different risk profiles?

**Q14.22 [A] (Scenario)** You are governing pipeline reliability across an enterprise.

- **Q14.22.1:** What would you standardize?
- **Q14.22.2:** How would you handle teams that resist?

---

## 15. Scalable Pipeline Architecture & Reproducible Builds

**Q15.1 [S]** What are reusable templates and reusable workflows?

**Q15.2 [S]** What are organization-wide pipeline libraries?

**Q15.3 [S]** What are repository-specific extension points?

**Q15.4 [S]** What is monorepo selective build?

**Q15.5 [S]** What is multi-repository dependency coordination?

**Q15.6 [S]** What are fan-out and fan-in stages?

**Q15.7 [S]** What are dynamic environments?

**Q15.8 [S] (Scenario)** A monorepo contains hundreds of projects.

- **Q15.8.1:** How would you avoid rebuilding and testing everything for every change?
- **Q15.8.2:** What would you change?

**Q15.9 [S]** What is a pinned toolchain, a pinned dependency, an isolated build environment, a deterministic output, network access controls during builds, and provenance metadata?

**Q15.10 [S] (Scenario)** A pipeline downloads tools from the internet during every build.

- **Q15.10.1:** How would you improve integrity and reproducibility?
- **Q15.10.2:** What would you change?

**Q15.11 [S]** What is a remote build cache, a layer cache, a package cache, cache poisoning, cache isolation, and cache effectiveness measurement?

**Q15.12 [S] (Scenario)** A stale cache causes an old dependency to appear in a release.

- **Q15.12.1:** How would you correct cache invalidation without disabling useful caching?
- **Q15.12.2:** What would you change?

**Q15.13 [L] (Scenario)** You are designing scalable pipeline architecture for a platform.

- **Q15.13.1:** What would you standardize for reuse, extension, and selective builds?
- **Q15.13.2:** How would you handle monorepos and multi-repo dependencies?

**Q15.14 [L] (Scenario)** You are designing for reproducible builds across a platform.

- **Q15.14.1:** How would you pin toolchains, isolate environments, and control network access?
- **Q15.14.2:** How would you measure reproducibility?

**Q15.15 [L] (Scenario)** You are designing advanced caching across a platform.

- **Q15.15.1:** How would you handle remote cache, cache poisoning, and cache isolation?
- **Q15.15.2:** How would you measure cache effectiveness?

**Q15.16 [A] (Scenario)** You are governing pipeline architecture across an enterprise.

- **Q15.16.1:** What governance would you put in place?
- **Q15.16.2:** How would you handle teams that resist?

**Q15.17 [A] (Scenario)** You are governing build reproducibility across an enterprise.

- **Q15.17.1:** What standards would you set?
- **Q15.17.2:** How would you measure compliance?

**Q15.18 [A] (Scenario)** You are governing caching across an enterprise.

- **Q15.18.1:** What would you standardize?
- **Q15.18.2:** How would you handle teams that need different caching strategies?

---

## 16. Progressive Delivery & Zero-Downtime Delivery

**Q16.1 [S]** What is a traffic-based canary?

**Q16.2 [S]** What is metric-based promotion?

**Q16.3 [S]** What is automated rollback?

**Q16.4 [S]** What is a feature flag, and what is a kill switch?

**Q16.5 [S]** What is an experiment, and what is a cohort?

**Q16.6 [S]** What is the difference between deployment and release?

**Q16.7 [S] (Scenario)** A canary looks healthy overall but fails for one customer segment.

- **Q16.7.1:** Which cohort metrics and rollout controls are needed?
- **Q16.7.2:** What would you change?

**Q16.8 [S]** What is a backward-compatible application change, expand-and-contract, mixed-version compatibility, connection draining, graceful shutdown, and stateful workload constraints?

**Q16.9 [S] (Scenario)** An application ignores `SIGTERM`, causing dropped requests during rolling deployments.

- **Q16.9.1:** How would you coordinate readiness, draining, and shutdown?
- **Q16.9.2:** What would you fix?

**Q16.10 [S] (Scenario)** A rolling deployment fails because the new application expects a schema that old instances cannot use.

- **Q16.10.1:** How would you redesign the migration sequence?
- **Q16.10.2:** What would you change?

**Q16.11 [L] (Scenario)** You are designing progressive delivery for a platform.

- **Q16.11.1:** What rollout controls, metrics, and rollback paths would you standardize?
- **Q16.11.2:** How would you handle teams with different risk profiles?

**Q16.12 [L] (Scenario)** You are designing zero-downtime delivery for a platform.

- **Q16.12.1:** How would you handle backward-compatible changes, expand-and-contract, and mixed-version compatibility?
- **Q16.12.2:** What would you change?

**Q16.13 [A] (Scenario)** You are governing progressive delivery across an enterprise.

- **Q16.13.1:** What governance would you put in place?
- **Q16.13.2:** How would you handle regulated workloads?

**Q16.14 [A] (Scenario)** You are governing zero-downtime delivery across an enterprise.

- **Q16.14.1:** What would you enforce, and what would you recommend?
- **Q16.14.2:** How would you handle teams that resist?

---

## 17. GitOps & Container Orchestrator Delivery

**Q17.1 [S]** What is GitOps?

**Q17.2 [S]** What is desired state in Git?

**Q17.3 [S]** What is reconciliation?

**Q17.4 [S]** What is pull-based deployment?

**Q17.5 [S]** What is drift detection, and what is drift correction?

**Q17.6 [S]** What is Git history as deployment audit?

**Q17.7 [S]** What are secret-handling challenges in GitOps?

**Q17.8 [S]** When is GitOps preferable to push-based deployment?

**Q17.9 [S]** What is a declarative workload definition?

**Q17.10 [S]** What is a readiness probe, a liveness probe, and a startup probe?

**Q17.11 [S]** What are resource requests and resource limits?

**Q17.12 [S]** What are rolling-update controls?

**Q17.13 [S]** What is Helm?

**Q17.14 [S]** How would you diagnose a failed rollout?

**Q17.15 [S] (Scenario)** A deployment enters a restart loop after a health check is added.

- **Q17.15.1:** How would you distinguish an incorrect check from an unhealthy application?
- **Q17.15.2:** What would you fix?

**Q17.16 [L] (Scenario)** You are designing GitOps for a platform.

- **Q17.16.1:** What would you standardize?
- **Q17.16.2:** How would you handle secret handling?

**Q17.17 [L] (Scenario)** You are designing container orchestrator delivery across a platform.

- **Q17.17.1:** What would you standardize for probes, resources, rolling updates, and Helm?
- **Q17.17.2:** How would you handle teams with unusual workloads?

**Q17.18 [A] (Scenario)** You are governing GitOps across an enterprise.

- **Q17.18.1:** What governance would you put in place?
- **Q17.18.2:** How would you handle teams that resist?

**Q17.19 [A] (Scenario)** You are governing orchestrator delivery across an enterprise.

- **Q17.19.1:** What standards would you set?
- **Q17.19.2:** How would you measure compliance?

---

## 18. Supply-Chain Security & Secretless Delivery

**Q18.1 [S]** What is a Software Bill of Materials?

**Q18.2 [S]** What is artifact signing?

**Q18.3 [S]** What is build provenance, and what is an attestation?

**Q18.4 [S]** What is dependency pinning, and what is action pinning?

**Q18.5 [S]** What is a trusted builder?

**Q18.6 [S]** What is admission verification?

**Q18.7 [S]** What is SLSA?

**Q18.8 [S] (Scenario)** A popular third-party pipeline action is compromised.

- **Q18.8.1:** How would version pinning, provenance, and runner isolation reduce exposure?
- **Q18.8.2:** What would you change?

**Q18.9 [S] (Scenario)** Build artifacts can be modified after publication.

- **Q18.9.1:** Which immutability, signing, and verification controls are missing?
- **Q18.9.2:** What would you implement?

**Q18.10 [S]** What is workload identity federation, OpenID Connect from CI, a short-lived token, separation of build and deployment identities, and elimination of static cloud credentials?

**Q18.11 [S] (Scenario)** A team requests permanent production administrator credentials for deployment.

- **Q18.11.1:** How would you replace them with least-privilege short-lived identity?
- **Q18.11.2:** What would you change?

**Q18.12 [L] (Scenario)** You are designing supply-chain security for a platform.

- **Q18.12.1:** What standards and tooling would you require?
- **Q18.12.2:** How would you sequence adoption?

**Q18.13 [L] (Scenario)** You are designing secretless delivery for a platform.

- **Q18.13.1:** How would you eliminate static credentials across the platform?
- **Q18.13.2:** How would you handle legacy systems?

**Q18.14 [A] (Scenario)** You are governing supply-chain security across an enterprise.

- **Q18.14.1:** What governance would you put in place?
- **Q18.14.2:** How would you handle teams that resist?

**Q18.15 [A] (Scenario)** You are governing identity across an enterprise.

- **Q18.15.1:** What standards would you set?
- **Q18.15.2:** How would you measure compliance?

---

## 19. Environment Strategy, .NET Delivery & Pipeline Troubleshooting

**Q19.1 [S]** What is an ephemeral preview environment?

**Q19.2 [S]** What is a production-like integration environment?

**Q19.3 [S]** What is environment drift?

**Q19.4 [S]** What is test-data privacy?

**Q19.5 [S]** What is cost and cleanup automation?

**Q19.6 [S] (Scenario)** Developers wait days for a shared test environment.

- **Q19.6.1:** Would you use ephemeral environments, service virtualization, or both?
- **Q19.6.2:** What would you recommend?

**Q19.7 [S]** What is SDK pinning, and how does `global.json` help?

**Q19.8 [S]** What is framework-dependent publishing, and what is self-contained publishing?

**Q19.9 [S]** What is trimming, and what is Native AOT?

**Q19.10 [S]** What is NuGet package signing?

**Q19.11 [S]** What is an EF Core migration bundle?

**Q19.12 [S]** What is runtime and OS compatibility testing?

**Q19.13 [S]** What extra checks are needed for trimmed or Native AOT applications?

**Q19.14 [S] (Scenario)** A .NET solution builds locally but fails in CI because a different SDK is selected.

- **Q19.14.1:** How would you make the toolchain deterministic?
- **Q19.14.2:** What would you change?

**Q19.15 [S]** What does "works locally but fails in CI" mean, and how would you diagnose it?

**Q19.16 [S]** What is runner image drift, and what is toolchain drift?

**Q19.17 [S]** What is a flaky test, and how would you handle it?

**Q19.18 [S]** What is a stale cache, and what is an incorrect cache?

**Q19.19 [S]** What is an artifact mismatch?

**Q19.20 [S]** What is runner disk exhaustion, and what is runner memory exhaustion?

**Q19.21 [S]** What are network, DNS, proxy, and certificate failures?

**Q19.22 [S]** What are hung jobs, and what are orphaned processes?

**Q19.23 [S] (Scenario)** A pipeline intermittently fails tests that always pass locally.

- **Q19.23.1:** How would you distinguish test pollution, timing, resource limits, and environment differences?
- **Q19.23.2:** What would you fix?

**Q19.24 [L] (Scenario)** You are designing environment strategy for a platform.

- **Q19.24.1:** What environment types and cleanup policies would you standardize?
- **Q19.24.2:** How would you handle test-data privacy?

**Q19.25 [L] (Scenario)** You are designing advanced .NET delivery across a platform.

- **Q19.25.1:** What would you standardize for SDK pinning, publishing, and compatibility testing?
- **Q19.25.2:** How would you handle trimming and AOT?

**Q19.26 [L] (Scenario)** You are troubleshooting a pipeline across a platform.

- **Q19.26.1:** How would you organize the investigation?
- **Q19.26.2:** What would you standardize for future troubleshooting?

**Q19.27 [A] (Scenario)** You are governing environments across an enterprise.

- **Q19.27.1:** What governance would you put in place?
- **Q19.27.2:** How would you handle teams with unusual environment needs?

**Q19.28 [A] (Scenario)** You are governing .NET delivery across an enterprise.

- **Q19.28.1:** What standards would you set?
- **Q19.28.2:** How would you handle teams that resist?

**Q19.29 [A] (Scenario)** You are governing pipeline troubleshooting across an enterprise.

- **Q19.29.1:** What would you standardize?
- **Q19.29.2:** How would you measure effectiveness?

---

## 20. Platform Engineering, Value Stream & Governance

**Q20.1 [S]** What is an internal developer platform?

**Q20.2 [S]** What is a paved road, and what are escape hatches?

**Q20.3 [S]** What is self-service project creation, and what is self-service environment creation?

**Q20.4 [S]** What are standard delivery capabilities?

**Q20.5 [S]** What is product thinking for developer experience?

**Q20.6 [S] (Scenario)** A central DevOps team is a bottleneck for all production releases.

- **Q20.6.1:** How would you redesign ownership and platform self-service?
- **Q20.6.2:** What would you change?

**Q20.7 [S]** What is central standards, and what is team autonomy?

**Q20.8 [S]** What are reusable capabilities, and how would you avoid pipeline lock-in?

**Q20.9 [S]** What is multi-account deployment, multi-subscription deployment, regional release strategies, and tenant-aware release strategies?

**Q20.10 [S] (Scenario)** A company must deploy to several cloud accounts and regions with strong isolation.

- **Q20.10.1:** How would you design identities, promotion, and controls?
- **Q20.10.2:** What would you do?

**Q20.11 [S]** What is lead time for changes, deployment frequency, change-failure rate, failed-deployment recovery time, queue time, handoff analysis, and the DORA metrics?

**Q20.12 [S] (Scenario)** A team has high deployment frequency but also high incident rate.

- **Q20.12.1:** How would you diagnose?
- **Q20.12.2:** What would you change?

**Q20.13 [S]** What is policy as code, separation of duties, evidence collection, a tamper-resistant audit trail, risk-based approvals, and an emergency-change process?

**Q20.14 [S] (Scenario)** Compliance requires proof of who approved and deployed each release.

- **Q20.14.1:** How would you collect evidence without making delivery entirely manual?
- **Q20.14.2:** What would you do?

**Q20.15 [S]** What are guardrails, manual gates, and how do they differ?

**Q20.16 [S]** What is an architecture decision record, technology lifecycle management, exception ownership, and risk ownership?

**Q20.17 [S]** How would you measure delivery outcomes?

**Q20.18 [S] (Scenario)** A central team approves every pipeline change.

- **Q20.18.1:** How would you move to guardrails?
- **Q20.18.2:** What would you change?

**Q20.19 [L] (Scenario)** You are building an internal developer platform.

- **Q20.19.1:** What would the platform provide, and what would it require?
- **Q20.19.2:** How would you balance standardization against team autonomy?

**Q20.20 [L] (Scenario)** You are designing delivery architecture across a platform.

- **Q20.20.1:** How would you handle multi-account, multi-region, and tenant-aware releases?
- **Q20.20.2:** What would you change?

**Q20.21 [L] (Scenario)** You are optimizing the value stream across a platform.

- **Q20.21.1:** How would you use DORA metrics and queue-time analysis?
- **Q20.21.2:** What would you change?

**Q20.22 [L] (Scenario)** You are designing governance across a platform.

- **Q20.22.1:** What guardrails, evidence collection, and approval processes would you standardize?
- **Q20.22.2:** How would you handle regulated workloads?

**Q20.23 [L] (Scenario)** You are designing architecture governance across a platform.

- **Q20.23.1:** What guardrails, ADRs, and lifecycle management would you standardize?
- **Q20.23.2:** How would you move from manual gates to guardrails?

**Q20.24 [A] (Scenario)** You are governing platform engineering across an enterprise.

- **Q20.24.1:** What governance would you put in place?
- **Q20.24.2:** How would you handle teams that resist?

**Q20.25 [A] (Scenario)** You are governing delivery architecture across an enterprise.

- **Q20.25.1:** What standards would you set?
- **Q20.25.2:** How would you measure effectiveness?

**Q20.26 [A] (Scenario)** You are governing value-stream optimization across an enterprise.

- **Q20.26.1:** What would you standardize?
- **Q20.26.2:** How would you handle teams with different value streams?

**Q20.27 [A] (Scenario)** You are governing compliance across an enterprise.

- **Q20.27.1:** What governance would you put in place?
- **Q20.27.2:** How would you handle regulated workloads?

**Q20.28 [A] (Scenario)** You are governing architecture across an enterprise.

- **Q20.28.1:** What would you enforce, and what would you recommend?
- **Q20.28.2:** How would you handle teams that resist?

---

## 21. Cost Engineering & Operational Excellence

**Q21.1 [S]** What is runner utilization?

**Q21.2 [S]** What is cache cost, and what is artifact storage cost?

**Q21.3 [S]** What is preview-environment cost?

**Q21.4 [S]** What is observability cost?

**Q21.5 [S]** What is build-versus-buy?

**Q21.6 [S] (Scenario)** CI runner costs are increasing faster than traffic.

- **Q21.6.1:** How would you diagnose and optimize?
- **Q21.6.2:** What would you change?

**Q21.7 [S]** How would you analyze a deployment-related incident?

**Q21.8 [S]** What is a game day?

**Q21.9 [S]** What is a recovery exercise?

**Q21.10 [S]** How would you reduce manual and undocumented work?

**Q21.11 [S]** How would you remove recurring pipeline toil?

**Q21.12 [S] (Scenario)** Production incidents repeatedly require manual steps.

- **Q21.12.1:** How would you automate safely?
- **Q21.12.2:** What would you change?

**Q21.13 [L] (Scenario)** You are engineering cost across a platform.

- **Q21.13.1:** What would you standardize for runner, cache, artifact, and observability cost?
- **Q21.13.2:** How would you measure effectiveness?

**Q21.14 [L] (Scenario)** You are driving operational excellence across a platform.

- **Q21.14.1:** How would you reduce manual work and pipeline toil?
- **Q21.14.2:** What would you change?

**Q21.15 [A] (Scenario)** You are governing cost across an enterprise.

- **Q21.15.1:** What governance would you put in place?
- **Q21.15.2:** How would you handle teams that resist?

**Q21.16 [A] (Scenario)** You are governing operational excellence across an enterprise.

- **Q21.16.1:** What standards would you set?
- **Q21.16.2:** How would you measure effectiveness?

---

## 22. Modernization, Operating Model & Enterprise Architecture

**Q22.1 [S]** How would you migrate classic pipelines to pipeline as code?

**Q22.2 [S]** How would you migrate manual deployment to automated delivery?

**Q22.3 [S]** How would you migrate long-lived branches to trunk-based development?

**Q22.4 [S]** How would you migrate static credentials to workload identity?

**Q22.5 [S]** How would you adopt incrementally without stopping releases?

**Q22.6 [S] (Scenario)** A legacy team deploys manually once a month.

- **Q22.6.1:** How would you sequence modernization?
- **Q22.6.2:** What would you do first?

**Q22.7 [S]** What is product-aligned team ownership?

**Q22.8 [S]** What is build-it-run-it responsibility?

**Q22.9 [S]** What are platform team boundaries, security team boundaries, and SRE team boundaries?

**Q22.10 [S]** What is Conway's Law, and how does it apply?

**Q22.11 [S]** How would you align incentives with delivery and reliability?

**Q22.12 [S] (Scenario)** Every team uses a different CI/CD product and security model.

- **Q22.12.1:** How would you consolidate capabilities without stopping delivery?
- **Q22.12.2:** What would you recommend?

**Q22.13 [S]** What are standard pipeline stages, standard controls, shared templates, runner topology, artifact architecture, registry architecture, environment promotion model, availability, and disaster recovery?

**Q22.14 [S] (Scenario)** Platform standards lag behind framework releases and block upgrades.

- **Q22.14.1:** How would you version the paved road and let teams migrate safely?
- **Q22.14.2:** What would you change?

**Q22.15 [S]** What is account isolation, subscription isolation, network boundaries, identity boundaries, environment separation, multi-region deployment, and ephemeral environments?

**Q22.16 [S] (Scenario)** A company must deploy to several cloud accounts and regions with strong isolation.

- **Q22.16.1:** How would you design identities, promotion, and controls?
- **Q22.16.2:** What would you do?

**Q22.17 [S]** What is a virtual machine, container, managed platform, and serverless?

**Q22.18 [S]** What are Kubernetes adoption criteria?

**Q22.19 [S]** What is GitOps suitability?

**Q22.20 [S]** What is managed CI/CD, and what is self-hosted CI/CD?

**Q22.21 [S] (Scenario)** Kubernetes is proposed mainly to standardize deployment.

- **Q22.21.1:** What workload, skills, cost, and operational evidence would justify it?
- **Q22.21.2:** What would you recommend?

**Q22.22 [S]** What is the source-to-production trust chain?

**Q22.23 [S]** What is workload identity, secret management, and key management?

**Q22.24 [S]** What are supply-chain controls, privileged production access, and compliance evidence?

**Q22.25 [S] (Scenario)** A regulated system requires approvals, but releases must remain frequent.

- **Q22.25.1:** How would you automate evidence and use risk-based gates?
- **Q22.25.2:** What would you recommend?

**Q22.26 [S]** What is a CI/CD platform outage plan, artifact recovery, source recovery, regional deployment failure, break-glass procedures, tested rollback, and tested rebuild?

**Q22.27 [S] (Scenario)** CI/CD is unavailable during a production incident.

- **Q22.27.1:** Which artifacts, access paths, and break-glass procedures should remain available?
- **Q22.27.2:** What would you design?

**Q22.28 [S]** What is current-state value-stream mapping, bottleneck-first improvement, pilot teams, incremental rollout, skills changes, and ownership changes?

**Q22.29 [S]** How would you avoid tool-only DevOps transformations?

**Q22.30 [S] (Scenario)** Leadership asks whether the DevOps transformation succeeded.

- **Q22.30.1:** Which delivery, reliability, security, cost, and developer-experience outcomes would you measure?
- **Q22.30.2:** What would you recommend?

**Q22.31 [L] (Scenario)** You are planning a modernization for a large enterprise.

- **Q22.31.1:** How would you sequence the phases?
- **Q22.31.2:** How would you keep the system shippable throughout?

**Q22.32 [L] (Scenario)** You are designing a DevOps operating model.

- **Q22.32.1:** How would you define ownership, boundaries, and incentives?
- **Q22.32.2:** How would you handle teams that resist?

**Q22.33 [L] (Scenario)** You are designing enterprise CI/CD architecture.

- **Q22.33.1:** What would you standardize for stages, controls, templates, runners, and artifacts?
- **Q22.33.2:** How would you handle teams with different technology stacks?

**Q22.34 [L] (Scenario)** You are designing cloud and environment architecture across a platform.

- **Q22.34.1:** How would you handle account isolation, network boundaries, identity boundaries, and multi-region?
- **Q22.34.2:** What would you change?

**Q22.35 [L] (Scenario)** You are choosing a deployment platform.

- **Q22.35.1:** What factors drive the choice?
- **Q22.35.2:** How would you sequence adoption?

**Q22.36 [L] (Scenario)** You are designing security architecture across a platform.

- **Q22.36.1:** How would you handle source-to-production trust, workload identity, and compliance evidence?
- **Q22.36.2:** How would you measure effectiveness?

**Q22.37 [L] (Scenario)** You are designing observability architecture across a platform.

- **Q22.37.1:** What SLIs, SLOs, and health gates would you standardize?
- **Q22.37.2:** How would you handle incident response and escalation?

**Q22.38 [L] (Scenario)** You are designing data and state change architecture across a platform.

- **Q22.38.1:** How would you handle schema compatibility, migrations, and backups?
- **Q22.38.2:** How would you test the design?

**Q22.39 [L] (Scenario)** You are designing business continuity for a platform.

- **Q22.39.1:** How would you handle CI/CD outage, artifact recovery, and break-glass?
- **Q22.39.2:** How would you test the design?

**Q22.40 [L] (Scenario)** You are planning a DevOps transformation.

- **Q22.40.1:** How would you sequence the work?
- **Q22.40.2:** How would you measure progress?

**Q22.41 [A] (Scenario)** You are governing modernization across an enterprise.

- **Q22.41.1:** What governance would you put in place?
- **Q22.41.2:** How would you handle teams that resist?

**Q22.42 [A] (Scenario)** You are governing the operating model across an enterprise.

- **Q22.42.1:** What standards would you set?
- **Q22.42.2:** How would you measure effectiveness?

**Q22.43 [A] (Scenario)** You are governing CI/CD across an enterprise.

- **Q22.43.1:** What would you enforce, and what would you recommend?
- **Q22.43.2:** How would you handle teams with different technology stacks?

**Q22.44 [A] (Scenario)** You are governing cloud architecture across an enterprise.

- **Q22.44.1:** What governance would you put in place?
- **Q22.44.2:** How would you handle teams that resist?

**Q22.45 [A] (Scenario)** You are governing platform strategy across an enterprise.

- **Q22.45.1:** What standards would you set?
- **Q22.45.2:** How would you measure effectiveness?

**Q22.46 [A] (Scenario)** You are governing security across an enterprise.

- **Q22.46.1:** What would you enforce, and what would you recommend?
- **Q22.46.2:** How would you handle regulated workloads?

**Q22.47 [A] (Scenario)** You are governing observability across an enterprise.

- **Q22.47.1:** What governance would you put in place?
- **Q22.47.2:** How would you measure effectiveness?

**Q22.48 [A] (Scenario)** You are governing data changes across an enterprise.

- **Q22.48.1:** What standards would you set?
- **Q22.48.2:** How would you handle regulated workloads?

**Q22.49 [A] (Scenario)** You are governing continuity across an enterprise.

- **Q22.49.1:** What would you standardize?
- **Q22.49.2:** How would you measure effectiveness?

**Q22.50 [A] (Scenario)** You are governing transformation across an enterprise.

- **Q22.50.1:** What governance would you put in place?
- **Q22.50.2:** How would you handle teams that resist?

---

## 23. Code Reading & Debugging

For each snippet: state what the code does, identify what is wrong or risky, and propose the fix.

**Q23.1 [S] (Code)** What is wrong with this pipeline?

```yaml
# No global.json in repository
steps:
  - task: UseDotNet@2
    inputs:
      version: '10.x'
```

- **Q23.1.1:** What toolchain risk does this create?

**Q23.2 [S] (Code)** What is wrong with this version handling?

```yaml
variables:
  buildVersion: '1.0.0'
```

- **Q23.2.1:** What identity does this lose?

**Q23.3 [S] (Code)** What is wrong with this build?

```yaml
steps:
  - task: DotNetCoreCLI@2
    inputs:
      command: 'restore'
```

- **Q23.3.1:** What optimization is missing?

**Q23.4 [S] (Code)** What is wrong with this action reference?

```yaml
- uses: actions/checkout@main
```

- **Q23.4.1:** What reproducibility risk does this create?

**Q23.5 [S] (Code)** What is wrong with this environment?

```yaml
env:
  DB_PASSWORD: secret123
```

- **Q23.5.1:** Where is the secret exposed?

**Q23.6 [S] (Code)** What is missing from this deployment?

```yaml
- stage: DeployProduction
  jobs:
    - deployment: Deploy
```

- **Q23.6.1:** What control is missing?

**Q23.7 [S] (Code)** What is missing from this deployment?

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

- **Q23.7.1:** What recovery path is missing?

**Q23.8 [S] (Code)** What is missing from this deployment?

```yaml
- script: kubectl apply -f deployment.yaml
# No wait or verification
```

- **Q23.8.1:** What feedback is missing?

**Q23.9 [S] (Code)** What is wrong with this test step?

```yaml
- script: dotnet test
  # Tests share database
```

- **Q23.9.1:** What test isolation risk exists?

**Q23.10 [S] (Code)** What is missing from this repository?

```yaml
# No branch protection policy configured
```

- **Q23.10.1:** What risks exist?

**Q23.11 [S] (Code)** What is wrong with this promotion model?

```yaml
# Each environment rebuilds from source
```

- **Q23.11.1:** What artifact integrity risk exists?

**Q23.12 [S] (Code)** What is wrong with this image build?

```yaml
- script: docker build -t myapp:latest .
# No commit SHA, no digest
```

- **Q23.12.1:** What provenance is missing?

**Q23.13 [S] (Code)** What is wrong with this service connection?

```yaml
# Service connection has contributor access to production
```

- **Q23.13.1:** What security risk exists?

**Q23.14 [S] (Code)** What is missing from this pipeline?

```yaml
# No secret scanning configured
```

- **Q23.14.1:** What risk does this create?

**Q23.15 [S] (Code)** What is missing from this pipeline?

```yaml
# No Dependabot or equivalent
```

- **Q23.15.1:** What supply-chain risk exists?

**Q23.16 [S] (Code)** What is missing from this pipeline?

```yaml
# No image scanning configured
```

- **Q23.16.1:** What risk does this create?

**Q23.17 [S] (Code)** What is missing from this deployment?

```yaml
- script: kubectl set image deployment/myapp myapp=myapp:latest
```

- **Q23.17.1:** What verification is missing?

**Q23.18 [S] (Code)** What is missing from this deployment?

```yaml
# No automated rollback on failure
```

- **Q23.18.1:** What recovery limitation exists?

**Q23.19 [S] (Code)** What is missing from this deployment?

```yaml
# No deployment marker in observability
```

- **Q23.19.1:** What correlation is missing?

**Q23.20 [S] (Code)** What is wrong with this environment usage?

```yaml
# Same environment used for dev and production
```

- **Q23.20.1:** What risk exists?

**Q23.21 [S] (Code)** What is missing from this pipeline?

```yaml
# Multiple deployments can run simultaneously
```

- **Q23.21.1:** What concurrency issue exists?

**Q23.22 [S] (Code)** What is missing from this test?

```yaml
- script: dotnet test
# No timeout configured
```

- **Q23.22.1:** What risk exists?

**Q23.23 [S] (Code)** What is wrong with this retry policy?

```yaml
retryCount: 5
# No backoff between retries
```

- **Q23.23.1:** What amplification risk does this create?

**Q23.24 [S] (Code)** What is wrong with this deployment step?

```yaml
- script: |
    kubectl create namespace myapp
    kubectl apply -f deployment.yaml
# Fails if namespace already exists
```

- **Q23.24.1:** What idempotency is missing?

**Q23.25 [S] (Code)** What is missing from this build step?

```yaml
- script: |
    docker build -t myapp:test .
# No cleanup of test artifacts
```

- **Q23.25.1:** What cleanup is missing?

**Q23.26 [S] (Code)** What is missing from this resource configuration?

```yaml
resources:
  containers:
    - container: myapp
      image: myapp:latest
      # No memory or CPU limits
```

- **Q23.26.1:** What resource risk exists?

**Q23.27 [S] (Code)** What is wrong with this Terraform usage?

```yaml
- script: terraform apply -auto-approve
```

- **Q23.27.1:** What control is missing?

**Q23.28 [S] (Code)** What is wrong with this Terraform backend?

```yaml
terraform {
  backend "local" {}
}
```

- **Q23.28.1:** What state management risk exists?

**Q23.29 [S] (Code)** What is missing from this infrastructure pipeline?

```yaml
# No scheduled plan or drift check
```

- **Q23.29.1:** What drift detection is missing?

**Q23.30 [S] (Code)** What is wrong with this application pipeline?

```yaml
- script: |
    npm install
    npm test
    npm run build
```

- **Q23.30.1:** What reproducibility is missing?

---

## 24. Scenario-Based Interviews

Long-form scenarios for a 20–40 minute interview conversation. Each opens with a realistic situation; follow-ups explore diagnosis, trade-offs, and prevention.

**Q24.1 [S] (Scenario)** CI feedback takes 90 minutes, and developers batch changes and bypass checks.

*Short alternative (optional):* "Tell me how you've cut CI feedback time."

- **Q24.1.1:** How would you investigate?
- **Q24.1.2:** What would you optimize?
- **Q24.1.3:** How would you measure improvement?

**Q24.2 [S] (Scenario)** A test fails intermittently in CI but passes locally.

- **Q24.2.1:** How would you diagnose?
- **Q24.2.2:** What would you fix?
- **Q24.2.3:** How would you prevent recurrence?

**Q24.3 [S] (Scenario)** A deployment fails and must be rolled back.

- **Q24.3.1:** How would you recover?
- **Q24.3.2:** What would you change?
- **Q24.3.3:** How would you prevent recurrence?

**Q24.4 [S] (Scenario)** A secret is exposed in the repository.

- **Q24.4.1:** How would you contain?
- **Q24.4.2:** What would you rotate?
- **Q24.4.3:** How would you prevent recurrence?

**Q24.5 [S] (Scenario)** A third-party pipeline action is compromised.

- **Q24.5.1:** How would you detect?
- **Q24.5.2:** What would you contain?
- **Q24.5.3:** How would you prevent recurrence?

**Q24.6 [S] (Scenario)** A database migration fails in production.

- **Q24.6.1:** How would you recover?
- **Q24.6.2:** What would you change?
- **Q24.6.3:** How would you prevent recurrence?

**Q24.7 [S] (Scenario)** Staging differs from production.

- **Q24.7.1:** How would you detect?
- **Q24.7.2:** What would you fix?
- **Q24.7.3:** How would you prevent recurrence?

**Q24.8 [S] (Scenario)** Auditors require deployment evidence.

- **Q24.8.1:** How would you collect?
- **Q24.8.2:** How would you prove?
- **Q24.8.3:** How would you automate?

**Q24.9 [S] (Scenario)** A central team blocks releases.

- **Q24.9.1:** How would you diagnose?
- **Q24.9.2:** What would you change?
- **Q24.9.3:** How would you measure progress?

**Q24.10 [S] (Scenario)** CI/CD costs grow faster than traffic.

- **Q24.10.1:** How would you analyze?
- **Q24.10.2:** What would you optimize?
- **Q24.10.3:** How would you govern?

**Q24.11 [S] (Scenario)** A release must go to multiple regions safely.

- **Q24.11.1:** How would you plan?
- **Q24.11.2:** What would you change?
- **Q24.11.3:** How would you validate?

**Q24.12 [S] (Scenario)** The company must choose between VMs, containers, and Kubernetes.

- **Q24.12.1:** How would you evaluate?
- **Q24.12.2:** What would you recommend?
- **Q24.12.3:** What would you consider?

**Q24.13 [S] (Scenario)** A schema change must happen without downtime.

- **Q24.13.1:** How would you design?
- **Q24.13.2:** What would you change?
- **Q24.13.3:** How would you test?

**Q24.14 [S] (Scenario)** Leadership wants to transform to DevOps.

- **Q24.14.1:** How would you plan?
- **Q24.14.2:** What would you do first?
- **Q24.14.3:** How would you measure success?

**Q24.15 [S] (Scenario)** A .NET solution builds locally but fails in CI because a different SDK is selected.

- **Q24.15.1:** How would you make the toolchain deterministic?
- **Q24.15.2:** What would you change?
- **Q24.15.3:** How would you prevent recurrence?

**Q24.16 [S] (Scenario)** Build time doubles after a repository restructure.

- **Q24.16.1:** How would you inspect dependency restore, cache keys, build context, and changed-file detection?
- **Q24.16.2:** What would you change?
- **Q24.16.3:** How would you measure improvement?

**Q24.17 [S] (Scenario)** A stale cache causes an old dependency to appear in a release.

- **Q24.17.1:** How would you correct cache invalidation without disabling useful caching?
- **Q24.17.2:** What would you change?
- **Q24.17.3:** How would you prevent recurrence?

**Q24.18 [S] (Scenario)** CI runners run out of disk space during Docker builds.

- **Q24.18.1:** How would you control layer, artifact, cache, and workspace cleanup?
- **Q24.18.2:** What would you change?
- **Q24.18.3:** How would you prevent recurrence?

**Q24.19 [S] (Scenario)** A pipeline hangs after tests finish.

- **Q24.19.1:** How would you find leaked processes, open handles, or incomplete asynchronous work?
- **Q24.19.2:** What would you fix?
- **Q24.19.3:** How would you prevent recurrence?

**Q24.20 [S] (Scenario)** A private NuGet restore fails only on hosted runners.

- **Q24.20.1:** Which identity, source, proxy, and certificate settings would you inspect?
- **Q24.20.2:** What would you change?
- **Q24.20.3:** How would you prevent recurrence?

**Q24.21 [S] (Scenario)** A deployment reports success, but the wrong artifact is running.

- **Q24.21.1:** How would you establish artifact identity and commit-to-deployment traceability?
- **Q24.21.2:** What would you fix?
- **Q24.21.3:** How would you prevent recurrence?

**Q24.22 [S] (Scenario)** Production configuration differs from staging even though the same artifact is used.

- **Q24.22.1:** How would you find and prevent environment drift?
- **Q24.22.2:** What would you change?
- **Q24.22.3:** How would you prevent recurrence?

**Q24.23 [S] (Scenario)** A self-hosted agent becomes unavailable halfway through a deployment.

- **Q24.23.1:** How would pipeline idempotency and resumability affect recovery?
- **Q24.23.2:** What would you change?
- **Q24.23.3:** How would you test recovery?

**Q24.24 [S] (Scenario)** A deployment passes smoke tests but error rate rises gradually as traffic increases.

- **Q24.24.1:** How would progressive delivery and health gates catch this?
- **Q24.24.2:** What would you implement?
- **Q24.24.3:** How would you test the gates?

**Q24.25 [S] (Scenario)** A rolling deployment fails because the new application expects a schema that old instances cannot use.

- **Q24.25.1:** How would you redesign the migration sequence?
- **Q24.25.2:** What would you change?
- **Q24.25.3:** How would you prevent recurrence?

**Q24.26 [S] (Scenario)** A rollback restores application code but cannot reverse a destructive database migration.

- **Q24.26.1:** What release strategy should have been used?
- **Q24.26.2:** What would you recommend?
- **Q24.26.3:** How would you prevent recurrence?

**Q24.27 [S] (Scenario)** A canary looks healthy overall but fails for one customer segment.

- **Q24.27.1:** Which cohort metrics and rollout controls are needed?
- **Q24.27.2:** What would you change?
- **Q24.27.3:** How would you test cohort-aware rollout?

**Q24.28 [S] (Scenario)** A feature flag disables a release problem but remains permanently in the codebase.

- **Q24.28.1:** How would you govern flag ownership and removal?
- **Q24.28.2:** What would you change?
- **Q24.28.3:** How would you prevent recurrence?

**Q24.29 [S] (Scenario)** An application ignores `SIGTERM`, causing dropped requests during rolling deployments.

- **Q24.29.1:** How would you coordinate readiness, draining, and shutdown?
- **Q24.29.2:** What would you fix?
- **Q24.29.3:** How would you test shutdown?

**Q24.30 [S] (Scenario)** Health checks pass while a critical downstream dependency is timing out.

- **Q24.30.1:** What should deployment verification and application telemetry measure?
- **Q24.30.2:** What would you change?
- **Q24.30.3:** How would you prevent recurrence?

**Q24.31 [S] (Scenario)** A blue-green switch succeeds, but user sessions become invalid.

- **Q24.31.1:** Which state, key, and compatibility concerns would you investigate?
- **Q24.31.2:** What would you fix?
- **Q24.31.3:** How would you prevent recurrence?

**Q24.32 [S] (Scenario)** A release must be stopped worldwide after a critical vulnerability is found.

- **Q24.32.1:** How would you identify every deployed artifact and coordinate remediation?
- **Q24.32.2:** What would you do?
- **Q24.32.3:** How would you communicate progress?

**Q24.33 [S] (Scenario)** A cloud credential is committed to the repository and used by CI.

- **Q24.33.1:** What containment, rotation, history, and identity changes are required?
- **Q24.33.2:** What would you do?
- **Q24.33.3:** How would you prevent recurrence?

**Q24.34 [S] (Scenario)** A pull request from an external contributor can access repository secrets.

- **Q24.34.1:** How would you isolate untrusted workflow execution?
- **Q24.34.2:** What would you change?
- **Q24.34.3:** How would you test isolation?

**Q24.35 [S] (Scenario)** A popular third-party pipeline action is compromised.

- **Q24.35.1:** How would version pinning, provenance, and runner isolation reduce exposure?
- **Q24.35.2:** What would you change?
- **Q24.35.3:** How would you prevent recurrence?

**Q24.36 [S] (Scenario)** An image scan finds a critical vulnerability after the image reaches production.

- **Q24.36.1:** How would you rebuild, verify, deploy, and prove remediation?
- **Q24.36.2:** What would you do?
- **Q24.36.3:** How would you prevent recurrence?

**Q24.37 [S] (Scenario)** A pipeline downloads tools from the internet during every build.

- **Q24.37.1:** How would you improve integrity and reproducibility?
- **Q24.37.2:** What would you change?
- **Q24.37.3:** How would you prevent recurrence?

**Q24.38 [S] (Scenario)** A team requests permanent production administrator credentials for deployment.

- **Q24.38.1:** How would you replace them with least-privilege short-lived identity?
- **Q24.38.2:** What would you change?
- **Q24.38.3:** How would you migrate without disrupting deployments?

**Q24.39 [S] (Scenario)** Build artifacts can be modified after publication.

- **Q24.39.1:** Which immutability, signing, and verification controls are missing?
- **Q24.39.2:** What would you implement?
- **Q24.39.3:** How would you prove the controls work?

**Q24.40 [S] (Scenario)** Compliance requires proof of who approved and deployed each release.

- **Q24.40.1:** How would you collect evidence without making delivery entirely manual?
- **Q24.40.2:** What would you do?
- **Q24.40.3:** How would you handle exceptions?

**Q24.41 [S] (Scenario)** A team wants a unique pipeline for every service.

- **Q24.41.1:** What should be standardized, and where should teams retain flexibility?
- **Q24.41.2:** What would you recommend?
- **Q24.41.3:** How would you measure the trade-off?

**Q24.42 [S] (Scenario)** A monorepo contains hundreds of projects.

- **Q24.42.1:** How would you avoid rebuilding and testing everything for every change?
- **Q24.42.2:** What would you change?
- **Q24.42.3:** How would you handle cross-project dependencies?

**Q24.43 [S] (Scenario)** End-to-end tests take three hours and frequently fail.

- **Q24.43.1:** How would you rebalance the test strategy and quality gates?
- **Q24.43.2:** What would you change?
- **Q24.43.3:** How would you measure improvement?

**Q24.44 [S] (Scenario)** Developers wait days for a shared test environment.

- **Q24.44.1:** Would you use ephemeral environments, service virtualization, or both?
- **Q24.44.2:** What would you recommend?
- **Q24.44.3:** How would you keep costs manageable?

**Q24.45 [S] (Scenario)** A company chooses GitFlow with long-lived branches but needs daily releases.

- **Q24.45.1:** What branching model and migration would you recommend?
- **Q24.45.2:** What would you change?
- **Q24.45.3:** How would you sequence the migration?

**Q24.46 [S] (Scenario)** A team wants automatic production deployment for every commit.

- **Q24.46.1:** Which test quality, observability, rollback, and risk conditions must exist first?
- **Q24.46.2:** What would you recommend?
- **Q24.46.3:** How would you evaluate readiness?

**Q24.47 [S] (Scenario)** Infrastructure changes and application changes require coordinated deployment.

- **Q24.47.1:** How would you structure pipeline dependencies and compatibility?
- **Q24.47.2:** What would you change?
- **Q24.47.3:** How would you test the coordination?

**Q24.48 [S] (Scenario)** A database migration takes hours.

- **Q24.48.1:** How would you separate online schema changes, backfill, verification, and cleanup?
- **Q24.48.2:** What would you change?
- **Q24.48.3:** How would you test the migration?

**Q24.49 [S] (Scenario)** Multiple teams copy a central YAML template and modify it independently.

- **Q24.49.1:** How would you provide reusable workflows without blocking local needs?
- **Q24.49.2:** What would you change?
- **Q24.49.3:** How would you measure reuse?

**Q24.50 [L] (Scenario)** Every team uses a different CI/CD product and security model.

- **Q24.50.1:** How would you consolidate capabilities without stopping delivery?
- **Q24.50.2:** What would you recommend?
- **Q24.50.3:** How would you sequence consolidation?

**Q24.51 [L] (Scenario)** A central DevOps team is a bottleneck for all production releases.

- **Q24.51.1:** How would you redesign ownership and platform self-service?
- **Q24.51.2:** What would you change?
- **Q24.51.3:** How would you measure progress?

**Q24.52 [L] (Scenario)** The company must deploy to several cloud accounts and regions with strong isolation.

- **Q24.52.1:** How would you design identities, promotion, and controls?
- **Q24.52.2:** What would you do?
- **Q24.52.3:** How would you test the design?

**Q24.53 [L] (Scenario)** Kubernetes is proposed mainly to standardize deployment.

- **Q24.53.1:** What workload, skills, cost, and operational evidence would justify it?
- **Q24.53.2:** What would you recommend?
- **Q24.53.3:** How would you sequence adoption if justified?

**Q24.54 [L] (Scenario)** A regulated system requires approvals, but releases must remain frequent.

- **Q24.54.1:** How would you automate evidence and use risk-based gates?
- **Q24.54.2:** What would you recommend?
- **Q24.54.3:** How would you handle teams that resist?

**Q24.55 [L] (Scenario)** CI/CD is unavailable during a production incident.

- **Q24.55.1:** Which artifacts, access paths, and break-glass procedures should remain available?
- **Q24.55.2:** What would you design?
- **Q24.55.3:** How would you test the design?

**Q24.56 [L] (Scenario)** Deployment frequency improves while incidents also increase.

- **Q24.56.1:** Which DORA, SLO, test, and rollout signals would guide corrective action?
- **Q24.56.2:** What would you do?
- **Q24.56.3:** How would you measure improvement?

**Q24.57 [L] (Scenario)** Platform standards lag behind framework releases and block upgrades.

- **Q24.57.1:** How would you version the paved road and let teams migrate safely?
- **Q24.57.2:** What would you change?
- **Q24.57.3:** How would you measure adoption?

**Q24.58 [L] (Scenario)** Acquisition teams use incompatible repositories, clouds, and release processes.

- **Q24.58.1:** How would you sequence integration based on risk and value?
- **Q24.58.2:** What would you do?
- **Q24.58.3:** How would you measure progress?

**Q24.59 [L] (Scenario)** Leadership asks whether the DevOps transformation succeeded.

- **Q24.59.1:** Which delivery, reliability, security, cost, and developer-experience outcomes would you measure?
- **Q24.59.2:** What would you recommend?
- **Q24.59.3:** How would you report progress?

**Q24.60 [A] (Scenario)** You are governing CI/CD and DevOps across an enterprise with many teams, legacy systems, and regulatory obligations.

- **Q24.60.1:** What would you standardize, and what would you leave to teams?
- **Q24.60.2:** How would you handle regulated workloads?
- **Q24.60.3:** How would you measure whether the standards are succeeding?
- **Q24.60.4:** How would you evolve the standards over time without breaking teams?

---

*End of question bank.*