# Docker

## 1. Prerequisites

- Linux command-line basics
- Processes, signals, users, groups, and file permissions
- Filesystems, paths, and environment variables
- Networking basics
  - IP addresses, DNS, ports, and TCP
  - HTTP and TLS
- Application build and dependency management
- YAML fundamentals
- Basic .NET build and configuration
  - `dotnet restore`, `build`, and `publish`
  - ASP.NET Core configuration and environment variables

## 2. Beginner

- Container fundamentals
  - Containers versus virtual machines
  - Image versus container
  - Registry and repository
  - Tag versus image digest
  - Container lifecycle
- Docker architecture
  - Docker CLI
  - Docker Engine and daemon
  - Registry interaction
- Essential commands
  - `docker pull`
  - `docker build`
  - `docker run`
  - `docker ps`
  - `docker logs`
  - `docker exec`
  - `docker inspect`
  - `docker stop` and `docker rm`
  - `docker image ls` and `docker image rm`
- Running containers
  - Foreground versus detached mode
  - Container names
  - Environment variables
  - Port publishing
  - Bind mounts and named volumes
  - Automatic removal
- Container process model
  - One main process
  - Process exit and container exit
  - Ephemeral writable container layer
  - Data that must survive container replacement
- Dockerfile fundamentals
  - `FROM`
  - `WORKDIR`
  - `COPY`
  - `RUN`
  - `ENV`
  - `EXPOSE`
  - `USER`
  - `ENTRYPOINT` and `CMD`
- Image construction
  - Build context
  - `.dockerignore`
  - Image layers
  - Layer cache basics
  - Image tags
- Basic networking
  - Published host port versus container port
  - Container `localhost` versus host `localhost`
  - Default bridge network
- Basic storage
  - Writable container layer
  - Bind mounts
  - Named volumes
- Registry workflow
  - Login
  - Tagging
  - Pushing and pulling
- Docker Compose fundamentals
  - Services
  - Images and builds
  - Ports
  - Environment variables
  - Networks
  - Volumes
  - Starting, stopping, and viewing logs

## 3. Intermediate

- Dockerfile design
  - Multi-stage builds
  - Build-stage versus runtime-stage dependencies
  - Layer ordering for cache reuse
  - Pinning base images and dependencies
  - Exec form versus shell form
  - `ENTRYPOINT` versus `CMD`
  - `ARG` versus `ENV`
  - Running as a non-root user
  - Minimal runtime images
- .NET container images
  - SDK versus ASP.NET Core runtime images
  - Restore and publish stages
  - Copying project files before source for restore caching
  - Framework-dependent publishing
  - ASP.NET Core port and URL configuration
  - Environment-specific configuration
  - Non-root .NET images
- Container networking
  - User-defined bridge networks
  - Automatic DNS by service or container name
  - Port publishing and NAT
  - Binding to loopback versus all interfaces
  - Accessing host services from a container
  - `EXPOSE` versus published ports
- Persistent storage
  - Bind mount versus named volume
  - Read-only mounts
  - File ownership and permissions
  - Volume backup and migration
  - Database data in volumes
- Docker Compose
  - Service-to-service discovery
  - Environment files and variable interpolation
  - Configuration precedence
  - Health checks
  - Startup order versus readiness
  - Restart policies
  - Profiles and overrides
  - Secrets and sensitive configuration
- Health and lifecycle
  - Container health checks
  - Liveness versus readiness concepts
  - `SIGTERM` and graceful shutdown
  - Stop timeout
  - Restart behavior
- Resource management
  - Memory limits
  - CPU limits
  - Process limits
  - Out-of-memory termination
- Logging and diagnostics
  - Standard output and standard error
  - Logging drivers
  - Log rotation
  - Exit codes
  - Container and image inspection
  - Process and resource statistics
- Security basics
  - Trusted base images
  - Least-privilege users
  - Secret injection rather than baking secrets into images
  - Image vulnerability scanning
  - Docker socket risk
  - Read-only filesystems
- Development workflow
  - Source bind mounts
  - Hot reload
  - Development versus production images
  - Reproducible local dependencies with Compose
- CI/CD workflow
  - Build, test, scan, tag, and push
  - Immutable image promotion
  - Commit and release tags
  - Registry authentication

## 4. Advanced

