# Docker — Complete Interview Questions

Practical questions only. No repetition. Levels: **J** Junior · **M** Mid · **S** Senior · **L** Lead · **A** Architect. Follow-ups indented where they naturally occur in a real interview.

---

## 1. Prerequisites & Linux Fundamentals

- **(J)** What is a process?
  - What is a signal?
- **(J)** What are users and groups?
  - How do file permissions work?
- **(M)** What is a filesystem?
  - What is a path?
  - What is an environment variable?
- **(M)** What is an IP address?
  - What is a port?
  - What is DNS?
- **(M)** What is TCP?
  - What is TLS?
- **(S)** What is YAML?
  - Why is it used for configuration?
- **(S)** What is a .NET build?
  - What does `dotnet restore`, `build`, and `publish` do?
- **(L)** How would you explain Linux process isolation to a developer new to containers?
  - What assumptions would you correct?

---

## 2. Container Fundamentals

- **(J)** What is a container?
  - What problem does it solve?
- **(J)** What is the difference between an image and a container?
- **(M)** How do containers differ from virtual machines?
  - What is shared?
  - What is isolated?
- **(M)** What is a registry?
  - What is a repository?
- **(M)** What is a tag?
  - What is an image digest?
  - How do they differ?
- **(S)** What is the container lifecycle?
  - What states exist?
- **(S)** What is the writable container layer?
  - Why is it ephemeral?
- **(S)** What data must survive container replacement?
  - How would you persist it?
- **(L)** How would you explain containers to a non-technical stakeholder?
  - What analogy would you use?
- **(A)** How would you decide whether to use containers for a workload?
  - What factors matter?

---

## 3. Docker Architecture

- **(J)** What is the Docker CLI?
  - What is the Docker daemon?
- **(M)** How does the Docker CLI communicate with the daemon?
  - What is the Docker socket?
- **(M)** What is Docker Engine?
  - What is `containerd`?
- **(S)** How does Docker interact with a registry?
  - What happens during `docker pull`?
  - What happens during `docker push`?
- **(S)** What is the OCI specification?
  - What does it standardize?
- **(S)** What is a low-level runtime?
  - How does it relate to `containerd`?
- **(L)** How would you describe the Docker architecture to a new team member?
- **(A)** How would you choose between Docker Engine, containerd, and a managed container platform?

---

## 4. Essential Commands

- **(J)** What does `docker pull` do?
- **(J)** What does `docker build` do?
- **(J)** What does `docker run` do?
- **(J)** What does `docker ps` do?
- **(M)** What does `docker logs` do?
- **(M)** What does `docker exec` do?
- **(M)** What does `docker inspect` do?
- **(S)** What does `docker stop` do?
  - What does `docker rm` do?
  - How do they differ?
- **(S)** What does `docker image ls` do?
  - What does `docker image rm` do?
- **(S)** A container starts and exits immediately with code 0.
  - How would you determine whether the command, process model, or application behavior is responsible?
- **(L)** How would you debug a container that won't start?
  - What commands would you use?

---

## 5. Running Containers

- **(J)** What is foreground mode?
  - What is detached mode?
- **(M)** How do you name a container?
  - Why would you?
- **(M)** How do you pass environment variables?
- **(M)** How do you publish a port?
- **(S)** What is a bind mount?
  - What is a named volume?
  - How do they differ?
- **(S)** What is automatic removal?
  - When would you use it?
- **(S)** An ASP.NET Core container works locally but is unreachable through the published port.
  - Which address binding and port mappings would you inspect?
- **(S)** A container can reach services by IP but not by name.
  - How would you troubleshoot its network and DNS configuration?
- **(L)** How would you run a container for a production workload?
  - What options would you set?

---

## 6. Container Process Model

- **(J)** What is the main process?
  - Why does a container have one?
- **(M)** What happens when the main process exits?
  - Why does the container stop?
- **(M)** What is the ephemeral writable layer?
  - What happens to data when the container is removed?
- **(S)** What is PID 1?
  - Why are its responsibilities important?
- **(S)** What is signal forwarding?
  - How does it work?
- **(S)** What is zombie-process reaping?
  - When does it matter?
- **(S)** What is an init process?
  - When would you use one?
- **(S)** A container receives `SIGTERM` but does not shut down before being killed.
  - What would you inspect in the entrypoint and application?
- **(L)** How would you design a container for graceful shutdown?
- **(A)** How would you handle process management across many containers?

---

## 7. Dockerfile Fundamentals

- **(J)** What is a Dockerfile?
- **(J)** What does `FROM` do?
- **(J)** What does `WORKDIR` do?
- **(J)** What does `COPY` do?
- **(M)** What does `RUN` do?
- **(M)** What does `ENV` do?
- **(M)** What does `EXPOSE` do?
  - Does it publish a port?
- **(S)** What does `USER` do?
  - Why is it important?
- **(S)** What is `ENTRYPOINT`?
  - What is `CMD`?
  - How do they differ?
- **(S)** What is exec form?
  - What is shell form?
  - When would you use each?
- **(S)** A .NET image is several gigabytes and contains the SDK in production.
  - How would you redesign its Dockerfile?
- **(S)** Source changes invalidate `dotnet restore` on every build.
  - How would you reorder Dockerfile instructions for better cache reuse?
- **(L)** How would you review a Dockerfile?
  - What would you check?

---

## 8. Image Construction

- **(J)** What is a build context?
  - Why does it matter?
- **(M)** What is `.dockerignore`?
  - Why should a project use it?
- **(M)** What is an image layer?
  - How do layers work?
- **(S)** How does the Docker build cache work?
  - What invalidates a layer?
- **(S)** What is an image tag?
  - How would you tag images?
- **(S)** A team uses `latest` for every deployment.
  - What reproducibility and rollback problems does this create?
