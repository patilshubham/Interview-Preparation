# Operating System Fundamentals for Backend Developers — Interview Question Bank

**Purpose:** A practical interview bank for backend developers, senior engineers, technical leads, and architects. It covers the OS mechanisms that shape production behavior: process and thread execution, virtual memory, scheduling, synchronization, files and durability, I/O, sockets, IPC, isolation, containers, resource limits, diagnostics, and runtime interactions.

**How to use:** Difficulty markers indicate expected reasoning depth: **[J]** Junior · **[M]** Mid-level · **[S]** Senior · **[L]** Lead · **[A]** Architect. Questions are designed to assess mechanisms, diagnosis, trade-offs, and decision-making—not recall alone. Platform-specific examples use Linux where noted; Windows and other operating systems may differ. .NET examples target modern .NET unless stated otherwise.

**Scope note:** This bank includes the OS and runtime boundary that backend engineers should understand. Deep Docker/Kubernetes configuration, TCP/IP protocol internals, .NET language/runtime internals, and distributed-systems patterns belong in their dedicated banks; selected cross-cutting cases appear here only where they illuminate OS behavior.

---

## Table of Contents

1. [OS Responsibilities & Execution Modes](#1-os-responsibilities--execution-modes)
2. [Processes & Process Creation](#2-processes--process-creation)
3. [Threads, Scheduling & Thread Pools](#3-threads-scheduling--thread-pools)
4. [Process Memory & Virtual Memory](#4-process-memory--virtual-memory)
5. [Memory Pressure, Leaks & OOM](#5-memory-pressure-leaks--oom)
6. [CPU Scheduling & Latency](#6-cpu-scheduling--latency)
7. [Synchronization & Concurrency Failures](#7-synchronization--concurrency-failures)
8. [Files, Storage & Durability](#8-files-storage--durability)
9. [I/O Models](#9-io-models)
10. [Sockets & Connection Resources](#10-sockets--connection-resources)
11. [IPC, Signals & Shutdown](#11-ipc-signals--shutdown)
12. [Permissions & Isolation](#12-permissions--isolation)
13. [Containers, Namespaces & Control Groups](#13-containers-namespaces--control-groups)
14. [Resource Limits & Failure Behavior](#14-resource-limits--failure-behavior)
15. [Service Lifecycle & Backpressure](#15-service-lifecycle--backpressure)
16. [Diagnostics & Production Debugging](#16-diagnostics--production-debugging)
17. [.NET Runtime Interactions](#17-net-runtime-interactions)
18. [Time, Clocks & Capacity Reasoning](#18-time-clocks--capacity-reasoning)
19. [Code Reading & Debugging](#19-code-reading--debugging)
20. [Integrated Scenario Interviews](#20-integrated-scenario-interviews)

---

## 1. OS Responsibilities & Execution Modes

### Q1.1 [J] — Operating System Responsibilities

**What responsibilities does an operating system provide to application processes?**

- Cover CPU scheduling, virtual memory, filesystems, device and network access, security boundaries, and resource accounting.
- Which responsibilities are visible to ordinary application code, and which are mostly abstracted by libraries or runtimes?

### Q1.2 [J] — User Mode and Kernel Mode

**What is the difference between user mode and kernel mode, and why does the distinction exist?**

- Explain privilege, address-space protection, and why ordinary application code cannot directly perform arbitrary privileged operations.
- Give examples of operations that require OS mediation.

### Q1.3 [M] — System Calls

**What happens when a program requests an OS service through a system call?**

- Distinguish a system call from a library call and a language-runtime call.
- What work may occur during the transition, and why can a system call be inexpensive in one case but costly in another?
- Avoid treating every system call as a full process context switch.

### Q1.4 [M] — Context Switches and Transitions

**How do a user/kernel transition and a thread context switch differ?**

- Discuss what state may need to be saved or restored and the effects of caches, scheduling, and address-space changes.
- Why is it misleading to assign one universal cost to a context switch?

### Q1.5 [S] — Isolation and Resource Accounting

**How does the OS isolate processes and account for their resource use, and where can those boundaries be incomplete?**

- Consider address spaces, credentials, handles/file descriptors, quotas, shared kernel resources, and shared files or memory.
- How can a process affect other workloads without directly accessing their memory?

### Q1.6 [L] (Scenario) — Investigating an OS Boundary Failure

**Scenario:** A backend operation intermittently fails with a permission, resource, or system-call error after a deployment.

**Question:** How would you determine whether the cause is application logic, runtime behavior, OS policy, or exhausted host/container resources?

- What error codes, logs, traces, process identity, limits, and recent changes would you collect?
- How would you reproduce the failure without weakening production security controls?

---

## 2. Processes & Process Creation

### Q2.1 [J] — Program vs. Process

**What is the difference between a program, a process, and a thread?**

- Explain executable code versus a running instance with state and resources.
- Can multiple processes execute the same program, and what do they share or keep separate?

### Q2.2 [J] — Process Identity and State

**What is a process identifier (PID), and why should a PID not be treated as a durable application identity?**

- Consider PID reuse, namespaces, process restarts, and supervisor/container identities.

### Q2.3 [M] — Process Configuration

**How do command-line arguments, environment variables, the working directory, credentials, and standard streams shape a child process?**

- Which of these are commonly inherited, and which may be explicitly overridden?
- What security risks arise from secrets in environment variables, inherited file descriptors, or unsanitized command arguments?

### Q2.4 [M] — Process Creation and Executable Loading

**At a high level, how does an OS create a process and load an executable?**

- Compare the concepts behind `fork`/`exec` on Unix-like systems with process creation on Windows; do not assume the APIs are equivalent.
- Where can startup fail before application code reaches its entry point?

### Q2.5 [S] — Parent, Child, Orphan and Zombie

**What are parent-child processes, and how do orphaned and zombie processes differ on Unix-like systems?**

- Explain process reaping and why a zombie has terminated but still has a process-table entry.
- What responsibilities does a supervisor or PID 1 process have in a containerized environment?

### Q2.6 [S] — Exit Status and Process Contract

**What should a reliable process exit code mean, and how should a caller interpret it?**

- Distinguish normal completion, application failure, signal termination, and timeout/forced termination where the platform exposes these differently.
- Why is exit code `0` insufficient to prove that a business operation succeeded?

### Q2.7 [S] (Scenario) — Process Exits Successfully but Work Failed

**Scenario:** A scheduled child process exits with code `0`, but expected output is missing and the scheduler marks the job successful.

**Question:** How would you investigate the process contract and make failure observable?

- Check output validation, stdout/stderr handling, argument and environment construction, working directory, and whether the child detached or delegated work.
- What tests should cover exit codes, partial output, timeout, cancellation, and signal termination?

### Q2.8 [L] (Scenario) — Standardizing Service Process Lifecycle

**Scenario:** Multiple teams deploy backend services with inconsistent startup, readiness, shutdown, and exit-code behavior.

**Question:** What lifecycle contract would you standardize, and which choices should remain workload-specific?

- Include startup failures, readiness semantics, child-process cleanup, termination deadlines, and evidence needed for compliance.

---

## 3. Threads, Scheduling & Thread Pools

### Q3.1 [J] — Threads and Shared State

**What does a thread have of its own, and what does it share with other threads in the same process?**

- Discuss registers/execution state and stack versus shared address space, heap, and process resources.
- Why can a thread failure or memory-safety bug have process-wide consequences?

### Q3.2 [M] — Concurrency vs. Parallelism

**What is the difference between concurrency and parallelism?**

- Explain how concurrent work can make progress on one CPU without running simultaneously.
- Why does adding threads not guarantee higher throughput?

### Q3.3 [M] — OS Scheduling

**How does an OS scheduler choose runnable threads, and what do preemption, time slices, priorities, and affinity contribute?**

- Explain that scheduling policies and details differ by operating system and configuration.
- What can happen when affinity is too restrictive or priorities are misused?

### Q3.4 [S] — Thread Pools

**Why do runtimes use thread pools, and what problems do pools solve—and not solve?**

- Discuss reuse, thread creation cost, queueing, pool growth, and the need to bound work.
- Why can a pool still be exhausted or starved by blocking work?

### Q3.5 [S] — Blocking and Asynchronous Work

**How does blocking I/O on a worker thread differ from awaiting an asynchronous operation?**

- Explain that `async`/`await` does not make CPU-bound work faster and does not guarantee that every underlying operation is implemented using nonblocking OS I/O.
- When might a dedicated thread or bounded worker pool be more appropriate than thread-pool work?

### Q3.6 [S] (Scenario) — Thread Count Rises Under Stable Traffic

**Scenario:** Request rate is stable, but a service's thread count increases continuously and latency worsens.

**Question:** How would you distinguish thread leaks, blocked workers, queue growth, and legitimate workload changes?

- Inspect thread stacks, queue delay, blocking calls, task lifetimes, and process/thread limits.
- What evidence would show that adding more threads is treating the symptom rather than the cause?

### Q3.7 [S] — Starvation, Oversubscription and Fairness

**What are thread starvation and CPU oversubscription, and how would you recognize each?**

- Distinguish runnable work waiting for CPU from work waiting on locks or I/O.
- How do fairness, priority inversion, and long-running tasks affect responsiveness?

### Q3.8 [L] (Scenario) — Designing Worker Execution

**Scenario:** A service handles low-latency HTTP requests and also runs CPU-heavy report generation and long-running background jobs.

**Question:** How would you separate, schedule, and bound the workloads?

- Discuss admission control, bounded queues, cancellation, isolation, and separate worker pools/processes where justified.
- What measurements would guide sizing, and how would the design behave during overload?

---

## 4. Process Memory & Virtual Memory

### Q4.1 [J] — Stack, Heap and Program Data

**What are the stack, heap, executable code, and static data in a process's memory model?**

- Explain typical roles without implying that every source-language variable maps directly to one fixed memory region.
- How do stack overflows and heap exhaustion differ in symptoms and diagnosis?

### Q4.2 [M] — Virtual Address Space

**What is virtual memory, and how does virtual addressing help isolate processes?**

- Explain that virtual addresses are translated through OS/hardware-managed mappings; virtual address space is not the same as resident physical memory.
- What are permissions on memory pages used for?

### Q4.3 [S] — Pages, Page Tables and Page Faults

**What happens during a page fault, and why is a page fault not necessarily an error?**

- Distinguish demand-zero/minor faults from faults requiring storage I/O, noting that terminology varies by OS.
- What evidence would indicate harmful paging rather than normal demand paging?

### Q4.4 [S] — Memory Mapping and Shared Pages

**How do memory-mapped files and shared memory work, and what problems can they solve?**

- Discuss mapping lifetime, access permissions, page-cache interactions, cross-process coordination, and failure modes.
- Why does mapping a large file not necessarily mean that all of it is resident in RAM?

### Q4.5 [S] — Copy-on-Write and Page Sharing

**What is copy-on-write, and what are its performance and memory implications?**

- Explain how pages can initially be shared and copied when written, where this is supported.
- How can writes after process creation or forking increase memory use unexpectedly?

### Q4.6 [S] — Virtual Size, RSS and Working Set

**How do virtual size, resident set size (RSS), working set, and managed-heap size differ?**

- Which values can include shared or file-backed pages, and why might they not be directly additive?
- What would you measure before concluding that a process is leaking memory?

### Q4.7 [S] — Page Cache and Memory Pressure

**Why can a host appear to have little free memory while still having reclaimable memory, and when is that situation dangerous?**

- Distinguish file cache from unreclaimable application working sets and explain why cache behavior varies by OS.
- Which signals indicate pressure: reclaim activity, swap/page-in rate, major faults, pressure-stall metrics, latency, or OOM events?

### Q4.8 [L] (Scenario) — Memory Use Exceeds the Managed Heap

**Scenario:** A .NET service's managed heap is stable, but its process RSS keeps rising.

**Question:** How would you investigate native allocations, thread stacks, mapped files, JIT/runtime structures, and buffers without assuming one category is responsible?

- Correlate runtime counters and dumps with OS-level memory maps and container accounting.
- How would you distinguish a leak from allocator retention, cache growth, or a workload-related peak?

---

## 5. Memory Pressure, Leaks & OOM

### Q5.1 [S] — Allocation Churn vs. Memory Leak

**How does a memory leak differ from high allocation rate or allocator-retained memory?**

- Use trends after collection, object retention paths, native allocation evidence, and workload normalization.
- Why does a high allocation rate matter even when the live heap remains stable?

### Q5.2 [S] — Managed and Native Memory

**What memory can contribute to process or container usage beyond a managed garbage-collected heap?**

- Consider native libraries, JIT/code pages, stacks, mapped files, runtime metadata, socket buffers, and kernel-accounted memory where relevant.
- Which tool or measurement would you use for each category?

### Q5.3 [S] — Swap and Paging Pressure

**How can memory pressure degrade latency before the process reaches a hard memory limit?**

- Discuss reclaim, page faults, swapping where enabled, working-set churn, and pressure on other processes.
- Which graphs or counters would you correlate with p95/p99 latency?

### Q5.4 [S] (Scenario) — Container OOM Without a Managed Exception

**Scenario:** A container is terminated for memory use, but the application logs no managed `OutOfMemoryException`.

**Question:** What mechanisms could explain the termination, and how would you establish which one occurred?

- Check container/cgroup or orchestrator events, kernel logs, exit status, memory-current/peak metrics, and runtime evidence.
- How would you set limits and operational headroom based on measured peak behavior?

### Q5.5 [S] (Scenario) — Large Uploads Cause Memory Spikes

**Scenario:** Memory peaks during file uploads and drops after traffic subsides.

**Question:** How would you determine whether buffering, copies, concurrency, or retained references cause the spike?

- Examine request concurrency, buffer sizes, streaming boundaries, pooled-buffer lifetimes, and large-object allocations.
- How would you test peak memory with realistic simultaneous uploads and cancellations?

### Q5.6 [S] — Out-of-Memory Failure Modes

**What is the difference between an allocation failure returned to an application, a managed out-of-memory exception, and an OS/container killing a process?**

- Explain why behavior depends on allocation type, OS policy, runtime, and container configuration.
- What evidence can be lost when a process is killed abruptly?

### Q5.7 [L] (Scenario) — Setting Memory Budgets Across Services

**Scenario:** Several services share a cluster, have different memory profiles, and some are repeatedly OOM-killed.

**Question:** How would you establish evidence-based memory budgets and safeguards without imposing one limit on every workload?

- Include peak and percentile usage, startup/transient overhead, burst behavior, headroom, alerts, and load tests.
- What standards should be mandatory, and which tuning decisions should remain with service owners?

---

## 6. CPU Scheduling & Latency

### Q6.1 [J] — Thread States

**What do running, runnable, blocked/waiting, and terminated states mean for a thread or task?**

- Distinguish an OS thread state from an application-level task state; runtimes may expose different abstractions.

### Q6.2 [M] — CPU-Bound vs. I/O-Bound Work

**How do CPU-bound and I/O-bound workloads behave differently under load?**

- Which changes tend to help each workload, and why can adding threads reduce CPU-bound throughput?

### Q6.3 [S] — CPU Metrics

**How do CPU utilization, load/run-queue pressure, user time, system time, I/O wait, and virtual-machine steal time differ?**

- Which of these metrics are platform-specific or easy to misinterpret?
- Why does low average CPU not prove that CPU scheduling is irrelevant to request latency?

### Q6.4 [S] (Scenario) — Low CPU, High Latency

**Scenario:** A service has low average CPU utilization, high p99 latency, and many runnable threads.

**Question:** How would you distinguish brief CPU bursts, throttling, lock contention, queueing, and downstream waits?

- What host/container metrics, traces, thread stacks, and off-CPU evidence would you collect?
- How would you test whether the fix improves tail latency under load?

### Q6.5 [S] — CPU Throttling and Noisy Neighbors

**How can CPU quotas and shared-host contention affect a service that appears healthy on a developer machine?**

- Distinguish utilization from throttled time and account for whether the process sees host CPUs or constrained CPUs.
- When are dedicated capacity, reservations, lower concurrency, or quota changes justified?

### Q6.6 [S] — Cache Locality and False Sharing

**What are CPU cache locality and false sharing, and how can they affect a multithreaded backend?**

- Explain why logically independent values can still contend when they share a cache line.
- What measurement would justify changing memory layout instead of guessing?

### Q6.7 [S] — Profiling CPU and Wait Time

**How do CPU profiling and off-CPU/wait analysis answer different questions?**

- Explain what a flame graph can and cannot establish.
- How would you separate time spent executing code from waiting on locks, I/O, or scheduling?

### Q6.8 [L] (Scenario) — Throughput Falls After Adding Threads

**Scenario:** Traffic doubles, CPU reaches saturation, and adding more workers lowers throughput while worsening p99 latency.

**Question:** How would you determine whether the limiting factor is CPU capacity, contention, context-switch overhead, queueing, or downstream saturation?

- What controlled experiments would you run, and which metrics would guide the next change?

---

## 7. Synchronization & Concurrency Failures

### Q7.1 [J] — Race Conditions and Critical Sections

**What is a race condition, and how can unsynchronized access to shared mutable state produce an incorrect result?**

- Distinguish a general race condition from a data race as defined by a language or memory model.
- What makes a critical section safe, and what performance cost can it introduce?

### Q7.2 [M] — Mutexes, Monitors and Semaphores

**How do a mutex/lock, monitor, and semaphore differ in ownership and purpose?**

- Which is appropriate for mutual exclusion, coordinating a signal/wait condition, or limiting concurrent access to a resource?
- Why are these terms not perfectly interchangeable across APIs and operating systems?

### Q7.3 [S] — Atomic Operations and Compound Actions

**What does atomicity guarantee, and why does a thread-safe collection not automatically make a multi-step check-then-act sequence atomic?**

- Discuss compare-and-swap and collection APIs that combine lookup and update into one operation.
- When is a simple lock more maintainable and reliable than a lock-free algorithm?

### Q7.4 [S] — Deadlock

**What conditions can lead to deadlock, and how can consistent lock ordering or reduced lock scope prevent it?**

- Describe how to prove a suspected deadlock from thread stacks or a wait-for graph.
- What are the trade-offs of timeouts, cancellation, and recovery rather than prevention?

### Q7.5 [S] — Livelock, Starvation and Priority Inversion

**How do deadlock, livelock, starvation, and priority inversion differ?**

- Give a production symptom that could distinguish each one.
- When supported by the OS/runtime, how can priority inheritance or priority ceilings help with priority inversion?

### Q7.6 [S] — Memory Ordering and Publication

**Why do visibility and memory ordering matter even when individual reads and writes appear atomic?**

- Explain happens-before relationships and acquire/release ordering at a conceptual level.
- What guarantees do locks provide that unsynchronized shared state may not?

### Q7.7 [S] — Lock-Free Algorithms

**What are the trade-offs of compare-and-swap loops and lock-free data structures?**

- Explain the ABA problem and why atomicity alone does not prove algorithm correctness.
- What evidence of a real bottleneck and what testing would justify adopting lock-free code?

### Q7.8 [S] (Scenario) — Threads Wait on One Lock

**Scenario:** A production thread dump shows many threads waiting for one lock and only one thread making progress.

**Question:** How would you identify the lock owner, determine why it holds the lock, and reduce contention safely?

- Examine lock hold time, I/O inside critical sections, lock ordering, and contention profiles.
- How would you establish that a change improves throughput without breaking correctness?

### Q7.9 [L] (Scenario) — Choosing a Concurrency Model

**Scenario:** A high-throughput service has complex shared state, frequent contention, and difficult concurrency bugs.

**Question:** How would you decide among shared-memory synchronization, immutable data, message passing, actor-style ownership, or queue-based ownership?

- Compare complexity, latency, throughput, failure isolation, observability, and team expertise.
- What would you prototype and measure before standardizing a pattern?

---

## 8. Files, Storage & Durability

### Q8.1 [J] — Paths, Files and Descriptors

**What is the difference between a path, a directory entry, an open file description, and a file descriptor/handle?**

- Explain why deleting a filename does not always immediately release the underlying storage while a process still has it open.
- How do file descriptors and handles differ across operating systems?

### Q8.2 [M] — Buffered I/O and the Page Cache

**How can application buffers, runtime buffers, the OS page cache, and device caches affect a file write?**

- What does a successful `write` or stream write actually guarantee—and what does it not guarantee about persistence?

### Q8.3 [M] — Sequential and Random I/O

**How do sequential and random I/O patterns affect storage latency and throughput?**

- Discuss queue depth, access pattern, cache behavior, and the fact that local disks, network filesystems, and cloud volumes have different characteristics.

### Q8.4 [S] — Flush, Sync and Durability

**What is the difference between flushing an application/runtime buffer and requesting OS-level durable storage?**

- On Linux, what do `fsync`/`fdatasync` aim to provide, and why may directory metadata need separate synchronization for a durable rename?
- Why must the filesystem and storage device's guarantees be considered?

### Q8.5 [S] — Atomic Replacement

**How would you update a configuration or state file so readers do not observe a partially written replacement?**

- Discuss writing a temporary file, validating it, replacing the destination atomically where the filesystem supports it, and the separate question of crash durability.
- What changes when the source and destination are on different filesystems or a network mount?

### Q8.6 [S] — Partial I/O and Corruption

**Why must code that performs low-level file or socket I/O handle partial reads/writes and errors?**

- Distinguish a complete application-level record from an individual system call completing successfully.
- What recovery or validation strategy is appropriate for truncated, stale, or corrupt state?

### Q8.7 [S] (Scenario) — Disk Full but Files Look Small

**Scenario:** A service receives `ENOSPC` or an equivalent storage error, but visible files are small.

**Question:** How would you investigate capacity and filesystem state before deleting files or increasing a quota?

- Check filesystem and inode usage, deleted-but-open files, mount/container volume limits, quotas, read-only remounts, and logs.
- How would you prevent recurrence and preserve forensic evidence?

### Q8.8 [S] (Scenario) — A Successful Write Is Lost After Power Failure

**Scenario:** An application reported a successful state-file write, but after a power failure the most recent update is missing.

**Question:** Which assumptions about buffering, atomicity, and durability might be wrong, and how would you redesign and test the write path?

- Distinguish process-crash tests from host/power-loss durability tests.

### Q8.9 [L] (Scenario) — Storage Choice for a Backend

**Scenario:** A backend needs low-latency local state, durable recovery, and the ability to recover in another region.

**Question:** How would you weigh local storage, network storage, a database, replication, backups, and restore objectives?

- Define recovery-point and recovery-time objectives and test restores, not just backups.

---

## 9. I/O Models

### Q9.1 [S] — Blocking and Nonblocking I/O

**What is the difference between blocking I/O, nonblocking I/O, and asynchronous I/O?**

- Explain that these terms describe different aspects of waiting and completion; exact APIs and implementation differ by OS and runtime.
- Why does an API named `Async` not by itself prove that a separate OS thread is never involved?

### Q9.2 [S] — Readiness vs. Completion

**How do readiness-notification and completion-based I/O models differ?**

- Explain the conceptual roles of `select`/`poll`, Linux `epoll`, BSD/macOS `kqueue`, and Windows I/O completion ports without implying identical semantics.
- What changes in application design when the API reports readiness versus completion of a specific operation?

### Q9.3 [S] — Event Loops

**How does an event loop manage many concurrent I/O operations, and what can prevent it from making progress?**

- Consider blocking callbacks, CPU-heavy work on the loop, unbounded queues, cancellation, and fairness.

### Q9.4 [S] — Thread-per-Connection vs. Multiplexing

**When can a thread-per-connection model be reasonable, and when is I/O multiplexing preferable?**

- Consider active versus mostly idle connections, memory per thread, implementation complexity, workload behavior, and operational limits.

### Q9.5 [L] (Scenario) — Selecting an I/O Model

**Scenario:** A backend must handle tens of thousands of mostly idle network connections while doing CPU-heavy processing for a smaller fraction of them.

**Question:** How would you choose the I/O model and isolate CPU work so one workload does not stall connection handling?

- State the assumptions you would validate with a representative load test.

### Q9.6 [L] — I/O Model Validation

**Which measurements and failure tests would you use to compare two I/O implementations?**

- Include throughput, p50/p95/p99 latency, memory per connection, queue delay, CPU, cancellation, partial I/O, overload, and recovery.

---

## 10. Sockets & Connection Resources

### Q10.1 [J] — Socket Lifecycle

**What do `bind`, `listen`, `accept`, and `connect` do in the lifecycle of a TCP socket?**

- Distinguish a listening socket from an accepted connection and an outbound connection.

### Q10.2 [M] — TCP Streams and UDP Datagrams

**How does TCP's byte-stream model differ from UDP's datagram model?**

- Why can a single send correspond to multiple receives, or multiple sends be observed together by a receiver?
- What framing must an application protocol provide over TCP?

### Q10.3 [S] — Partial Reads/Writes and Close Semantics

**How should a program handle partial socket reads/writes, orderly close, half-close, and connection reset?**

- How do EOF, timeout, cancellation, and reset affect the application protocol state?
- Why should a successful write not be interpreted as proof that the remote application processed the data?

### Q10.4 [S] — Connection Errors

**What can `connection refused`, connect timeout, read timeout, reset, broken pipe, and DNS failure tell you—and what can they not prove?**

- Trace the likely failure stages but avoid treating an error as a complete root-cause diagnosis.
- What logs, packet-level evidence, server health, and timeout configuration would you correlate?

### Q10.5 [S] — Connection Pooling and `TIME_WAIT`

**Why do clients use connection pooling, and when is a large number of TCP connections in `TIME_WAIT` normal versus harmful?**

- Consider connection churn, local ephemeral-port availability, connection lifetime, NAT/load-balancer behavior, and OS TCP state handling.
- Why is globally shortening `TIME_WAIT` or changing kernel TCP settings not the default first fix?

### Q10.6 [S] — Backlog, Accept Rate and Readiness

**What is a listening backlog, and what symptoms may occur when connection arrival outpaces acceptance or application startup?**

- Distinguish the relevant OS queues and limits where the platform exposes them.
- How should readiness and accept-loop behavior be tested during startup bursts?

### Q10.7 [S] — File Descriptors, Ports and Connection Budgets

**How can open-file limits, ephemeral ports, socket buffers, connection pools, and egress quotas limit a service before CPU or memory appears saturated?**

- How would you estimate a per-instance connection budget and inspect current usage?

### Q10.8 [S] (Scenario) — Outbound Calls Fail After a Traffic Spike

**Scenario:** Outbound calls start failing during a traffic spike although downstream services appear healthy.

**Question:** How would you investigate local port exhaustion, socket/handle limits, connection churn, pool configuration, DNS, retries, and per-request connection creation?

- Which metrics would confirm or disprove each hypothesis?

### Q10.9 [S] (Scenario) — Client Times Out but Server Keeps Working

**Scenario:** Clients time out, but the server continues expensive computation and holds resources for several seconds.

**Question:** How should disconnect detection, request cancellation, deadlines, and downstream operations interact?

- Which work can safely be cancelled, and which side effects require idempotency or compensation?

---

## 11. IPC, Signals & Shutdown

### Q11.1 [J] — Inter-Process Communication

**What IPC mechanisms are available, and how do pipes, Unix-domain sockets, network sockets, and shared memory differ?**

- Compare copying overhead, locality, access control, framing, backpressure, and operational complexity.
- When is shared memory worth its synchronization and lifecycle complexity?

### Q11.2 [M] — Signals and Interrupts

**What is an OS signal, and how is it different from a hardware interrupt?**

- Give common Unix signal examples, while noting that Windows uses different process-control mechanisms.
- Why should low-level signal handlers do minimal, signal-safe work instead of logging, allocating, or performing complex cleanup?

### Q11.3 [M] — `SIGTERM` vs. `SIGKILL`

**On Unix-like systems, how do `SIGTERM` and `SIGKILL` differ, and what can an application do in response to each?**

- Explain that `SIGKILL` cannot be caught or handled and that graceful handling of `SIGTERM` depends on the process and its runtime.

### Q11.4 [S] — Graceful Shutdown

**What sequence should a long-running backend follow when it receives a termination request?**

- Consider stopping admission, marking readiness false, draining in-flight work, cancelling background work, flushing essential state, and exiting before the deadline.
- What should happen when the deadline expires?

### Q11.5 [S] (Scenario) — Termination During Message Processing

**Scenario:** A worker receives a termination request while processing a queue message, and it may be forcibly killed before completion.

**Question:** How should cancellation, message acknowledgment, retries, idempotency, and shutdown deadlines be coordinated?

- How would you test termination before processing, during processing, after side effects, and before acknowledgment?

### Q11.6 [S] — Child Processes and Signal Delivery

**How can entrypoints, shell wrappers, child-process trees, and signal forwarding affect container shutdown?**

- How would you verify that the intended application process receives the signal and that children are reaped?

### Q11.7 [L] (Scenario) — Standardizing Shutdown

**Scenario:** Services regularly exceed their termination grace period and are force-killed during deployments.

**Question:** What common shutdown contract, observability, and tests would you establish, while allowing workload-specific cleanup?

- Measure drain duration, incomplete work, forced termination rate, and recovery correctness.

---

## 12. Permissions & Isolation

### Q12.1 [J] — Users, Groups and Permissions

**How do operating-system identities, groups, file permissions, and access-control lists determine what a process can do?**

- Explain read/write/execute access and how directory permissions differ from file permissions on Unix-like systems.

### Q12.2 [M] — Least Privilege

**Why should a backend service normally run with the least privileges it needs rather than as root or an administrator?**

- Which operations genuinely require elevated privileges, and how can they be isolated from request processing?

### Q12.3 [S] — Linux Capabilities and Mount Controls

**How do Linux capabilities, read-only mounts, device restrictions, and user namespaces reduce privilege compared with unrestricted root in a container?**

- Why is “runs as non-root” valuable but not, by itself, a complete isolation strategy?

### Q12.4 [S] — Attack Surface and Isolation Boundaries

**What are the isolation boundaries between processes, containers, virtual machines, and hosts, and what assumptions should not be made about them?**

- Consider shared kernels, mounted host paths, privileged access, device access, and kernel vulnerabilities.

### Q12.5 [S] (Scenario) — Compromised Process Can Reach Cloud Metadata

**Scenario:** A compromised service process can reach a cloud instance metadata endpoint and obtain credentials broader than its workload requires.

**Question:** How would you contain access and reduce the impact of credential theft?

- Discuss workload identity, least-privilege authorization, metadata endpoint protections, egress controls, and credential rotation/audit evidence.

### Q12.6 [L] (Scenario) — Isolation for Multi-Tenant Workloads

**Scenario:** A platform must host both trusted internal services and less-trusted customer-supplied workloads.

**Question:** How would you choose and validate isolation boundaries, including when a separate VM or stronger sandbox is justified?

- Balance threat model, compliance, performance, operational cost, and blast radius rather than assuming one mechanism fits every workload.

---

## 13. Containers, Namespaces & Control Groups

### Q13.1 [S] — What a Container Is

**What OS mechanisms make a container appear isolated, and how does that differ from a virtual machine?**

- Explain that typical containers share the host kernel while VMs run a guest OS kernel under a hypervisor or equivalent virtualization layer.
- How does this affect isolation risk, startup, density, and kernel compatibility?

### Q13.2 [S] — Namespaces

**What do Linux namespaces isolate, and which resources remain shared unless separately constrained?**

- Cover PID, network, mount, IPC, UTS, and user namespaces at a conceptual level.
- Why do namespaces provide views/isolation but not, by themselves, a complete resource limit or security boundary?

### Q13.3 [S] — Control Groups

**How do Linux control groups (cgroups) account for and constrain CPU, memory, processes, and I/O?**

- Distinguish CPU requests/shares or weights from hard quotas where the platform provides both.
- What do memory limit events and process-limit failures reveal that host-wide metrics may hide?

### Q13.4 [S] — Filesystem Layers and Mounts

**How do layered container filesystems and bind mounts affect writeability, capacity, and isolation?**

- Explain why a read-only root filesystem requires explicit writable locations for temporary files, logs, caches, and runtime state.
- What risk is introduced by mounting sensitive host paths or the container-runtime socket into a workload?

### Q13.5 [S] (Scenario) — CPU Throttling in a Container

**Scenario:** A backend performs well on a developer machine but has periodic latency spikes in a container despite moderate average CPU utilization.

**Question:** How would you investigate CPU quota throttling, scheduling contention, and workload concurrency?

- Correlate throttled time, run-queue pressure, latency, CPU profile, and orchestration settings before changing limits.

### Q13.6 [S] (Scenario) — Runtime Misreads Container Memory

**Scenario:** Runtime behavior suggests the process is sizing itself using host memory even though it runs under a smaller container memory limit.

**Question:** What runtime version, cgroup version, configuration, and measurements would you inspect before changing GC or process settings?

- Treat container-awareness as runtime- and version-dependent; validate actual observed behavior.

### Q13.7 [L] (Scenario) — Containers vs. VMs for a Workload

**Scenario:** A platform team proposes migrating every service from VMs to containers, including workloads with elevated privileges, strict isolation needs, and local state.

**Question:** How would you make a workload-by-workload decision and sequence migration safely?

- Compare isolation, compatibility, state handling, capacity, operations, cost, recovery, and evidence from representative pilots.

---

## 14. Resource Limits & Failure Behavior

### Q14.1 [S] — Resource Limits

**Which operating-system or platform limits commonly affect backend services, and what are their observable failure modes?**

- Include open files/handles, process and thread counts, address space, memory, CPU, disk/inodes, ports, and connection capacity.
- Distinguish a per-process limit from a host-wide or container-scoped limit.

### Q14.2 [S] — Limit Discovery and Effective Configuration

**How would you find the effective resource limits for a process running under a service manager, container runtime, or orchestrator?**

- Explain why an interactive shell's limits may differ from the service's actual limits.
- What evidence would you preserve before raising a limit?

### Q14.3 [S] — OOM Selection and Process Termination

**How can system-wide memory pressure and a container memory limit lead to different out-of-memory behavior?**

- Discuss allocation failure, reclaim, OOM selection, cgroup-scoped events, and orchestrator restart behavior without assuming every OOM ends in the same way.
- Which kernel, runtime, and orchestration records should be correlated?

### Q14.4 [S] (Scenario) — Open-File Limit During a Burst

**Scenario:** A service begins failing to open sockets or files during a traffic burst although CPU and memory look normal.

**Question:** How would you verify descriptor exhaustion, identify leaked versus legitimate descriptors, and decide whether to fix the leak, pool resources, or raise the limit?

- Include current descriptor counts, descriptor types, effective limits, churn, and the expected concurrency model.

### Q14.5 [L] (Scenario) — Setting Limits Without Guesswork

**Scenario:** Teams choose CPU and memory limits by copying values from unrelated services, causing throttling in some services and OOM kills in others.

**Question:** What measurement-driven process would you introduce for setting, testing, and reviewing limits?

- Consider baseline profiling, load and soak testing, burst/headroom policy, alerts, exceptions, ownership, and periodic revalidation.

### Q14.6 [A] — Platform Resource Governance

**Which resource policies should be enforced platform-wide, and which limits should be tailored to workload-specific service objectives?**

- Define compliance evidence and exception/expiry processes.
- How would you measure whether the policy reduces incidents without systematically wasting capacity?

---

## 15. Service Lifecycle & Backpressure

### Q15.1 [J] — Startup, Readiness and Liveness

**What is the difference between a process being started, ready to receive traffic, and alive?**

- What failure can occur when a liveness check depends on a temporarily unavailable downstream service?
- How should startup, readiness, and liveness checks influence deployment behavior?

### Q15.2 [M] — Graceful Stop and Forced Termination

**How does graceful shutdown differ from forced termination, and what does the application need to do to shut down safely?**

- Connect shutdown deadlines to admission control, in-flight work, cancellation, and persistent state.

### Q15.3 [S] — Bounded Queues and Backpressure

**Why should work queues be bounded, and what choices exist when a queue reaches capacity?**

- Compare producer blocking, rejection, load shedding, durable queuing, and controlled degradation.
- What overload behavior is safest depends on which business work may be dropped or delayed?

### Q15.4 [S] — Streaming and Bounded Buffers

**How can streaming and bounded buffers reduce memory pressure, and what constraints do they introduce?**

- Consider partial I/O, buffer ownership, cancellation, consumer speed, retries, and resource cleanup.

### Q15.5 [S] (Scenario) — Queue Fills During a Dependency Outage

**Scenario:** A downstream dependency is unavailable, producers continue sending work, and the in-memory queue reaches its limit.

**Question:** How would you choose between blocking, rejecting, shedding, persisting, or pausing producers?

- Define overload signals, recovery behavior, duplicate handling, and user-visible failure semantics.

### Q15.6 [S] — Cancellation and Retry Loops

**How should a long-running worker propagate cancellation and bound retries during shutdown or dependency failure?**

- Consider cancellation checks between operations, cancellable waits, retry budgets, backoff, deadlines, and idempotency.
- What can happen when a retry loop ignores cancellation or retries immediately forever?

### Q15.7 [L] (Scenario) — Lifecycle and Backpressure Standards

**Scenario:** A platform has recurring crash loops, unbounded queues, and deployments that exceed termination deadlines.

**Question:** Which reusable lifecycle and backpressure contracts would you standardize, and how would teams demonstrate compliance?

- Measure queue depth/age, rejected work, drain duration, forced kills, recovery correctness, and overload behavior.

---

## 16. Diagnostics & Production Debugging

### Q16.1 [S] — Start with a Hypothesis

**How would you investigate a slow backend when CPU and memory averages appear normal?**

- Build a timeline and correlate request latency, queue depth, thread states, dependency timing, resource saturation, deployments, and errors.
- How would you distinguish symptoms from root cause and avoid collecting expensive diagnostics indiscriminately?

### Q16.2 [S] — OS-Level Evidence

**Which operating-system tools and metrics would you use to inspect processes, threads, open files, ports, memory, disk, and system calls?**

- For Linux, consider tools such as `ps`, `top`/`pidstat`, `vmstat`, `iostat`, `ss`, `lsof`, `strace`, `perf`, `/proc`, and cgroup files where available.
- What permissions, production overhead, and privacy/security risks do these tools introduce?

### Q16.3 [S] — Thread, Memory and CPU Diagnostics

**What questions can thread dumps, memory dumps, allocation profiles, CPU profiles, and off-CPU analysis answer?**

- Choose evidence based on the hypothesis rather than collecting every artifact by default.
- How would you protect dumps that may contain secrets or personal data?

### Q16.4 [S] — Correlating Clocks and Logs

**How would you correlate application logs, host logs, traces, and metrics when clocks may be skewed or timestamps use different time zones?**

- Distinguish wall-clock timestamps from monotonic elapsed-time measurements.
- What contextual fields make an incident timeline more trustworthy?

### Q16.5 [S] (Scenario) — High Latency Without Obvious Saturation

**Scenario:** Request latency has increased, but average CPU, memory, and disk utilization look normal.

**Question:** How would you identify waiting, contention, queueing, throttling, connection exhaustion, or a slow dependency?

- Which high-resolution measurements would you collect first, and how would you avoid a misleading average?

### Q16.6 [L] (Scenario) — Safe Self-Service Diagnostics

**Scenario:** Production incidents repeatedly require privileged host access from a small platform team.

**Question:** Which diagnostics could become safe self-service capabilities, and what access controls and auditability would they need?

- Balance time-to-diagnosis with least privilege, sensitive dump content, retention, and incident response requirements.

### Q16.7 [A] — Observability Standards

**How would you establish cross-platform observability standards for OS and runtime behavior without forcing identical dashboards on different workloads?**

- Define baseline signals, ownership, retention, SLO relevance, escalation, and exception criteria.
- How would you measure diagnostic effectiveness—for example, time to detect, time to mitigate, and recurrence rate?

---

## 17. .NET Runtime Interactions

### Q17.1 [J] — Runtime and OS Threads

**How does a .NET process use OS processes, threads, handles, and memory while the runtime manages higher-level abstractions?**

- Distinguish a `Task` from an OS thread and from a request or logical operation.

### Q17.2 [M] — Thread Pool and Starvation

**How does the .NET ThreadPool support queued work, and what symptoms indicate ThreadPool starvation?**

- Consider queue length, thread count, completed work, blocked stacks, request latency, and CPU utilization.
- Runtime heuristics vary by .NET version; what evidence would you gather before tuning minimum/maximum thread settings?

### Q17.3 [S] — Async I/O and Sync-over-Async

**Why can calling `.Result` or `.Wait()` on asynchronous work reduce server scalability, and under what conditions can it contribute to deadlock or ThreadPool starvation?**

- Explain how `await` can free the current thread while an operation is pending, without claiming that every async operation is inherently faster.
- Which blocking APIs and dependency calls would you look for in traces or thread stacks?

### Q17.4 [S] — GC Heap vs. Process Memory

**How do the managed heap, Large Object Heap (LOH), pinned objects, native allocations, and process working set relate?**

- Why is `GC.GetTotalMemory` not a measurement of total process memory or the container's memory limit?
- How would you distinguish allocation pressure, retained objects, fragmentation, and native leaks?

### Q17.5 [S] — Native Interop Lifetimes

**What lifetime and ownership issues arise when managed code uses native libraries, unmanaged buffers, pinned memory, or handles?**

- Explain deterministic disposal, safe-handle patterns, pinning costs, and how unmanaged allocations may escape managed heap counters.

### Q17.6 [S] — Container-Aware Runtime Settings

**How can container CPU and memory limits influence .NET runtime behavior, and how would you verify the runtime's view of those limits?**

- Discuss GC mode/heap sizing and processor-count behavior at a high level; validate details for the deployed .NET version and OS.
- Why is blindly changing GC or ThreadPool settings a poor substitute for diagnosing resource pressure?

### Q17.7 [S] (Scenario) — Waiting Tasks, Few Active Threads

**Scenario:** A dump shows many waiting tasks but few active threads, and requests are stalled.

**Question:** How would you distinguish normal asynchronous suspension from a stuck dependency, an uncompleted task, a lock wait, or starvation elsewhere?

- Correlate task state, traces, dependency latency, thread stacks, and ThreadPool counters.

### Q17.8 [S] (Scenario) — Background Service Blocks Shutdown

**Scenario:** A .NET `BackgroundService` does not stop within the host's shutdown deadline.

**Question:** How should its loop, waits, downstream operations, and cleanup use the stopping token and bounded completion?

- What should happen if a dependency ignores cancellation or one item takes longer than the remaining shutdown budget?

### Q17.9 [S] — .NET Diagnostics

**Which .NET diagnostic tools would you use for high CPU, ThreadPool starvation, GC pressure, memory retention, or deadlock, and how would you correlate them with OS evidence?**

- Consider `dotnet-counters`, `dotnet-trace`, `dotnet-stack`, `dotnet-dump`, and platform profilers where supported.
- How do you control diagnostic overhead and protect sensitive dump data?

### Q17.10 [S] — Data Protection Keys in Containers

**Why does a containerized ASP.NET Core service need an intentional Data Protection key-persistence and sharing strategy?**

- What happens to encrypted/authenticated payloads if keys are lost or replicas use incompatible key rings?
- How do persistence permissions, access controls, key rotation, and multi-replica behavior affect the design?

---

## 18. Time, Clocks & Capacity Reasoning

### Q18.1 [S] — Wall Clock vs. Monotonic Clock

**When should code use wall-clock time, and when should it use a monotonic clock?**

- Use wall-clock time for calendar timestamps and monotonic time for elapsed durations and timeout measurement.
- Why can NTP corrections, manual clock changes, or leap-handling behavior distort elapsed-time calculations based on wall-clock timestamps?

### Q18.2 [S] — Clock Synchronization and Distributed Timestamps

**What does clock synchronization provide, and why does it not make timestamps from separate machines a perfect total ordering of events?**

- Consider clock skew, uncertainty, time zones, timestamp precision, and causality.
- What evidence can request IDs, trace context, sequence numbers, or logical ordering add?

### Q18.3 [S] — Capacity Beyond CPU and RAM

**Which less-obvious host and process limits can cap horizontal scaling even when CPU and memory are available?**

- Include descriptors/handles, ephemeral ports, process/thread limits, queue capacity, disk IOPS/latency, bandwidth, and dependency connection budgets.

### Q18.4 [S] — Utilization vs. Tail Latency

**Why can a highly utilized cluster deliver poor p95/p99 latency even if aggregate throughput is good?**

- Explain queueing, burst headroom, noisy neighbors, throttling, uneven load, and autoscaling lag.
- What evidence would justify reservations or dedicated capacity?

### Q18.5 [S] (Scenario) — Horizontal Scaling Hits a Host Limit

**Scenario:** Adding replicas improves CPU capacity, but connection or file-open failures continue to cap throughput.

**Question:** How would you locate the limiting per-process, host, container, NAT, or downstream resource and verify the actual scaling ceiling?

- Use load tests that vary replica count and concurrency rather than assuming linear scaling.

### Q18.6 [L] — Capacity Planning Under Uncertainty

**How would you set capacity headroom and failure-domain budgets for workloads with different peaks, startup costs, and recovery requirements?**

- Consider measured peaks, growth, burst duration, redundancy, autoscaling lag, and cost.
- How would you prevent overcommit from creating correlated latency or failure across services?

### Q18.7 [A] — Capacity Governance

**What capacity signals and review processes should be standardized across a platform, and which decisions should remain workload-specific?**

- Include ownership, forecasting, load/soak testing, alert thresholds, resource exceptions, and post-incident updates to sizing assumptions.

---

## 19. Code Reading & Debugging

For each snippet, ask the candidate to describe the behavior, identify concrete failure modes, and propose a safe correction. Do not assume a snippet is defective for a reason that is not supported by the shown code; request the missing context where necessary.

### Q19.1 [S] (Code) — Creating a Thread per Request

**What scalability and lifecycle issues can this code introduce?**

```csharp
public void HandleRequest()
{
    var thread = new Thread(ProcessRequest);
    thread.Start();
}
```

- How would you bound concurrency, observe failures, and choose between a pool, asynchronous I/O, or a dedicated worker?

### Q19.2 [S] (Code) — Sync-over-Async

**Why is blocking on asynchronous work risky in a request handler?**

```csharp
public async Task<IResult> GetAsync()
{
    var result = _service.GetDataAsync().Result;
    return Results.Ok(result);
}
```

- What thread remains blocked, and how could this affect throughput or starvation under load?
- Rewrite the call to preserve asynchronous flow and propagate cancellation where appropriate.

### Q19.3 [S] (Code) — Unbounded Task Creation and Loop Capture

**What are the concurrency and correctness risks in this loop?**

```csharp
for (int i = 0; i < 10_000; i++)
{
    _ = Task.Run(() => ProcessItemAsync(i));
}
```

- Discuss unbounded queued work, unobserved exceptions, cancellation, and the loop-variable capture behavior.
- How would you implement bounded parallelism and wait for/observe all work?

### Q19.4 [S] (Code) — Missing Cancellation in a Worker Loop

**What lifecycle behavior is missing from this background loop?**

```csharp
public async Task ProcessAsync()
{
    while (true)
    {
        await DoWorkAsync();
    }
}
```

- Add cancellation and an appropriate delay/backoff or blocking wait when no work is available.
- What should happen when one iteration fails?

### Q19.5 [S] (Code) — Lock Ordering

**What deadlock can this code create, and how could it be prevented?**

```csharp
// Thread 1
lock (a) { lock (b) { DoWork(); } }

// Thread 2
lock (b) { lock (a) { DoOtherWork(); } }
```

- Explain a consistent lock order and why reducing work inside locks often helps.

### Q19.6 [S] (Code) — Direct State-File Replacement

**What integrity and durability guarantees does this write provide, and which guarantees does it not provide?**

```csharp
File.WriteAllText("state.json", json);
```

- Consider truncation/partial update on failure, concurrent readers/writers, atomic replacement, validation, and durable flush requirements.
- Design a replacement strategy appropriate to the OS and filesystem.

### Q19.7 [S] (Code) — Undisposed File Handle

**What resource-lifetime issue is present, and what consequences can follow?**

```csharp
public void ProcessFile(string path)
{
    var stream = File.OpenRead(path);
    // Process the file; stream is never disposed.
}
```

- Rewrite using deterministic disposal and explain why relying on finalization is insufficient for predictable resource release.

### Q19.8 [S] (Code) — Blocking DNS Lookup

**What does this call block, and how would you choose an appropriate alternative?**

```csharp
var entry = Dns.GetHostEntry("api.example.com");
```

- Consider asynchronous DNS APIs, timeout/deadline behavior, caching, resolver outages, and the fact that cancellation support varies by API/runtime.

### Q19.9 [S] (Code) — Measuring the Wrong Memory

**Why is this measurement insufficient for deciding whether the process is near its container memory limit?**

```csharp
long managedBytes = GC.GetTotalMemory(forceFullCollection: true);
```

- Identify native allocations, stacks, mapped memory, runtime overhead, and container/kernel accounting that it does not represent.

### Q19.10 [S] (Code) — Elapsed Time Based on Wall Clock

**Why can this calculation be unsuitable for a timeout or elapsed duration?**

```csharp
var start = DateTime.UtcNow;
await Task.Delay(TimeSpan.FromSeconds(1));
var elapsed = DateTime.UtcNow - start;
```

- Replace wall-clock subtraction with a monotonic elapsed-time source such as `Stopwatch` or an appropriate `TimeProvider` API.

### Q19.11 [S] (Code) — Allocating a Large Buffer Per Request

**What risks arise from allocating this buffer for every concurrent request?**

```csharp
var buffer = new byte[100_000_000];
```

- Discuss large-object allocation, memory peaks, allocation rate, concurrency limits, streaming, and safe buffer pooling.
- What ownership rules prevent pooled buffers from being reused while still in use?

### Q19.12 [S] (Code) — Process Working Set as a Restart Trigger

**Why is working-set size alone a weak restart policy?**

```csharp
using var process = Process.GetCurrentProcess();
long workingSet = process.WorkingSet64;
// Restart the service whenever workingSet exceeds a fixed threshold.
```

- Explain reclaimable/shared pages, workload variation, transient peaks, container limits, and the risk of creating restart loops.
- What additional signals and controlled remediation would you require?

### Q19.13 [S] (Code) — Network Call Without a Deadline

**What failure behavior is unspecified in this synchronous socket code?**

```csharp
using var socket = new Socket(
    AddressFamily.InterNetwork,
    SocketType.Stream,
    ProtocolType.Tcp);

socket.Connect(endpoint);
```

- Discuss bounded connect/read/write operations, cancellation and disposal semantics, endpoint family assumptions, and resource cleanup.
- Why must the application distinguish connection timeout from response timeout?

### Q19.14 [S] (Code) — Shutdown Handler Doing Long Work

**What shutdown risks does this event handler introduce?**

```csharp
AppDomain.CurrentDomain.ProcessExit += (_, _) =>
{
    Thread.Sleep(5_000);
};
```

- This .NET process-exit event is not the same thing as a POSIX signal handler; focus on blocking shutdown, the host's termination deadline, and unreliable cleanup under forced termination.
- Move essential asynchronous cleanup into the host's controlled shutdown lifecycle and keep it bounded.

### Q19.15 [S] (Code) — Container Writable Paths

**What assumptions about filesystem writeability and privileges should be checked in this container image?**

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app
COPY . /app
ENTRYPOINT ["dotnet", "app.dll"]
```

- Do not assume the container runs as root or non-root solely from this snippet; behavior depends on the base image and configuration.
- How would you explicitly configure the runtime user and writable locations, and test with a read-only root filesystem?

### Q19.16 [S] (Code) — Aggressive Health Check

**What false failures or operational problems could this health check cause under load?**

```yaml
healthcheck:
  test: ["CMD", "curl", "--fail", "http://localhost:8080/health"]
  interval: 1s
  timeout: 100ms
  retries: 1
```

- Consider whether `curl` exists in the image, the endpoint's semantics, startup behavior, dependency sensitivity, and whether the timeout/retry policy is justified by measurements.
- Distinguish a process liveness check from readiness to receive traffic.

---

## 20. Integrated Scenario Interviews

These scenarios are intended for 20–40 minute discussions. Ask candidates to state assumptions, identify the first evidence they would collect, describe competing hypotheses, propose a reversible mitigation, and explain how they would prove and prevent recurrence. Avoid leading them immediately to a single suspected cause.

### Q20.1 [S] (Scenario) — Low CPU, High Latency

**Scenario:** p99 latency increases sharply while average CPU and memory remain normal. The thread count and queue depth rise, but no single downstream dependency is obviously slow.

**Question:** Build an investigation plan that separates scheduler delay, blocking, lock contention, queueing, throttling, and dependency waits.

- Which measurements would you collect first, and why?
- What would you mitigate before root cause is fully confirmed?
- How would you verify that the fix improves tail latency and not just averages?

### Q20.2 [S] (Scenario) — Throughput Falls as Concurrency Increases

**Scenario:** A CPU-heavy endpoint initially scales with added workers, then throughput declines while context switches and p99 latency increase.

**Question:** How would you find the saturation point and decide whether to reduce concurrency, optimize CPU work, or add capacity?

- Which controlled load tests and profiles would you run?
- How would you rule out downstream throttling and shared-resource contention?

### Q20.3 [S] (Scenario) — Memory Grows Outside the Managed Heap

**Scenario:** Managed heap metrics remain steady, but RSS and container usage grow over several days until the container is OOM-killed.

**Question:** Design an investigation across native allocations, mapped files, stacks, buffers, caches, and container accounting.

- Which artifacts can you collect safely in production?
- How would you distinguish retained memory from allocator behavior and workload variation?

### Q20.4 [S] (Scenario) — Memory Spike During Uploads

**Scenario:** A service is stable at ordinary traffic but exceeds its memory budget during large, concurrent uploads.

**Question:** How would you restructure request handling, buffer ownership, admission control, and upload limits?

- What risks remain with streaming or buffer pooling?
- Which concurrency levels and adversarial payload sizes belong in the test plan?

### Q20.5 [S] (Scenario) — File State Corrupt After Restart

**Scenario:** A process is killed during a configuration/state update; the next startup cannot parse the file.

**Question:** Design a crash-safe update approach and explain the separate guarantees of atomic visibility and durability.

- How would you handle validation, concurrent writers, filesystem boundaries, and recovery from an incomplete temporary file?
- What fault-injection tests would you run?

### Q20.6 [S] (Scenario) — Storage Dependency Blocks Request Threads

**Scenario:** A network file share becomes intermittently slow, and request latency rises with worker threads blocked in file operations.

**Question:** How would you isolate the storage dependency and choose timeouts, concurrency bounds, async behavior, caching, and fallback semantics?

- Which operations are safe to retry, and how would you prevent duplicate or stale state?
- What failure test would confirm that the service stays responsive when the mount stalls?

### Q20.7 [S] (Scenario) — Outbound Connection Failures

**Scenario:** After traffic spikes, a client reports connection failures despite a healthy downstream service. Many short-lived connections and `TIME_WAIT` sockets are observed.

**Question:** Investigate connection churn, pooling, port/descriptor limits, DNS, retry behavior, and timeout budgets.

- Which counters or OS tools would validate the leading hypothesis?
- What change would you test first, and which kernel-level changes would you avoid without evidence?

### Q20.8 [S] (Scenario) — Lock Contention Becomes a Production Outage

**Scenario:** Multiple request threads wait on one lock. The owner occasionally performs slow I/O while holding it, and throughput collapses under load.

**Question:** How would you prove the contention path and redesign ownership or critical-section boundaries without introducing races?

- Would immutable snapshots, a narrower lock, a concurrent collection, or message passing fit best?
- Which correctness and performance tests would be required?

### Q20.9 [S] (Scenario) — Graceful Shutdown Loses Work

**Scenario:** A worker receives a termination signal while processing a queue message. The deployment deadline expires before logs and application state are flushed.

**Question:** Design the shutdown ordering, deadline budget, acknowledgment behavior, cancellation propagation, and recovery contract.

- What guarantees are impossible after forced termination?
- How would you test each interruption point and prove that retries are safe?

### Q20.10 [S] (Scenario) — Health Checks Create a Restart Loop

**Scenario:** A service begins restarting after a health check is introduced. The endpoint occasionally takes longer under load, and it also depends on a shared database.

**Question:** How would you separate incorrect probe design from a genuinely unhealthy process and configure startup, readiness, and liveness appropriately?

- Which probe failures should remove traffic versus restart a process?
- How would you test startup delays and dependency outages?

### Q20.11 [S] (Scenario) — Container Has CPU or Memory Trouble Despite Modest Averages

**Scenario:** A container is periodically throttled or OOM-killed although host-level averages look safe.

**Question:** How would you correlate cgroup limits/events, runtime counters, workload peaks, and orchestration telemetry?

- How would you choose revised resource limits and leave enough headroom without blindly increasing every limit?

### Q20.12 [S] (Scenario) — Descriptor or Process Limit Is Reached

**Scenario:** A service fails during a burst with errors creating sockets or child processes; host CPU and memory are not saturated.

**Question:** How would you identify the effective limit, find resource leaks, and determine whether the correct fix is cleanup, bounded concurrency, pooling, or a changed limit?

- How would you reproduce the failure and verify that normal operations remain below the new budget?

### Q20.13 [S] (Scenario) — DNS or Dependency Calls Stall Workers

**Scenario:** During a resolver or downstream outage, synchronous calls block request workers and the service becomes unresponsive before CPU reaches saturation.

**Question:** How would you bound waits, propagate deadlines, avoid retry amplification, and preserve useful failure semantics?

- What is the role and limit of asynchronous APIs, caching, circuit breakers, and bulkheads in this situation?

### Q20.14 [S] (Scenario) — Timeouts Behave Differently After a Clock Change

**Scenario:** A process calculates elapsed time from UTC timestamps, and a system clock adjustment causes an operation to time out too early or too late.

**Question:** How would you audit timeout and deadline calculations and separate calendar-time requirements from elapsed-time requirements?

- How would you test time-dependent code deterministically?

### Q20.15 [L] (Scenario) — Multi-Tenant Cluster Has Good Utilization but Poor Tail Latency

**Scenario:** The cluster is cost-efficient by aggregate utilization metrics, but latency-sensitive services suffer from noisy neighbors and bursts from batch workloads.

**Question:** How would you weigh quotas, requests/reservations, admission control, workload isolation, dedicated capacity, and scheduling policy?

- Define measurable objectives for both latency and cost.
- How would you prevent a team-specific exception from silently becoming platform-wide policy?

### Q20.16 [L] (Scenario) — Moving Workloads from VMs to Containers

**Scenario:** A platform proposes migrating all services to containers, including stateful applications and workloads with special kernel, device, or isolation requirements.

**Question:** Create a decision framework and phased migration plan that evaluates security, compatibility, operations, storage, capacity, recovery, and cost.

- Which workloads would you exclude from the first migration wave?
- What rollback criteria and success metrics would you define?

### Q20.17 [L] (Scenario) — Production Diagnostics Require Privileged Access

**Scenario:** Incident responders frequently need host-level access to diagnose thread stalls, resource exhaustion, and network failures.

**Question:** Design a safer diagnostic capability that provides useful evidence without giving every service team unrestricted host access.

- Consider preapproved commands, dump/trace capture, permissions, auditing, retention, and secrets in diagnostic output.
- How would you assess whether the new capability shortens incident resolution?

### Q20.18 [A] (Scenario) — Enterprise OS Standards Without One-Size-Fits-All Limits

**Scenario:** An enterprise platform serves interactive APIs, batch processing, stateful services, and regulated workloads across teams with different risk and latency requirements.

**Question:** Define what should be standardized for process lifecycle, resource budgets, isolation, observability, diagnostics, and recovery—and what should remain workload-specific.

- How would you set measurable compliance criteria, time-bound exceptions, and an evolution process?
- How would you demonstrate that the standards reduce incidents while allowing justified differences?

### Q20.19 [A] (Scenario) — Choose Containers, VMs, or Serverless

**Scenario:** A new workload has uncertain traffic, strict recovery objectives, potentially sensitive data, and a team with limited operational capacity.

**Question:** What evidence and constraints would you evaluate before choosing containers, VMs, or a serverless platform?

- Compare isolation, startup behavior, runtime constraints, state, networking, observability, cost under realistic load, and operational ownership.
- How would you validate the decision with a pilot and revisit it if workload characteristics change?