- Container internals
  - Linux namespaces
  - Control groups
  - Union or overlay filesystems
  - OCI image and runtime specifications
  - `containerd` and low-level runtimes
  - Container isolation versus virtualization
- BuildKit
  - Parallel build execution
  - Cache mounts
  - External and registry-backed cache
  - Build secrets
  - SSH mounts
  - Named build stages and targets
  - Reproducible builds
- Multi-platform images
  - Image indexes and manifests
  - `buildx`
  - AMD64 versus ARM64
  - Native builds versus emulation
- Advanced networking
  - Bridge, host, and none drivers
  - Docker DNS behavior
  - NAT and firewall rules
  - Network namespace troubleshooting
  - MTU and proxy-related failures
- Advanced storage
  - Overlay filesystem copy-on-write behavior
  - Storage-driver performance
  - Volume drivers
  - Temporary filesystems
  - Host and container UID/GID mapping
- Process and signal handling
  - PID 1 responsibilities
  - Signal forwarding
  - Zombie-process reaping
  - Init processes
  - Graceful ASP.NET Core shutdown
- Resource behavior
  - CPU shares versus quotas
  - Memory limits and OOM selection
  - Container-aware .NET GC
  - File-descriptor and process exhaustion
  - Disk and inode exhaustion
- Image optimization
  - Reducing build context
  - Dependency and layer reuse
  - Removing unnecessary build tools
  - Distroless and .NET chiseled images
  - Size versus compatibility and diagnostics
- Supply-chain security
  - Image digests
  - Software bills of materials
  - Image signing and provenance
  - Vulnerability scanning and remediation
  - Base-image update strategy
  - Preventing secret leakage through layers and build history
- Runtime hardening
  - Linux capabilities
  - Seccomp and AppArmor
  - Rootless Docker
  - User namespaces
  - `no-new-privileges`
  - Read-only root filesystem
- .NET diagnostics in containers
  - Runtime counters and traces
  - Memory dumps
  - Diagnostic tooling in minimal images
  - Diagnosing thread-pool starvation
  - Data Protection key persistence
- Production troubleshooting
  - Container exits and restart loops
  - Failed health checks
  - Port conflicts
  - DNS and connectivity failures
  - Volume permission failures
  - Image architecture mismatch
  - Certificate trust failures
  - Disk-space reclamation

## 5. Expert / Senior

- Production image engineering
  - Deterministic and auditable builds
  - Minimal trusted base-image inventory
  - Patch and rebuild cadence
  - Compatibility testing across base-image updates
  - Debuggable production images without unnecessary attack surface
- Build-performance engineering
  - Cache-key analysis
  - Remote BuildKit cache
  - Monorepo build contexts
  - Multi-platform build pipelines
  - Build parallelism and registry bandwidth
- Container performance
  - Startup and image-pull latency
  - Filesystem and bind-mount overhead
  - CPU throttling
  - Memory pressure and GC behavior
  - Network and DNS overhead
  - Measuring host versus container bottlenecks
- Runtime security decisions
  - Rootless versus rootful operation
  - Capability and syscall minimization
  - Workload identity instead of static credentials
  - Admission and policy enforcement
  - Incident response for compromised images
- Registry operations
  - Availability and geographic replication
  - Retention and garbage collection
  - Immutability policies
  - Access control and audit logs
  - Recovery from registry outage
- Stateful workload decisions
  - Data durability and backup ownership
  - Volume failure and migration
  - Database containers in development versus production
  - External managed storage trade-offs
- Reliability and operability
  - Graceful deployment and termination
  - Health-check quality
  - Log and metric collection
  - Host and runtime upgrades
  - Capacity and disk management
- Troubleshooting methodology
  - Separating image, runtime, network, storage, host, and application faults
  - Reproducing with the exact image digest and configuration
  - Inspecting namespace and cgroup state
  - Collecting evidence before container replacement
- Container boundary decisions
  - What belongs in one container
  - Sidecars and helper processes
  - Shared lifecycle and scaling requirements
  - Avoiding containers as lightweight virtual machines

## 6. Senior / Architect

- Containerization strategy
  - Workloads that benefit from containers
  - Containers versus virtual machines or serverless platforms
  - Developer portability versus production complexity
  - Standardization goals and measurable outcomes
- Platform boundaries
  - Docker Engine and Compose responsibilities
  - Container orchestrator responsibilities
  - Managed container-platform trade-offs
  - Avoiding environment-specific image rebuilds