- **(S)** Build times are slow across ephemeral CI agents.
  - How would you design remote cache and layer reuse?
- **(L)** How would you optimize a Docker build?
  - What would you measure?
- **(A)** How would you establish image build standards across a platform?

---

## 9. Basic Networking

- **(J)** What is a published host port?
  - What is a container port?
  - How do they differ?
- **(M)** Why does `localhost` inside a container not refer to the host?
- **(M)** What is the default bridge network?
  - How does it work?
- **(S)** What is a user-defined bridge network?
  - How does it differ from the default?
- **(S)** How do containers discover one another on a user-defined network?
- **(S)** A service is accessible from the host but not from another container.
  - How do published ports and container networks differ in this case?
- **(S)** A host port remains unavailable after a container is removed.
  - How would you identify whether another process or the Docker backend owns it?
- **(L)** How would you design container networking?
- **(A)** How would you govern networking across a platform?

---

## 10. Basic Storage

- **(J)** What is the writable container layer?
- **(M)** What is a bind mount?
  - When would you use one?
- **(M)** What is a named volume?
  - When would you use one?
- **(S)** What are the differences between bind mounts and named volumes?
- **(S)** A bind-mounted directory works on the host but produces permission errors in the container.
  - How would you diagnose UID, GID, and mount permissions?
- **(S)** Database performance is poor when its files are bind-mounted from a Windows or macOS host.
  - What storage alternatives would you evaluate?
- **(L)** How would you design storage for a stateful container?
- **(A)** How would you govern data persistence across a platform?

---

## 11. Registry Workflow

- **(J)** How do you log in to a registry?
- **(M)** How do you tag an image?
  - How do you push it?
- **(M)** How do you pull an image?
- **(S)** What is image promotion?
  - Why should the same image be used across environments?
- **(S)** A registry outage blocks all new deployments.
  - Which caching, replication, and recovery measures would you design?
- **(L)** How would you design a registry strategy?
- **(A)** How would you govern registry operations across an enterprise?

---

## 12. Docker Compose Fundamentals

- **(J)** What is Docker Compose?
  - What problem does it solve?
- **(M)** What is a service?
  - How do you define one?
- **(M)** How do you define images and builds?
- **(M)** How do you define ports?
  - How do you define environment variables?
- **(S)** How do you define networks?
  - How do you define volumes?
- **(S)** How do you start, stop, and view logs?
- **(S)** Two Compose services start together, but the API fails because the database is not ready.
  - Why is startup order insufficient, and how would you handle readiness?
- **(S)** Does `depends_on` guarantee that a dependency is ready?
  - What would you use instead?
- **(L)** How would you design a Compose-based development environment?
- **(A)** How would you govern Compose usage across a platform?

---

## 13. Dockerfile Design

- **(S)** What is a multi-stage build?
  - Why is it useful?
- **(S)** What is a build-stage dependency?
  - What is a runtime-stage dependency?
- **(S)** How would you order layers for cache reuse?
- **(S)** Why pin base images and dependencies?
- **(S)** What is the difference between `ARG` and `ENV`?
- **(S)** Why run as a non-root user?
- **(S)** What is a minimal runtime image?
  - When would you use one?
- **(S)** A secret passed as a build argument is visible in image history.
  - How would you remove it and prevent future leakage?
- **(S)** A security scan finds a critical vulnerability in the base image but not in application packages.
  - What rebuild and validation process would you follow?
- **(S)** A minimal image reduces vulnerabilities but lacks tools needed during incidents.
  - How would you balance security, compatibility, and diagnostics?
- **(L)** How would you design a production Dockerfile?
- **(A)** How would you standardize Dockerfile design across an enterprise?

---

## 14. .NET Container Images

- **(S)** What is the SDK image?
  - What is the ASP.NET Core runtime image?
  - How do they differ?
- **(S)** What is a restore stage?
  - What is a publish stage?
- **(S)** Why copy project files before source for restore caching?
- **(S)** What is framework-dependent publishing?
- **(S)** How does ASP.NET Core choose its listening address and port in a container?
- **(S)** How do .NET applications receive configuration and secrets in containers?
- **(S)** What is a non-root .NET image?
  - Why would you use one?
- **(S)** How does the .NET GC respond to container memory limits?
- **(S)** How do you persist ASP.NET Core Data Protection keys when required?
- **(S)** How do you collect .NET traces, counters, and dumps from a container?
- **(S)** An ASP.NET Core service exceeds its memory limit after moving into a container.
  - How would you evaluate GC settings, allocations, and limit sizing?
- **(L)** How would you design .NET container images?
- **(A)** How would you standardize .NET container images across a platform?

---

## 15. Container Networking

- **(S)** What is a user-defined bridge network?
  - How does it work?
- **(S)** What is automatic DNS by service name?
- **(S)** What is port publishing and NAT?
- **(S)** What is binding to loopback versus all interfaces?
- **(S)** How would you access host services from a container?
- **(S)** What is the difference between `EXPOSE` and published ports?
- **(S)** A container can reach services by IP but not by name.
  - How would you troubleshoot its network and DNS configuration?
- **(S)** HTTPS calls fail only inside containers because the certificate issuer is untrusted.
  - How would you identify the trust-chain or proxy issue?
- **(L)** How would you design container networking for a platform?
- **(A)** How would you govern networking across an enterprise?

---

## 16. Persistent Storage

- **(S)** What is a bind mount?
  - What is a named volume?
- **(S)** What is a read-only mount?
  - When would you use one?
- **(S)** How do file ownership and permissions work?
- **(S)** How would you back up a volume?
  - How would you migrate it?
- **(S)** How would you store database data in a volume?
- **(S)** A named volume contains critical data, but the container must be replaced.
  - How would you preserve, back up, and migrate the data?
