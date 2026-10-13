# Docker — Interview Question Bank

**Purpose:** A technically focused interview bank covering Linux and container fundamentals, Docker architecture, image construction, networking, storage, Compose, .NET containerization, security, build pipelines, diagnostics, and platform-level decisions. Questions progress from foundational knowledge to senior, lead, and architect-level judgment. They emphasize mechanisms, practical trade-offs, troubleshooting, and evidence-based decisions rather than memorized definitions.

**How to use:** Difficulty markers describe the expected depth: [J] Junior · [M] Mid-level · [S] Senior · [L] Lead · [A] Architect. **(Scenario)** marks a practical situation; **(Code)** marks a snippet to inspect. Discussion bullets are prompts for useful follow-up—not model answers—and interviewers should select the ones relevant to the candidate's level. Some platform topics overlap intentionally, but each section should assess a different angle. This bank focuses on Docker and container engineering; Kubernetes, application architecture, and distributed systems can be explored in separate banks.

## Table of Contents

1. [Linux & Container Fundamentals](#1-linux--container-fundamentals)
2. [Docker Architecture](#2-docker-architecture)
3. [Essential Commands & Container Lifecycle](#3-essential-commands--container-lifecycle)
4. [Container Process Model & Signals](#4-container-process-model--signals)
5. [Dockerfile Fundamentals](#5-dockerfile-fundamentals)
6. [Image Construction, Layers & Build Cache](#6-image-construction-layers--build-cache)
7. [Networking Fundamentals](#7-networking-fundamentals)
8. [Storage Fundamentals](#8-storage-fundamentals)
9. [Registry Workflow & Image Promotion](#9-registry-workflow--image-promotion)
10. [Docker Compose Fundamentals](#10-docker-compose-fundamentals)
11. [Dockerfile Design & Multi-Stage Builds](#11-dockerfile-design--multi-stage-builds)
12. [.NET Container Images](#12-net-container-images)
13. [Advanced Networking](#13-advanced-networking)
14. [Advanced Storage & Stateful Workloads](#14-advanced-storage--stateful-workloads)
15. [Health Checks, Lifecycle & Resource Management](#15-health-checks-lifecycle--resource-management)
16. [Logging & Diagnostics](#16-logging--diagnostics)
17. [Container Security Basics](#17-container-security-basics)
18. [Development Workflow](#18-development-workflow)
19. [CI/CD & Container Pipelines](#19-cicd--container-pipelines)
20. [Container Internals](#20-container-internals)
21. [BuildKit & Build Performance](#21-buildkit--build-performance)
22. [Multi-Platform Images](#22-multi-platform-images)
23. [Supply-Chain Security & Image Governance](#23-supply-chain-security--image-governance)
24. [Runtime Hardening](#24-runtime-hardening)
25. [.NET Diagnostics in Containers](#25-net-diagnostics-in-containers)
26. [Production Troubleshooting](#26-production-troubleshooting)
27. [Containerization Strategy & Platform Boundaries](#27-containerization-strategy--platform-boundaries)
28. [Code Reading & Debugging](#28-code-reading--debugging)
29. [Scenario-Based Interviews](#29-scenario-based-interviews)

---

## 1. Linux & Container Fundamentals

### Q1.1 [J] — Processes and Signals

**What is a process, and what is a signal on Linux?**

- How do process IDs, parent processes, and exit codes help explain application lifecycle?
- How do termination signals differ from a process being killed by the kernel?

### Q1.2 [J–M] — Users, Groups, and Permissions

**How do Linux users, groups, ownership, and file permissions affect a process running inside a container?**

- How can a host bind mount introduce UID/GID permission mismatches?
- Why does being root inside a container not automatically mean unrestricted host-root access, and why is it still risky?

### Q1.3 [M] — Container Isolation

**Which operating-system mechanisms provide container isolation, and what does each mechanism isolate or constrain?**

- Explain the practical roles of namespaces and cgroups without treating them as interchangeable.
- Which security boundaries are not provided by namespaces and cgroups alone?

### Q1.4 [J] — Images and Containers

**What is the difference between a container image and a running container?**

- What changes when a container starts, and which parts of the image remain unchanged?
- What happens to the container's writable layer when the container is removed?

### Q1.5 [M] — Containers and Virtual Machines

**How do containers differ from virtual machines in their isolation model, operating-system requirements, startup characteristics, and operational risks?**

- Which kernel is shared by Linux containers on the same Linux host?
- When might a VM or a stronger isolation boundary be preferable despite additional overhead?

### Q1.6 [M] — IP Addresses, Ports, DNS, and TCP

**How do IP addresses, ports, DNS, and TCP work together when one container connects to a service in another container?**

- Which part of a connection does DNS resolve, and which parts are handled by transport and application protocols?
- How would you distinguish name-resolution failure from a refused connection or a timeout?

### Q1.7 [M–S] — TLS and Certificate Trust

**What does TLS establish, and why can a connection succeed on the host but fail from inside a container?**

- How do certificate chains, trust stores, hostname validation, and corporate proxies affect the connection?
- Why is disabling certificate validation not an acceptable general fix?

### Q1.8 [M] — Container Lifecycle

**What are the main states in a Docker container's lifecycle, and which commands move it between those states?**

- How do stopping, killing, restarting, and removing a container differ?
- Which information remains available after a container exits, and what is lost after removal?

### Q1.9 [S] — Persistence Boundaries

**Which kinds of data belong in an image, a container's writable layer, a volume, a bind mount, or an external service?**

- How would you decide which data must survive a container replacement?
- What separate backup and recovery mechanisms are needed even when data is stored in a named volume?

### Q1.10 [A] (Scenario) — Choosing Containers

**Scenario:** A team proposes containerizing a workload with strict security, low-latency, hardware, licensing, and operational constraints.

**Question:** How would you determine whether containers are a good fit compared with VMs, managed services, or serverless options?

- What workload characteristics and operational costs would you measure?
- What proof of concept or risk assessment would you require before committing to a platform?

---

## 2. Docker Architecture

### Q2.1 [J] — CLI and Daemon

**What are the Docker CLI and Docker daemon, and what responsibilities does each have?**

- What does the CLI do when a user runs a command such as `docker ps`?
- Can the CLI and daemon run on different machines?

### Q2.2 [M] — Docker API and Socket

**How does a Docker client communicate with the Docker Engine API, and what security implications arise from access to the Docker socket?**

- How can remote access be secured, and why should unauthenticated daemon access be avoided?
- Why can access to a rootful daemon effectively grant extensive control over the host?

### Q2.3 [M–S] — Engine, containerd, and Runtime

**How do Docker Engine, `containerd`, and a low-level OCI runtime relate to one another?**

- Trace the major stages from a request to start a container to the process being created.
- Which responsibilities are implementation details, and which interfaces are standardized?

### Q2.4 [S] — OCI Standards

**What do the OCI image, runtime, and distribution specifications standardize, and what do they leave to implementations?**

- How do an image manifest, image configuration, filesystem layers, and runtime configuration relate?
- What does OCI compatibility not guarantee about application behavior or host-kernel compatibility?

### Q2.5 [S] (Scenario) — Pull, Build, and Push

**Scenario:** A developer builds an image, pushes it to a registry, and another host later runs it.

**Question:** Describe the major components and data transfers involved in the build, push, pull, and container-start operations.

- Which content may be reused from local caches, and which operations require registry communication?
- How would authentication, authorization, and digest verification fit into the flow?

### Q2.6 [L] — Architecture Diagram

**How would you diagram Docker's control plane and execution path for a team that is debugging slow starts or failed container creation?**

- Which logs, APIs, and host-level signals would you inspect at each boundary?
- How would you avoid presenting one version's internal implementation as a permanent Docker or OCI guarantee?

### Q2.7 [A] (Scenario) — Choosing a Container Runtime Platform

**Scenario:** A platform team is comparing Docker Engine on hosts, a runtime such as `containerd` integrated into another system, and a managed container service.

**Question:** What requirements would drive the choice, and how would you reduce lock-in and migration risk?

- Consider operational ownership, security patching, observability, networking, scheduling, cost, and support expectations.
- What evidence would justify adopting the more operationally complex option?

---

## 3. Essential Commands & Container Lifecycle

### Q3.1 [J] — Core Docker Commands

**What is the difference between `docker pull`, `docker build`, and `docker run`?**

- Which command obtains an image, creates an image, or creates and starts a container?
- What changes when `docker run` is supplied with a command that overrides the image's default command?

### Q3.2 [J] — Listing Containers

**How do `docker ps` and `docker ps -a` differ, and when would you use each?**

- How would you locate an exited container and determine when it stopped?

### Q3.3 [M] — Logs and Interactive Access

**When would you use `docker logs`, `docker exec`, and `docker attach`, and what are the risks or limitations of each?**

- Why might `docker exec` be unavailable for a minimal image or a stopped container?
- What evidence can be lost if you remove a failed container too early?

### Q3.4 [M] — Inspecting Runtime State

**How do `docker inspect`, `docker stats`, and `docker top` answer different diagnostic questions?**

- Which configuration and runtime fields would you inspect when a port, mount, restart policy, or user appears incorrect?
- Which readings are snapshots rather than long-term performance evidence?

### Q3.5 [M] — Stop, Kill, and Remove

**How do `docker stop`, `docker kill`, and `docker rm` differ?**

- What is the purpose of the stop timeout?
- How can forced removal or automatic removal affect incident investigation and data recovery?

### Q3.6 [M] — Images, Volumes, and Pruning

**What do `docker image ls`, `docker image rm`, `docker image prune`, and `docker volume prune` do, and how do their deletion scopes differ?**

- Why should cleanup commands be reviewed carefully on shared or production hosts?
- How would you estimate disk usage before deleting data or cache?

### Q3.7 [M] — Runtime Options

**How would you use Docker CLI options to set a container name, environment variables, published ports, mounts, resource limits, and restart behavior?**

- Which configuration belongs in a deployment definition rather than a one-off shell command?
- Which options can expose services or credentials unintentionally?

### Q3.8 [S] (Scenario) — Container Exits Immediately

**Scenario:** A container starts and exits with code `0` within a second.

**Question:** How would you determine whether the configured command completed normally, the wrong process was launched, or the application exited unexpectedly?

- Which image defaults, command overrides, logs, and exit metadata would you check first?
- How would you reproduce the exact launch configuration without changing the evidence?

### Q3.9 [S] (Scenario) — Container Will Not Start

**Scenario:** Docker reports that a container failed to start, but the error does not immediately identify the cause.

**Question:** Describe a diagnostic sequence that distinguishes image/configuration problems from mount, port, permissions, runtime, and host-resource problems.

- Which commands would you run, and in what order?
- What would you capture before removing or recreating the container?

### Q3.10 [L] — Safe Production Operations

**How would you standardize operational Docker commands and safeguards for a production support team?**

- Which actions require explicit confirmation or change control?
- How would you make troubleshooting repeatable without giving every operator unrestricted daemon access?

---

## 4. Container Process Model & Signals

### Q4.1 [J–M] — Main Process

**Why does a container's main process matter, and what happens when that process exits?**

- How does the configured `ENTRYPOINT`/`CMD` determine the process launched?
- Why is a container not a general-purpose virtual machine that remains running independently of its workload?

### Q4.2 [S] — PID 1 Responsibilities

**What is special about PID 1 in a Linux PID namespace, and how can application behavior differ when it runs as PID 1?**

- Discuss signal handling and reaping orphaned child processes.
- When is a minimal init process useful, and what overhead or complexity does it introduce?

### Q4.3 [S] — Shell Form and Exec Form

**How do shell-form and exec-form `ENTRYPOINT`/`CMD` differ in process creation, argument handling, and signal delivery on Linux?**

- Why is exec form usually preferable for a service's main process?
- When might a shell be necessary, and how can a wrapper safely replace itself with the target process?

### Q4.4 [S] — Graceful Shutdown

**What should a well-behaved containerized application do when it receives `SIGTERM`?**

- How should it stop accepting work, drain requests, release resources, and exit within a deadline?
- Which behavior depends on the application framework rather than Docker itself?

### Q4.5 [S] (Scenario) — Forced Termination

**Scenario:** A container receives a termination request but is eventually killed after the configured grace period.

**Question:** How would you identify whether the signal was not forwarded, the application ignored it, or cleanup took too long?

- What would you inspect in the entrypoint, process tree, application logs, and stop timeout?
- How would you test shutdown under active traffic and pending work?

### Q4.6 [L] — Standardizing Process Behavior

**What container process and shutdown conventions would you define for production services, and where should exceptions be allowed?**

- How would you test signal delivery, child-process cleanup, and bounded shutdown time in CI?
- What evidence would show that the conventions improve reliability rather than merely enforcing style?

---

## 5. Dockerfile Fundamentals

### Q5.1 [J] — Dockerfile Purpose

**What does a Dockerfile describe, and how does Docker use it to construct an image?**

- Distinguish build-time instructions from container runtime configuration.

### Q5.2 [J–M] — Core Instructions

**What do `FROM`, `WORKDIR`, `COPY`, and `RUN` do, and how do their effects differ?**

- What happens when a relative destination is used without an explicit `WORKDIR`?
- Why should paths and copied files be intentional rather than relying on the entire repository by default?

### Q5.3 [M] — `ARG` and `ENV`

**How do `ARG` and `ENV` differ in scope, timing, and persistence, and when is each appropriate?**

- Why are neither appropriate as a secure mechanism for build secrets?
- How can build arguments still affect cache invalidation and reproducibility?

### Q5.4 [M] — `EXPOSE` and Port Publishing

**What does `EXPOSE` document, and why does it not by itself publish a container port on the host?**

- How do Dockerfile metadata, the application's listening socket, and runtime port mapping fit together?

### Q5.5 [M–S] — `USER`

**What does `USER` configure, and how does the selected user affect file access and process privileges at runtime?**

- What ownership or write-access changes may be needed when switching from root?
- How would you verify which user an image actually runs as instead of assuming based on its name?

### Q5.6 [S] — `ENTRYPOINT` and `CMD`

**How do `ENTRYPOINT` and `CMD` work together, and how can runtime arguments override the default command?**

- When would you choose an executable entrypoint with default arguments from `CMD`?
- How would you make command overrides intentional and predictable?

### Q5.7 [S] (Scenario) — Reviewing a Dockerfile

**Scenario:** A production Dockerfile copies the full repository, uses a floating base-image tag, runs as root, and has unclear startup behavior.

**Question:** How would you review it for correctness, security, reproducibility, image size, and cache efficiency?

- Which changes would you make first, and which would require application-level validation?
- What measurements and automated checks would demonstrate improvement?

---

## 6. Image Construction, Layers & Build Cache

### Q6.1 [J–M] — Build Context and `.dockerignore`

**What is the Docker build context, and how does `.dockerignore` affect it?**

- Which files are commonly excluded, and how can an oversized context affect speed or leak sensitive data?
- How can a `.dockerignore` rule accidentally omit required build inputs?

### Q6.2 [M] — Layers and Image Identity

**How do image layers contribute to image construction and storage, and what is the difference between a tag and a digest?**

- Why is a tag a mutable reference while a digest identifies content?
- How can layers be shared across images, and what does that imply for storage estimates?

### Q6.3 [S] — Cache Invalidation

**How does Docker build-cache reuse work, and which changes invalidate a cached instruction or later layers?**

- Why does a package-install command not necessarily run again simply because upstream package repositories have changed?
- How would you balance cache reuse with freshness and security patching?

### Q6.4 [S] (Scenario) — Restore Runs on Every Build

**Scenario:** A small source-code change causes a .NET container build to restore every dependency again.

**Question:** How would you reorganize the build inputs and instructions to improve cache reuse without making dependency resolution incorrect?

- How would you handle multi-project solutions, central package files, lock files, and project references?
- How would you verify cache hits rather than assuming the Dockerfile is faster?

### Q6.5 [S] — Image Tagging

**How would you tag images for development, pull requests, releases, and production deployment?**

- How do commit-specific tags, release tags, digests, and `latest` differ operationally?
- How would you make rollback resolve to the exact artifact previously deployed?

### Q6.6 [S] (Scenario) — Slow Builds on Ephemeral Agents

**Scenario:** CI agents are recreated for every run, so local Docker cache is rarely available.

**Question:** How would you evaluate registry-backed or other remote build caches and decide whether the extra complexity is worthwhile?

- What would you measure: cache hit rate, transfer volume, build duration, registry latency, and total pipeline cost?
- How would you protect cache integrity and avoid sharing sensitive build outputs across trust boundaries?

### Q6.7 [L] — Build Standards

**Which image-build properties should be standardized across teams, and which should remain workload-specific?**

- Consider base images, metadata, cache policy, provenance, artifact naming, image size, and patch cadence.
- How would you enforce standards without creating a bottleneck for application teams?

---

## 7. Networking Fundamentals

### Q7.1 [J] — Container and Host Ports

**What is the difference between a port on which a process listens inside a container and a port published on the host?**

- Must the two port numbers match?
- How would you verify the process's listening address as well as the configured mapping?

### Q7.2 [M] — `localhost`

**Why does `localhost` inside a container normally refer to that container's own network namespace rather than the host or another container?**

- How should a containerized application address a database or API running in a different container?
- How does the answer differ when host networking is explicitly used?

### Q7.3 [M] — Bridge Networks

**How does Docker's default bridge network differ from a user-defined bridge network?**

- How do isolation and automatic name resolution differ?
- Why is a user-defined network usually the better choice for a multi-container application on one Docker host?

### Q7.4 [S] — Service Discovery

**How does a container discover another container by name on a user-defined bridge network, and what lifecycle assumptions should the client avoid?**

- What happens when the target container is replaced and its IP address changes?
- How would you distinguish DNS failure from an application that is not listening or ready?

### Q7.5 [S] (Scenario) — Host Can Reach Service, Peer Cannot

**Scenario:** An API is reachable from the host through a published port, but another container cannot reach it.

**Question:** How would you diagnose the listener address, target hostname, shared network membership, container port, and published-port assumptions?

- Which connections need a published host port, and which should use container-to-container networking?
- How would you test the fix from the same network namespace as the failing caller?

### Q7.6 [S] (Scenario) — Port Conflict

**Scenario:** Docker cannot bind a requested host port, or the port appears occupied after a container has been removed.

**Question:** How would you identify the process or Docker networking component that owns the mapping and decide on a safe resolution?

- What host and Docker inspection commands would you use on the relevant operating system?
- Why should a port conflict not be “fixed” by indiscriminately killing processes?

### Q7.7 [L] — Networking Boundaries

**How would you design network boundaries for several applications sharing a Docker host?**

- Consider service discovery, least exposure, host-published ports, network membership, and administrative access.
- Where do standalone Docker networking responsibilities end and multi-host orchestration responsibilities begin?

---

## 8. Storage Fundamentals

### Q8.1 [J] — Writable Layer

**What is the container writable layer, and why should important application data not depend on it?**

- What is lost when the container is removed?
- How can writes to this layer differ in performance from writes to a mounted volume?

### Q8.2 [M] — Bind Mounts

**What is a bind mount, and when is it appropriate?**

- How does it couple the container to a particular host path?
- What permission, portability, and file-sharing concerns arise on Linux, Windows, and macOS development systems?

### Q8.3 [M] — Named Volumes

**What is a Docker named volume, and how does its lifecycle differ from a container's lifecycle?**

- What does Docker manage, and when is a bind mount a better fit?
- Why does a named volume provide persistence but not, by itself, a backup or disaster-recovery strategy?

### Q8.4 [S] — Mount Selection

**How would you choose between a writable layer, bind mount, named volume, and `tmpfs` mount for a particular directory?**

- Consider durability, host access, performance, portability, sensitivity, and cleanup requirements.
- Which data is safe to reconstruct, and which needs explicit recovery testing?

### Q8.5 [S] (Scenario) — Volume Permission Failure

**Scenario:** A container can read a mounted directory but cannot write to it after the image is changed to run as a non-root user.

**Question:** How would you diagnose ownership, UID/GID mapping, mount options, and application expectations without weakening permissions unnecessarily?

- What host and in-container evidence would you collect?
- How would you validate the correction across developer machines and deployment hosts?

### Q8.6 [S] (Scenario) — Slow Development Bind Mount

**Scenario:** File-intensive database or build operations are much slower when data resides in a bind-mounted directory on a Windows or macOS development host.

**Question:** What filesystem-sharing overheads and alternatives would you test before recommending a change?

- How would you benchmark representative I/O rather than relying on anecdotal performance?
- What trade-offs exist between a named volume, a local database, and a remote development service?

### Q8.7 [L] — Storage Reliability

**How would you define a reliable storage lifecycle for a stateful container, from provisioning through backup, restore, migration, and deletion?**

- How would you test restore integrity and recovery objectives?
- Who owns data retention and backup verification: application teams, platform teams, or both?

---

## 9. Registry Workflow & Image Promotion

### Q9.1 [J–M] — Registry and Repository

**What are a container registry and an image repository, and how do image names, tags, and digests identify an artifact?**

- How are registry authentication and repository authorization different?
- What should be inspected when a push or pull fails with an authorization or manifest error?

### Q9.2 [M] — Push and Pull Workflow

**How would you tag, authenticate, push, pull, and verify an image using the Docker CLI?**

- What data is generally reused when layers already exist in the target registry?
- How would you keep credentials out of command history, logs, and source control?

### Q9.3 [S] — Immutable Promotion

**What does immutable image promotion mean, and why is rebuilding separately for each environment risky?**

- How would you promote and deploy the same artifact across test, staging, and production while varying configuration safely?
- What role do digests, signatures, and deployment records play in rollback and auditability?

### Q9.4 [S] (Scenario) — Registry Outage

**Scenario:** A registry outage prevents fresh nodes from pulling images, while already-running containers continue to serve traffic.

**Question:** How would you assess the impact, preserve critical service capacity, and design registry resilience and recovery?

- Consider replicas, regional availability, pull-through caches, node-local cache, rate limits, and access to previously deployed digests.
- What failure test would demonstrate the actual recovery behavior?

### Q9.5 [L] — Registry Strategy

**How would you design registry access, retention, availability, and promotion practices for an organization with multiple teams and environments?**

- Which controls prevent untrusted images from reaching production?
- Which metrics would indicate healthy adoption and a registry that is becoming a delivery bottleneck?

---

## 10. Docker Compose Fundamentals

### Q10.1 [J] — Purpose of Compose

**What problem does Docker Compose solve, and how does a Compose service relate to a container and an image?**

- What responsibilities remain outside Compose, such as multi-host scheduling or application-level resilience?

### Q10.2 [M] — Compose Configuration

**How do you define builds or images, ports, environment variables, networks, and volumes in a Compose file?**

- How are service names used for communication on a Compose-created network?
- How would you separate safe committed defaults from environment-specific or sensitive settings?

### Q10.3 [M–S] — Configuration and Overrides

**How does Compose combine configuration from multiple files and environment sources, and how would you inspect the resulting model?**

- How can interpolation or precedence rules cause a configuration to differ from what a developer expects?
- What would you check before applying an override to production?

### Q10.4 [S] — Startup Dependencies

**Does `depends_on` by itself guarantee that a dependency is ready to accept requests? Explain the distinction between startup order and readiness.**

- How can a Compose health check and `condition: service_healthy` help where supported by the Compose implementation?
- Why should an application still retry transient dependency failures after startup?

### Q10.5 [S] (Scenario) — API Starts Before Database Is Ready

**Scenario:** The API and database start together, but the API fails because the database process is running before it can accept connections.

**Question:** How would you fix startup coordination and make the API resilient to dependency restarts?

- What should the database health check actually test?
- How would you prevent a one-time startup dependency from becoming a permanent runtime assumption?

### Q10.6 [S] — Compose Lifecycle and Profiles

**How would you start, stop, rebuild, and inspect a multi-service Compose application without unnecessarily recreating unrelated services?**

- When would profiles or additional Compose files improve separation between development, testing, and production?
- How would you avoid destructive volume or container cleanup during normal developer workflows?

### Q10.7 [L] — Compose in Production

**Under what conditions is Compose a reasonable production deployment mechanism, and when would a scheduler or managed platform be more appropriate?**

- Evaluate single-host failure, placement, scaling, service discovery, rollout, secrets, monitoring, and operational ownership.
- What explicit constraints would you document if choosing a single-host Compose deployment?

---

## 11. Dockerfile Design & Multi-Stage Builds

### Q11.1 [S] — Multi-Stage Builds

**How do multi-stage builds separate build-time dependencies from runtime artifacts, and what does `COPY --from` accomplish?**

- Which files must cross from the build stage to the final stage, and which should remain behind?
- How would you keep the final image minimal without omitting native libraries or runtime assets?

### Q11.2 [S] — Dependency-Aware Layer Ordering

**How would you order Dockerfile instructions to make dependency restore and compilation cacheable without making builds incorrect?**

- Which project files and dependency metadata must be copied before restoring a .NET solution?
- How do lock files, central package management, generated files, and source changes affect cache correctness?

### Q11.3 [S] — Base Image and Dependency Pinning

**What should be pinned for reproducible builds, and how would you balance exact digest pinning with timely security updates?**

- How do a major/minor image tag, a patch tag, and a digest differ?
- What automated process should discover and roll out updated base images?

### Q11.4 [S] — Build-Time Secrets

**How should a build access a private package feed or source repository without embedding credentials into image layers?**

- Why can `ARG`, `ENV`, copied credential files, or logging still expose secrets?
- How do BuildKit secret and SSH mounts reduce exposure, and what can they not protect against if the build command itself is malicious?

### Q11.5 [S] — Minimal Runtime Images

**How do you decide whether to use a standard, slim, chiseled, distroless, or otherwise minimal runtime image?**

- Consider CVE exposure, native dependencies, globalization, shell/tool availability, compatibility, and incident diagnostics.
- How would you provide approved debugging options without permanently adding unnecessary tools to every production image?

### Q11.6 [S] (Scenario) — Critical Base-Image Vulnerability

**Scenario:** A scanner reports a critical vulnerability in a base image, although no known vulnerability is reported in the application's direct packages.

**Question:** How would you establish exposure, obtain or build a patched image, test compatibility, and roll out the updated artifact?

- How would you prioritize the finding if no fixed upstream image is available?
- What evidence and exception criteria should be recorded when remediation cannot be immediate?

### Q11.7 [L] (Scenario) — Production Dockerfile Standard

**Scenario:** Several teams maintain Dockerfiles with inconsistent security, build performance, and runtime behavior.

**Question:** What reference pattern and automated checks would you introduce, and how would you handle justified exceptions?

- Which decisions belong in a reusable base or template versus each application's Dockerfile?
- How would you measure adoption, image health, build time, and developer friction?

---

## 12. .NET Container Images

### Q12.1 [S] — SDK and Runtime Images

**What is the difference between a .NET SDK image, an ASP.NET Core runtime image, and a .NET runtime image?**

- Which image should be used for compilation, and which should usually be used to host a framework-dependent application?
- How do application type, target framework, native dependencies, and deployment mode affect base-image choice?

### Q12.2 [S] — Restore, Build, and Publish

**What do `dotnet restore`, `dotnet build`, and `dotnet publish` do, and which outputs should be transferred to a runtime image?**

- How do framework-dependent and self-contained publishing differ?
- How would you avoid accidentally shipping source, intermediate output, or the SDK in the production stage?

### Q12.3 [S] — Restore Caching in a Solution

**How would you structure a Dockerfile for a .NET solution with several projects so dependency restore is reused when application source changes?**

- Which `.csproj`, solution, `Directory.Build.*`, `Directory.Packages.props`, `NuGet.config`, and lock files may influence restore?
- How would you test that the build remains correct when a referenced project or central dependency file changes?

### Q12.4 [S] — ASP.NET Core Listening Ports

**How do the application's Kestrel configuration, environment variables, Docker port publishing, and the host firewall interact to determine whether an ASP.NET Core endpoint is reachable?**

- What changed in the official Linux .NET container images beginning with .NET 8 regarding the default HTTP port and non-root capability?
- How can explicitly setting a loopback URL override otherwise suitable container defaults?

### Q12.5 [S] — Runtime Configuration and Secrets

**How should a containerized .NET application receive environment-specific configuration and runtime secrets?**

- How do environment variables, mounted files, external secret stores, and the .NET configuration provider system interact?
- How would you avoid logging secrets or baking environment-specific settings into the image?

### Q12.6 [S] — Non-Root Execution

**How would you run an ASP.NET Core container as a non-root user, and what filesystem or port assumptions must be checked?**

- How do official .NET image defaults vary by image type and tag, and how would you verify the effective user?
- Which paths may need to be writable for temporary files, certificates, or application state?

### Q12.7 [S] — Memory Limits and the .NET GC

**How can container memory limits affect the .NET garbage collector, and how would you investigate memory-related termination after containerization?**

- How would you distinguish managed-heap growth from native allocations, memory-mapped files, thread stacks, and other process memory?
- Which GC settings would you test only after collecting runtime and container evidence?

### Q12.8 [S] — Data Protection Keys

**When does an ASP.NET Core application need persistent Data Protection keys across container replacements or replicas?**

- What user-visible failures can occur when key storage is ephemeral or replicas do not share the required key ring?
- How would you protect the persisted keys and plan key access across environments?

### Q12.9 [L] (Scenario) — Standardizing .NET Images

**Scenario:** A platform hosts many .NET APIs with different target frameworks, native dependencies, diagnostic needs, and security requirements.

**Question:** How would you define supported base-image families, patching, non-root defaults, health checks, diagnostics, and exceptions?

- How would you validate compatibility when base images or runtime patches change?
- Which measures would show that the standard improves security and operational consistency?

---

## 13. Advanced Networking

### Q13.1 [S] — Network Drivers and Boundaries

**When would you choose bridge, host, or `none` networking for a standalone Docker container, and what isolation or portability trade-offs follow?**

- How does host networking change the meaning of loopback and port publishing?
- Which aspects behave differently across Linux, Docker Desktop, and rootless configurations?

### Q13.2 [S] — NAT and Published Ports

**How does Docker make a container port reachable through a published host port, and what role can NAT or host firewall rules play?**

- Why may the implementation differ by platform or networking backend?
- How would you test the effective exposure rather than relying on `EXPOSE` metadata alone?

### Q13.3 [S] — Binding to Interfaces

**What is the difference between listening on `127.0.0.1`, a specific interface address, and `0.0.0.0` inside a container?**

- Why can a service be healthy from inside the container but unreachable from outside it?
- What are the exposure implications of publishing a port on all host interfaces versus loopback only?

### Q13.4 [S] — Reaching Host Services

**How can a container access a service running on the host, and what assumptions vary between Linux and Docker Desktop?**

- Why should a solution not hard-code a dynamically assigned bridge gateway as a universal answer?
- How would you limit host-service exposure to the intended clients?

### Q13.5 [S] (Scenario) — DNS Works Intermittently

**Scenario:** A containerized service intermittently fails to resolve a peer service by name, while connections to a recently observed IP address succeed.

**Question:** How would you investigate network membership, service aliases, DNS behavior, replacement lifecycle, and client connection handling?

- Which observations would distinguish transient DNS issues from stale application-level caching?
- How would you test name resolution after the peer is recreated?

### Q13.6 [S] (Scenario) — TLS or Proxy Works Only on Host

**Scenario:** HTTPS requests work from the host but fail inside a container with certificate-chain, proxy, or timeout errors.

**Question:** How would you isolate trust-store, proxy configuration, DNS, MTU, and egress-policy causes?

- Which diagnostics would you run from the failing container context?
- Which fixes would you reject because they suppress certificate validation or weaken egress controls?

### Q13.7 [L] — Enterprise Networking Standards

**How would you define reusable network patterns and guardrails for teams running containers on shared hosts?**

- Which requirements concern single-host Docker networking, and which need an orchestrator or external network platform?
- How would exceptions be assessed, documented, and periodically reviewed?

---

## 14. Advanced Storage & Stateful Workloads

### Q14.1 [S] — Overlay Filesystems

**How does an overlay filesystem provide a container's merged root filesystem, and what is copy-on-write behavior?**

- What are the consequences for file-heavy workloads and container writable-layer size?
- Why should storage-driver behavior and performance assumptions be verified on the actual host platform?

### Q14.2 [S] — Volumes, Drivers, and `tmpfs`

**What storage problems do Docker volumes and volume drivers solve, and when is a `tmpfs` mount more appropriate?**

- How do local volumes differ from remote or plugin-backed storage in availability and failure modes?
- What happens to `tmpfs` data when the container stops or is removed?

### Q14.3 [S] (Scenario) — Critical Data in a Named Volume

**Scenario:** A database container must be replaced, and its data resides in a named volume.

**Question:** How would you preserve the data, validate a backup, restore to a replacement, and avoid corrupting a live database during file-level copying?

- What application-consistent backup or database-native mechanism is appropriate?
- How would you verify recoverability and document the recovery time and data-loss objectives?

### Q14.4 [S] (Scenario) — Single-Host Stateful Production Service

**Scenario:** A critical database runs in Docker Compose on a single host with a named volume and a restart policy.

**Question:** Which risks remain for host failure, disk failure, data corruption, backup, upgrade, and recovery, and how would you address them?

- What does a restart policy recover from, and what does it not recover from?
- When would an external managed database or a different stateful platform be preferable?

### Q14.5 [L] — Stateful Workload Placement

**How would you choose between an in-container stateful service, a host-managed service, and an external managed data service?**

- Consider data locality, durability, latency, failover, patching, backup ownership, licensing, and operator skills.
- How would you test host-loss recovery and data migration before production adoption?

### Q14.6 [A] — Storage Governance

**What minimum storage, retention, encryption, backup, and recovery standards should a container platform require without prescribing every team's database design?**

- How would you handle workloads with regulatory retention or recovery obligations?
- Which periodic recovery exercises and audit evidence would be mandatory?

---

## 15. Health Checks, Lifecycle & Resource Management

### Q15.1 [S] — Health Checks

**How does a Docker health check work, and what does the `healthy` or `unhealthy` status tell an operator?**

- How do interval, timeout, retries, and start period affect the result?
- Does Docker's health status automatically restart an unhealthy container in every setup?

### Q15.2 [S] — Readiness and Liveness

**How do application readiness and liveness differ from a Docker health check, and when should those concepts be separated?**

- What should a check verify without becoming an expensive or fragile dependency probe?
- How can a check that fails during startup or a temporary downstream outage create a feedback loop?

### Q15.3 [S] — Restart Policies

**How do Docker restart policies differ, and how do they interact with normal process exit, manual stop, and daemon restart?**

- Why is a restart policy not a substitute for application retry logic, health monitoring, or orchestration?
- How would you verify the effective policy on the running container?

### Q15.4 [S] — Memory Limits and OOM

**What happens when a container exceeds its memory limit, and how would you distinguish a kernel OOM kill from an application-managed out-of-memory failure?**

- Which container, cgroup, host, and runtime metrics would you collect?
- How would you account for native memory and diagnostic overhead when sizing the limit?

### Q15.5 [S] — CPU Quotas and Shares

**How do CPU quotas, CPU shares/weights, and CPU affinity differ in the resource controls available through Docker on Linux?**

- Why can a service be throttled despite low average host CPU utilization?
- Which throttling and latency metrics would you compare before changing limits?

### Q15.6 [S] — Process and Other Limits

**Which process-count, file-descriptor, and other operating-system limits can affect a containerized service?**

- How would you investigate process exhaustion or failures to open files?
- Which limits are Docker settings, and which also depend on host and kernel configuration?

### Q15.7 [S] (Scenario) — Health Check Causes a Restart Loop

**Scenario:** A container begins restarting after a health check is added.

**Question:** How would you determine whether the check is misconfigured, too aggressive, incompatible with the image, or correctly exposing an unhealthy application?

- What would logs, health-check history, startup timing, and direct endpoint tests show?
- How would you validate the revised thresholds under both startup and degraded conditions?

### Q15.8 [S] (Scenario) — CPU Throttling

**Scenario:** An API has rising latency and CPU throttling, even though average host CPU utilization is low.

**Question:** How would you evaluate the container's quota, scheduling behavior, workload profile, and relevant cgroup metrics?

- How would you distinguish a restrictive quota from an application bottleneck?
- What controlled load test would justify a limit change?

### Q15.9 [S] (Scenario) — Disk Exhaustion

**Scenario:** Docker reports “no space left on device,” although the application has little business data.

**Question:** How would you locate usage across image layers, writable layers, volumes, logs, temporary files, and build cache before freeing space?

- Which data is safe to prune, and which deletion could destroy application state?
- How would you add alerts and retention controls to prevent recurrence?

### Q15.10 [L] — Resource Sizing

**How would you establish CPU, memory, process, and disk limits for a production workload?**

- What load tests, production measurements, safety margins, and failure tests would guide the initial limits?
- How would you detect when a workload's demand or risk profile changes over time?

---

## 16. Logging & Diagnostics

### Q16.1 [M–S] — Standard Streams and Logging Drivers

**How do stdout, stderr, and Docker logging drivers affect the collection and availability of container logs?**

- What operational differences arise between blocking and non-blocking logging delivery where supported?
- Why should applications avoid relying on local container logs as their only durable incident record?

### Q16.2 [S] — Log Rotation and Retention

**How would you prevent container logs from exhausting host disk space while preserving enough evidence for incident response?**

- What should be configured at the application, Docker logging, and centralized collection layers?
- How would you test behavior when the logging destination becomes slow or unavailable?

### Q16.3 [S] — Exit Codes and Runtime Inspection

**How do process exit codes, container state, logs, and runtime inspection complement one another during diagnosis?**

- Which information should be captured before a container is removed?
- Why should a particular exit code be treated as evidence rather than a complete explanation of root cause?

### Q16.4 [S] — Resource Diagnostics

**How would you combine `docker stats`, host metrics, process inspection, and application telemetry to investigate performance degradation?**

- Which symptoms require time-series data rather than a single snapshot?
- How would you correlate container identity and image digest with application-level telemetry?

### Q16.5 [L] — Platform Observability

**Which logging, metrics, and diagnostic capabilities should be common across containerized services, and how would you control their operational cost?**

- Consider correlation IDs, structured logs, redaction, retention, access control, and cardinality.
- Which measures would show better incident resolution rather than merely more telemetry?

---

## 17. Container Security Basics

### Q17.1 [S] — Base-Image Trust

**How would you choose and verify a trusted base image for production?**

- Consider publisher identity, provenance, maintenance status, supported variants, vulnerability data, and update cadence.
- How would you distinguish an image being small from an image being trustworthy?

### Q17.2 [S] — Non-Root and Least Privilege

**How do non-root execution, file permissions, Linux capabilities, and read-only filesystem settings reduce risk?**

- What application behavior can break when write access is removed?
- How would you grant one required capability or writable path without switching the whole container to privileged mode?

### Q17.3 [S] — Secrets at Build and Runtime

**How should build-time credentials and runtime application secrets be supplied, rotated, and audited?**

- Why can image layers, build logs, environment inspection, crash dumps, and application logs all become exposure paths?
- Which protections differ between a BuildKit secret mount and a runtime secret-management mechanism?

### Q17.4 [S] — Vulnerability Scanning

**What can image vulnerability scanning tell you, and what security risks does it not detect?**

- How do severity, exploitability, reachability, fix availability, and deployment exposure influence remediation priority?
- How would you handle false positives and vulnerabilities without an available fix?

### Q17.5 [S] — Docker Socket Access

**Why is mounting the Docker socket into an application container a significant security risk?**

- Which host-level operations could a compromised application perform through a powerful daemon API?
- What alternative architecture would you use if the application needs to request container creation?

### Q17.6 [S] — Isolation Controls

**What roles do seccomp, AppArmor or SELinux, Linux capabilities, namespaces, cgroups, and user namespaces play in container security?**

- Which are primarily defense-in-depth controls rather than complete tenant-isolation guarantees?
- How would you verify that expected profiles are active on the actual runtime host?

### Q17.7 [S] (Scenario) — Privileged Mode Requested

**Scenario:** A service requests `--privileged` to access one host resource or kernel capability.

**Question:** How would you identify the minimum required permissions and assess whether the workload belongs in a container at all?

- What would you test with a reduced capability set, device access, or narrower mount permissions?
- What approval and monitoring would be required if elevated privileges were unavoidable?

### Q17.8 [S] (Scenario) — Shared-Host Tenancy

**Scenario:** Containers from multiple teams with different trust levels run on the same hosts.

**Question:** How would you assess whether ordinary container isolation is adequate or whether stronger boundaries or dedicated hosts are required?

- Consider daemon access, kernel attack surface, workload privilege, secrets, resource exhaustion, and threat model.
- How would you validate isolation assumptions and respond to a container escape or host compromise?

### Q17.9 [L] — Security Baseline

**What security baseline would you enforce for production containers, and how would you handle documented exceptions?**

- Which controls belong in the Dockerfile, runtime configuration, CI policy, registry, and host configuration?
- How would you measure effective risk reduction rather than only policy pass rates?

---

## 18. Development Workflow

### Q18.1 [M] — Source Mounts and Hot Reload

**How do source bind mounts and hot reload improve inner-loop development, and what differs from a production image workflow?**

- What file-watching, permission, filesystem-performance, or platform issues can make hot reload unreliable?
- How would you prevent development-only tools and mounts from leaking into production?

### Q18.2 [M–S] — Local Dependencies

**How would you create a repeatable local environment for an API and its dependencies using Compose?**

- Which dependencies should run locally, be mocked, or be shared remotely?
- How would you manage test data, port collisions, secrets, and environment cleanup?

### Q18.3 [S] (Scenario) — Production Parity Versus Productivity

**Scenario:** A production system has dozens of services, while developers need a fast local startup and reliable tests.

**Question:** How would you decide which services to run locally and which to simulate or share?

- What risks arise from excessive local simulation or attempts to reproduce the entire production platform?
- How would you measure setup time, test fidelity, and developer feedback-cycle duration?

### Q18.4 [S] — Build and Run Separation

**How would you maintain separate development and production container workflows without duplicating the entire Dockerfile or creating inconsistent artifacts?**

- When are named stages, Compose overrides, and development targets useful?
- How would you ensure that production validation tests the same artifact that will be deployed?

### Q18.5 [L] — Developer Experience Standards

**Which container development conventions should be shared across teams, and how would you keep them adaptable to different tools and workloads?**

- Consider onboarding, secrets, debugging, build speed, local data, dependency versions, and cleanup.
- How would you gather evidence that a standard saves time rather than shifting work to developers?

---

## 19. CI/CD & Container Pipelines

### Q19.1 [S] — Pipeline Stages

**What stages should a production container pipeline include from source checkout through deployment?**

- Where would you place tests, static analysis, dependency and image scanning, SBOM generation, signing, and policy checks?
- Which checks should block release, and how should time-sensitive exceptions be recorded?

### Q19.2 [S] — Immutable Artifacts

**How would you build an image once and promote that exact artifact through multiple environments?**

- How do immutable identifiers, deployment manifests, environment configuration, signatures, and provenance support traceability?
- How would you demonstrate which exact image digest is running in an environment?

### Q19.3 [S] — Pipeline Credentials

**How would you authenticate CI agents to registries and private package feeds while minimizing credential exposure?**

- What is the difference between a short-lived workload identity and a static long-lived secret?
- How would you scope permissions and avoid exposing credentials to untrusted pull-request code?

### Q19.4 [S] (Scenario) — Slow Ephemeral CI Builds

**Scenario:** Container builds are a major part of pipeline time, and agents do not retain local cache between jobs.

**Question:** How would you profile the build and determine whether layer ordering, remote cache, parallelism, registry bandwidth, or runner capacity is the main constraint?

- Which before-and-after metrics would you record?
- How would you ensure cache use cannot cross trust boundaries or silently compromise build correctness?

### Q19.5 [L] — Delivery Safety

**How would you design container delivery to support progressive rollout, fast rollback, vulnerability remediation, and auditable approval?**

- Which responsibilities belong to image construction, artifact promotion, and deployment orchestration?
- How would you avoid rebuilding an image just to change a deployment-time setting?

### Q19.6 [A] — Pipeline Governance

**How would you govern pipeline security and reliability across many repositories without forcing every service through an identical implementation?**

- What should be mandatory, reusable, observable, and overridable?
- Which lead-time, failure, vulnerability-remediation, and rollback metrics would guide investment?

---

## 20. Container Internals

### Q20.1 [S] — Namespaces and Cgroups

**How do Linux namespaces and cgroups contribute to container isolation and resource control, and what do they not guarantee?**

- Which namespaces are commonly involved in process, network, mount, and user isolation?
- How could host-kernel vulnerabilities or excessive privileges weaken the intended boundary?

### Q20.2 [S] — Image Filesystem and Writable Layer

**How does a layered image become a container root filesystem, and what happens when a running container modifies a file inherited from a lower layer?**

- What is copy-on-write, and why can deleting a file in a later image layer fail to remove the bytes from the earlier layer?
- Why do storage-driver implementation details vary by platform and configuration?

### Q20.3 [S] — OCI Image and Runtime

**How do an OCI image manifest, configuration, layers, and runtime specification fit together when creating a container?**

- Which metadata chooses a platform-specific image from a multi-platform index?
- What is the difference between a portable image artifact and the host-specific runtime configuration?

### Q20.4 [S] — Containerd and Low-Level Runtimes

**What problem does `containerd` solve, and how does a low-level OCI runtime participate in starting a container?**

- How would you diagnose a failure that happens before the application process starts?
- Which details should be treated as implementation- or version-dependent?

### Q20.5 [S] (Scenario) — `exec format error`

**Scenario:** An image builds on a developer's machine but fails in CI or on another host with `exec format error`.

**Question:** How would you verify the image's operating system and CPU architecture, inspect the executable format, and determine whether the issue is a platform mismatch or an invalid entrypoint artifact?

- How would you reproduce the issue on the intended target architecture?
- What should change in the build and release validation process?

### Q20.6 [A] — Internals and Engineering Decisions

**Which container internals are important enough to influence design decisions about performance, security, portability, and debugging?**

- Which assumptions would you validate on the target runtime rather than treat as universal behavior?
- How would you document implementation-sensitive decisions so they can be revisited after upgrades?

---

## 21. BuildKit & Build Performance

### Q21.1 [S] — BuildKit

**What is BuildKit, and which capabilities does it provide beyond a basic sequential view of Dockerfile execution?**

- How do its build graph, concurrency, cache, and frontend concepts affect the build process?
- Which capabilities require explicit Dockerfile syntax or builder configuration?

### Q21.2 [S] — Cache Mounts and External Cache

**How do cache mounts differ from ordinary image layers and external build cache?**

- When can a package-manager cache accelerate repeated builds even if the layer itself is rebuilt?
- How would you decide whether registry-backed cache is useful for the team's CI topology?

### Q21.3 [S] — Build Secrets and SSH Mounts

**How do BuildKit secret mounts and SSH mounts expose credentials to selected build steps without storing them as ordinary image-layer content?**

- What risks remain if a build command copies or logs the secret?
- How would you scope access to secrets for untrusted source changes?

### Q21.4 [S] — Build Graph and Targets

**How do named stages and build targets help organize a multi-stage build?**

- How can independent stages run in parallel, and what dependencies prevent parallel execution?
- How would you separate test, publish, debug, and final-runtime targets without introducing inconsistent artifacts?

### Q21.5 [S] — Reproducibility

**What makes a container build reproducible, and how is that different from merely building successfully twice?**

- Consider pinned inputs, timestamps, network dependencies, package feeds, build arguments, and generated metadata.
- How would you evaluate whether bit-for-bit reproducibility is required for a given delivery pipeline?

### Q21.6 [S] (Scenario) — Cache Is Slow or Ineffective

**Scenario:** BuildKit is enabled, but CI builds remain slow and logs show frequent cache misses.

**Question:** How would you inspect cache keys, changed inputs, build context, stage dependencies, cache transfer, and registry performance before making changes?

- How would you identify whether the bottleneck is restore, compilation, image export, or cache transfer?
- What controlled experiment would tell you if the optimization worked?

### Q21.7 [L] — Build Platform Standard

**How would you standardize BuildKit use across teams while preserving support for unusual build graphs and dependency requirements?**

- What should be standardized about builders, cache isolation, secrets, provenance, and supported Dockerfile syntax?
- Which metrics and supply-chain controls should govern exceptions?

---

## 22. Multi-Platform Images

### Q22.1 [S] — Manifests and Image Indexes

**What is the difference between an image manifest and a multi-platform image index?**

- How does a client select the variant matching its operating system and architecture?
- Why does using the same image tag not imply that every host downloads identical filesystem layers?

### Q22.2 [S] — `buildx` and Build Strategies

**How does `docker buildx` support multi-platform builds, and how do emulation, multiple native builders, and cross-compilation differ?**

- Which workload characteristics make emulation especially slow?
- How would you choose a build strategy for native dependencies or architecture-sensitive tests?

### Q22.3 [S] — Architecture Compatibility

**What can cause an executable or image to work on AMD64 but fail on ARM64, or vice versa?**

- Consider native libraries, executable format, base-image availability, CPU instructions, and hard-coded architecture assumptions.
- How would you validate all supported targets rather than trusting successful image publication?

### Q22.4 [S] (Scenario) — Supporting AMD64 and ARM64

**Scenario:** A service must run on both `linux/amd64` and `linux/arm64` hosts, but the current build pipeline targets only the runner's default architecture.

**Question:** How would you build, publish, test, and verify a multi-platform artifact?

- How would you ensure the release index contains the intended variants and that deployments use the correct digest/index?
- Which tests must execute natively on each target architecture?

### Q22.5 [L] — Multi-Platform Governance

**How would you decide which architectures to support and maintain that commitment over time?**

- Consider demand, image availability, native dependencies, build cost, testing coverage, and incident-response capability.
- What evidence would justify dropping a platform or investing in native build infrastructure?

---

## 23. Supply-Chain Security & Image Governance

### Q23.1 [S] — SBOM

**What is a Software Bill of Materials (SBOM), what should it describe for a container image, and how would it be used operationally?**

- How can the SBOM help identify affected artifacts when a dependency vulnerability is announced?
- What are its limitations when components are missing, misidentified, or not runtime-reachable?

### Q23.2 [S] — Signing, Provenance, and Verification

**What do image signing and build provenance establish, and how should a deployment system verify them?**

- What identities and trusted build processes should be represented in the evidence?
- Why does signing an artifact not by itself prove that the source or build process was trustworthy?

### Q23.3 [S] — Vulnerability Triage

**How would you prioritize and remediate image vulnerabilities across base operating-system packages, language dependencies, and application components?**

- How do exploitability, reachability, available fixes, exposure, and operational impact alter priority?
- How would you track a vulnerability when an image has been built but has not yet been deployed?

### Q23.4 [S] — Deterministic and Auditable Builds

**How do deterministic builds, reproducible builds, provenance, and auditability differ?**

- Which inputs and build records must be retained to explain how an image was produced?
- How would you investigate two builds from the same source that yield different artifacts?

### Q23.5 [S] — Base-Image Inventory and Patching

**How would you maintain a trusted base-image inventory and a defensible patch-and-rebuild cadence?**

- How would you know which services are affected by an upstream image update?
- How would you handle end-of-life images, delayed fixes, and emergency patch releases?

### Q23.6 [S] (Scenario) — Secret Leaked into an Image

**Scenario:** A credential was supplied as a build argument and written into a file in an image layer.

**Question:** How would you contain the exposure, rotate the credential, rebuild the image safely, and prevent affected artifacts from being deployed again?

- Why is deleting the file in a later layer insufficient to remove the earlier layer's content?
- Which registries, caches, logs, and downstream artifacts would need to be assessed?

### Q23.7 [L] (Scenario) — Untrusted Public Base Images

**Scenario:** Teams select arbitrary public base images, and no one can reliably identify the publisher, patch status, or build provenance of production artifacts.

**Question:** How would you establish an approved-image policy, exception process, and migration path without breaking delivery?

- Which controls belong in developer tooling, CI, registries, and deployment policy?
- How would you measure the reduction of unsupported images and time-to-remediation?

### Q23.8 [A] — Enterprise Supply-Chain Governance

**How would you govern image provenance, signing, SBOMs, vulnerability remediation, retention, and exception handling across multiple teams and registries?**

- Which evidence should be required at release time and again at deployment time?
- How would you respond if signing keys, the build system, or a trusted base image were compromised?

---

## 24. Runtime Hardening

### Q24.1 [S] — Capabilities and System Calls

**How would you reduce Linux capabilities and restrict system calls for a containerized workload?**

- What is the purpose of `no-new-privileges`, and how does it complement other controls?
- How would you derive a practical profile without breaking normal runtime behavior?

### Q24.2 [S] — Seccomp and Mandatory Access Controls

**How do seccomp and controls such as AppArmor or SELinux differ, and how do they complement namespaces and capabilities?**

- How would you investigate a permission-denied failure that appears only under the hardened profile?
- How would you test and roll out profile changes without broadly disabling controls?

### Q24.3 [S] — Rootless Docker and User Namespaces

**How does rootless Docker differ from running a rootful daemon with user-namespace remapping?**

- Which daemon and container privileges are reduced by each approach?
- What networking, storage, port-binding, capability, and operational limitations would you verify for the target environment?

### Q24.4 [S] — Read-Only Root Filesystem

**What does a read-only root filesystem protect against, and how should an application handle required writable paths?**

- When would writable temporary storage or dedicated mounts be necessary?
- How would you test that the service does not silently rely on writes to its root filesystem?

### Q24.5 [S] — Workload Identity

**Why is short-lived workload identity generally preferable to long-lived static credentials for a containerized workload?**

- How should identity, authorization scope, rotation, and audit records be handled?
- What is the difference between providing an identity to the container and granting it permission to use a resource?

### Q24.6 [S] — Runtime Policy and Incident Response

**How would runtime policy detect or prevent dangerous container settings, and what should happen when a deployed image is later found to be compromised?**

- Consider privileged mode, host mounts, Docker socket access, host networking, user identity, and unapproved images.
- How would you contain the workload, preserve evidence, revoke credentials, and verify that replacement artifacts are trusted?

### Q24.7 [L/A] (Scenario) — Exception for Elevated Privileges

**Scenario:** A legacy workload cannot operate under the platform's default runtime-hardening profile and its team requests a broad exception.

**Question:** How would you assess necessity, find a narrower alternative, approve any residual risk, and set conditions for removing the exception?

- What evidence and compensating controls would be required?
- How would you test the exception periodically and prevent it from becoming permanent by default?

---

## 25. .NET Diagnostics in Containers

### Q25.1 [S] — Runtime Metrics and Traces

**How would you collect .NET runtime counters and traces from an application running in a container?**

- Which permissions, diagnostic sockets, tooling, and runtime settings affect collection?
- How would you limit diagnostic overhead and protect the data from unauthorized access?

### Q25.2 [S] — Memory Dumps

**How would you capture and analyze a .NET process dump from a container when investigating memory growth or a crash?**

- What disk-space, process-permission, architecture, symbol, and sensitive-data concerns must be considered?
- How would you collect evidence without making an already unhealthy service worse?

### Q25.3 [S] — Minimal Images and Diagnostics

**How would you diagnose a production container built from a minimal image that lacks a shell or common debugging utilities?**

- How can a separate diagnostic container or approved ephemeral tooling help, and what access risks do they introduce?
- Which signals should be available through logs, metrics, traces, and host-level observation without interactive access?

### Q25.4 [S] — Thread-Pool Starvation

**How would you investigate .NET thread-pool starvation in a containerized service?**

- Which counters, traces, stack information, latency signals, and blocking patterns would you examine?
- How would you distinguish thread-pool starvation from CPU throttling, lock contention, and slow downstream dependencies?

### Q25.5 [L] — Diagnostics Standard

**What .NET diagnostic capabilities and access controls should be standardized across a container platform?**

- How would you balance incident response needs against least privilege and sensitive dump contents?
- What operational exercise would prove that responders can actually collect and interpret evidence during an incident?

---

## 26. Production Troubleshooting

### Q26.1 [S] — Triage by Failure Boundary

**How would you systematically distinguish image-build, container-configuration, runtime, host, network, storage, and application faults?**

- What is your first-pass evidence checklist before restarting or replacing anything?
- How would you use the exact deployed image digest and effective configuration to reproduce the failure?

### Q26.2 [S] — Exit and Restart Loop

**How would you diagnose a container that exits repeatedly or remains running but stops serving requests?**

- How would you combine exit code, command, logs, health status, restart policy, resource metrics, and application telemetry?
- What would you check before changing the entrypoint or restart policy?

### Q26.3 [S] — Network and DNS Failure

**How would you investigate a container that cannot reach a peer by service name, address, or published host port?**

- How would you separate name resolution, routing, port mapping, listener binding, firewall, and application readiness issues?
- How would you run tests from the same network context as the failing process?

### Q26.4 [S] — Storage and Permission Failure

**How would you diagnose failed writes, unexpected empty directories, or slow I/O involving container mounts?**

- What would you check about the mount source, destination, ownership, volume identity, filesystem, and container recreation?
- How would you protect data while testing a repair?

### Q26.5 [S] — Resource Pressure

**How would you diagnose a process killed without an application exception, rising latency under low host CPU use, or disk exhaustion on a Docker host?**

- Which cgroup, kernel, Docker, runtime, and application metrics would confirm or eliminate each hypothesis?
- How would you avoid treating correlation as proof of root cause?

### Q26.6 [S] — Image and Certificate Failure

**How would you diagnose `exec format error`, missing shared libraries, or certificate trust errors that appear only after deployment?**

- How would you verify architecture, base-image variant, native dependencies, trust store, proxy configuration, and artifact digest?
- What must be reproduced in a controlled environment before changing the production image?

### Q26.7 [S] — Preserve Evidence

**What evidence should be captured before a failing container is restarted, recreated, or removed?**

- Consider inspection output, health history, logs, image digest, effective configuration, mount details, resource metrics, and host events.
- How would you retain sensitive evidence securely and consistently across incidents?

### Q26.8 [L] (Scenario) — Leading a Production Investigation

**Scenario:** Several services degrade simultaneously after a deployment, and different teams suspect the image, the network, and a shared dependency.

**Question:** How would you organize the investigation, define hypotheses, assign owners, communicate uncertainty, and decide whether to roll back?

- What evidence would distinguish a common platform fault from several local application faults?
- Which incident timeline, decision log, and follow-up actions would you capture?

---

## 27. Containerization Strategy & Platform Boundaries

### Q27.1 [S] — Workload Suitability

**Which workload characteristics make containers a strong fit, and which may favor a VM, a managed service, or serverless execution?**

- Consider OS and kernel dependencies, hardware access, startup behavior, state, security boundaries, licensing, and operational skills.
- What measurable workload evidence would you gather before deciding?

### Q27.2 [S] — Windows-Only Legacy Workloads

**How would you evaluate containerization options for a legacy .NET Framework application that depends on Windows-only components?**

- When are Windows containers feasible, and when do compatibility, host-version, dependency, or operations constraints favor a VM or modernization?
- How would you sequence the decision to avoid a high-risk “lift and shift” that provides little operational value?

### Q27.3 [S] — Container Boundaries

**What should determine whether a process belongs in its own container or shares a container with related processes?**

- Consider independent lifecycle, scaling, security, deployment, resource isolation, and operational ownership.
- Why is a blanket rule that every process must have its own container too simplistic?

### Q27.4 [S] — Docker, Compose, and Orchestration

**Which responsibilities belong to Docker Engine, Docker Compose, and a multi-host orchestrator, and where are their boundaries?**

- Which capabilities does a single-host Compose deployment not inherently provide for high availability and multi-host scheduling?
- Under what constraints can Compose remain a reasonable production option?

### Q27.5 [S] — Statelessness and External State

**Why are stateless application containers often easier to scale and replace, and what does that imply for sessions, files, configuration, and durable state?**

- What external dependencies must be designed for availability and recovery?
- Which state cannot simply be moved to shared storage without considering consistency or concurrency?

### Q27.6 [L] (Scenario) — Platform Inconsistency

**Scenario:** Hundreds of containers run on several hosts, but image availability, networking, logging, storage, and operational access differ between teams.

**Question:** How would you define platform boundaries and a migration roadmap that improves consistency without forcing an immediate all-at-once rewrite?

- Which capabilities should be delivered as a reusable platform service or paved path?
- How would you prioritize migration by risk, service criticality, and measurable operational pain?

### Q27.7 [A] — Enterprise Container Strategy

**How would you govern container adoption across teams with different workloads, skills, regulatory obligations, and existing infrastructure?**

- Which standards should be mandatory, which are recommendations, and how should exceptions be retired?
- How would you measure outcomes such as recovery time, deployment frequency, patch latency, cost, and developer effort?

---

## 28. Code Reading & Debugging

For each snippet, identify what the configuration guarantees, what it does not guarantee, the likely failure modes, and the smallest safe correction. Treat these as focused review exercises; do not assume that a single snippet contains every relevant project or runtime setting.

### Q28.1 [S] (Code) — Missing Application Command

**What can you conclude from this Dockerfile, and what else would you inspect before predicting its runtime behavior?**

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app
COPY . /app
# No explicit ENTRYPOINT or CMD
```

- How would you inspect the base image's configured command and entrypoint?
- Which application artifacts and startup command would a deployable image need?

### Q28.2 [S] (Code) — Listener and Published Port Mismatch

**Why might this ASP.NET Core application be unreachable when run in a container, even if port 8080 is published?**

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:10.0
EXPOSE 8080
```

```csharp
// Part of Program.cs
app.Run("http://localhost:5000");
```

- How do loopback binding, the actual listening port, `EXPOSE`, and host port mapping differ?
- What would you change, and how would you verify the service from outside the container?

### Q28.3 [S] (Code) — Database on `localhost`

**Why might this connection string fail when the API and database run in separate Compose services?**

```csharp
var connectionString = "Server=localhost;Database=Orders;...";
```

- Which hostname should the API use on the shared Compose network?
- How would you separate configuration for local development, integration tests, and production?

### Q28.4 [S] (Code) — Startup Order Is Not Readiness

**What failure can occur with this Compose configuration, and what would make startup more reliable?**

```yaml
services:
  api:
    image: example/api:1.0
    depends_on:
      - db
  db:
    image: postgres:17
```

- What health check and dependency condition could coordinate startup where supported?
- Why should the API still handle connection failures after it has started?

### Q28.5 [S] (Code) — Secret in a Build Layer

**Why is this Dockerfile unsafe, and what remediation is required if the credential was already used?**

```dockerfile
ARG DB_PASSWORD
RUN printf 'password=%s\n' "$DB_PASSWORD" > /app/config
```

- Where might the value persist or be exposed beyond the final filesystem view?
- How would you use a build secret where appropriate, rotate the leaked credential, and rebuild from a clean artifact?

### Q28.6 [S] (Code) — Floating Base Tag

**What reproducibility and patch-management risks arise from this base-image reference?**

```dockerfile
FROM ubuntu:latest
```

- Which supported tag or digest strategy fits the release process?
- How would you continue receiving security updates without unintentionally changing the production artifact between deployments?

### Q28.7 [S] (Code) — Explicit Root User

**What is the security concern in this runtime configuration, and how would you verify the effective user and required file access?**

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app
COPY --chown=app:app ./publish/ .
USER root
ENTRYPOINT ["dotnet", "app.dll"]
```

- What is the practical effect of the explicit `USER root` instruction?
- How would you remove unnecessary privilege without breaking access to application files or required writable paths?

### Q28.8 [S] (Code) — Build Context and Copying Everything

**What risks and build inefficiencies can result from copying the entire repository without an intentional build context or `.dockerignore`?**

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY . .
RUN dotnet publish ./src/Api/Api.csproj -c Release -o /out
```

- Which files should usually be excluded, and which repository-level dependency files must remain available?
- How would you avoid accidentally including credentials, local artifacts, or unrelated projects?

### Q28.9 [S] (Code) — Restore Cache Invalidated by Source Changes

**Why may this build repeat dependency restore after ordinary source edits, and how would you restructure it for a multi-project solution?**

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY . .
RUN dotnet restore ./src/Api/Api.csproj
RUN dotnet publish ./src/Api/Api.csproj -c Release -o /out --no-restore
```

- Which project and central dependency files must be copied before `dotnet restore`?
- What build output would you use to confirm that the cache behaves as intended?

### Q28.10 [S] (Code) — SDK in the Runtime Image

**What are the runtime-image, attack-surface, and reproducibility concerns with this single-stage Dockerfile?**

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0
WORKDIR /app
COPY . .
RUN dotnet publish ./Api.csproj -c Release -o /app/publish
ENTRYPOINT ["dotnet", "/app/publish/Api.dll"]
```

- How would a multi-stage build separate compilation from the runtime image?
- Which runtime assets and native dependencies must be retained in the final stage?

### Q28.11 [S] (Code) — Shell-Form Entrypoint

**How can this entrypoint affect signal handling and argument processing on Linux?**

```dockerfile
ENTRYPOINT dotnet Api.dll
```

- How does it differ from exec form?
- If a wrapper script is needed, how would you ensure the application receives termination signals correctly?

### Q28.12 [S] (Code) — Named Volume Declaration

**Why might this Compose model be rejected, and what persistence responsibilities would remain even after the syntax is corrected?**

```yaml
services:
  db:
    image: postgres:17
    volumes:
      - db-data:/var/lib/postgresql/data
```

- What top-level declaration is required for a named volume in this model?
- How would you keep backup, restore, retention, and data migration separate from volume declaration?

### Q28.13 [S] (Code) — Database Port Exposure

**What does this port mapping expose, and how would you restrict it for a database used only by local development tools?**

```yaml
services:
  db:
    image: postgres:17
    ports:
      - "5432:5432"
```

- How does binding to a specific host interface differ from publishing on all interfaces?
- When should peer containers use the Compose network instead of the host-published port?

### Q28.14 [S] (Code) — Production Readiness Controls

**Which production-readiness controls are absent from this service definition, and which would you add only after considering the workload?**

```yaml
services:
  api:
    image: example/api:1.0
    ports:
      - "8080:8080"
```

- Consider health checks, resource limits, user identity, secrets, logging, restart behavior, and deployment-level monitoring.
- Which of these belong in Compose, the image, the application, or an external deployment platform?

### Q28.15 [S] (Code) — No Restart Policy

**What failure-recovery behavior should you expect from this service if its main process exits?**

```yaml
services:
  worker:
    image: example/worker:1.0
    # No restart policy configured
```

- What does the absence of a restart policy mean, and what does it not mean?
- How would you select and test a restart policy without masking a crash loop?

### Q28.16 [S] (Code) — Runtime Secret in Compose Environment

**What exposure risks arise from declaring a production secret directly in this Compose environment list?**

```yaml
services:
  api:
    image: example/api:1.0
    environment:
      DB_PASSWORD: "replace-me"
```

- Where could the value appear to users with access to configuration, inspection, logs, or source control?
- Which runtime secret mechanism is available in the chosen deployment environment, and what access controls protect it?

### Q28.17 [S] (Code) — Missing Artifact in Final Stage

**Why will this multi-stage image fail to run the application, and what should be copied into the final stage?**

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY . .
RUN dotnet publish ./Api.csproj -c Release -o /out

FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app
ENTRYPOINT ["dotnet", "Api.dll"]
```

- What does the final stage inherit from its own `FROM` instruction?
- How would you verify that publish output and required runtime assets are present?

### Q28.18 [S] (Code) — Restore Step Has Incomplete Context

**What assumptions are missing from this standalone restore instruction, and how would you make the build context and project selection explicit?**

```dockerfile
WORKDIR /src
RUN dotnet restore
```

- Which files must already exist in the stage for restore to work?
- What should change for a solution with multiple projects or a custom NuGet configuration?

---

## 29. Scenario-Based Interviews

These scenarios are intended for longer interview discussions. They combine multiple Docker concerns and assess the candidate's ability to form hypotheses, prioritize evidence, explain trade-offs, and verify outcomes. They deliberately avoid repeating every isolated troubleshooting exercise in the preceding sections.

### Q29.1 [S] (Scenario) — API Unavailable After Containerization

**Scenario:** An ASP.NET Core API works on a developer's machine but is unreachable after containerization. The container is running, logs show no obvious fatal error, and a published port is configured.

**Question:** Lead the investigation from the application listener through container networking and host exposure, then propose a verifiable correction.

- What evidence would distinguish loopback binding, port mismatch, DNS, firewall, and application-readiness problems?
- How would you test the fix from both inside the container network and from the actual client location?

### Q29.2 [S] (Scenario) — Termination and Restart Loop

**Scenario:** A service deployment shows repeated restarts during traffic peaks. Logs indicate that graceful shutdown often does not complete, and the health check sometimes fails during startup.

**Question:** How would you determine whether the root cause is lifecycle handling, health-check configuration, resource pressure, or an application defect?

- Which timestamps, exit metadata, stop timeouts, health history, and resource signals would you correlate?
- What controlled test would validate a fix under load and during dependency failure?

### Q29.3 [S] (Scenario) — Memory Growth in a .NET Container

**Scenario:** A .NET service's memory grows over several hours and the process is eventually killed. The application records no managed out-of-memory exception, and raising the limit only delays the next failure.

**Question:** How would you distinguish managed heap growth, native memory, workload growth, and a container limit problem before changing GC settings?

- Which runtime counters, dumps, cgroup values, and host events would you collect?
- What test would show that the remediation addresses the cause rather than merely increasing the failure threshold?

### Q29.4 [S] (Scenario) — Image Release Cannot Be Reproduced

**Scenario:** A team deploys `latest`; after a rollback, the image no longer matches the previously tested artifact, and production differs from staging.

**Question:** How would you redesign tagging, digest tracking, promotion, deployment configuration, and rollback so the deployed artifact is traceable and repeatable?

- How would you preserve rapid patching without making tags the only record of artifact identity?
- What pipeline evidence would prove that the same artifact passed the required checks before production deployment?

### Q29.5 [S] (Scenario) — Supply-Chain Incident

**Scenario:** A critical vulnerability is found in a common base image, and a credential is discovered in a historical image layer used by multiple services.

**Question:** How would you contain the credential exposure, identify affected artifacts and deployments, prioritize rebuilds, and prevent vulnerable images from being redeployed?

- How would the image inventory, SBOMs, registry metadata, provenance, and deployment records help?
- How would you manage systems that cannot be patched immediately while recording residual risk?

### Q29.6 [S] (Scenario) — Multi-Platform Release Failure

**Scenario:** CI publishes a multi-platform tag, but some ARM64 hosts fail with `exec format error` or missing-library errors while AMD64 tests pass.

**Question:** How would you investigate the image index, target-platform build configuration, native dependencies, and architecture-specific test coverage?

- Which verification must run on real target architecture, and where is emulation an acceptable substitute?
- How would you stop the release pipeline from publishing an incomplete platform set?

### Q29.7 [S] (Scenario) — Stateful Service on One Host

**Scenario:** A critical database runs in Compose on a single host, stores data in a named volume, and uses a restart policy. The team describes this as highly available.

**Question:** Challenge that claim and design a recovery model covering host loss, corruption, backup, restore, upgrade, and migration.

- What failure modes are not solved by a named volume or restart policy?
- Which recovery objective and restore test must be agreed with the business before choosing the architecture?

### Q29.8 [L] (Scenario) — Platform Inconsistency Across Teams

**Scenario:** Many teams deploy containers independently. Some images run as root, some publish internal ports to every host interface, logs fill disks, and base-image patches are not consistently applied.

**Question:** Propose a staged platform improvement plan that prioritizes risk and reliability without requiring every service to migrate simultaneously.

- Which controls would be enforced at build time, registry time, runtime, and host level?
- How would you design exception handling and measure whether the plan reduces risk and operational toil?

### Q29.9 [L] (Scenario) — Build Pipeline Bottleneck

**Scenario:** A monorepo has many container images. Builds are slow on ephemeral CI agents, package feeds are rate-limited, and teams want to share a remote cache.

**Question:** How would you profile the build graph and design cache sharing, isolation, secret handling, and invalidation policies?

- Which workloads and trust boundaries should not share cache content?
- What metrics would justify the added infrastructure and show that it improves end-to-end delivery time?

### Q29.10 [L] (Scenario) — Containerization of Legacy Workloads

**Scenario:** An organization wants to containerize every application, including Windows-specific .NET Framework services, stateful databases, and workloads with hardware dependencies.

**Question:** How would you segment the portfolio and select container, VM, managed-service, or modernization paths?

- Which discovery, compatibility, security, and cost data would you gather before selecting pilot workloads?
- How would you sequence migration and measure success beyond the number of applications containerized?

### Q29.11 [A] (Scenario) — Enterprise Container Platform Strategy

**Scenario:** Several business units use different registries, build systems, runtime policies, logging tools, and deployment models. Some workloads have regulatory and isolation requirements.

**Question:** Design an enterprise strategy that defines paved paths, policy enforcement, platform ownership, supported exceptions, migration sequencing, and outcome measurement.

- Which capabilities should be centrally operated, and which decisions should remain with service teams?
- How would you balance consistency, autonomy, security, delivery speed, total cost, and the long-term cost of exceptions?

### Q29.12 [A] (Scenario) — Container, VM, or Managed Platform Decision

**Scenario:** A new high-criticality workload has uncertain traffic, strict recovery objectives, sensitive data, and limited operational support capacity.

**Question:** How would you decide among self-managed containers, VMs, and managed or serverless services, and how would you validate the chosen path before full adoption?

- What evidence would be required for availability, isolation, scaling, recovery, observability, cost, and operational responsibility?
- Which assumptions would trigger a reassessment after launch, and how would you preserve a credible exit or migration path?

---