- Image and registry governance
  - Approved base images
  - Internal registries and mirrors
  - Signing, provenance, and SBOM policy
  - Vulnerability response SLAs
  - Image lifecycle and retention
- Security architecture
  - Host and daemon trust boundaries
  - Rootless runtimes
  - Network segmentation
  - Secret and workload-identity systems
  - Multi-tenant isolation requirements
  - Docker socket and privileged-container policy
- Networking architecture
  - Ingress and egress controls
  - Service discovery
  - TLS and certificate management
  - Proxy and corporate network integration
  - Network policy ownership
- Storage architecture
  - Stateless workload preference
  - Persistent volume and backup strategy
  - Data locality
  - Disaster recovery
  - Stateful service placement
- .NET container platform standards
  - Supported .NET and base-image versions
  - Multi-stage Dockerfile templates
  - Non-root and health-check defaults
  - OpenTelemetry and diagnostics standards
  - GC and resource-limit guidance
- Developer experience
  - Reproducible local environments
  - Compose-based dependency stacks
  - Fast inner-loop builds
  - Standard debugging workflows
  - Production parity without reproducing the entire platform locally
- Migration and operations
  - Incremental container adoption
  - Legacy application compatibility
  - Runtime and base-image upgrades
  - Rollback strategy
  - Cost, reliability, and security measurement

## 7. Scenario-Based Interview Questions

### Debugging and Production Failures

- A container starts and exits immediately with code 0. How would you determine whether the command, process model, or application behavior is responsible?
- An ASP.NET Core container works locally but is unreachable through the published port. Which address binding and port mappings would you inspect?
- An application tries to connect to a database at `localhost` from inside its container and fails. How should the connection be configured?
- Two Compose services start together, but the API fails because the database is not ready. Why is startup order insufficient, and how would you handle readiness?
- A container can reach services by IP but not by name. How would you troubleshoot its network and DNS configuration?
- A bind-mounted directory works on the host but produces permission errors in the container. How would you diagnose UID, GID, and mount permissions?
- A deployment enters a restart loop after a health check is added. How would you distinguish an incorrect check from an unhealthy application?
- A container receives `SIGTERM` but does not shut down before being killed. What would you inspect in the entrypoint and application?
- An image works on a developer's machine but fails with `exec format error` in CI. How would you diagnose the platform mismatch?
- Container memory usage grows until the process is killed without an application exception. How would you confirm and investigate an OOM termination?
- Docker reports no space left even though application data is small. Which image, layer, volume, log, and build-cache usage would you inspect?
- HTTPS calls fail only inside containers because the certificate issuer is untrusted. How would you identify the trust-chain or proxy issue?

### Build and Image Decisions

- A .NET image is several gigabytes and contains the SDK in production. How would you redesign its Dockerfile?
- Source changes invalidate `dotnet restore` on every build. How would you reorder Dockerfile instructions for better cache reuse?
- A secret passed as a build argument is visible in image history. How would you remove it and prevent future leakage?
- A team uses `latest` for every deployment. What reproducibility and rollback problems does this create?
- A security scan finds a critical vulnerability in the base image but not in application packages. What rebuild and validation process would you follow?
- A minimal image reduces vulnerabilities but lacks tools needed during incidents. How would you balance security, compatibility, and diagnostics?
- The same image must run on AMD64 and ARM64 hosts. How would you build, test, and publish it?
- Build times are slow across ephemeral CI agents. How would you design remote cache and layer reuse?

### Networking, Storage, and Performance

- A service is accessible from the host but not from another container. How do published ports and container networks differ in this case?
- A host port remains unavailable after a container is removed. How would you identify whether another process or the Docker backend owns it?
- Database performance is poor when its files are bind-mounted from a Windows or macOS host. What storage alternatives would you evaluate?
- A container is CPU-throttled despite low average host CPU. Which limits and runtime metrics would you inspect?
- An ASP.NET Core service exceeds its memory limit after moving into a container. How would you evaluate GC settings, allocations, and limit sizing?
- Image pulls dominate deployment time. How would you reduce transfer size and improve registry locality without unsafe caching?
- A named volume contains critical data, but the container must be replaced. How would you preserve, back up, and migrate the data?
- Thousands of containers create excessive logs and fill host disks. How would you design log collection and retention?

### Security and Architecture Decisions