- **(S)** A container is CPU-throttled despite low average host CPU.
  - Which limits and runtime metrics would you inspect?
- **(L)** How would you design persistent storage for containers?
- **(A)** How would you govern storage across an enterprise?

---

## 17. Docker Compose (Intermediate)

- **(S)** How does service-to-service discovery work?
- **(S)** What are environment files?
  - How does variable interpolation work?
- **(S)** What is configuration precedence?
  - How does it work?
- **(S)** What is a health check?
  - How would you define one?
- **(S)** What is startup order?
  - What is readiness?
  - How do they differ?
- **(S)** What is a restart policy?
  - When would you use each?
- **(S)** What are profiles?
  - What are overrides?
- **(S)** How should secrets and sensitive configuration be handled?
- **(S)** Two Compose services start together, but the API fails because the database is not ready.
  - Why is startup order insufficient, and how would you handle readiness?
- **(L)** How would you design a Compose-based environment?
- **(A)** How would you govern Compose usage across an enterprise?

---

## 18. Health & Lifecycle

- **(S)** What is a container health check?
  - How does it work?
- **(S)** What is liveness?
  - What is readiness?
  - How do they differ?
- **(S)** What is `SIGTERM`?
  - How does graceful shutdown work?
- **(S)** What is stop timeout?
  - How would you configure it?
- **(S)** What is restart behavior?
  - When would you use each policy?
- **(S)** A deployment enters a restart loop after a health check is added.
  - How would you distinguish an incorrect check from an unhealthy application?
- **(S)** What should a production container health check verify?
- **(L)** How would you design health and lifecycle for a container?
- **(A)** How would you govern lifecycle management across a platform?

---

## 19. Resource Management

- **(S)** What is a memory limit?
  - What happens when it is exceeded?
- **(S)** What is a CPU limit?
  - How does it work?
- **(S)** What is a process limit?
- **(S)** What is OOM termination?
  - How would you diagnose it?
- **(S)** Container memory usage grows until the process is killed without an application exception.
  - How would you confirm and investigate an OOM termination?
- **(S)** A container is CPU-throttled despite low average host CPU.
  - Which limits and runtime metrics would you inspect?
- **(L)** How would you size container resources?
- **(A)** How would you govern resource management across an enterprise?

---

## 20. Logging & Diagnostics

- **(S)** What is standard output?
  - What is standard error?
- **(S)** What is a logging driver?
  - How does it work?
- **(S)** What is log rotation?
  - Why is it important?
- **(S)** What is an exit code?
  - How would you use it?
- **(S)** How would you inspect a container?
  - How would you inspect an image?
- **(S)** What is process and resource statistics?
- **(S)** Thousands of containers create excessive logs and fill host disks.
  - How would you design log collection and retention?
- **(S)** How should logs be emitted and collected from containers?
- **(L)** How would you design logging for containers?
- **(A)** How would you govern observability across a platform?

---

## 21. Security Basics

- **(S)** What is a trusted base image?
  - How would you verify one?
- **(S)** What is a least-privilege user?
  - Why is it important?
- **(S)** What is secret injection?
  - Why not bake secrets into images?
- **(S)** What is image vulnerability scanning?
  - When would you run it?
- **(S)** What is the Docker socket risk?
  - Why is mounting it dangerous?
- **(S)** What is a read-only filesystem?
  - When would you use one?
- **(S)** A container requires privileged mode to access one host capability.
  - How would you find a narrower permission model?
- **(S)** An application mounts the Docker socket to start sibling containers.
  - What security boundary does this bypass, and what alternatives exist?
- **(L)** How would you secure a container?
- **(A)** How would you govern container security across an enterprise?

---

## 22. Development Workflow

- **(S)** What is a source bind mount?
  - How does it help development?
- **(S)** What is hot reload?
  - How does it work?
- **(S)** What is a development image?
  - What is a production image?
  - How do they differ?
- **(S)** What is a reproducible local dependency?
  - How would you implement it with Compose?
- **(S)** Developers want production parity locally, but the production system has dozens of services.
  - What would you reproduce and what would you simulate?
- **(L)** How would you design a development workflow?
- **(A)** How would you govern development workflows across an enterprise?

---

## 23. CI/CD Workflow

- **(S)** What are the stages of a container CI/CD pipeline?
- **(S)** What is immutable image promotion?
  - Why is it important?
- **(S)** What are commit tags?
  - What are release tags?
- **(S)** What is registry authentication?
  - How would you manage it?
- **(S)** Build times are slow across ephemeral CI agents.
  - How would you design remote cache and layer reuse?
- **(L)** How would you design a CI/CD pipeline for containers?
- **(A)** How would you govern CI/CD across an enterprise?

---

## 24. Container Internals

- **(S)** What is a Linux namespace?
  - What does it isolate?
- **(S)** What is a control group?
  - What does it limit?
- **(S)** What is an overlay filesystem?
  - How does copy-on-write work?
- **(S)** What is the OCI image specification?
  - What is the OCI runtime specification?
- **(S)** What is `containerd`?
  - What is a low-level runtime?
- **(S)** What is container isolation?
  - How does it differ from virtualization?
- **(S)** A container works on a developer's machine but fails with `exec format error` in CI.
  - How would you diagnose the platform mismatch?
- **(L)** How would you explain container internals to a team?
- **(A)** How would you make architectural decisions based on container internals?

---

## 25. BuildKit

- **(S)** What is BuildKit?
  - How does it differ from the legacy builder?
- **(S)** What is parallel build execution?
- **(S)** What is a cache mount?
  - How would you use one?
- **(S)** What is an external cache?
  - What is a registry-backed cache?
- **(S)** What is a build secret?
  - How would you use one?
