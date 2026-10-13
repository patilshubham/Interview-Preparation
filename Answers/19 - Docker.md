# Docker — Interview Question Bank

**Purpose:** A curated, interview-ready question bank covering Linux fundamentals, container concepts, Docker architecture, image building, networking, storage, security, and production operations for software engineers, senior engineers, technical leads, and software architects. Questions are organized by topic, progress from fundamentals to architect-level reasoning, and include realistic scenario-based questions with structured follow-ups. Main questions are independently understandable; follow-ups explore depth, trade-offs, failure modes, and production implications.

**How to use:** Levels indicate the depth of reasoning expected — [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Questions marked **(Scenario)** describe a realistic engineering situation. Questions marked **(Code)** include a snippet to read and critique. Short alternatives are optional, more conversational ways to open the same topic. This bank focuses on Docker itself; Kubernetes, .NET application architecture, and broader distributed-systems topics have separate banks, though cross-references are noted where useful.

---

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

**Q1.1 [J]** What is a process, and what is a signal?

**Q1.2 [J]** What are users and groups, and how do file permissions work?

**Q1.3 [M]** What is a filesystem, what is a path, and what is an environment variable?

**Q1.4 [M]** What is an IP address, what is a port, and what is DNS?

**Q1.5 [M]** What is TCP, and what is TLS?

**Q1.6 [S]** What is YAML, and why is it used for configuration?

**Q1.7 [S]** What is a .NET build, and what do `dotnet restore`, `dotnet build`, and `dotnet publish` do?

**Q1.8 [L] (Scenario)** You need to explain Linux process isolation to a developer who is new to containers.

- **Q1.8.1:** What assumptions would you correct first?
- **Q1.8.2:** Which analogy would you use to make it concrete?

**Q1.9 [J]** What is a container, and what problem does it solve?

**Q1.10 [J]** What is the difference between an image and a container?

**Q1.11 [M]** How do containers differ from virtual machines?

- **Q1.11.1:** What is shared between containers on the same host?
- **Q1.11.2:** What is isolated?

**Q1.12 [M]** What is a registry, and what is a repository?

**Q1.13 [M]** What is a tag, and what is an image digest, and how do they differ?

**Q1.14 [S]** What is the container lifecycle, and what states exist?

**Q1.15 [S]** What is the writable container layer, and why is it ephemeral?

**Q1.16 [S]** What data must survive container replacement, and how would you persist it?

**Q1.17 [L] (Scenario)** You need to explain containers to a non-technical stakeholder.

- **Q1.17.1:** What analogy would you use?
- **Q1.17.2:** What misunderstanding would you try to prevent?

**Q1.18 [A] (Scenario)** You are deciding whether to use containers for a specific workload.

- **Q1.18.1:** What factors matter beyond portability?
- **Q1.18.2:** When would containers be the wrong choice?

---

## 2. Docker Architecture

**Q2.1 [J]** What is the Docker CLI, and what is the Docker daemon?

**Q2.2 [M]** How does the Docker CLI communicate with the daemon, and what is the Docker socket?

**Q2.3 [M]** What is Docker Engine, and what is `containerd`?

**Q2.4 [S] (Scenario)** You need to explain what happens during `docker pull` and during `docker push` from the registry's perspective.

- **Q2.4.1:** Which components participate in each operation?
- **Q2.4.2:** What is cached, and where?

**Q2.5 [S]** What is the OCI specification, and what does it standardize?

**Q2.6 [S]** What is a low-level runtime, and how does it relate to `containerd`?

**Q2.7 [L] (Scenario)** You are describing the Docker architecture to a new team member.

- **Q2.7.1:** How would you draw the components and their interactions?
- **Q2.7.2:** Which parts are commonly misunderstood?

**Q2.8 [A] (Scenario)** You are choosing between Docker Engine, `containerd` directly, and a managed container platform.

- **Q2.8.1:** What factors drive the choice?
- **Q2.8.2:** How would you handle migration if the initial choice proves wrong?

---

## 3. Essential Commands & Container Lifecycle

**Q3.1 [J]** What does `docker pull` do, what does `docker build` do, and what does `docker run` do?

**Q3.2 [J]** What does `docker ps` do?

**Q3.3 [M]** What does `docker logs` do?

**Q3.4 [M]** What does `docker exec` do?

**Q3.5 [M]** What does `docker inspect` do?

**Q3.6 [S]** What does `docker stop` do, what does `docker rm` do, and how do they differ?

**Q3.7 [S]** What does `docker image ls` do, and what does `docker image rm` do?

**Q3.8 [S] (Scenario)** A container starts and exits immediately with code 0.

- **Q3.8.1:** How would you determine whether the command, the process model, or the application behavior is responsible?
- **Q3.8.2:** What would you check first?

**Q3.9 [S]** What does `docker image prune` do, and what does `docker volume prune` do?

**Q3.10 [L] (Scenario)** You are debugging a container that will not start.

- **Q3.10.1:** What commands would you use, and in what order?
- **Q3.10.2:** What evidence would you collect before changing anything?

**Q3.11 [J]** What is foreground mode, and what is detached mode?

**Q3.12 [M]** How do you name a container, and why would you?

**Q3.13 [M]** How do you pass environment variables to a container?

**Q3.14 [M]** How do you publish a port?

**Q3.15 [S]** What is a bind mount, what is a named volume, and how do they differ?

**Q3.16 [S]** What is automatic removal, and when would you use it?

**Q3.17 [S] (Scenario)** An ASP.NET Core container works locally but is unreachable through the published port.

- **Q3.17.1:** Which address binding and port mappings would you inspect?
- **Q3.17.2:** What would you fix?

**Q3.18 [S] (Scenario)** A container can reach services by IP but not by name.

- **Q3.18.1:** How would you troubleshoot its network and DNS configuration?
- **Q3.18.2:** What would you change?

**Q3.19 [L] (Scenario)** You are running a container for a production workload.

- **Q3.19.1:** What runtime options would you set, and why?
- **Q3.19.2:** What would you deliberately leave out?

---

## 4. Container Process Model & Signals

**Q4.1 [J]** What is the main process, and why does a container have one?

**Q4.2 [M]** What happens when the main process exits, and why does the container stop?

**Q4.3 [M]** What is the ephemeral writable layer, and what happens to data when the container is removed?

**Q4.4 [S]** What is PID 1, and why are its responsibilities important?

**Q4.5 [S]** What is signal forwarding, and how does it work?

**Q4.6 [S]** What is zombie-process reaping, and when does it matter?

**Q4.7 [S]** What is an init process, and when would you use one?

**Q4.8 [S] (Scenario)** A container receives `SIGTERM` but does not shut down before being killed.

- **Q4.8.1:** What would you inspect in the entrypoint and in the application itself?
- **Q4.8.2:** What would you change?

**Q4.9 [L] (Scenario)** You are designing a container for graceful shutdown.

- **Q4.9.1:** How would you handle signal propagation and cleanup?
- **Q4.9.2:** How would you test the shutdown behavior?

**Q4.10 [A] (Scenario)** You are managing process behavior across many containers.

- **Q4.10.1:** What patterns would you standardize?
- **Q4.10.2:** How would you detect deviations?

---

## 5. Dockerfile Fundamentals

**Q5.1 [J]** What is a Dockerfile?

**Q5.2 [J]** What does `FROM`, `WORKDIR`, and `COPY` do?

**Q5.3 [M]** What does `RUN` do, and what does `ENV` do?

**Q5.4 [M]** What does `EXPOSE` do, and does it publish a port?

**Q5.5 [S]** What does `USER` do, and why is it important?

**Q5.6 [S]** What is `ENTRYPOINT`, what is `CMD`, and how do they differ?

**Q5.7 [S]** What is exec form, what is shell form, and when would you use each?

**Q5.8 [S] (Scenario)** A .NET image is several gigabytes and contains the SDK in production.

- **Q5.8.1:** How would you redesign its Dockerfile?
- **Q5.8.2:** What would you measure before and after?

**Q5.9 [S] (Scenario)** Source changes invalidate `dotnet restore` on every build.

- **Q5.9.1:** How would you reorder Dockerfile instructions for better cache reuse?
- **Q5.9.2:** What would you standardize across teams?

**Q5.10 [L] (Scenario)** You are reviewing a Dockerfile.

- **Q5.10.1:** What would you check for correctness and security?
- **Q5.10.2:** What would you check for build performance?

---

## 6. Image Construction, Layers & Build Cache

**Q6.1 [J]** What is a build context, and why does it matter?

**Q6.2 [M]** What is `.dockerignore`, and why should a project use it?

**Q6.3 [M]** What is an image layer, and how do layers work?

**Q6.4 [S]** How does the Docker build cache work, and what invalidates a layer?

**Q6.5 [S]** What is an image tag, and how would you tag images?

**Q6.6 [S] (Scenario)** A team uses `latest` for every deployment.

- **Q6.6.1:** What reproducibility and rollback problems does this create?
- **Q6.6.2:** What tagging strategy would you recommend?

**Q6.7 [S] (Scenario)** Build times are slow across ephemeral CI agents.

- **Q6.7.1:** How would you design remote cache and layer reuse?
- **Q6.7.2:** What would you measure?

**Q6.8 [L] (Scenario)** You are optimizing a Docker build.

- **Q6.8.1:** What would you measure before optimizing?
- **Q6.8.2:** What would you change first?

**Q6.9 [A] (Scenario)** You are establishing image build standards across a platform.

- **Q6.9.1:** What would you standardize, and what would you leave to teams?
- **Q6.9.2:** How would you enforce the standards?

---

## 7. Networking Fundamentals

**Q7.1 [J]** What is a published host port, what is a container port, and how do they differ?

**Q7.2 [M]** Why does `localhost` inside a container not refer to the host?

**Q7.3 [M]** What is the default bridge network, and how does it work?

**Q7.4 [S]** What is a user-defined bridge network, and how does it differ from the default?

**Q7.5 [S]** How do containers discover one another on a user-defined network?

**Q7.6 [S] (Scenario)** A service is accessible from the host but not from another container.

- **Q7.6.1:** How do published ports and container networks differ in this case?
- **Q7.6.2:** What would you fix?

**Q7.7 [S] (Scenario)** A host port remains unavailable after a container is removed.

- **Q7.7.1:** How would you identify whether another process or the Docker backend owns it?
- **Q7.7.2:** What would you do?

**Q7.8 [L] (Scenario)** You are designing container networking for a platform.

- **Q7.8.1:** What would you standardize?
- **Q7.8.2:** How would you handle teams with unusual networking needs?

**Q7.9 [A] (Scenario)** You are governing networking across an enterprise.

- **Q7.9.1:** What governance would you put in place?
- **Q7.9.2:** How would you measure compliance?

---

## 8. Storage Fundamentals

**Q8.1 [J]** What is the writable container layer?

**Q8.2 [M]** What is a bind mount, and when would you use one?

**Q8.3 [M]** What is a named volume, and when would you use one?

**Q8.4 [S]** What are the differences between bind mounts and named volumes?

**Q8.5 [S] (Scenario)** A bind-mounted directory works on the host but produces permission errors in the container.

- **Q8.5.1:** How would you diagnose UID, GID, and mount permissions?
- **Q8.5.2:** What would you change?

**Q8.6 [S] (Scenario)** Database performance is poor when its files are bind-mounted from a Windows or macOS host.

- **Q8.6.1:** What storage alternatives would you evaluate?
- **Q8.6.2:** What would you recommend?

**Q8.7 [L] (Scenario)** You are designing storage for a stateful container.

- **Q8.7.1:** How would you handle durability, backup, and migration?
- **Q8.7.2:** How would you test the design?

**Q8.8 [A] (Scenario)** You are governing data persistence across a platform.

- **Q8.8.1:** What standards would you set?
- **Q8.8.2:** How would you handle teams that resist?

---

## 9. Registry Workflow & Image Promotion

**Q9.1 [J]** How do you log in to a registry?

**Q9.2 [M]** How do you tag an image, and how do you push it?

**Q9.3 [M]** How do you pull an image?

**Q9.4 [S]** What is image promotion, and why should the same image be used across environments?

**Q9.5 [S] (Scenario)** A registry outage blocks all new deployments.

- **Q9.5.1:** Which caching, replication, and recovery measures would you design?
- **Q9.5.2:** What would you implement first?

**Q9.6 [L] (Scenario)** You are designing a registry strategy.

- **Q9.6.1:** How would you handle availability, latency, and access control?
- **Q9.6.2:** What would you standardize across the organization?

**Q9.7 [A] (Scenario)** You are governing registry operations across an enterprise.

- **Q9.7.1:** What governance would you put in place?
- **Q9.7.2:** How would you measure effectiveness?

---

## 10. Docker Compose Fundamentals

**Q10.1 [J]** What is Docker Compose, and what problem does it solve?

**Q10.2 [M]** What is a service, and how do you define one?

**Q10.3 [M]** How do you define images and builds?

**Q10.4 [M]** How do you define ports and environment variables?

**Q10.5 [S]** How do you define networks and volumes?

**Q10.6 [S]** How do you start, stop, and view logs?

**Q10.7 [S] (Scenario)** Two Compose services start together, but the API fails because the database is not ready.

- **Q10.7.1:** Why is startup order insufficient, and how would you handle readiness?
- **Q10.7.2:** What would you implement?

**Q10.8 [S]** Does `depends_on` guarantee that a dependency is ready, and what would you use instead?

**Q10.9 [L] (Scenario)** You are designing a Compose-based development environment.

- **Q10.9.1:** What would you include, and what would you leave out?
- **Q10.9.2:** How would you keep it fast for developers?

**Q10.10 [A] (Scenario)** You are governing Compose usage across a platform.

- **Q10.10.1:** Where would Compose be appropriate, and where would you discourage it?
- **Q10.10.2:** How would you handle teams that want to use Compose in production?

---

## 11. Dockerfile Design & Multi-Stage Builds

**Q11.1 [S]** What is a multi-stage build, and why is it useful?

**Q11.2 [S]** What is a build-stage dependency, and what is a runtime-stage dependency?

**Q11.3 [S]** How would you order layers for cache reuse?

**Q11.4 [S]** Why pin base images and dependencies?

**Q11.5 [S]** What is the difference between `ARG` and `ENV`?

**Q11.6 [S]** Why run as a non-root user?

**Q11.7 [S]** What is a minimal runtime image, and when would you use one?

**Q11.8 [S] (Scenario)** A secret passed as a build argument is visible in image history.

- **Q11.8.1:** How would you remove it and prevent future leakage?
- **Q11.8.2:** What would you use instead?

**Q11.9 [S] (Scenario)** A security scan finds a critical vulnerability in the base image but not in application packages.

- **Q11.9.1:** What rebuild and validation process would you follow?
- **Q11.9.2:** What would you change about the base-image policy?

**Q11.10 [S] (Scenario)** A minimal image reduces vulnerabilities but lacks tools needed during incidents.

- **Q11.10.1:** How would you balance security, compatibility, and diagnostics?
- **Q11.10.2:** What would you recommend?

**Q11.11 [L] (Scenario)** You are designing a production Dockerfile for a new service.

- **Q11.11.1:** What structure would you use?
- **Q11.11.2:** What would you standardize across services?

**Q11.12 [A] (Scenario)** You are standardizing Dockerfile design across an enterprise.

- **Q11.12.1:** What standards would you enforce?
- **Q11.12.2:** How would you handle teams that resist?

---

## 12. .NET Container Images

**Q12.1 [S]** What is the SDK image, what is the ASP.NET Core runtime image, and how do they differ?

**Q12.2 [S]** What is a restore stage, and what is a publish stage?

**Q12.3 [S]** Why copy project files before source for restore caching?

**Q12.4 [S]** What is framework-dependent publishing?

**Q12.5 [S]** How does ASP.NET Core choose its listening address and port in a container?

**Q12.6 [S]** How do .NET applications receive configuration and secrets in containers?

**Q12.7 [S]** What is a non-root .NET image, and why would you use one?

**Q12.8 [S]** How does the .NET GC respond to container memory limits?

**Q12.9 [S]** How do you persist ASP.NET Core Data Protection keys when required?

**Q12.10 [S]** How do you collect .NET traces, counters, and dumps from a container?

**Q12.11 [S] (Scenario)** An ASP.NET Core service exceeds its memory limit after moving into a container.

- **Q12.11.1:** How would you evaluate GC settings, allocations, and limit sizing?
- **Q12.11.2:** What would you change?

**Q12.12 [L] (Scenario)** You are designing .NET container images for a platform.

- **Q12.12.1:** What base images, user defaults, and health checks would you standardize?
- **Q12.12.2:** How would you keep images small and debuggable?

**Q12.13 [A] (Scenario)** You are standardizing .NET container images across a platform.

- **Q12.13.1:** What would you enforce, and what would you recommend?
- **Q12.13.2:** How would you handle teams with unusual workloads?

---

## 13. Advanced Networking

**Q13.1 [S]** What is a user-defined bridge network, and how does it work?

**Q13.2 [S]** What is automatic DNS by service name?

**Q13.3 [S]** What is port publishing and NAT?

**Q13.4 [S]** What is binding to loopback versus all interfaces?

**Q13.5 [S]** How would you access host services from a container?

**Q13.6 [S]** What is the difference between `EXPOSE` and published ports?

**Q13.7 [S] (Scenario)** A container can reach services by IP but not by name.

- **Q13.7.1:** How would you troubleshoot its network and DNS configuration?
- **Q13.7.2:** What would you fix?

**Q13.8 [S] (Scenario)** HTTPS calls fail only inside containers because the certificate issuer is untrusted.

- **Q13.8.1:** How would you identify the trust-chain or proxy issue?
- **Q13.8.2:** What would you change?

**Q13.9 [S]** What is bridge networking, host networking, and none networking?

**Q13.10 [S]** What is MTU, and what are proxy-related failures?

**Q13.11 [L] (Scenario)** You are designing container networking for a platform.

- **Q13.11.1:** What would you standardize?
- **Q13.11.2:** How would you handle teams with unusual networking needs?

**Q13.12 [A] (Scenario)** You are governing networking across an enterprise.

- **Q13.12.1:** What governance would you put in place?
- **Q13.12.2:** How would you measure compliance?

---

## 14. Advanced Storage & Stateful Workloads

**Q14.1 [S]** What is overlay copy-on-write, and how does it work?

**Q14.2 [S]** What is storage-driver performance, and how would you measure it?

**Q14.3 [S]** What is a volume driver, and when would you use one?

**Q14.4 [S]** What is a temporary filesystem, and when would you use one?

**Q14.5 [S]** What is host and container UID/GID mapping, and why does it matter?

**Q14.6 [S] (Scenario)** Database performance is poor when its files are bind-mounted from a Windows or macOS host.

- **Q14.6.1:** What storage alternatives would you evaluate?
- **Q14.6.2:** What would you change?

**Q14.7 [S] (Scenario)** A named volume contains critical data, but the container must be replaced.

- **Q14.7.1:** How would you preserve, back up, and migrate the data?
- **Q14.7.2:** How would you verify the backup?

**Q14.8 [S] (Scenario)** A stateful production database currently runs in Compose on one host.

- **Q14.8.1:** What durability, failover, backup, and operational risks would you address?
- **Q14.8.2:** What would you change?

**Q14.9 [L] (Scenario)** You are designing persistent storage for a stateful container.

- **Q14.9.1:** How would you handle durability, backup, and migration?
- **Q14.9.2:** How would you test the design?

**Q14.10 [A] (Scenario)** You are governing storage across an enterprise.

- **Q14.10.1:** What standards would you set?
- **Q14.10.2:** How would you handle teams that need stateful workloads?

---

## 15. Health Checks, Lifecycle & Resource Management

**Q15.1 [S]** What is a container health check, and how does it work?

**Q15.2 [S]** What is liveness, what is readiness, and how do they differ?

**Q15.3 [S]** What is `SIGTERM`, and how does graceful shutdown work?

**Q15.4 [S]** What is stop timeout, and how would you configure it?

**Q15.5 [S]** What is restart behavior, and when would you use each policy?

**Q15.6 [S] (Scenario)** A deployment enters a restart loop after a health check is added.

- **Q15.6.1:** How would you distinguish an incorrect check from an unhealthy application?
- **Q15.6.2:** What would you fix?

**Q15.7 [S]** What should a production container health check verify?

**Q15.8 [S]** What is a memory limit, and what happens when it is exceeded?

**Q15.9 [S]** What is a CPU limit, and how does it work?

**Q15.10 [S]** What is a process limit?

**Q15.11 [S]** What is OOM termination, and how would you diagnose it?

**Q15.12 [S] (Scenario)** Container memory usage grows until the process is killed without an application exception.

- **Q15.12.1:** How would you confirm and investigate an OOM termination?
- **Q15.12.2:** What would you change?

**Q15.13 [S] (Scenario)** A container is CPU-throttled despite low average host CPU.

- **Q15.13.1:** Which limits and runtime metrics would you inspect?
- **Q15.13.2:** What would you change?

**Q15.14 [S]** What are CPU shares, and what are CPU quotas?

**Q15.15 [S]** What is container-aware .NET GC, and how does it work?

**Q15.16 [S] (Scenario)** Docker reports no space left even though application data is small.

- **Q15.16.1:** Which image, layer, volume, log, and build-cache usage would you inspect?
- **Q15.16.2:** What would you clean up?

**Q15.17 [L] (Scenario)** You are sizing container resources for a workload.

- **Q15.17.1:** How would you determine the right limits?
- **Q15.17.2:** How would you validate them in production?

**Q15.18 [A] (Scenario)** You are governing resource management across an enterprise.

- **Q15.18.1:** What standards would you set?
- **Q15.18.2:** How would you handle teams that resist?

---

## 16. Logging & Diagnostics

**Q16.1 [S]** What is standard output, and what is standard error?

**Q16.2 [S]** What is a logging driver, and how does it work?

**Q16.3 [S]** What is log rotation, and why is it important?

**Q16.4 [S]** What is an exit code, and how would you use it?

**Q16.5 [S]** How would you inspect a container, and how would you inspect an image?

**Q16.6 [S]** What is process and resource statistics?

**Q16.7 [S] (Scenario)** Thousands of containers create excessive logs and fill host disks.

- **Q16.7.1:** How would you design log collection and retention?
- **Q16.7.2:** What would you change?

**Q16.8 [S]** How should logs be emitted and collected from containers?

**Q16.9 [L] (Scenario)** You are designing logging for containers.

- **Q16.9.1:** What would you standardize across services?
- **Q16.9.2:** How would you balance detail against cost?

**Q16.10 [A] (Scenario)** You are governing observability across a platform.

- **Q16.10.1:** What would you enforce, and what would you recommend?
- **Q16.10.2:** How would you measure effectiveness?

---

## 17. Container Security Basics

**Q17.1 [S]** What is a trusted base image, and how would you verify one?

**Q17.2 [S]** What is a least-privilege user, and why is it important?

**Q17.3 [S]** What is secret injection, and why not bake secrets into images?

**Q17.4 [S]** What is image vulnerability scanning, and when would you run it?

**Q17.5 [S]** What is the Docker socket risk, and why is mounting it dangerous?

**Q17.6 [S]** What is a read-only filesystem, and when would you use one?

**Q17.7 [S] (Scenario)** A container requires privileged mode to access one host capability.

- **Q17.7.1:** How would you find a narrower permission model?
- **Q17.7.2:** What would you change?

**Q17.8 [S] (Scenario)** An application mounts the Docker socket to start sibling containers.

- **Q17.8.1:** What security boundary does this bypass?
- **Q17.8.2:** What alternatives exist?

**Q17.9 [S]** What are Linux capabilities, and how would you minimize them?

**Q17.10 [S]** What is seccomp, and what is AppArmor?

**Q17.11 [S]** What is rootless Docker, and when would you use it?

**Q17.12 [S]** What are user namespaces?

**Q17.13 [S]** What is `no-new-privileges`?

**Q17.14 [S] (Scenario)** A platform runs workloads from multiple teams on shared hosts.

- **Q17.14.1:** How would you assess whether container isolation is sufficient?
- **Q17.14.2:** What would you change?

**Q17.15 [L] (Scenario)** You are securing a container for a production workload.

- **Q17.15.1:** What controls would you apply?
- **Q17.15.2:** How would you verify them?

**Q17.16 [A] (Scenario)** You are governing container security across an enterprise.

- **Q17.16.1:** What would you standardize?
- **Q17.16.2:** How would you handle teams that resist?

---

## 18. Development Workflow

**Q18.1 [S]** What is a source bind mount, and how does it help development?

**Q18.2 [S]** What is hot reload, and how does it work?

**Q18.3 [S]** What is a development image, what is a production image, and how do they differ?

**Q18.4 [S]** What is a reproducible local dependency, and how would you implement it with Compose?

**Q18.5 [S] (Scenario)** Developers want production parity locally, but the production system has dozens of services.

- **Q18.5.1:** What would you reproduce, and what would you simulate?
- **Q18.5.2:** What would you recommend?

**Q18.6 [L] (Scenario)** You are designing a development workflow for a containerized system.

- **Q18.6.1:** What would you prioritize for developer productivity?
- **Q18.6.2:** How would you keep the local environment close to production?

**Q18.7 [A] (Scenario)** You are governing development workflows across an enterprise.

- **Q18.7.1:** What would you standardize?
- **Q18.7.2:** How would you handle teams with different tooling preferences?

---

## 19. CI/CD & Container Pipelines

**Q19.1 [S]** What are the stages of a container CI/CD pipeline?

**Q19.2 [S]** What is immutable image promotion, and why is it important?

**Q19.3 [S]** What are commit tags, and what are release tags?

**Q19.4 [S]** What is registry authentication, and how would you manage it?

**Q19.5 [S] (Scenario)** Build times are slow across ephemeral CI agents.

- **Q19.5.1:** How would you design remote cache and layer reuse?
- **Q19.5.2:** What would you change?

**Q19.6 [L] (Scenario)** You are designing a CI/CD pipeline for containers.

- **Q19.6.1:** What would you standardize across services?
- **Q19.6.2:** How would you balance speed against safety?

**Q19.7 [A] (Scenario)** You are governing CI/CD across an enterprise.

- **Q19.7.1:** What would you enforce, and what would you recommend?
- **Q19.7.2:** How would you measure effectiveness?

---

## 20. Container Internals

**Q20.1 [S]** What is a Linux namespace, and what does it isolate?

**Q20.2 [S]** What is a control group, and what does it limit?

**Q20.3 [S]** What is an overlay filesystem, and how does copy-on-write work?

**Q20.4 [S]** What is the OCI image specification, and what is the OCI runtime specification?

**Q20.5 [S]** What is `containerd`, and what is a low-level runtime?

**Q20.6 [S]** What is container isolation, and how does it differ from virtualization?

**Q20.7 [S] (Scenario)** A container works on a developer's machine but fails with `exec format error` in CI.

- **Q20.7.1:** How would you diagnose the platform mismatch?
- **Q20.7.2:** What would you fix?

**Q20.8 [L] (Scenario)** You are explaining container internals to a team.

- **Q20.8.1:** Which internals matter most for practical engineering decisions?
- **Q20.8.2:** Which are commonly misunderstood?

**Q20.9 [A] (Scenario)** You are making architectural decisions based on container internals.

- **Q20.9.1:** Which internals drive your decisions about isolation, performance, and security?
- **Q20.9.2:** How would you document the trade-offs?

---

## 21. BuildKit & Build Performance

**Q21.1 [S]** What is BuildKit, and how does it differ from the legacy builder?

**Q21.2 [S]** What is parallel build execution?

**Q21.3 [S]** What is a cache mount, and how would you use one?

**Q21.4 [S]** What is an external cache, and what is a registry-backed cache?

**Q21.5 [S]** What is a build secret, and how would you use one?

**Q21.6 [S]** What is an SSH mount?

**Q21.7 [S]** What is a named build stage, and what is a target?

**Q21.8 [S]** What is a reproducible build, and why is it important?

**Q21.9 [S] (Scenario)** Build times are slow across ephemeral CI agents.

- **Q21.9.1:** How would you design remote cache and layer reuse?
- **Q21.9.2:** What would you measure?

**Q21.10 [S]** What is cache-key analysis, and how would you perform it?

**Q21.11 [S]** What is remote BuildKit cache, and how would you use it?

**Q21.12 [S]** What is a monorepo build context, and how would you optimize it?

**Q21.13 [S]** What is build parallelism, and what is registry bandwidth?

**Q21.14 [L] (Scenario)** You are optimizing a BuildKit build.

- **Q21.14.1:** What would you measure first?
- **Q21.14.2:** What would you change?

**Q21.15 [A] (Scenario)** You are governing BuildKit usage across an enterprise.

- **Q21.15.1:** What would you standardize?
- **Q21.15.2:** How would you handle teams that want different tooling?

---

## 22. Multi-Platform Images

**Q22.1 [S]** What is an image index, and what is a manifest?

**Q22.2 [S]** What is `buildx`, and how does it work?

**Q22.3 [S]** What is AMD64, and what is ARM64?

**Q22.4 [S]** What is a native build, what is emulation, and when would you use each?

**Q22.5 [S] (Scenario)** The same image must run on AMD64 and ARM64 hosts.

- **Q22.5.1:** How would you build, test, and publish it?
- **Q22.5.2:** What would you implement?

**Q22.6 [S] (Scenario)** An image works on a developer's machine but fails with `exec format error` in CI.

- **Q22.6.1:** How would you diagnose the platform mismatch?
- **Q22.6.2:** What would you fix?

**Q22.7 [L] (Scenario)** You are designing multi-platform builds for a platform.

- **Q22.7.1:** How would you handle emulation, testing, and publishing?
- **Q22.7.2:** What would you standardize?

**Q22.8 [A] (Scenario)** You are governing multi-platform images across an enterprise.

- **Q22.8.1:** What governance would you put in place?
- **Q22.8.2:** How would you measure compliance?

---

## 23. Supply-Chain Security & Image Governance

**Q23.1 [S]** What is an image digest, and why is it more secure than a tag?

**Q23.2 [S]** What is a Software Bill of Materials, and how would you generate one?

**Q23.3 [S]** What is image signing, and what is provenance?

**Q23.4 [S]** What is vulnerability scanning, and what is remediation?

**Q23.5 [S]** What is a base-image update strategy?

**Q23.6 [S]** How would you prevent secret leakage through layers and build history?

**Q23.7 [S] (Scenario)** A secret passed as a build argument is visible in image history.

- **Q23.7.1:** How would you remove it and prevent future leakage?
- **Q23.7.2:** What would you use instead?

**Q23.8 [S] (Scenario)** A security scan finds a critical vulnerability in the base image but not in application packages.

- **Q23.8.1:** What rebuild and validation process would you follow?
- **Q23.8.2:** What would you change?

**Q23.9 [S]** What is a deterministic build, and what is an auditable build?

**Q23.10 [S]** What is a minimal trusted base-image inventory?

**Q23.11 [S]** What is a patch and rebuild cadence?

**Q23.12 [S]** How would you test compatibility across base-image updates?

**Q23.13 [S] (Scenario)** Teams build from arbitrary public base images.

- **Q23.13.1:** How would you establish trusted-image and patch governance?
- **Q23.13.2:** What would you do?

**Q23.14 [L] (Scenario)** You are designing supply-chain security for container images.

- **Q23.14.1:** What standards and tooling would you require?
- **Q23.14.2:** How would you sequence adoption?

**Q23.15 [L] (Scenario)** You are engineering production images.

- **Q23.15.1:** How would you balance security, diagnostics, and compatibility?
- **Q23.15.2:** What would you standardize?

**Q23.16 [A] (Scenario)** You are governing supply-chain security across an enterprise.

- **Q23.16.1:** What governance would you put in place?
- **Q23.16.2:** How would you handle teams that resist?

**Q23.17 [A] (Scenario)** You are governing image engineering across an enterprise.

- **Q23.17.1:** What would you standardize?
- **Q23.17.2:** How would you measure effectiveness?

---

## 24. Runtime Hardening

**Q24.1 [S]** What are Linux capabilities, and how would you minimize them?

**Q24.2 [S]** What is seccomp, and what is AppArmor?

**Q24.3 [S]** What is rootless Docker, and when would you use it?

**Q24.4 [S]** What are user namespaces?

**Q24.5 [S]** What is `no-new-privileges`?

**Q24.6 [S]** What is a read-only root filesystem?

**Q24.7 [S] (Scenario)** A container requires privileged mode to access one host capability.

- **Q24.7.1:** How would you find a narrower permission model?
- **Q24.7.2:** What would you change?

**Q24.8 [S] (Scenario)** A platform runs workloads from multiple teams on shared hosts.

- **Q24.8.1:** How would you assess whether container isolation is sufficient?
- **Q24.8.2:** What would you change?

**Q24.9 [S]** When would you choose rootless operation, and when rootful?

**Q24.10 [S]** How would you minimize capabilities and syscalls?

**Q24.11 [S]** What is workload identity, and why is it better than static credentials?

**Q24.12 [S]** What is admission control, and what is policy enforcement?

**Q24.13 [S]** What is incident response for a compromised image?

**Q24.14 [L] (Scenario)** You are hardening a container runtime for a platform.

- **Q24.14.1:** What controls would you standardize?
- **Q24.14.2:** How would you test them?

**Q24.15 [A] (Scenario)** You are governing runtime security across an enterprise.

- **Q24.15.1:** What would you enforce, and what would you recommend?
- **Q24.15.2:** How would you handle teams that need privileged access?

---

## 25. .NET Diagnostics in Containers

**Q25.1 [S]** How do you collect runtime counters, and how do you collect traces?

**Q25.2 [S]** How do you capture a memory dump?

**Q25.3 [S]** What diagnostic tooling is available in minimal images?

**Q25.4 [S]** How would you diagnose thread-pool starvation?

**Q25.5 [S]** What is Data Protection key persistence, and how would you handle it in containers?

**Q25.6 [S] (Scenario)** You need to collect .NET traces, counters, and dumps from a container.

- **Q25.6.1:** What tooling would you use?
- **Q25.6.2:** How would you do it without degrading the running service?

**Q25.7 [L] (Scenario)** You are designing .NET diagnostics for containers across a platform.

- **Q25.7.1:** What tooling and access would you standardize?
- **Q25.7.2:** How would you balance security against diagnostic capability?

**Q25.8 [A] (Scenario)** You are governing diagnostics across a platform.

- **Q25.8.1:** What would you require, and what would you recommend?
- **Q25.8.2:** How would you measure effectiveness?

---

## 26. Production Troubleshooting

**Q26.1 [S]** How would you diagnose a container exit, and what about a restart loop?

**Q26.2 [S]** How would you diagnose a failed health check?

**Q26.3 [S]** How would you diagnose a port conflict?

**Q26.4 [S]** How would you diagnose DNS failure and connectivity failure?

**Q26.5 [S]** How would you diagnose a volume permission failure?

**Q26.6 [S]** How would you diagnose an image architecture mismatch?

**Q26.7 [S]** How would you diagnose a certificate trust failure?

**Q26.8 [S]** How would you reclaim disk space?

**Q26.9 [S] (Scenario)** A container starts and exits immediately with code 0.

- **Q26.9.1:** How would you determine whether the command, process model, or application behavior is responsible?
- **Q26.9.2:** What would you check?

**Q26.10 [S] (Scenario)** Container memory usage grows until the process is killed without an application exception.

- **Q26.10.1:** How would you confirm and investigate an OOM termination?
- **Q26.10.2:** What would you change?

**Q26.11 [S]** How would you separate image faults, runtime faults, network faults, storage faults, host faults, and application faults?

**Q26.12 [S]** How would you reproduce with the exact image digest and configuration?

**Q26.13 [S]** How would you inspect namespace and cgroup state?

**Q26.14 [S]** How would you collect evidence before container replacement?

**Q26.15 [L] (Scenario)** You are leading a production troubleshooting effort across a containerized system.

- **Q26.15.1:** How would you organize the investigation?
- **Q26.15.2:** How would you communicate progress to stakeholders?

**Q26.16 [A] (Scenario)** You are building a troubleshooting methodology for a platform.

- **Q26.16.1:** What would you standardize across teams?
- **Q26.16.2:** How would you measure effectiveness?

---

## 27. Containerization Strategy & Platform Boundaries

**Q27.1 [S]** Which workloads benefit from containers, and which do not?

**Q27.2 [S]** When would you use containers, when virtual machines, and when serverless?

**Q27.3 [S]** What is developer portability, and what is production complexity?

**Q27.4 [S]** What are standardization goals, and how would you measure them?

**Q27.5 [S] (Scenario)** A legacy .NET Framework application depends on Windows-only components.

- **Q27.5.1:** How would you evaluate Windows containers, modernization, or virtual machines?
- **Q27.5.2:** What would you recommend?

**Q27.6 [S] (Scenario)** An organization treats Docker Compose as its production orchestrator for critical multi-host workloads.

- **Q27.6.1:** Which platform capabilities are missing?
- **Q27.6.2:** What would you recommend?

**Q27.7 [S] (Scenario)** A company wants every process placed in its own container.

- **Q27.7.1:** How would lifecycle, scaling, communication, and operability guide the boundary?
- **Q27.7.2:** What would you recommend?

**Q27.8 [S]** What are Docker Engine responsibilities, Compose responsibilities, and orchestrator responsibilities?

**Q27.9 [S]** What are managed container-platform trade-offs?

**Q27.10 [S]** How would you avoid environment-specific image rebuilds?

**Q27.11 [S]** What is a stateless workload, and why prefer it?

**Q27.12 [S]** What is a persistent volume, and what is a backup strategy?

**Q27.13 [S]** What is data locality, and what is disaster recovery?

**Q27.14 [S]** Where would you place stateful services?

**Q27.15 [S] (Scenario)** An organization has hundreds of containers across multiple hosts, and image availability, networking, and storage are becoming inconsistent.

- **Q27.15.1:** What platform boundaries would you define?
- **Q27.15.2:** What would you standardize?

**Q27.16 [L] (Scenario)** You are defining a containerization strategy for an organization.

- **Q27.16.1:** Which workloads would you containerize first?
- **Q27.16.2:** How would you sequence adoption?

**Q27.17 [L] (Scenario)** You are defining platform boundaries across Docker, Compose, and an orchestrator.

- **Q27.17.1:** What belongs at each layer?
- **Q27.17.2:** How would you handle migration between them?

**Q27.18 [A] (Scenario)** You are governing containerization across an enterprise.

- **Q27.18.1:** What governance would you put in place?
- **Q27.18.2:** How would you measure success?

**Q27.19 [A] (Scenario)** You are governing platform boundaries across an enterprise.

- **Q27.19.1:** What would you standardize, and what would you leave to teams?
- **Q27.19.2:** How would you handle teams that need different platforms?

---

## 28. Code Reading & Debugging

For each snippet: state what the code does, identify what is wrong or risky, and propose the fix.

**Q28.1 [S] (Code)** What is wrong with this Dockerfile?

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:10.0
COPY . /app
WORKDIR /app
# No ENTRYPOINT or CMD
```

- **Q28.1.1:** What happens when this image is run?

**Q28.2 [S] (Code)** What is wrong with this port configuration?

```dockerfile
EXPOSE 8080
```
```csharp
// Program.cs
app.Run("http://localhost:5000");
```

- **Q28.2.1:** What would you change?

**Q28.3 [S] (Code)** What is wrong with this connection string?

```csharp
var connectionString = "Server=localhost;Database=Orders;...";
```

- **Q28.3.1:** What should it be in a container?

**Q28.4 [S] (Code)** What is wrong with this Compose setup?

```yaml
services:
  api:
    depends_on:
      - db
```

- **Q28.4.1:** What failure does this cause?

**Q28.5 [S] (Code)** What is wrong with this Dockerfile?

```dockerfile
ARG DB_PASSWORD
RUN echo "password=$DB_PASSWORD" > config
```

- **Q28.5.1:** Where is the secret visible?

**Q28.6 [S] (Code)** What is wrong with this base image tag?

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:latest
```

- **Q28.6.1:** What reproducibility problems does this create?

**Q28.7 [S] (Code)** What is wrong with this Dockerfile?

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:10.0
COPY . /app
WORKDIR /app
ENTRYPOINT ["dotnet", "app.dll"]
```

- **Q28.7.1:** What runs as the container user, and why does it matter?

**Q28.8 [S] (Code)** What is wrong with this build?

```dockerfile
COPY . .
```

- **Q28.8.1:** What is missing, and what impact does it have?

**Q28.9 [S] (Code)** What is wrong with this build order?

```dockerfile
COPY . .
RUN dotnet restore
RUN dotnet build
```

- **Q28.9.1:** What caching behavior results?

**Q28.10 [S] (Code)** What is wrong with this Dockerfile?

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0
COPY . .
RUN dotnet publish -c Release -o /app
ENTRYPOINT ["dotnet", "app.dll"]
```

- **Q28.10.1:** What is missing, and what problems does it cause?

**Q28.11 [S] (Code)** What is wrong with this entrypoint form?

```dockerfile
ENTRYPOINT dotnet app.dll
```

- **Q28.11.1:** How does signal handling differ?

**Q28.12 [S] (Code)** What is wrong with this container user?

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:10.0
COPY . /app
WORKDIR /app
USER root
ENTRYPOINT ["dotnet", "app.dll"]
```

- **Q28.12.1:** What security risk does it introduce?

**Q28.13 [S] (Code)** What is wrong with this volume configuration?

```yaml
volumes:
  - ./data:/app/data
```

- **Q28.13.1:** When is this appropriate, and when is it not?

**Q28.14 [S] (Code)** What is wrong with this named volume setup?

```yaml
volumes:
  - db-data:/var/lib/postgresql/data
```

- **Q28.14.1:** What is missing from this configuration?

**Q28.15 [S] (Code)** What is wrong with this published port?

```yaml
ports:
  - "5432:5432"
```

- **Q28.15.1:** What is exposed, and how would you restrict it?

**Q28.16 [S] (Code)** What is missing from this service?

```yaml
services:
  api:
    image: myapp:latest
    ports:
      - "8080:8080"
```

- **Q28.16.1:** What operational feature is missing?

**Q28.17 [S] (Code)** What is missing from this Compose service?

```yaml
services:
  api:
    image: myapp:latest
    # No restart policy
```

- **Q28.17.1:** What behavior results on failure?

**Q28.18 [S] (Code)** What is wrong with this configuration?

```yaml
environment:
  - DB_PASSWORD=secret123
```

- **Q28.18.1:** Where is the secret visible, and what would you use instead?

**Q28.19 [S] (Code)** What is wrong with this multi-stage build?

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY . .
RUN dotnet publish -c Release -o /app

FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app
# No COPY --from=build
ENTRYPOINT ["dotnet", "app.dll"]
```

- **Q28.19.1:** What is missing?

**Q28.20 [S] (Code)** What is wrong with this restore step?

```dockerfile
RUN dotnet restore
```

- **Q28.20.1:** What would improve build performance?

**Q28.21 [S] (Code)** What is wrong with this runtime configuration?

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:10.0
COPY . /app
WORKDIR /app
ENTRYPOINT ["dotnet", "app.dll"]
```

- **Q28.21.1:** What user runs the application, and what security risk does that introduce?

---

## 29. Scenario-Based Interviews

Long-form scenarios for a 20–40 minute interview conversation. Each opens with a realistic situation; follow-ups explore diagnosis, trade-offs, and prevention.

**Q29.1 [S] (Scenario)** A container starts and exits immediately with code 0.

*Short alternative (optional):* "Tell me how you've debugged a container that won't stay running."

- **Q29.1.1:** How would you determine whether the command, process model, or application behavior is responsible?
- **Q29.1.2:** What commands would you use, and in what order?
- **Q29.1.3:** How would you prevent the issue in future Dockerfiles?

**Q29.2 [S] (Scenario)** An ASP.NET Core container works locally but is unreachable through the published port.

- **Q29.2.1:** Which address binding and port mappings would you inspect?
- **Q29.2.2:** What would you fix?
- **Q29.2.3:** How would you prevent recurrence?

**Q29.3 [S] (Scenario)** An application tries to connect to a database at `localhost` from inside its container and fails.

- **Q29.3.1:** How should the connection be configured?
- **Q29.3.2:** What would you change?
- **Q29.3.3:** How would you make this discovery easier for developers?

**Q29.4 [S] (Scenario)** Two Compose services start together, but the API fails because the database is not ready.

- **Q29.4.1:** Why is startup order insufficient?
- **Q29.4.2:** How would you handle readiness?
- **Q29.4.3:** How would you test the fix?

**Q29.5 [S] (Scenario)** A container can reach services by IP but not by name.

- **Q29.5.1:** How would you troubleshoot its network and DNS configuration?
- **Q29.5.2:** What would you fix?
- **Q29.5.3:** How would you prevent recurrence?

**Q29.6 [S] (Scenario)** A bind-mounted directory works on the host but produces permission errors in the container.

- **Q29.6.1:** How would you diagnose UID, GID, and mount permissions?
- **Q29.6.2:** What would you change?
- **Q29.6.3:** How would you standardize this for the team?

**Q29.7 [S] (Scenario)** A deployment enters a restart loop after a health check is added.

- **Q29.7.1:** How would you distinguish an incorrect check from an unhealthy application?
- **Q29.7.2:** What would you fix?
- **Q29.7.3:** How would you prevent recurrence?

**Q29.8 [S] (Scenario)** A container receives `SIGTERM` but does not shut down before being killed.

- **Q29.8.1:** What would you inspect in the entrypoint and application?
- **Q29.8.2:** What would you change?
- **Q29.8.3:** How would you test graceful shutdown?

**Q29.9 [S] (Scenario)** An image works on a developer's machine but fails with `exec format error` in CI.

- **Q29.9.1:** How would you diagnose the platform mismatch?
- **Q29.9.2:** What would you fix?
- **Q29.9.3:** How would you prevent recurrence?

**Q29.10 [S] (Scenario)** Container memory usage grows until the process is killed without an application exception.

- **Q29.10.1:** How would you confirm and investigate an OOM termination?
- **Q29.10.2:** What would you change?
- **Q29.10.3:** How would you prevent recurrence?

**Q29.11 [S] (Scenario)** Docker reports no space left even though application data is small.

- **Q29.11.1:** Which image, layer, volume, log, and build-cache usage would you inspect?
- **Q29.11.2:** What would you clean up?
- **Q29.11.3:** How would you prevent recurrence?

**Q29.12 [S] (Scenario)** HTTPS calls fail only inside containers because the certificate issuer is untrusted.

- **Q29.12.1:** How would you identify the trust-chain or proxy issue?
- **Q29.12.2:** What would you fix?
- **Q29.12.3:** How would you handle this for future images?

**Q29.13 [S] (Scenario)** A .NET image is several gigabytes and contains the SDK in production.

- **Q29.13.1:** How would you redesign its Dockerfile?
- **Q29.13.2:** What would you measure before and after?
- **Q29.13.3:** How would you standardize this for other services?

**Q29.14 [S] (Scenario)** Source changes invalidate `dotnet restore` on every build.

- **Q29.14.1:** How would you reorder Dockerfile instructions for better cache reuse?
- **Q29.14.2:** What would you change?
- **Q29.14.3:** How would you measure the improvement?

**Q29.15 [S] (Scenario)** A secret passed as a build argument is visible in image history.

- **Q29.15.1:** How would you remove it and prevent future leakage?
- **Q29.15.2:** What would you use instead?
- **Q29.15.3:** How would you audit the current image estate for the same issue?

**Q29.16 [S] (Scenario)** A team uses `latest` for every deployment.

- **Q29.16.1:** What reproducibility and rollback problems does this create?
- **Q29.16.2:** What tagging strategy would you recommend?
- **Q29.16.3:** How would you migrate existing deployments?

**Q29.17 [S] (Scenario)** A security scan finds a critical vulnerability in the base image but not in application packages.

- **Q29.17.1:** What rebuild and validation process would you follow?
- **Q29.17.2:** What would you change about the base-image policy?
- **Q29.17.3:** How would you communicate the fix to stakeholders?

**Q29.18 [S] (Scenario)** A minimal image reduces vulnerabilities but lacks tools needed during incidents.

- **Q29.18.1:** How would you balance security, compatibility, and diagnostics?
- **Q29.18.2:** What would you recommend?
- **Q29.18.3:** How would you test the balance?

**Q29.19 [S] (Scenario)** The same image must run on AMD64 and ARM64 hosts.

- **Q29.19.1:** How would you build, test, and publish it?
- **Q29.19.2:** What would you implement?
- **Q29.19.3:** How would you verify both architectures work?

**Q29.20 [S] (Scenario)** Build times are slow across ephemeral CI agents.

- **Q29.20.1:** How would you design remote cache and layer reuse?
- **Q29.20.2:** What would you change?
- **Q29.20.3:** How would you measure improvement?

**Q29.21 [S] (Scenario)** A service is accessible from the host but not from another container.

- **Q29.21.1:** How do published ports and container networks differ in this case?
- **Q29.21.2:** What would you fix?
- **Q29.21.3:** How would you prevent recurrence?

**Q29.22 [S] (Scenario)** A host port remains unavailable after a container is removed.

- **Q29.22.1:** How would you identify whether another process or the Docker backend owns it?
- **Q29.22.2:** What would you do?
- **Q29.22.3:** How would you prevent recurrence?

**Q29.23 [S] (Scenario)** Database performance is poor when its files are bind-mounted from a Windows or macOS host.

- **Q29.23.1:** What storage alternatives would you evaluate?
- **Q29.23.2:** What would you change?
- **Q29.23.3:** How would you communicate the trade-off to developers?

**Q29.24 [S] (Scenario)** A container is CPU-throttled despite low average host CPU.

- **Q29.24.1:** Which limits and runtime metrics would you inspect?
- **Q29.24.2:** What would you change?
- **Q29.24.3:** How would you verify the fix?

**Q29.25 [S] (Scenario)** An ASP.NET Core service exceeds its memory limit after moving into a container.

- **Q29.25.1:** How would you evaluate GC settings, allocations, and limit sizing?
- **Q29.25.2:** What would you change?
- **Q29.25.3:** How would you prevent recurrence?

**Q29.26 [S] (Scenario)** A named volume contains critical data, but the container must be replaced.

- **Q29.26.1:** How would you preserve, back up, and migrate the data?
- **Q29.26.2:** How would you verify the backup?
- **Q29.26.3:** How would you standardize this for the team?

**Q29.27 [S] (Scenario)** Thousands of containers create excessive logs and fill host disks.

- **Q29.27.1:** How would you design log collection and retention?
- **Q29.27.2:** What would you change?
- **Q29.27.3:** How would you prevent recurrence?

**Q29.28 [S] (Scenario)** A container requires privileged mode to access one host capability.

- **Q29.28.1:** How would you find a narrower permission model?
- **Q29.28.2:** What would you change?
- **Q29.28.3:** How would you verify the change?

**Q29.29 [S] (Scenario)** An application mounts the Docker socket to start sibling containers.

- **Q29.29.1:** What security boundary does this bypass?
- **Q29.29.2:** What alternatives exist?
- **Q29.29.3:** How would you migrate the application?

**Q29.30 [S] (Scenario)** A platform runs workloads from multiple teams on shared hosts.

- **Q29.30.1:** How would you assess whether container isolation is sufficient?
- **Q29.30.2:** What would you change?
- **Q29.30.3:** How would you test isolation?

**Q29.31 [S] (Scenario)** A company wants every process placed in its own container.

- **Q29.31.1:** How would lifecycle, scaling, communication, and operability guide the boundary?
- **Q29.31.2:** What would you recommend?
- **Q29.31.3:** How would you justify the recommendation?

**Q29.32 [S] (Scenario)** A stateful production database currently runs in Compose on one host.

- **Q29.32.1:** What durability, failover, backup, and operational risks would you address?
- **Q29.32.2:** What would you change?
- **Q29.32.3:** How would you migrate without downtime?

**Q29.33 [S] (Scenario)** Teams build from arbitrary public base images.

- **Q29.33.1:** How would you establish trusted-image and patch governance?
- **Q29.33.2:** What would you do?
- **Q29.33.3:** How would you enforce it?

**Q29.34 [S] (Scenario)** A registry outage blocks all new deployments.

- **Q29.34.1:** Which caching, replication, and recovery measures would you design?
- **Q29.34.2:** What would you implement?
- **Q29.34.3:** How would you test the design?

**Q29.35 [S] (Scenario)** Developers want production parity locally, but the production system has dozens of services.

- **Q29.35.1:** What would you reproduce and what would you simulate?
- **Q29.35.2:** What would you recommend?
- **Q29.35.3:** How would you measure developer productivity?

**Q29.36 [S] (Scenario)** A legacy .NET Framework application depends on Windows-only components.

- **Q29.36.1:** How would you evaluate Windows containers, modernization, or virtual machines?
- **Q29.36.2:** What would you recommend?
- **Q29.36.3:** How would you sequence the migration?

**Q29.37 [S] (Scenario)** An organization treats Docker Compose as its production orchestrator for critical multi-host workloads.

- **Q29.37.1:** Which platform capabilities are missing?
- **Q29.37.2:** What would you recommend?
- **Q29.37.3:** How would you sequence the migration?

**Q29.38 [L] (Scenario)** You are defining a containerization strategy for an organization with mixed workloads, legacy systems, and multiple teams.

- **Q29.38.1:** Which workloads would you containerize first?
- **Q29.38.2:** How would you sequence adoption?
- **Q29.38.3:** How would you handle workloads that cannot easily be containerized?
- **Q29.38.4:** How would you measure success?

**Q29.39 [L] (Scenario)** You are defining platform boundaries across Docker, Compose, and an orchestrator.

- **Q29.39.1:** What belongs at each layer?
- **Q29.39.2:** How would you handle migration between them?
- **Q29.39.3:** How would you govern consistency across teams?

**Q29.40 [L] (Scenario)** You are standardizing .NET container images across a platform with many services and teams.

- **Q29.40.1:** What base images, user defaults, and health checks would you standardize?
- **Q29.40.2:** How would you handle teams with unusual workloads?
- **Q29.40.3:** How would you measure adoption?

**Q29.41 [L] (Scenario)** You are designing supply-chain security for container images across an enterprise.

- **Q29.41.1:** What standards and tooling would you require?
- **Q29.41.2:** How would you sequence adoption?
- **Q29.41.3:** How would you handle teams that resist?

**Q29.42 [L] (Scenario)** You are building a troubleshooting methodology for a containerized platform.

- **Q29.42.1:** How would you organize the investigation process?
- **Q29.42.2:** What would you standardize across teams?
- **Q29.42.3:** How would you measure effectiveness?

**Q29.43 [A] (Scenario)** You are governing containerization across an enterprise with many teams, workloads, and regulatory obligations.

- **Q29.43.1:** What would you standardize, and what would you leave to teams?
- **Q29.43.2:** How would you handle regulated workloads?
- **Q29.43.3:** How would you measure whether the strategy is succeeding?
- **Q29.43.4:** How would you evolve the standards over time without breaking teams?

**Q29.44 [A] (Scenario)** You are deciding whether containers, virtual machines, or serverless is the right platform for a new workload.

- **Q29.44.1:** What evidence would you require?
- **Q29.44.2:** What alternatives would you evaluate?
- **Q29.44.3:** How would you sequence adoption if containers are chosen?
- **Q29.44.4:** How would you measure whether the choice was right?

**Q29.45 [A] (Scenario)** You are governing supply-chain security across an enterprise with many registries, base images, and external dependencies.

- **Q29.45.1:** What governance would you put in place?
- **Q29.45.2:** How would you handle teams that cannot meet the standard?
- **Q29.45.3:** How would you measure effectiveness?

---

*End of question bank.*