- A container requires privileged mode to access one host capability. How would you find a narrower permission model?
- An application mounts the Docker socket to start sibling containers. What security boundary does this bypass, and what alternatives exist?
- A platform runs workloads from multiple teams on shared hosts. How would you assess whether container isolation is sufficient?
- A company wants every process placed in its own container. How would lifecycle, scaling, communication, and operability guide the boundary?
- A stateful production database currently runs in Compose on one host. What durability, failover, backup, and operational risks would you address?
- Teams build from arbitrary public base images. How would you establish trusted-image and patch governance?
- A registry outage blocks all new deployments. Which caching, replication, and recovery measures would you design?
- Developers want production parity locally, but the production system has dozens of services. What would you reproduce and what would you simulate?
- A legacy .NET Framework application depends on Windows-only components. How would you evaluate Windows containers, modernization, or virtual machines?
- An organization treats Docker Compose as its production orchestrator for critical multi-host workloads. Which platform capabilities are missing?

## 8. Common Interview Questions

### Fundamentals

- What is Docker, and what problem does it solve?
- What is the difference between an image and a container?
- How do containers differ from virtual machines?
- What happens when you run `docker run`?
- What is a Dockerfile?
- What is a build context?
- Why should a project use `.dockerignore`?
- What is an image layer?
- How does the Docker build cache work?
- What is the difference between a tag and a digest?
- What happens to a container's writable layer when the container is removed?
- Why does a container stop when its main process exits?

### Dockerfile and Image Questions

- What is the difference between `RUN`, `CMD`, and `ENTRYPOINT`?
- How do exec-form and shell-form commands differ?
- What is the difference between `ARG` and `ENV`?
- What does `EXPOSE` do, and does it publish a port?
- Why are multi-stage builds useful?
- How should Dockerfile instructions be ordered for cache efficiency?
- Why should containers run as a non-root user?
- Why should base-image versions be pinned?
- How do you reduce image size and attack surface?
- How can build secrets be used without storing them in image layers?
- What are distroless or chiseled images, and what trade-offs do they introduce?
- How do multi-platform images work?

### Networking, Storage, and Compose

- What is the difference between a container port and a published host port?
- Why does `localhost` inside a container not refer to the host?
- How do containers discover one another on a user-defined network?
- What is the difference between bridge and host networking?
- What is the difference between a bind mount and a named volume?
- When should data be stored in a volume?
- How do file permissions affect mounted data?
- What problem does Docker Compose solve?
- What is the difference between `docker compose up`, `run`, and `exec`?
- Does `depends_on` guarantee that a dependency is ready?
- How do Compose environment files and variable interpolation work?
- How should secrets be supplied to containers?

### Runtime, Security, and Troubleshooting

- How do namespaces and cgroups enable containers?
- What are `containerd` and an OCI runtime?
- How do CPU and memory limits work?
- What happens when a container exceeds its memory limit?
- Why is PID 1 behavior important?
- How should a container handle graceful shutdown?
- What is the difference between liveness and readiness?
- How do you inspect a container that exits or restarts repeatedly?
- How do you debug networking between containers?
- What commonly causes container permission errors?
- Why is mounting the Docker socket dangerous?
- What are Linux capabilities and seccomp profiles?
- What is rootless Docker?
- How do image scanning, SBOMs, signing, and provenance differ?
- How do you safely reclaim unused Docker disk space?

### .NET and Production Questions

- Which .NET images belong in build and runtime stages?
- How do you optimize `dotnet restore` caching in a Dockerfile?
- How does ASP.NET Core choose its listening address and port in a container?
- How do .NET applications receive configuration and secrets in containers?
- How does the .NET GC respond to container memory limits?
- How do you persist ASP.NET Core Data Protection keys when required?
- How do you collect .NET traces, counters, and dumps from a container?
- What should a production container health check verify?
- How should logs be emitted and collected from containers?
- Why should the same immutable image be promoted across environments?

### Senior-Level Questions

- When should an application not be containerized?
- What makes an image reproducible and trustworthy?
- How would you govern base images across many teams?
- How do you patch a vulnerability present in thousands of deployed images?
- How do you balance minimal images with production diagnostics?
- What belongs in one container, and when is a sidecar appropriate?
- What Docker responsibilities move to a container orchestrator?
- How would you design registry availability and retention?
- How would you secure a multi-tenant container platform?
- How do you measure whether container adoption improved delivery, reliability, or cost?