- **(S)** What is an SSH mount?
- **(S)** What is a named build stage?
  - What is a target?
- **(S)** What is a reproducible build?
  - Why is it important?
- **(S)** Build times are slow across ephemeral CI agents.
  - How would you design remote cache and layer reuse?
- **(L)** How would you optimize a BuildKit build?
- **(A)** How would you govern BuildKit usage across an enterprise?

---

## 26. Multi-Platform Images

- **(S)** What is an image index?
  - What is a manifest?
- **(S)** What is `buildx`?
  - How does it work?
- **(S)** What is AMD64?
  - What is ARM64?
- **(S)** What is a native build?
  - What is emulation?
  - When would you use each?
- **(S)** The same image must run on AMD64 and ARM64 hosts.
  - How would you build, test, and publish it?
- **(S)** An image works on a developer's machine but fails with `exec format error` in CI.
  - How would you diagnose the platform mismatch?
- **(L)** How would you design multi-platform builds?
- **(A)** How would you govern multi-platform images across an enterprise?

---

## 27. Advanced Networking

- **(S)** What is bridge networking?
  - What is host networking?
  - What is none networking?
- **(S)** What is Docker DNS behavior?
- **(S)** What is NAT?
  - What are firewall rules?
- **(S)** How would you troubleshoot a network namespace?
- **(S)** What is MTU?
  - What are proxy-related failures?
- **(S)** A container can reach services by IP but not by name.
  - How would you troubleshoot its network and DNS configuration?
- **(S)** HTTPS calls fail only inside containers because the certificate issuer is untrusted.
  - How would you identify the trust-chain or proxy issue?
- **(L)** How would you design advanced networking?
- **(A)** How would you govern networking across an enterprise?

---

## 28. Advanced Storage

- **(S)** What is overlay copy-on-write?
  - How does it work?
- **(S)** What is storage-driver performance?
  - How would you measure it?
- **(S)** What is a volume driver?
  - When would you use one?
- **(S)** What is a temporary filesystem?
  - When would you use one?
- **(S)** What is host and container UID/GID mapping?
  - Why does it matter?
- **(S)** Database performance is poor when its files are bind-mounted from a Windows or macOS host.
  - What storage alternatives would you evaluate?
- **(L)** How would you design advanced storage?
- **(A)** How would you govern storage across an enterprise?

---

## 29. Process & Signal Handling

- **(S)** What is PID 1?
  - What are its responsibilities?
- **(S)** What is signal forwarding?
  - How would you implement it?
- **(S)** What is zombie-process reaping?
  - When does it matter?
- **(S)** What is an init process?
  - When would you use one?
- **(S)** How does ASP.NET Core handle graceful shutdown?
- **(S)** A container receives `SIGTERM` but does not shut down before being killed.
  - What would you inspect in the entrypoint and application?
- **(L)** How would you design process and signal handling?
- **(A)** How would you govern process management across a platform?

---

## 30. Resource Behavior

- **(S)** What are CPU shares?
  - What are CPU quotas?
- **(S)** What are memory limits?
  - How does OOM selection work?
- **(S)** What is container-aware .NET GC?
  - How does it work?
- **(S)** What is file-descriptor exhaustion?
  - What is process exhaustion?
- **(S)** What is disk exhaustion?
  - What is inode exhaustion?
- **(S)** Docker reports no space left even though application data is small.
  - Which image, layer, volume, log, and build-cache usage would you inspect?
- **(L)** How would you design for resource behavior?
- **(A)** How would you govern resource management across an enterprise?

---

## 31. Image Optimization

- **(S)** How would you reduce build context?
- **(S)** How would you reuse dependencies and layers?
- **(S)** How would you remove unnecessary build tools?
- **(S)** What is a distroless image?
  - What is a .NET chiseled image?
- **(S)** What is the trade-off between size and compatibility?
  - What about diagnostics?
- **(S)** A minimal image reduces vulnerabilities but lacks tools needed during incidents.
  - How would you balance security, compatibility, and diagnostics?
- **(S)** A .NET image is several gigabytes and contains the SDK in production.
  - How would you redesign its Dockerfile?
- **(L)** How would you optimize an image?
- **(A)** How would you govern image optimization across an enterprise?

---

## 32. Supply-Chain Security

- **(S)** What is an image digest?
  - Why is it more secure than a tag?
- **(S)** What is a software bill of materials?
  - How would you generate one?
- **(S)** What is image signing?
  - What is provenance?
- **(S)** What is vulnerability scanning?
  - What is remediation?
- **(S)** What is a base-image update strategy?
- **(S)** How would you prevent secret leakage through layers and build history?
- **(S)** A secret passed as a build argument is visible in image history.
  - How would you remove it and prevent future leakage?
- **(S)** A security scan finds a critical vulnerability in the base image but not in application packages.
  - What rebuild and validation process would you follow?
- **(L)** How would you design supply-chain security?
- **(A)** How would you govern supply-chain security across an enterprise?

---

## 33. Runtime Hardening

- **(S)** What are Linux capabilities?
  - How would you minimize them?
- **(S)** What is seccomp?
  - What is AppArmor?
- **(S)** What is rootless Docker?
  - When would you use it?
- **(S)** What are user namespaces?
- **(S)** What is `no-new-privileges`?
- **(S)** What is a read-only root filesystem?
- **(S)** A container requires privileged mode to access one host capability.
  - How would you find a narrower permission model?
- **(S)** A platform runs workloads from multiple teams on shared hosts.
  - How would you assess whether container isolation is sufficient?
- **(L)** How would you harden container runtime?
- **(A)** How would you govern runtime hardening across an enterprise?

---

## 34. .NET Diagnostics in Containers

- **(S)** How do you collect runtime counters?
  - How do you collect traces?
- **(S)** How do you capture a memory dump?
- **(S)** What diagnostic tooling is available in minimal images?
- **(S)** How would you diagnose thread-pool starvation?
- **(S)** What is Data Protection key persistence?
  - How would you handle it in containers?
- **(S)** How do you collect .NET traces, counters, and dumps from a container?
- **(L)** How would you design .NET diagnostics for containers?
- **(A)** How would you govern diagnostics across a platform?

---

## 35. Production Troubleshooting

- **(S)** How would you diagnose a container exit?
  - What about a restart loop?
- **(S)** How would you diagnose a failed health check?
- **(S)** How would you diagnose a port conflict?
- **(S)** How would you diagnose DNS failure?
  - What about connectivity failure?
- **(S)** How would you diagnose a volume permission failure?
- **(S)** How would you diagnose an image architecture mismatch?
- **(S)** How would you diagnose a certificate trust failure?
- **(S)** How would you reclaim disk space?
- **(S)** A container starts and exits immediately with code 0.
  - How would you determine whether the command, process model, or application behavior is responsible?
- **(S)** Container memory usage grows until the process is killed without an application exception.
  - How would you confirm and investigate an OOM termination?
- **(L)** How would you lead a production troubleshooting effort?
- **(A)** How would you build a troubleshooting methodology?

---

## 36. Production Image Engineering

- **(S)** What is a deterministic build?
  - What is an auditable build?
- **(S)** What is a minimal trusted base-image inventory?
- **(S)** What is a patch and rebuild cadence?
- **(S)** How would you test compatibility across base-image updates?
- **(S)** How would you create debuggable production images without unnecessary attack surface?
- **(S)** A security scan finds a critical vulnerability in the base image but not in application packages.
  - What rebuild and validation process would you follow?
- **(L)** How would you engineer production images?
- **(A)** How would you govern image engineering across an enterprise?

---

## 37. Build-Performance Engineering

- **(S)** What is cache-key analysis?
  - How would you perform it?
- **(S)** What is remote BuildKit cache?
  - How would you use it?
- **(S)** What is a monorepo build context?
  - How would you optimize it?
- **(S)** What is a multi-platform build pipeline?
- **(S)** What is build parallelism?
  - What is registry bandwidth?
- **(S)** Build times are slow across ephemeral CI agents.
  - How would you design remote cache and layer reuse?
- **(L)** How would you optimize build performance?
- **(A)** How would you govern build performance across an enterprise?

---

## 38. Container Performance

- **(S)** What is startup latency?
  - What is image-pull latency?
- **(S)** What is filesystem overhead?
  - What is bind-mount overhead?
- **(S)** What is CPU throttling?
- **(S)** What is memory pressure?
  - How does GC behavior affect it?
- **(S)** What is network overhead?
  - What is DNS overhead?
- **(S)** How would you measure host versus container bottlenecks?
- **(S)** A container is CPU-throttled despite low average host CPU.
  - Which limits and runtime metrics would you inspect?
- **(S)** An ASP.NET Core service exceeds its memory limit after moving into a container.
  - How would you evaluate GC settings, allocations, and limit sizing?
- **(L)** How would you optimize container performance?
- **(A)** How would you govern performance across an enterprise?

---

## 39. Runtime Security Decisions

- **(S)** When would you choose rootless operation?
  - When rootful?
- **(S)** How would you minimize capabilities and syscalls?
- **(S)** What is workload identity?
  - Why is it better than static credentials?
- **(S)** What is admission control?
  - What is policy enforcement?
- **(S)** What is incident response for a compromised image?
- **(S)** A platform runs workloads from multiple teams on shared hosts.
  - How would you assess whether container isolation is sufficient?
- **(L)** How would you make runtime security decisions?
- **(A)** How would you govern runtime security across an enterprise?

---

## 40. Registry Operations

- **(S)** What is registry availability?
  - What is geographic replication?
- **(S)** What is retention?
  - What is garbage collection?
- **(S)** What is an immutability policy?
- **(S)** What is access control?
  - What are audit logs?
- **(S)** How would you recover from a registry outage?
- **(S)** A registry outage blocks all new deployments.
  - Which caching, replication, and recovery measures would you design?
- **(L)** How would you design registry operations?
- **(A)** How would you govern registry operations across an enterprise?

---

## 41. Stateful Workload Decisions

- **(S)** What is data durability?
  - Who owns backup?
- **(S)** What is volume failure?
  - How would you migrate?
- **(S)** When would you run a database in a container?
  - When would you not?
- **(S)** What are external managed storage trade-offs?
- **(S)** A stateful production database currently runs in Compose on one host.
  - What durability, failover, backup, and operational risks would you address?
- **(L)** How would you design for stateful workloads?
- **(A)** How would you govern stateful workloads across an enterprise?

---

## 42. Reliability & Operability

- **(S)** What is graceful deployment?
  - What is graceful termination?
- **(S)** What is health-check quality?
- **(S)** How would you collect logs and metrics?
- **(S)** How would you handle host and runtime upgrades?
- **(S)** What is capacity and disk management?
- **(S)** How would you design reliability and operability?
- **(S)** Thousands of containers create excessive logs and fill host disks.
  - How would you design log collection and retention?
- **(L)** How would you build reliability and operability?
- **(A)** How would you govern reliability across an enterprise?

---

## 43. Troubleshooting Methodology

- **(S)** How would you separate image faults?
  - Runtime faults?
  - Network faults?
  - Storage faults?
  - Host faults?
  - Application faults?
- **(S)** How would you reproduce with the exact image digest and configuration?
- **(S)** How would you inspect namespace and cgroup state?
- **(S)** How would you collect evidence before container replacement?
- **(S)** A container starts and exits immediately with code 0.
  - How would you determine whether the command, process model, or application behavior is responsible?
- **(L)** How would you build a troubleshooting methodology?
- **(A)** How would you govern troubleshooting across an enterprise?

---

## 44. Container Boundary Decisions

- **(S)** What belongs in one container?
  - What belongs in another?
- **(S)** What is a sidecar?
  - When would you use one?
- **(S)** What are shared lifecycle and scaling requirements?
- **(S)** How would you avoid containers as lightweight virtual machines?
- **(S)** A company wants every process placed in its own container.
  - How would lifecycle, scaling, communication, and operability guide the boundary?
- **(L)** How would you make container boundary decisions?
- **(A)** How would you govern container boundaries across an enterprise?

---

## 45. Containerization Strategy

- **(S)** Which workloads benefit from containers?
  - Which do not?
- **(S)** When would you use containers?
  - When virtual machines?
  - When serverless?
- **(S)** What is developer portability?
  - What is production complexity?
- **(S)** What are standardization goals?
  - How would you measure them?
- **(S)** A legacy .NET Framework application depends on Windows-only components.
  - How would you evaluate Windows containers, modernization, or virtual machines?
- **(L)** How would you define a containerization strategy?
- **(A)** How would you govern containerization across an enterprise?

---

## 46. Platform Boundaries

- **(S)** What are Docker Engine responsibilities?
  - What are Compose responsibilities?
- **(S)** What are orchestrator responsibilities?
- **(S)** What are managed container-platform trade-offs?
- **(S)** How would you avoid environment-specific image rebuilds?
- **(S)** An organization treats Docker Compose as its production orchestrator for critical multi-host workloads.
  - Which platform capabilities are missing?
- **(L)** How would you define platform boundaries?
- **(A)** How would you govern platform boundaries across an enterprise?

---

## 47. Image & Registry Governance

- **(S)** What is an approved base image?
  - How would you enforce it?
- **(S)** What is an internal registry?
  - What is a mirror?
- **(S)** What is signing?
  - What is provenance?
  - What is SBOM policy?
- **(S)** What is vulnerability response SLA?
- **(S)** What is image lifecycle?
  - What is retention?
- **(S)** Teams build from arbitrary public base images.
  - How would you establish trusted-image and patch governance?
- **(L)** How would you govern images and registries?
- **(A)** How would you build an image governance model?

---

## 48. Security Architecture

- **(S)** What is a host trust boundary?
  - What is a daemon trust boundary?
- **(S)** What is a rootless runtime?
  - When would you use it?
- **(S)** What is network segmentation?
- **(S)** What is a secret system?
  - What is a workload-identity system?
- **(S)** What are multi-tenant isolation requirements?
- **(S)** What is Docker socket policy?
  - What is privileged-container policy?
- **(S)** A company wants every process placed in its own container.
  - How would lifecycle, scaling, communication, and operability guide the boundary?
- **(S)** A platform runs workloads from multiple teams on shared hosts.
  - How would you assess whether container isolation is sufficient?
- **(L)** How would you design security architecture?
- **(A)** How would you govern security across an enterprise?

---

## 49. Networking Architecture

- **(S)** What is ingress?
  - What is egress?
- **(S)** What is service discovery?
- **(S)** What is TLS?
  - What is certificate management?
- **(S)** What is proxy integration?
  - What is corporate network integration?
- **(S)** Who owns network policy?
- **(S)** A service is accessible from the host but not from another container.
  - How do published ports and container networks differ in this case?
- **(L)** How would you design networking architecture?
- **(A)** How would you govern networking across an enterprise?

---

## 50. Storage Architecture

- **(S)** What is a stateless workload?
  - Why prefer it?
- **(S)** What is a persistent volume?
  - What is a backup strategy?
- **(S)** What is data locality?
- **(S)** What is disaster recovery?
- **(S)** Where would you place stateful services?
- **(S)** Database performance is poor when its files are bind-mounted from a Windows or macOS host.
  - What storage alternatives would you evaluate?
- **(S)** A named volume contains critical data, but the container must be replaced.
  - How would you preserve, back up, and migrate the data?
- **(L)** How would you design storage architecture?
- **(A)** How would you govern storage across an enterprise?

---

## 51. .NET Container Platform Standards

- **(S)** What are supported .NET versions?
  - What are supported base-image versions?
- **(S)** What is a multi-stage Dockerfile template?
- **(S)** What are non-root defaults?
  - What are health-check defaults?
- **(S)** What are OpenTelemetry standards?
  - What are diagnostics standards?
- **(S)** What are GC and resource-limit guidelines?
- **(S)** How would you design .NET container platform standards?
  - How would you enforce them?
- **(L)** How would you govern .NET container standards?
- **(A)** How would you build a .NET container platform?

---

## 52. Developer Experience

- **(S)** What is a reproducible local environment?
- **(S)** What is a Compose-based dependency stack?
- **(S)** What is a fast inner-loop build?
- **(S)** What is a standard debugging workflow?
- **(S)** How would you achieve production parity without reproducing the entire platform locally?
- **(S)** Developers want production parity locally, but the production system has dozens of services.
  - What would you reproduce and what would you simulate?
- **(L)** How would you design developer experience?
- **(A)** How would you govern developer experience across an enterprise?

---

## 53. Migration & Operations

- **(S)** What is incremental container adoption?
- **(S)** What is legacy application compatibility?
- **(S)** What is a runtime upgrade?
  - What is a base-image upgrade?
- **(S)** What is rollback strategy?
- **(S)** How would you measure cost, reliability, and security?
- **(S)** A legacy .NET Framework application depends on Windows-only components.
  - How would you evaluate Windows containers, modernization, or virtual machines?
- **(L)** How would you design a migration?
- **(A)** How would you govern migration across an enterprise?

---

## 54. Scenario-Based Questions — Debugging & Production Failures

**S1. Container Exits Immediately**
A container starts and exits immediately with code 0.
- How would you determine whether the command, process model, or application behavior is responsible?
- What would you check?

**S2. Unreachable Published Port**
An ASP.NET Core container works locally but is unreachable through the published port.
- Which address binding and port mappings would you inspect?
- What would you fix?

**S3. localhost Database Connection**
An application tries to connect to a database at `localhost` from inside its container and fails.
- How should the connection be configured?
- What would you change?

**S4. Database Not Ready**
Two Compose services start together, but the API fails because the database is not ready.
- Why is startup order insufficient, and how would you handle readiness?
- What would you implement?

**S5. DNS Fails by Name**
A container can reach services by IP but not by name.
- How would you troubleshoot its network and DNS configuration?
- What would you fix?

**S6. Bind Mount Permission Errors**
A bind-mounted directory works on the host but produces permission errors in the container.
- How would you diagnose UID, GID, and mount permissions?
- What would you change?

**S7. Restart Loop After Health Check**
A deployment enters a restart loop after a health check is added.
- How would you distinguish an incorrect check from an unhealthy application?
- What would you fix?

**S8. SIGTERM Not Handled**
A container receives `SIGTERM` but does not shut down before being killed.
- What would you inspect in the entrypoint and application?
- What would you change?

**S9. exec format error**
An image works on a developer's machine but fails with `exec format error` in CI.
- How would you diagnose the platform mismatch?
- What would you fix?

**S10. OOM Kill Without Exception**
Container memory usage grows until the process is killed without an application exception.
- How would you confirm and investigate an OOM termination?
- What would you change?

**S11. No Space Left**
Docker reports no space left even though application data is small.
- Which image, layer, volume, log, and build-cache usage would you inspect?
- What would you clean up?

**S12. Untrusted Certificate**
HTTPS calls fail only inside containers because the certificate issuer is untrusted.
- How would you identify the trust-chain or proxy issue?
- What would you fix?

---

## 55. Scenario-Based Questions — Build & Image Decisions

**S13. Giant .NET Image**
A .NET image is several gigabytes and contains the SDK in production.
- How would you redesign its Dockerfile?
- What would you change?

**S14. Restore Cache Invalidated**
Source changes invalidate `dotnet restore` on every build.
- How would you reorder Dockerfile instructions for better cache reuse?
- What would you change?

**S15. Secret in Build History**
A secret passed as a build argument is visible in image history.
- How would you remove it and prevent future leakage?
- What would you change?

**S16. latest Tag**
A team uses `latest` for every deployment.
- What reproducibility and rollback problems does this create?
- What would you change?

**S17. Base Image Vulnerability**
A security scan finds a critical vulnerability in the base image but not in application packages.
- What rebuild and validation process would you follow?
- What would you do?

**S18. Minimal Image Lacks Tools**
A minimal image reduces vulnerabilities but lacks tools needed during incidents.
- How would you balance security, compatibility, and diagnostics?
- What would you change?

**S19. Multi-Platform Build**
The same image must run on AMD64 and ARM64 hosts.
- How would you build, test, and publish it?
- What would you implement?

**S20. Slow CI Build**
Build times are slow across ephemeral CI agents.
- How would you design remote cache and layer reuse?
- What would you change?

---

## 56. Scenario-Based Questions — Networking, Storage & Performance

**S21. Container Cannot Reach Container**
A service is accessible from the host but not from another container.
- How do published ports and container networks differ in this case?
- What would you fix?

**S22. Port Already in Use**
A host port remains unavailable after a container is removed.
- How would you identify whether another process or the Docker backend owns it?
- What would you do?

**S23. Bind Mount Performance**
Database performance is poor when its files are bind-mounted from a Windows or macOS host.
- What storage alternatives would you evaluate?
- What would you change?

**S24. CPU Throttling with Low Host CPU**
A container is CPU-throttled despite low average host CPU.
- Which limits and runtime metrics would you inspect?
- What would you change?

**S25. Memory Limit Exceeded**
An ASP.NET Core service exceeds its memory limit after moving into a container.
- How would you evaluate GC settings, allocations, and limit sizing?
- What would you change?

**S26. Image Pulls Dominate**
Image pulls dominate deployment time.
- How would you reduce transfer size and improve registry locality without unsafe caching?
- What would you change?

**S27. Volume Data Preservation**
A named volume contains critical data, but the container must be replaced.
- How would you preserve, back up, and migrate the data?
- What would you do?

**S28. Logs Fill Host Disk**
Thousands of containers create excessive logs and fill host disks.
- How would you design log collection and retention?
- What would you change?

---

## 57. Scenario-Based Questions — Security & Architecture

**S29. Privileged Mode Required**
A container requires privileged mode to access one host capability.
- How would you find a narrower permission model?
- What would you change?

**S30. Docker Socket Mounted**
An application mounts the Docker socket to start sibling containers.
- What security boundary does this bypass, and what alternatives exist?
- What would you change?

**S31. Multi-Team Shared Hosts**
A platform runs workloads from multiple teams on shared hosts.
- How would you assess whether container isolation is sufficient?
- What would you change?

**S32. Every Process in Its Own Container**
A company wants every process placed in its own container.
- How would lifecycle, scaling, communication, and operability guide the boundary?
- What would you recommend?

**S33. Stateful Database in Compose**
A stateful production database currently runs in Compose on one host.
- What durability, failover, backup, and operational risks would you address?
- What would you change?

**S34. Arbitrary Public Base Images**
Teams build from arbitrary public base images.
- How would you establish trusted-image and patch governance?
- What would you do?

**S35. Registry Outage**
A registry outage blocks all new deployments.
- Which caching, replication, and recovery measures would you design?
- What would you implement?

**S36. Production Parity Locally**
Developers want production parity locally, but the production system has dozens of services.
- What would you reproduce and what would you simulate?
- What would you recommend?

**S37. Legacy Windows-Only App**
A legacy .NET Framework application depends on Windows-only components.
- How would you evaluate Windows containers, modernization, or virtual machines?
- What would you recommend?

**S38. Compose as Production Orchestrator**
An organization treats Docker Compose as its production orchestrator for critical multi-host workloads.
- Which platform capabilities are missing?
- What would you recommend?

---

## 58. Code Reading & Debugging

Read each snippet. What is wrong, and how would you fix it?

**(S)** Container exits immediately
```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:10.0
COPY . /app
WORKDIR /app
# No ENTRYPOINT or CMD
```

**(S)** Wrong port binding
```dockerfile
EXPOSE 8080
```
```csharp
// Program.cs
app.Run("http://localhost:5000");
```

**(S)** localhost database
```csharp
var connectionString = "Server=localhost;Database=Orders;...";
```

**(S)** depends_on without health check
```yaml
services:
  api:
    depends_on:
      - db
```

**(S)** Secret in build arg
```dockerfile
ARG DB_PASSWORD
RUN echo "password=$DB_PASSWORD" > config
```

**(S)** latest tag
```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:latest
```

**(S)** Root user
```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:10.0
COPY . /app
WORKDIR /app
ENTRYPOINT ["dotnet", "app.dll"]
```

**(S)** No .dockerignore
```dockerfile
COPY . .
```
```
# No .dockerignore file
```

**(S)** Restore before copy project files
```dockerfile
COPY . .
RUN dotnet restore
RUN dotnet build
```

**(S)** Missing WORKDIR
```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0
COPY . .
RUN dotnet publish -c Release -o /app
ENTRYPOINT ["dotnet", "app.dll"]
```

**(S)** Shell form ENTRYPOINT
```dockerfile
ENTRYPOINT dotnet app.dll
```

**(S)** No non-root user
```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:10.0
COPY . /app
WORKDIR /app
USER root
ENTRYPOINT ["dotnet", "app.dll"]
```

**(S)** Bind mount in production
```yaml
volumes:
  - ./data:/app/data
```

**(S)** Named volume without backup
```yaml
volumes:
  - db-data:/var/lib/postgresql/data
```

**(S)** Published port binding to all interfaces
```yaml
ports:
  - "5432:5432"
```

**(S)** No health check
```yaml
services:
  api:
    image: myapp:latest
    ports:
      - "8080:8080"
```

**(S)** No restart policy
```yaml
services:
  api:
    image: myapp:latest
    # No restart policy
```

**(S)** Secrets in environment variables
```yaml
environment:
  - DB_PASSWORD=secret123
```

**(S)** Multi-stage build without copy from build stage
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

**(S)** No cache mount for NuGet
```dockerfile
RUN dotnet restore
```

**(S)** Running as root with read-write filesystem
```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:10.0
COPY . /app
WORKDIR /app
ENTRYPOINT ["dotnet", "app.dll"]
```

---

## 59. Real-World Scenario Scripts

**S39. The Container That Won't Start**
A container exits immediately.
- How would you investigate?
- What would you check?
- How would you fix it?

**S40. The Unreachable App**
An ASP.NET Core container is unreachable.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S41. The Database Connection Failure**
An app cannot reach its database.
- How would you investigate?
- What would you fix?
- How would you prevent recurrence?

**S42. The Startup Race**
Services start in the wrong order.
- How would you diagnose?
- What would you implement?
- How would you test?

**S43. The DNS Failure**
Containers cannot resolve each other.
- How would you investigate?
- What would you fix?
- How would you prevent recurrence?

**S44. The Permission Error**
A bind mount fails with permission errors.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S45. The OOM Kill**
A container is killed without an exception.
- How would you investigate?
- What would you change?
- How would you prevent recurrence?

**S46. The Slow Build**
CI builds take too long.
- How would you diagnose?
- What would you optimize?
- How would you measure improvement?

**S47. The Giant Image**
An image is several gigabytes.
- How would you analyze?
- What would you change?
- How would you prevent recurrence?

**S48. The Secret Leak**
A secret is exposed in image history.
- How would you contain?
- What would you fix?
- How would you prevent recurrence?

**S49. The Registry Outage**
A registry is unavailable.
- How would you recover?
- What would you change?
- How would you prevent recurrence?

**S50. The Security Scan**
A scan finds critical vulnerabilities.
- How would you prioritize?
- What would you fix first?
- How would you prevent recurrence?

**S51. The Log Flood**
Logs fill the host disk.
- How would you diagnose?
- What would you change?
- How would you prevent recurrence?

**S52. The Volume Migration**
A volume must be moved to a new host.
- How would you plan?
- What would you do?
- How would you validate?

**S53. The Multi-Platform Build**
An image must run on ARM64.
- How would you build?
- What would you test?
- How would you publish?

**S54. The Production Parity Gap**
Developers cannot reproduce production locally.
- How would you diagnose?
- What would you change?
- How would you measure improvement?

**S55. The Legacy Migration**
A legacy application must be containerized.
- How would you assess?
- What would you change?
- How would you validate?

**S56. The Platform Decision**
A team must choose between Docker, Kubernetes, and serverless.
- How would you evaluate?
- What would you recommend?
- What would you consider?

**S57. The Governance Problem**
Teams use inconsistent base images.
- How would you diagnose?
- What would you change?
- How would you govern?

**S58. The Cost Problem**
Container infrastructure costs grow.
- How would you analyze?
- What would you optimize?
- How would you govern?

---