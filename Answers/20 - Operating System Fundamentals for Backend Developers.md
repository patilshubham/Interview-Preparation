# Operating System Fundamentals for Backend Developers — Interview Question Bank

**Purpose:** A curated, interview-ready question bank covering operating system fundamentals that backend developers and architects need to reason about production systems, including processes, threads, memory, scheduling, synchronization, files, sockets, containers, and diagnostics. Questions are organized by topic, progress from fundamentals to architect-level reasoning, and include realistic scenario-based questions with structured follow-ups. Main questions are independently understandable; follow-ups explore depth, trade-offs, failure modes, and production implications.

**How to use:** Levels indicate the depth of reasoning expected — [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Questions marked **(Scenario)** describe a realistic engineering situation. Questions marked **(Code)** include a snippet to read and critique. Short alternatives are optional, more conversational ways to open the same topic. This bank focuses on OS fundamentals for backend work; Docker, .NET runtime, networking protocols, and distributed-systems topics have separate banks, though cross-references are noted where useful.

---

## Table of Contents

1. [OS Responsibilities & Modes](#1-os-responsibilities--modes)
2. [Processes & Process Creation](#2-processes--process-creation)
3. [Threads & Thread Pools](#3-threads--thread-pools)
4. [Process Memory & Virtual Memory](#4-process-memory--virtual-memory)
5. [Memory Pressure, Managed & Native Memory](#5-memory-pressure-managed--native-memory)
6. [CPU Scheduling & Latency](#6-cpu-scheduling--latency)
7. [Synchronization & Concurrency Failures](#7-synchronization--concurrency-failures)
8. [Files, Storage & Durability](#8-files-storage--durability)
9. [I/O Models](#9-io-models)
10. [Sockets & Connection Resources](#10-sockets--connection-resources)
11. [Inter-Process Communication & Signals](#11-inter-process-communication--signals)
12. [Permissions & Isolation](#12-permissions--isolation)
13. [Containers, Namespaces & Control Groups](#13-containers-namespaces--control-groups)
14. [Resource Limits & Out-of-Memory Behavior](#14-resource-limits--out-of-memory-behavior)
15. [Service Lifecycle & Backpressure](#15-service-lifecycle--backpressure)
16. [Diagnostics & Production Debugging](#16-diagnostics--production-debugging)
17. [.NET Runtime Interactions](#17-net-runtime-interactions)
18. [Time, Clocks & Capacity Reasoning](#18-time-clocks--capacity-reasoning)
19. [Code Reading & Debugging](#19-code-reading--debugging)
20. [Scenario-Based Interviews](#20-scenario-based-interviews)

---

## 1. OS Responsibilities & Modes

**Q1.1 [J]** What is an operating system, and what are its main responsibilities?

**Q1.2 [J]** What is process execution, and what is CPU scheduling?

**Q1.3 [M]** What is memory management, and how does the OS manage memory?

**Q1.4 [M]** What is file and device access, and how does networking work at the OS level?

**Q1.5 [S]** What is isolation, and what are permissions, and why do they matter?

**Q1.6 [S]** What is resource accounting, and how does the OS track resources?

**Q1.7 [L] (Scenario)** You are explaining OS responsibilities to a backend developer who is new to systems-level reasoning.

- **Q1.7.1:** What misconceptions would you correct first?
- **Q1.7.2:** Which responsibilities matter most for backend work?

**Q1.8 [A] (Scenario)** You are designing a backend that respects OS boundaries.

- **Q1.8.1:** What would you consider about process model, resource limits, and failure isolation?
- **Q1.8.2:** How would you validate the design against OS constraints?

**Q1.9 [J]** What is user mode, and what is kernel mode?

**Q1.10 [J]** What is a privileged operation? Give examples.

**Q1.11 [M]** What is a system call, and how does it work?

**Q1.12 [M]** What is context transition, and why does it cost?

**Q1.13 [S]** What is application responsibility, and what is kernel responsibility?

**Q1.14 [S]** What is failure isolation, and how does it work?

**Q1.15 [S]** Why can't user-mode code directly access hardware, and what protects the kernel?

**Q1.16 [L] (Scenario)** You are debugging a system call failure.

- **Q1.16.1:** What would you check first?
- **Q1.16.2:** How would you determine whether the fault is in application code, the runtime, or the kernel interaction?

**Q1.17 [A] (Scenario)** You are designing for safe kernel interaction.

- **Q1.17.1:** What patterns would you standardize?
- **Q1.17.2:** How would you audit for unsafe interactions?

---

## 2. Processes & Process Creation

**Q2.1 [J]** What is a program, what is a process, and how do they differ?

**Q2.2 [J]** What is a process identifier, and why is it important?

**Q2.3 [M]** What is an address space, and what does it contain?

**Q2.4 [M]** What are executable and arguments, and what are environment variables?

**Q2.5 [S]** What is a current working directory, and why does it matter?

**Q2.6 [S]** What is a parent process, and what is a child process?

**Q2.7 [S]** What is an exit status, and how would you use it?

**Q2.8 [S]** How does a process terminate, and what happens to its resources?

**Q2.9 [S]** What is executable loading, and how does it work?

**Q2.10 [S]** What is a parent-child relationship, and how does it work?

**Q2.11 [S]** What is environment inheritance, and why does it matter?

**Q2.12 [S]** What is standard-stream redirection, and how would you use it?

**Q2.13 [S]** What is exit-code handling, and how would you use it?

**Q2.14 [S]** What is an orphan process, and what is a zombie process?

**Q2.15 [S]** What is a service supervisor, and why is it important?

**Q2.16 [S] (Scenario)** A process exits with code 0 but is considered failed.

- **Q2.16.1:** How would you investigate?
- **Q2.16.2:** What would you change about the process contract?

**Q2.17 [L] (Scenario)** You are designing a process lifecycle for a backend service.

- **Q2.17.1:** What would you consider about startup, readiness, and shutdown?
- **Q2.17.2:** How would you test the lifecycle?

**Q2.18 [L] (Scenario)** You are designing process execution for a platform.

- **Q2.18.1:** How would you handle isolation, environment, and exit-code semantics?
- **Q2.18.2:** What would you standardize?

**Q2.19 [A] (Scenario)** You are governing process management across a platform.

- **Q2.19.1:** What would you enforce, and what would you recommend?
- **Q2.19.2:** How would you measure compliance?

---

## 3. Threads & Thread Pools

**Q3.1 [J]** What is a thread, and how does it differ from a process?

**Q3.2 [J]** What is shared process memory, and what is per-thread stack?

**Q3.3 [M]** What is a scheduling unit, and how does it work?

**Q3.4 [M]** What is concurrency, what is parallelism, and how do they differ?

**Q3.5 [S]** What is thread safety, and why is it required?

**Q3.6 [S]** What are the risks of shared mutable state, and how would you mitigate them?

**Q3.7 [S] (Scenario)** A process creates a new thread per request and fails under load.

- **Q3.7.1:** Why is pooled or asynchronous execution more scalable?
- **Q3.7.2:** What would you change?

**Q3.8 [S] (Scenario)** Thread count grows continuously while request rate remains stable.

- **Q3.8.1:** Which blocked work or lifecycle leak could cause it?
- **Q3.8.2:** What would you fix?

**Q3.9 [S]** What is worker thread reuse, and why is it important?

**Q3.10 [S]** What is queueing work, and how does it work?

**Q3.11 [S]** What is adaptive sizing, and how does it work?

**Q3.12 [S]** What is starvation, and how would you detect it?

**Q3.13 [S]** What is blocking work in async servers, and why is it dangerous?

**Q3.14 [S]** What is long-running work, and how would you handle it?

**Q3.15 [S]** How would you measure queue delay, and what would you monitor?

**Q3.16 [S] (Scenario)** One background task monopolizes thread-pool workers and HTTP requests stall.

- **Q3.16.1:** How would you separate or bound the work?
- **Q3.16.2:** What would you change?

**Q3.17 [S]** What is a runnable queue, and how does it work?

**Q3.18 [S]** What is preemption, and why does it matter?

**Q3.19 [S]** What is priority, and how does it work?

**Q3.20 [S]** What is scheduler fairness?

**Q3.21 [S]** What is context-switch cost?

**Q3.22 [S]** What is affinity, and when would you use it?

**Q3.23 [S]** What is oversubscription, and how would you detect it?

**Q3.24 [S] (Scenario)** A high-priority task waits on a lock held by lower-priority work.

- **Q3.24.1:** Which scheduling issue may be involved?
- **Q3.24.2:** What would you change?

**Q3.25 [L] (Scenario)** You are designing a threading model for a backend service.

- **Q3.25.1:** What would you consider about thread pool sizing, blocking work, and cancellation?
- **Q3.25.2:** How would you test the model?

**Q3.26 [L] (Scenario)** You are designing thread-pool usage across a platform.

- **Q3.26.1:** What would you standardize?
- **Q3.26.2:** How would you handle CPU-bound and I/O-bound workloads differently?

**Q3.27 [A] (Scenario)** You are governing threading and thread-pool usage across a platform.

- **Q3.27.1:** What would you enforce, and what would you recommend?
- **Q3.27.2:** How would you measure effectiveness?

---

## 4. Process Memory & Virtual Memory

**Q4.1 [J]** What is code, and what is static data?

**Q4.2 [J]** What is the heap, and what is the stack?

**Q4.3 [M]** What is virtual address space, and how does it work?

**Q4.4 [M]** What is a managed heap, what is native memory, and how do they differ?

**Q4.5 [S]** What is memory layout, and how would you inspect it?

**Q4.6 [S] (Scenario)** Why does a process use more memory than its managed heap?

- **Q4.6.1:** What would you check first?
- **Q4.6.2:** Which tooling would you use?

**Q4.7 [S] (Scenario)** Managed heap size is stable, but process memory continues growing.

- **Q4.7.1:** Which native, stack, mapped-file, and buffer categories would you inspect?
- **Q4.7.2:** What would you change?

**Q4.8 [S]** What is a virtual page, and what is physical memory?

**Q4.9 [S]** What is a page table, and how does it work?

**Q4.10 [S]** What is a page fault, and what triggers it?

**Q4.11 [S]** What is demand paging?

**Q4.12 [S]** What is memory mapping?

**Q4.13 [S]** What are shared pages?

**Q4.14 [S]** What is process isolation?

**Q4.15 [S] (Scenario)** A service swaps heavily and latency collapses before memory is fully exhausted.

- **Q4.15.1:** Which page-fault and working-set behavior matters?
- **Q4.15.2:** What would you change?

**Q4.16 [S]** What is copy-on-write?

**Q4.17 [S]** What is a memory-mapped file?

**Q4.18 [S]** What is shared memory?

**Q4.19 [S]** What is page-cache interaction?

**Q4.20 [S]** What is fragmentation?

**Q4.21 [S]** What are large pages?

**Q4.22 [S]** What is NUMA awareness?

**Q4.23 [S]** What is memory overcommit?

**Q4.24 [S] (Scenario)** A large page cache makes host memory look full.

- **Q4.24.1:** How would you distinguish reclaimable cache from application pressure?
- **Q4.24.2:** What would you check?

**Q4.25 [L] (Scenario)** You are analyzing process memory for a slow service.

- **Q4.25.1:** What tools would you use?
- **Q4.25.2:** How would you separate managed, native, stack, and mapped memory?

**Q4.26 [L] (Scenario)** You are designing for virtual memory behavior.

- **Q4.26.1:** How would you avoid swap-induced latency collapse?
- **Q4.26.2:** What would you standardize?

**Q4.27 [A] (Scenario)** You are governing memory across a platform.

- **Q4.27.1:** What standards would you set?
- **Q4.27.2:** How would you measure effectiveness?

**Q4.28 [A] (Scenario)** You are designing memory-efficient backend services.

- **Q4.28.1:** How would you think about allocation rate, retention, and headroom?
- **Q4.28.2:** What patterns would you recommend?

---

## 5. Memory Pressure, Managed & Native Memory

**Q5.1 [S]** What is a working set, and what is resident memory?

**Q5.2 [S]** What is anonymous memory, and what is file-backed memory?

**Q5.3 [S]** What is swap, and what is a paging file?

**Q5.4 [S]** What is a minor page fault, and what is a major page fault?

**Q5.5 [S]** What is out-of-memory behavior, and how would you handle it?

**Q5.6 [S]** What is a memory leak, what is high allocation, and how do they differ?

**Q5.7 [S] (Scenario)** A container is OOM-killed without a managed out-of-memory exception.

- **Q5.7.1:** How does cgroup enforcement explain it?
- **Q5.7.2:** What would you change?

**Q5.8 [S] (Scenario)** Memory spikes only during large uploads.

- **Q5.8.1:** How would streaming and bounded buffers change the profile?
- **Q5.8.2:** What would you change?

**Q5.9 [S]** What is a garbage-collected heap?

**Q5.10 [S]** What are native allocations?

**Q5.11 [S]** What are thread stacks?

**Q5.12 [S]** What are memory-mapped files?

**Q5.13 [S]** What are socket and file buffers?

**Q5.14 [S]** What is runtime metadata?

**Q5.15 [S]** What is total process memory versus managed heap?

**Q5.16 [S] (Scenario)** A memory dump shows objects retained by event handlers.

- **Q5.16.1:** How does reachability differ from allocation rate?
- **Q5.16.2:** What would you fix?

**Q5.17 [S] (Scenario)** A native library leaks memory that .NET counters do not explain.

- **Q5.17.1:** Which process-level evidence is needed?
- **Q5.17.2:** What would you fix?

**Q5.18 [S]** What is allocation failure?

**Q5.19 [S]** What is kernel OOM selection?

**Q5.20 [S]** What is container-scoped OOM?

**Q5.21 [S]** What is a managed exception, and what is a process kill?

**Q5.22 [S]** What is crash evidence?

**Q5.23 [S]** What is headroom, and what are limits?

**Q5.24 [S]** What is a recovery strategy for OOM?

**Q5.25 [L] (Scenario)** You are diagnosing memory pressure across a service.

- **Q5.25.1:** How would you distinguish a leak from high churn?
- **Q5.25.2:** How would you identify the retaining root?

**Q5.26 [L] (Scenario)** You are analyzing managed and native memory together.

- **Q5.26.1:** What tooling would you use?
- **Q5.26.2:** How would you correlate runtime counters with OS evidence?

**Q5.27 [A] (Scenario)** You are governing memory across an enterprise.

- **Q5.27.1:** What governance would you put in place?
- **Q5.27.2:** How would you handle teams with different workloads?

---

## 6. CPU Scheduling & Latency

**Q6.1 [J]** What is a runnable state, what is a running state, what is a blocked state, and what is a terminated state?

**Q6.2 [M]** What is time slicing, and what is preemption?

**Q6.3 [M]** What is a context switch, and what does it cost?

**Q6.4 [S]** What is CPU-bound work, what is I/O-bound work, and how do they differ?

**Q6.5 [S]** What is multicore execution, and how does it work?

**Q6.6 [S] (Scenario)** A backend has low average CPU but high request latency and many runnable threads.

- **Q6.6.1:** Which scheduling and queueing evidence would you inspect?
- **Q6.6.2:** What would you change?

**Q6.7 [S] (Scenario)** CPU reaches 100 percent after traffic doubles, but adding threads makes throughput worse.

- **Q6.7.1:** How do context switching and contention explain it?
- **Q6.7.2:** What would you change?

**Q6.8 [S]** What is user time, and what is system time?

**Q6.9 [S]** What is I/O wait?

**Q6.10 [S]** What is steal time?

**Q6.11 [S]** What is run-queue pressure?

**Q6.12 [S]** What is context-switch rate?

**Q6.13 [S]** What is cache locality?

**Q6.14 [S]** What is false sharing?

**Q6.15 [S]** What is CPU saturation?

**Q6.16 [S]** What is tail latency?

**Q6.17 [S]** What is a long-running thread?

**Q6.18 [S]** What is lock-holder preemption?

**Q6.19 [S]** What is timer resolution?

**Q6.20 [S]** What is a noisy neighbor?

**Q6.21 [S]** What is CPU throttling?

**Q6.22 [S] (Scenario)** A service performs well on a developer machine but is heavily throttled in a container.

- **Q6.22.1:** Which CPU quota and runtime metrics would you compare?
- **Q6.22.2:** What would you change?

**Q6.23 [S]** What is CPU utilization, and what is load?

**Q6.24 [S]** What is CPU profiling?

**Q6.25 [S]** What is off-CPU analysis?

**Q6.26 [S]** What is a flame graph?

**Q6.27 [L] (Scenario)** You are designing for CPU scheduling behavior.

- **Q6.27.1:** How would you prevent latency collapse under load?
- **Q6.27.2:** What would you measure?

**Q6.28 [L] (Scenario)** You are analyzing scheduling latency for a service.

- **Q6.28.1:** What evidence would you collect?
- **Q6.28.2:** How would you distinguish scheduling delay from execution cost?

**Q6.29 [L] (Scenario)** You are leading performance diagnostics on a slow service.

- **Q6.29.1:** How would you separate CPU time from wait time?
- **Q6.29.2:** How would you identify the bottleneck?

**Q6.30 [A] (Scenario)** You are governing CPU across a platform.

- **Q6.30.1:** What standards would you set?
- **Q6.30.2:** How would you measure effectiveness?

**Q6.31 [A] (Scenario)** You are governing scheduling across an enterprise.

- **Q6.31.1:** What governance would you put in place?
- **Q6.31.2:** How would you handle noisy neighbors across teams?

---

## 7. Synchronization & Concurrency Failures

**Q7.1 [J]** What is a race condition? Give an example.

**Q7.2 [J]** What is a critical section, and why is it important?

**Q7.3 [M]** What is mutual exclusion, and how would you implement it?

**Q7.4 [M]** What is a lock, and what is a semaphore?

**Q7.5 [S]** What is an atomic operation, and when would you use one?

**Q7.6 [S]** What is a deadlock, and how does it occur?

**Q7.7 [S] (Scenario)** A thread dump shows many threads waiting on one lock.

- **Q7.7.1:** How would you identify the lock owner and reduce contention?
- **Q7.7.2:** What would you change?

**Q7.8 [S] (Scenario)** A concurrent dictionary is used, but a check-then-act sequence still races.

- **Q7.8.1:** Which operation must become atomic?
- **Q7.8.2:** What would you change?

**Q7.9 [S]** What is a mutex, and what is a monitor?

**Q7.10 [S]** What is a semaphore, and when would you use one?

**Q7.11 [S]** What is a reader-writer lock?

**Q7.12 [S]** What is a condition variable, and what is an event?

**Q7.13 [S]** What is compare-and-swap, and how does it work?

**Q7.14 [S]** What is spin waiting, and when would you use it?

**Q7.15 [S]** How would you choose a synchronization primitive based on contention and ownership?

**Q7.16 [S]** What is a data race?

**Q7.17 [S]** What is a lost update?

**Q7.18 [S]** What is a livelock?

**Q7.19 [S]** What is starvation?

**Q7.20 [S]** What is priority inversion?

**Q7.21 [S]** What is unsafe publication?

**Q7.22 [S] (Scenario)** Two threads acquire the same locks in different orders and occasionally freeze.

- **Q7.22.1:** How would you prove and prevent deadlock?
- **Q7.22.2:** What would you change?

**Q7.23 [S] (Scenario)** Lock-free code occasionally loses updates.

- **Q7.23.1:** What evidence would justify retaining it instead of using a simpler primitive?
- **Q7.23.2:** What would you change?

**Q7.24 [S]** What is mutual exclusion, hold-and-wait, no preemption, and circular wait in the context of deadlock conditions?

**Q7.25 [S]** What is consistent lock ordering, and what is reducing lock scope?

**Q7.26 [S]** What is memory ordering, and what is visibility?

**Q7.27 [S]** What are acquire and release semantics?

**Q7.28 [S]** What are lock-free data-structure risks?

**Q7.29 [S]** What is the ABA problem?

**Q7.30 [S]** What is contention profiling?

**Q7.31 [S]** What is immutability, and what is message passing?

**Q7.32 [L] (Scenario)** You are diagnosing concurrency failures across a service.

- **Q7.32.1:** How would you organize the investigation?
- **Q7.32.2:** What evidence would you collect?

**Q7.33 [L] (Scenario)** You are designing synchronization for a high-contention system.

- **Q7.33.1:** What primitives would you use, and where?
- **Q7.33.2:** How would you test the design?

**Q7.34 [L] (Scenario)** You are designing concurrency architecture for a platform.

- **Q7.34.1:** When would you use shared-memory synchronization, message passing, actor-based ownership, or queue-based ownership?
- **Q7.34.2:** How would you sequence adoption?

**Q7.35 [A] (Scenario)** You are governing concurrency across an enterprise.

- **Q7.35.1:** What governance would you put in place?
- **Q7.35.2:** How would you measure effectiveness?

**Q7.36 [A] (Scenario)** You are governing deadlock prevention across a platform.

- **Q7.36.1:** What standards would you set?
- **Q7.36.2:** How would you detect drift?

**Q7.37 [A] (Scenario)** You are governing synchronization across an enterprise.

- **Q7.37.1:** What would you standardize, and what would you leave to teams?
- **Q7.37.2:** How would you handle teams that resist?

---

## 8. Files, Storage & Durability

**Q8.1 [J]** What is a path, and what is a file descriptor?

**Q8.2 [J]** What is open, read, write, seek, and close?

**Q8.3 [M]** What are file permissions, and how do they work?

**Q8.4 [M]** What is standard input, standard output, and standard error?

**Q8.5 [S]** What is buffered I/O, what is flush, what is durability, and how do they differ?

**Q8.6 [S] (Scenario)** A process writes a configuration file and crashes midway, leaving it corrupt.

- **Q8.6.1:** How can temporary write plus atomic rename help?
- **Q8.6.2:** What would you change?

**Q8.7 [S] (Scenario)** An application reports disk full although the visible files are small.

- **Q8.7.1:** Which deleted-open files, logs, volumes, or inode limits would you inspect?
- **Q8.7.2:** What would you fix?

**Q8.8 [J]** What is block storage, and what is a file system?

**Q8.9 [M]** What is the page cache, and how does it work?

**Q8.10 [M]** What is sequential I/O, what is random I/O, and how do they differ?

**Q8.11 [S]** What is local storage, and what is network storage?

**Q8.12 [S]** What is latency, and what is throughput?

**Q8.13 [S] (Scenario)** A network file share becomes slow and every request thread blocks.

- **Q8.13.1:** How would async design, timeouts, and dependency isolation help?
- **Q8.13.2:** What would you change?

**Q8.14 [S] (Scenario)** A database on network storage shows unpredictable latency.

- **Q8.14.1:** Which storage metrics and access patterns would you analyze?
- **Q8.14.2:** What would you change?

**Q8.15 [S]** What is metadata?

**Q8.16 [S]** What is a directory entry?

**Q8.17 [S]** What is an inode?

**Q8.18 [S]** What is a hard link, and what is a symbolic link?

**Q8.19 [S]** What is atomic rename?

**Q8.20 [S]** What is a temporary-file pattern?

**Q8.21 [S]** What is file locking?

**Q8.22 [S]** What is permission and ownership inheritance?

**Q8.23 [S]** What is an application buffer, a runtime buffer, the kernel page cache, and a device cache?

**Q8.24 [S]** What is flush, and what is sync?

**Q8.25 [S]** What is atomicity, what is durability, and how do they differ?

**Q8.26 [S]** What is write-ahead logging?

**Q8.27 [S] (Scenario)** A write call succeeds, but data is missing after a power failure.

- **Q8.27.1:** Which buffering and durability assumptions were wrong?
- **Q8.27.2:** What would you change?

**Q8.28 [S]** What is disk full, inode exhaustion, a read-only filesystem, and a permission change?

**Q8.29 [S]** What is a slow network mount, and what is a failed network mount?

**Q8.30 [S]** What is a partial write, what is corrupt data, and what is stale data?

**Q8.31 [S]** What is safe temporary-file replacement?

**Q8.32 [L] (Scenario)** You are designing storage for a backend service.

- **Q8.32.1:** How would you handle durability, atomicity, and failure recovery?
- **Q8.32.2:** How would you test the design?

**Q8.33 [L] (Scenario)** You are designing file handling across a platform.

- **Q8.33.1:** What would you standardize?
- **Q8.33.2:** How would you handle failure modes?

**Q8.34 [A] (Scenario)** You are governing file access across a platform.

- **Q8.34.1:** What standards would you set?
- **Q8.34.2:** How would you measure compliance?

**Q8.35 [A] (Scenario)** You are governing storage across an enterprise.

- **Q8.35.1:** What governance would you put in place?
- **Q8.35.2:** How would you handle teams with different workloads?

**Q8.36 [A] (Scenario)** You are designing storage architecture across a platform.

- **Q8.36.1:** How would you balance durability, consistency, locality, throughput, and latency?
- **Q8.36.2:** How would you handle failover, backup, and restore?

---

## 9. I/O Models

**Q9.1 [S]** What is blocking I/O, and what is non-blocking I/O?

**Q9.2 [S]** What is readiness notification, and what is completion-based asynchronous I/O?

**Q9.3 [S]** What is an event loop?

**Q9.4 [S]** What is thread-per-request, and what are the trade-offs?

**Q9.5 [S]** What is async I/O in .NET, and how does it work?

**Q9.6 [S] (Scenario)** Thousands of connections remain in `TIME_WAIT`.

- **Q9.6.1:** When is that normal, and when does connection churn become harmful?
- **Q9.6.2:** What would you change?

**Q9.7 [S]** What is `select`, and what is `poll`?

**Q9.8 [S]** What is `epoll`, and what is `kqueue`?

**Q9.9 [S]** What is an I/O completion port?

**Q9.10 [S]** What is async runtime integration?

**Q9.11 [S]** How would you avoid one blocked thread per connection?

**Q9.12 [S]** What is readiness, and what is completion?

**Q9.13 [L] (Scenario)** You are choosing an I/O model for a backend.

- **Q9.13.1:** What factors drive the choice?
- **Q9.13.2:** How would you test the model under load?

**Q9.14 [L] (Scenario)** You are designing I/O multiplexing for a platform.

- **Q9.14.1:** What would you standardize?
- **Q9.14.2:** How would you handle teams with unusual I/O patterns?

**Q9.15 [A] (Scenario)** You are governing I/O across a platform.

- **Q9.15.1:** What standards would you set?
- **Q9.15.2:** How would you measure effectiveness?

**Q9.16 [A] (Scenario)** You are governing I/O across an enterprise.

- **Q9.16.1:** What governance would you put in place?
- **Q9.16.2:** How would you handle teams that resist?

---

## 10. Sockets & Connection Resources

**Q10.1 [J]** What is an endpoint, and what is a listening socket?

**Q10.2 [J]** What is an accepted connection, and how does it work?

**Q10.3 [M]** What is a TCP stream, what is a UDP datagram, and how do they differ?

**Q10.4 [M]** What is a blocking read, and what is a blocking write?

**Q10.5 [S]** What is a connection close, and how does it work?

**Q10.6 [S] (Scenario)** A service receives connection refused, timeout, and reset errors at different times.

- **Q10.6.1:** What does each reveal about the failure stage?
- **Q10.6.2:** What would you fix?

**Q10.7 [S] (Scenario)** Outbound calls fail after a traffic spike despite healthy dependencies.

- **Q10.7.1:** How would ephemeral ports and connection pooling explain it?
- **Q10.7.2:** What would you fix?

**Q10.8 [S] (Scenario)** A server's listen backlog fills during startup and clients time out.

- **Q10.8.1:** Which readiness and accept-rate behavior should change?
- **Q10.8.2:** What would you fix?

**Q10.9 [S] (Scenario)** Thousands of connections remain in `TIME_WAIT`.

- **Q10.9.1:** When is that normal, and when does connection churn become harmful?
- **Q10.9.2:** What would you change?

**Q10.10 [S]** What is bind, listen, accept, connect, read, and write?

**Q10.11 [S]** What is half-close, orderly close, and reset?

**Q10.12 [S]** What is a file descriptor, and what is a handle?

**Q10.13 [S]** What are socket buffers?

**Q10.14 [S]** What is a listen backlog?

**Q10.15 [S]** What is an ephemeral port?

**Q10.16 [S]** What is a connection state?

**Q10.17 [S]** What is `TIME_WAIT`?

**Q10.18 [S]** What is connection pooling?

**Q10.19 [S]** What is resource exhaustion?

**Q10.20 [S] (Scenario)** A process reaches its open-file limit during a traffic burst.

- **Q10.20.1:** Which sockets, files, and configured limits would you inspect?
- **Q10.20.2:** What would you fix?

**Q10.21 [S]** What is resolver configuration, DNS lookup, host file, and resolver caching?

**Q10.22 [S]** What is blocking resolution, and why is it dangerous?

**Q10.23 [S]** What is a stale address, and how would you handle it?

**Q10.24 [S] (Scenario)** DNS resolution blocks worker threads during an outage.

- **Q10.24.1:** Which caching and asynchronous-boundary choices matter?
- **Q10.24.2:** What would you fix?

**Q10.25 [S]** What is connection refused, connect timeout, read timeout, reset by peer, broken pipe, DNS failure, port exhaustion, and backlog overflow?

**Q10.26 [S] (Scenario)** A client times out, but the server continues expensive work.

- **Q10.26.1:** How should disconnect and cancellation propagate?
- **Q10.26.2:** What would you fix?

**Q10.27 [S] (Scenario)** Partial socket writes corrupt a custom protocol.

- **Q10.27.1:** Which assumption about write completion was wrong?
- **Q10.27.2:** What would you change?

**Q10.28 [S]** What is a connection budget, pool ownership, long-lived connections, egress limits, load-balancer behavior, regional routing, and failure and retry semantics?

**Q10.29 [S] (Scenario)** A backend needs hundreds of thousands of mostly idle connections.

- **Q10.29.1:** Which I/O and connection architecture is required?
- **Q10.29.2:** What would you design?

**Q10.30 [L] (Scenario)** You are designing socket handling for a backend.

- **Q10.30.1:** How would you handle timeouts, pooling, and error semantics?
- **Q10.30.2:** What would you standardize?

**Q10.31 [L] (Scenario)** You are designing connection resources across a platform.

- **Q10.31.1:** What would you standardize?
- **Q10.31.2:** How would you handle teams with unusual connection needs?

**Q10.32 [A] (Scenario)** You are governing sockets and networking across an enterprise.

- **Q10.32.1:** What governance would you put in place?
- **Q10.32.2:** How would you measure compliance?

**Q10.33 [A] (Scenario)** You are designing network and connection architecture across a platform.

- **Q10.33.1:** How would you balance availability, latency, and failure isolation?
- **Q10.33.2:** How would you measure effectiveness?

---

## 11. Inter-Process Communication & Signals

**Q11.1 [J]** What is a pipe, what is a file, and what is a socket?

**Q11.2 [M]** What is shared memory, and when would you use it?

**Q11.3 [M]** What is a signal, and how does it work?

**Q11.4 [S]** When would you use an explicit network protocol, and why?

**Q11.5 [S]** What are the trade-offs between IPC mechanisms, and how would you choose?

**Q11.6 [S] (Scenario)** Two processes need to share data at high throughput.

- **Q11.6.1:** Would you use shared memory, sockets, or pipes?
- **Q11.6.2:** What would you design?

**Q11.7 [J]** What is a signal? Give examples.

**Q11.8 [M]** What is `SIGTERM`, what is `SIGKILL`, and how do they differ?

**Q11.9 [M]** What is an interrupt, and how does it work?

**Q11.10 [S]** What is graceful shutdown, and how would you implement it?

**Q11.11 [S]** What are signal-handling limits, and what can't you do in a signal handler?

**Q11.12 [S] (Scenario)** A service receives `SIGTERM` while processing a queue message.

- **Q11.12.1:** How should cancellation, acknowledgment, and idempotency coordinate?
- **Q11.12.2:** What would you change?

**Q11.13 [S] (Scenario)** A container receives `SIGTERM` but does not shut down before being killed.

- **Q11.13.1:** What would you inspect in the entrypoint and application?
- **Q11.13.2:** What would you change?

**Q11.14 [S]** What are signal-safe constraints?

**Q11.15 [S]** What is cooperative cancellation?

**Q11.16 [S]** How would you stop accepting new work?

**Q11.17 [S]** How would you drain in-flight work?

**Q11.18 [S]** How would you flush essential state?

**Q11.19 [S]** What is a deadline before forced termination?

**Q11.20 [S]** What is idempotent cleanup?

**Q11.21 [S] (Scenario)** Forced termination occurs before logs and state flush.

- **Q11.21.1:** How should termination grace and shutdown priorities be designed?
- **Q11.21.2:** What would you change?

**Q11.22 [L] (Scenario)** You are designing IPC for a system.

- **Q11.22.1:** What mechanisms would you choose, and why?
- **Q11.22.2:** How would you test the design?

**Q11.23 [L] (Scenario)** You are designing graceful shutdown for a platform.

- **Q11.23.1:** What would you standardize?
- **Q11.23.2:** How would you test shutdown behavior?

**Q11.24 [A] (Scenario)** You are governing IPC across a platform.

- **Q11.24.1:** What standards would you set?
- **Q11.24.2:** How would you measure compliance?

**Q11.25 [A] (Scenario)** You are governing signal handling across a platform.

- **Q11.25.1:** What governance would you put in place?
- **Q11.25.2:** How would you measure effectiveness?

**Q11.26 [A] (Scenario)** You are governing shutdown across an enterprise.

- **Q11.26.1:** What would you standardize, and what would you leave to teams?
- **Q11.26.2:** How would you handle teams that resist?

---

## 12. Permissions & Isolation

**Q12.1 [J]** What is a user, and what is a group?

**Q12.2 [J]** What are read, write, and execute permissions?

**Q12.3 [M]** What are process credentials, and how do they work?

**Q12.4 [M]** What is least privilege, and why is it important?

**Q12.5 [S]** Why run services as non-root, and what risks does root pose?

**Q12.6 [S] (Scenario)** A container runs as root and a vulnerable process writes to mounted host paths.

- **Q12.6.1:** Which user, capability, and mount controls reduce impact?
- **Q12.6.2:** What would you change?

**Q12.7 [S] (Scenario)** A process works on a virtual machine but fails in a read-only container filesystem.

- **Q12.7.1:** Which writable paths should be explicit?
- **Q12.7.2:** What would you change?

**Q12.8 [S]** What is user and kernel attack surface?

**Q12.9 [S]** What are Linux capabilities?

**Q12.10 [S]** What is privilege escalation?

**Q12.11 [S]** What are mount permissions?

**Q12.12 [S]** What is device access?

**Q12.13 [S]** What are host networking risks?

**Q12.14 [S]** What is container escape?

**Q12.15 [S] (Scenario)** An attacker accesses a cloud metadata endpoint from a compromised process.

- **Q12.15.1:** Which network and workload-identity controls should contain it?
- **Q12.15.2:** What would you fix?

**Q12.16 [L] (Scenario)** You are designing permissions for a service.

- **Q12.16.1:** What would you standardize?
- **Q12.16.2:** How would you verify least privilege?

**Q12.17 [L] (Scenario)** You are designing isolation across a platform.

- **Q12.17.1:** What isolation boundaries would you define?
- **Q12.17.2:** How would you test them?

**Q12.18 [A] (Scenario)** You are governing permissions across an enterprise.

- **Q12.18.1:** What governance would you put in place?
- **Q12.18.2:** How would you measure compliance?

**Q12.19 [A] (Scenario)** You are governing isolation across an enterprise.

- **Q12.19.1:** What standards would you set?
- **Q12.19.2:** How would you handle teams that need different isolation levels?

**Q12.20 [A] (Scenario)** You are hardenning a backend.

- **Q12.20.1:** What controls would you apply?
- **Q12.20.2:** How would you verify them?

---

## 13. Containers, Namespaces & Control Groups

**Q13.1 [S]** What is a container, and how does it work?

**Q13.2 [S]** What is a Linux namespace?

**Q13.3 [S]** What is a control group?

**Q13.4 [S]** What is a filesystem layer?

**Q13.5 [S]** What is a capability restriction?

**Q13.6 [S]** What is seccomp?

**Q13.7 [S]** What is a shared host kernel?

**Q13.8 [S] (Scenario)** A container runs as root and a vulnerable process writes to mounted host paths.

- **Q13.8.1:** Which user, capability, and mount controls reduce impact?
- **Q13.8.2:** What would you change?

**Q13.9 [S]** What is a process identifier namespace?

**Q13.10 [S]** What is a network namespace?

**Q13.11 [S]** What is a mount namespace?

**Q13.12 [S]** What is a hostname namespace?

**Q13.13 [S]** What is an IPC namespace?

**Q13.14 [S]** What is a user namespace?

**Q13.15 [S]** What are isolation boundaries?

**Q13.16 [S] (Scenario)** A container escape would expose workloads sharing the host kernel.

- **Q13.16.1:** When would stronger virtual-machine isolation be justified?
- **Q13.16.2:** What would you recommend?

**Q13.17 [S]** What is a CPU quota, memory limit, process limit, I/O accounting, out-of-memory termination, and runtime awareness of limits in the context of control groups?

**Q13.18 [S] (Scenario)** A container reaches its process limit because an application spawns uncontrolled children.

- **Q13.18.1:** Which limit and design safeguard apply?
- **Q13.18.2:** What would you change?

**Q13.19 [S] (Scenario)** The runtime sees host memory rather than the container limit and chooses unsafe settings.

- **Q13.19.1:** Which runtime and cgroup compatibility should be checked?
- **Q13.19.2:** What would you fix?

**Q13.20 [S]** What is a hypervisor boundary, a separate guest kernel, startup, density, isolation strength, operational model, and nested container workload in the context of VMs vs containers?

**Q13.21 [L] (Scenario)** You are designing container workloads for OS isolation.

- **Q13.21.1:** What namespaces, capabilities, and cgroups would you configure?
- **Q13.21.2:** How would you test isolation?

**Q13.22 [L] (Scenario)** You are designing namespace isolation across a platform.

- **Q13.22.1:** What would you standardize?
- **Q13.22.2:** How would you handle multi-tenant workloads?

**Q13.23 [L] (Scenario)** You are choosing between VMs and containers.

- **Q13.23.1:** What factors drive the choice?
- **Q13.23.2:** When would stronger isolation be justified?

**Q13.24 [L] (Scenario)** You are designing container resource behavior.

- **Q13.24.1:** How would you handle CPU requests, quotas, throttling, and memory working sets?
- **Q13.24.2:** How would you test the design?

**Q13.25 [A] (Scenario)** You are governing container isolation across an enterprise.

- **Q13.25.1:** What governance would you put in place?
- **Q13.25.2:** How would you measure effectiveness?

**Q13.26 [A] (Scenario)** You are governing control groups across a platform.

- **Q13.26.1:** What standards would you set?
- **Q13.26.2:** How would you handle teams that need different limits?

**Q13.27 [A] (Scenario)** You are governing runtime platform selection across an enterprise.

- **Q13.27.1:** What would you standardize, and what would you leave to teams?
- **Q13.27.2:** How would you handle workloads that require different platforms?

**Q13.28 [A] (Scenario)** You are governing container resources across a platform.

- **Q13.28.1:** What governance would you put in place?
- **Q13.28.2:** How would you measure compliance?

---

## 14. Resource Limits & Out-of-Memory Behavior

**Q14.1 [S]** What is an open-file limit?

**Q14.2 [S]** What is a process limit, and what is a thread limit?

**Q14.3 [S]** What is an address-space limit, and what is a memory limit?

**Q14.4 [S]** What is a CPU quota?

**Q14.5 [S]** What is a core dump?

**Q14.6 [S]** What is a disk quota?

**Q14.7 [S]** What are failure symptoms of resource limits?

**Q14.8 [S] (Scenario)** A process reaches its open-file limit during a traffic burst.

- **Q14.8.1:** Which sockets, files, and configured limits would you inspect?
- **Q14.8.2:** What would you fix?

**Q14.9 [S]** What is allocation failure, kernel OOM selection, container-scoped OOM, a managed exception, a process kill, crash evidence, headroom, limits, and recovery strategy in the context of OOM?

**Q14.10 [S] (Scenario)** A container is OOM-killed without a managed out-of-memory exception.

- **Q14.10.1:** How does cgroup enforcement explain it?
- **Q14.10.2:** What would you change?

**Q14.11 [L] (Scenario)** You are designing resource limits for a service.

- **Q14.11.1:** How would you determine the right limits?
- **Q14.11.2:** How would you validate them?

**Q14.12 [L] (Scenario)** You are designing OOM handling for a platform.

- **Q14.12.1:** What would you standardize?
- **Q14.12.2:** How would you test?

**Q14.13 [A] (Scenario)** You are governing resource limits across a platform.

- **Q14.13.1:** What standards would you set?
- **Q14.13.2:** How would you handle teams that resist?

**Q14.14 [A] (Scenario)** You are governing OOM behavior across a platform.

- **Q14.14.1:** What governance would you put in place?
- **Q14.14.2:** How would you measure effectiveness?

---

## 15. Service Lifecycle & Backpressure

**Q15.1 [J]** What is start, readiness, and running in a service lifecycle?

**Q15.2 [M]** What is graceful stop, and what is forced termination?

**Q15.3 [M]** What is restart, and what is a crash loop?

**Q15.4 [S] (Scenario)** A deployment enters a restart loop after a health check is added.

- **Q15.4.1:** How would you distinguish an incorrect check from an unhealthy application?
- **Q15.4.2:** What would you fix?

**Q15.5 [S]** What is a bounded queue?

**Q15.6 [S]** What is producer throttling?

**Q15.7 [S]** What is a slow consumer?

**Q15.8 [S]** What are partial reads and writes?

**Q15.9 [S]** What is streaming?

**Q15.10 [S]** What is admission control?

**Q15.11 [S]** What is failure instead of unbounded buffering?

**Q15.12 [S] (Scenario)** A bounded queue is full during an outage.

- **Q15.12.1:** Should producers block, reject, shed, or persist work?
- **Q15.12.2:** What would you change?

**Q15.13 [S]** What is a retry loop without cancellation?

**Q15.14 [S] (Scenario)** A retry loop ignores cancellation and prevents deployment completion.

- **Q15.14.1:** Where should cooperative cancellation be checked?
- **Q15.14.2:** What would you fix?

**Q15.15 [S]** What are startup dependencies?

**Q15.16 [S]** What is graceful degradation?

**Q15.17 [S]** What is crash recovery?

**Q15.18 [S]** What is idempotent restart?

**Q15.19 [S]** What is state externalization?

**Q15.20 [S] (Scenario)** A service crashes and restarts with inconsistent state.

- **Q15.20.1:** How would you design idempotent recovery?
- **Q15.20.2:** What would you change?

**Q15.21 [L] (Scenario)** You are designing service lifecycle management.

- **Q15.21.1:** What would you standardize?
- **Q15.21.2:** How would you test the lifecycle?

**Q15.22 [L] (Scenario)** You are designing backpressure for a platform.

- **Q15.22.1:** What would you standardize?
- **Q15.22.2:** How would you handle different producer and consumer workloads?

**Q15.23 [L] (Scenario)** You are designing application lifecycle for a platform.

- **Q15.23.1:** What would you standardize?
- **Q15.23.2:** How would you handle crash loops?

**Q15.24 [A] (Scenario)** You are governing service lifecycle across an enterprise.

- **Q15.24.1:** What governance would you put in place?
- **Q15.24.2:** How would you measure effectiveness?

**Q15.25 [A] (Scenario)** You are governing backpressure across a platform.

- **Q15.25.1:** What standards would you set?
- **Q15.25.2:** How would you handle teams that resist?

**Q15.26 [A] (Scenario)** You are governing lifecycle across an enterprise.

- **Q15.26.1:** What would you standardize, and what would you leave to teams?
- **Q15.26.2:** How would you handle teams that need different lifecycles?

---

## 16. Diagnostics & Production Debugging

**Q16.1 [S]** How would you list processes?

**Q16.2 [S]** How would you monitor resources?

**Q16.3 [S]** How would you inspect open files?

**Q16.4 [S]** How would you inspect listening ports?

**Q16.5 [S]** How would you inspect connections?

**Q16.6 [S]** How would you inspect disk space and inodes?

**Q16.7 [S]** How would you read system and application logs?

**Q16.8 [S]** How would you correlate timestamps?

**Q16.9 [S] (Scenario)** A service is slow but CPU and memory are normal.

- **Q16.9.1:** What would you check first?
- **Q16.9.2:** What would you measure?

**Q16.10 [S]** What is CPU utilization, load, memory usage, disk space, disk I/O, open files, network connections, and process and thread counts in the context of core resource metrics?

**Q16.11 [S]** What metrics would you monitor for a backend service, and why?

**Q16.12 [S]** What is a timeline, resource saturation, process evidence, runtime evidence, OS evidence, recent changes, mitigation, reproduction, and regression prevention in the context of production debugging?

**Q16.13 [S]** What is a thread dump, a memory dump, and allocation profiling?

**Q16.14 [S]** What is system-call tracing?

**Q16.15 [S]** What is disk latency, and what is network latency?

**Q16.16 [S] (Scenario)** A backend has low average CPU but high request latency and many runnable threads.

- **Q16.16.1:** Which scheduling and queueing evidence would you inspect?
- **Q16.16.2:** What would you fix?

**Q16.17 [L] (Scenario)** You are designing diagnostics for a service.

- **Q16.17.1:** What would you standardize?
- **Q16.17.2:** How would you balance diagnostic depth against cost?

**Q16.18 [L] (Scenario)** You are leading performance diagnostics on a slow service.

- **Q16.18.1:** How would you organize the investigation?
- **Q16.18.2:** How would you communicate findings?

**Q16.19 [L] (Scenario)** You are leading production debugging on a live incident.

- **Q16.19.1:** How would you organize the timeline and evidence collection?
- **Q16.19.2:** How would you prioritize mitigation versus root cause?

**Q16.20 [L] (Scenario)** You are building a troubleshooting methodology for a platform.

- **Q16.20.1:** What would you standardize across teams?
- **Q16.20.2:** How would you measure effectiveness?

**Q16.21 [L] (Scenario)** You are designing platform observability.

- **Q16.21.1:** What host, runtime, and workload metrics would you standardize?
- **Q16.21.2:** How would you balance retention against privacy?

**Q16.22 [A] (Scenario)** You are governing diagnostics across an enterprise.

- **Q16.22.1:** What governance would you put in place?
- **Q16.22.2:** How would you measure effectiveness?

**Q16.23 [A] (Scenario)** You are governing production debugging across an enterprise.

- **Q16.23.1:** What standards would you set?
- **Q16.23.2:** How would you handle teams that resist?

**Q16.24 [A] (Scenario)** You are governing observability across an enterprise.

- **Q16.24.1:** What would you standardize?
- **Q16.24.2:** How would you handle teams with different observability needs?

---

## 17. .NET Runtime Interactions

**Q17.1 [J]** What is a .NET process, and what is a managed thread?

**Q17.2 [M]** What is the thread pool, and how does it work?

**Q17.3 [M]** What is the managed heap, and what is the garbage collector?

**Q17.4 [S]** What is a file handle, and what is a socket handle?

**Q17.5 [S]** How does the runtime interact with OS primitives, and what does it abstract?

**Q17.6 [S] (Scenario)** ASP.NET Core latency rises while CPU is low and thread-pool queue length grows.

- **Q17.6.1:** Which sync-over-async or blocking calls would you investigate?
- **Q17.6.2:** What would you fix?

**Q17.7 [S] (Scenario)** Garbage-collection pauses increase after memory limits are lowered.

- **Q17.7.1:** How would heap size, allocation, and container headroom be tuned?
- **Q17.7.2:** What would you change?

**Q17.8 [S]** What is thread-pool starvation?

**Q17.9 [S]** What is sync-over-async?

**Q17.10 [S]** What is server garbage collection?

**Q17.11 [S]** What is the Large Object Heap?

**Q17.12 [S]** What is pinned memory?

**Q17.13 [S]** What is native interop lifetime?

**Q17.14 [S]** What is a socket pool, and what is an HTTP connection pool?

**Q17.15 [S]** What are container-aware runtime settings?

**Q17.16 [S] (Scenario)** Kestrel stops accepting connections before CPU or memory saturates.

- **Q17.16.1:** Which file-handle, socket, backlog, and connection limits would you inspect?
- **Q17.16.2:** What would you fix?

**Q17.17 [S] (Scenario)** A `BackgroundService` prevents graceful process shutdown.

- **Q17.17.1:** How should cancellation and bounded completion work?
- **Q17.17.2:** What would you fix?

**Q17.18 [S]** What are thread-pool counters, garbage-collection counters, allocation rate, exception rate, process CPU and memory, dumps, traces, and runtime counters?

**Q17.19 [S] (Scenario)** A dump contains many waiting tasks but few active threads.

- **Q17.19.1:** How would you distinguish normal async suspension from a stuck dependency?
- **Q17.19.2:** What would you check?

**Q17.20 [S] (Scenario)** A service allocates large buffers per request and pressures the Large Object Heap.

- **Q17.20.1:** Would streaming or pooling be appropriate?
- **Q17.20.2:** What would you change?

**Q17.21 [S]** What is Data Protection key persistence, and how would you handle it in containers?

**Q17.22 [L] (Scenario)** You are designing .NET services for OS efficiency.

- **Q17.21.1:** How would you handle thread pool usage, GC settings, and container limits?
- **Q17.21.2:** What would you standardize?

**Q17.23 [L] (Scenario)** You are designing .NET runtime interactions across a platform.

- **Q17.23.1:** What would you standardize?
- **Q17.23.2:** How would you handle CPU-bound and I/O-bound workloads?

**Q17.24 [L] (Scenario)** You are designing .NET diagnostics for a platform.

- **Q17.24.1:** What tooling and access would you standardize?
- **Q17.24.2:** How would you balance diagnostics against security?

**Q17.25 [A] (Scenario)** You are governing .NET runtime usage across a platform.

- **Q17.25.1:** What would you enforce, and what would you recommend?
- **Q17.25.2:** How would you measure effectiveness?

**Q17.26 [A] (Scenario)** You are governing .NET runtime across a platform.

- **Q17.26.1:** What governance would you put in place?
- **Q17.26.2:** How would you handle teams that resist?

**Q17.27 [A] (Scenario)** You are governing .NET diagnostics across a platform.

- **Q17.27.1:** What would you standardize?
- **Q17.27.2:** How would you handle regulated workloads?

---

## 18. Time, Clocks & Capacity Reasoning

**Q18.1 [S]** What is wall clock, and what is monotonic clock?

**Q18.2 [S]** What is clock synchronization?

**Q18.3 [S]** What is time-zone separation?

**Q18.4 [S]** What is timeout measurement?

**Q18.5 [S]** What are distributed timestamp limitations?

**Q18.6 [S]** What is leap adjustment, and what is clock adjustment?

**Q18.7 [S] (Scenario)** Clock adjustment causes a timeout to run too long.

- **Q18.7.1:** Why should elapsed time use a monotonic clock?
- **Q18.7.2:** What would you fix?

**Q18.8 [S]** What are CPU cores, memory headroom, file descriptors, connection limits, queue length, disk throughput, disk latency, network bandwidth, and per-instance concurrency in the context of capacity reasoning?

**Q18.9 [S] (Scenario)** An application can scale horizontally, but a host-level file or port limit caps each instance.

- **Q18.9.1:** How would capacity testing expose it?
- **Q18.9.2:** What would you fix?

**Q18.10 [S]** What are workload resource profiles, overcommit policy, noisy-neighbor controls, reserved headroom, failure-domain capacity, autoscaling lag, and cost efficiency in the context of host and cluster capacity?

**Q18.11 [S] (Scenario)** A shared cluster has excellent utilization but poor tail latency.

- **Q18.11.1:** How would reservations, quotas, and dedicated capacity trade off?
- **Q18.11.2:** What would you change?

**Q18.12 [L] (Scenario)** You are designing time handling for a platform.

- **Q18.12.1:** What would you standardize?
- **Q18.12.2:** How would you handle monotonic versus wall-clock time?

**Q18.13 [L] (Scenario)** You are reasoning about capacity for a platform.

- **Q18.13.1:** How would you identify host-level limits that cap horizontal scaling?
- **Q18.13.2:** How would you sequence capacity work?

**Q18.14 [L] (Scenario)** You are managing host and cluster capacity.

- **Q18.14.1:** How would you balance utilization against tail latency?
- **Q18.14.2:** What would you measure?

**Q18.15 [A] (Scenario)** You are governing time across a platform.

- **Q18.15.1:** What governance would you put in place?
- **Q18.15.2:** How would you handle distributed clock skew?

**Q18.16 [A] (Scenario)** You are governing capacity across an enterprise.

- **Q18.16.1:** What standards would you set?
- **Q18.16.2:** How would you handle teams that resist?

---

## 19. Code Reading & Debugging

For each snippet: state what the code does, identify what is wrong or risky, and propose the fix.

**Q19.1 [S] (Code)** What is wrong with this threading approach?

```csharp
public void HandleRequest()
{
    var thread = new Thread(() => ProcessRequest());
    thread.Start();
}
```

- **Q19.1.1:** What failure mode does this cause under load?

**Q19.2 [S] (Code)** What is wrong with this call?

```csharp
public IActionResult Get()
{
    var result = _service.GetDataAsync().Result;
    return Ok(result);
}
```

- **Q19.2.1:** What does this block, and why does it matter?

**Q19.3 [S] (Code)** What is wrong with this DNS lookup?

```csharp
var hostEntry = Dns.GetHostEntry("api.example.com");
```

- **Q19.3.1:** What blocks, and what alternative exists?

**Q19.4 [S] (Code)** What is wrong with this task creation?

```csharp
for (int i = 0; i < 10000; i++)
{
    Task.Run(() => ProcessItem(i));
}
```

- **Q19.4.1:** What resource is exhausted, and how would you bound it?

**Q19.5 [S] (Code)** What is wrong with this loop?

```csharp
public async Task ProcessAsync()
{
    while (true)
    {
        await DoWorkAsync();
    }
}
```

- **Q19.5.1:** What lifecycle concern is missing?

**Q19.6 [S] (Code)** What is wrong with this lock usage?

```csharp
// Thread 1
lock (a) { lock (b) { } }
// Thread 2
lock (b) { lock (a) { } }
```

- **Q19.6.1:** What failure mode occurs?

**Q19.7 [S] (Code)** What is wrong with this file write?

```csharp
File.WriteAllText("config.json", json);
```

- **Q19.7.1:** What failure mode can leave a corrupt file?

**Q19.8 [S] (Code)** What is wrong with this code?

```csharp
public void ProcessFile(string path)
{
    var stream = File.OpenRead(path);
    // stream never disposed
}
```

- **Q19.8.1:** What resource is leaked?

**Q19.9 [S] (Code)** What is wrong with this socket usage?

```csharp
var socket = new Socket(AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
socket.Connect(endpoint);
```

- **Q19.9.1:** What timeout is missing?

**Q19.10 [S] (Code)** What is wrong with this background service?

```csharp
public class Worker : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (true)
        {
            await ProcessAsync();
        }
    }
}
```

- **Q19.10.1:** What happens on shutdown?

**Q19.11 [S] (Code)** What is wrong with this memory-mapped file usage?

```csharp
var mmf = MemoryMappedFile.CreateFromFile("data.bin");
// mmf never disposed
```

- **Q19.11.1:** What resource is leaked?

**Q19.12 [S] (Code)** What is wrong with this Dockerfile user?

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:10.0
COPY . /app
WORKDIR /app
USER root
ENTRYPOINT ["dotnet", "app.dll"]
```

- **Q19.12.1:** What security risk does it introduce?

**Q19.13 [S] (Code)** What is wrong with this Compose service?

```yaml
services:
  api:
    image: myapp:latest
    # No memory or CPU limits
```

- **Q19.13.1:** What resource risk does this create?

**Q19.14 [S] (Code)** What is wrong with this container config?

```yaml
services:
  api:
    image: myapp:latest
    mem_limit: 512m
    memswap_limit: 1g
```

- **Q19.14.1:** What performance risk does swap introduce?

**Q19.15 [S] (Code)** What is wrong with this network configuration?

```yaml
services:
  api:
    network_mode: host
```

- **Q19.15.1:** What isolation does this remove?

**Q19.16 [S] (Code)** What is wrong with this environment variable configuration?

```yaml
environment:
  - DB_PASSWORD=secret123
```

- **Q19.16.1:** Where is the secret exposed?

**Q19.17 [S] (Code)** What is wrong with this filesystem configuration?

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:10.0
COPY . /app
WORKDIR /app
ENTRYPOINT ["dotnet", "app.dll"]
```

- **Q19.17.1:** What could be read-only, and why?

**Q19.18 [S] (Code)** What is wrong with this file descriptor limit?

```bash
ulimit -n 1024
```

- **Q19.18.1:** What workload would hit this first?

**Q19.19 [S] (Code)** What is wrong with this memory measurement?

```csharp
var memory = GC.GetTotalMemory(true);
// Used to determine container memory limit
```

- **Q19.19.1:** What memory is not accounted for?

**Q19.20 [S] (Code)** What is wrong with this elapsed time calculation?

```csharp
var start = DateTime.UtcNow;
await Task.Delay(1000);
var elapsed = DateTime.UtcNow - start;
```

- **Q19.20.1:** What clock adjustment could distort this?

**Q19.21 [S] (Code)** What is wrong with this message loop?

```csharp
while (true)
{
    var message = await _queue.ReceiveAsync();
    await _processor.ProcessAsync(message);
}
```

- **Q19.21.1:** What backpressure is missing?

**Q19.22 [S] (Code)** What is wrong with this signal handler?

```csharp
AppDomain.CurrentDomain.ProcessExit += (s, e) =>
{
    Thread.Sleep(5000); // Heavy work in signal handler
};
```

- **Q19.22.1:** What constraint is violated?

**Q19.23 [S] (Code)** What is wrong with this container configuration?

```yaml
services:
  api:
    image: myapp:latest
    ports:
      - "8080:8080"
```

- **Q19.23.1:** What operational feature is missing?

**Q19.24 [S] (Code)** What is wrong with this thread pool usage?

```csharp
public async Task<IActionResult> Get()
{
    var result = _service.GetDataAsync().Result;
    return Ok(result);
}
```

- **Q19.24.1:** What starvation risk does this create?

**Q19.25 [S] (Code)** What is wrong with this file write pattern?

```csharp
File.WriteAllText("state.json", json);
```

- **Q19.25.1:** What durability assumption is unsafe?

**Q19.26 [S] (Code)** What is wrong with this memory allocation?

```csharp
var buffer = new byte[100_000_000];
// Allocated for each request
```

- **Q19.26.1:** What heap does this affect, and why?

**Q19.27 [S] (Code)** What is wrong with this process monitoring?

```csharp
var process = Process.GetCurrentProcess();
var memory = process.WorkingSet64;
// Used to decide if service should restart
```

- **Q19.27.1:** What does WorkingSet64 include that may not indicate a leak?

**Q19.28 [S] (Code)** What is wrong with this container mount?

```yaml
volumes:
  - /var/run/docker.sock:/var/run/docker.sock
```

- **Q19.28.1:** What security boundary does this cross?

**Q19.29 [S] (Code)** What is wrong with this resource setting?

```yaml
services:
  api:
    image: myapp:latest
    deploy:
      resources:
        limits:
          memory: 512M
        reservations:
          memory: 1024M
```

- **Q19.29.1:** What inconsistency does this create?

**Q19.30 [S] (Code)** What is wrong with this health check?

```yaml
services:
  api:
    image: myapp:latest
    ports:
      - "8080:8080"
    healthcheck:
      test: ["CMD", "curl", "http://localhost:8080/health"]
      interval: 1s
      timeout: 100ms
      retries: 1
```

- **Q19.30.1:** What false negative could this create under load?

---

## 20. Scenario-Based Interviews

Long-form scenarios for a 20–40 minute interview conversation. Each opens with a realistic situation; follow-ups explore diagnosis, trade-offs, and prevention.

**Q20.1 [S] (Scenario)** A backend has low average CPU but high request latency and many runnable threads.

*Short alternative (optional):* "Tell me how you've investigated a service that is slow with low CPU."

- **Q20.1.1:** Which scheduling and queueing evidence would you inspect?
- **Q20.1.2:** What would you measure?
- **Q20.1.3:** What would you fix?

**Q20.2 [S] (Scenario)** CPU reaches 100 percent after traffic doubles, but adding threads makes throughput worse.

- **Q20.2.1:** How do context switching and contention explain it?
- **Q20.2.2:** What would you change?
- **Q20.2.3:** How would you verify the fix?

**Q20.3 [S] (Scenario)** A service performs well on a developer machine but is heavily throttled in a container.

- **Q20.3.1:** Which CPU quota and runtime metrics would you compare?
- **Q20.3.2:** What would you change?
- **Q20.3.3:** How would you prevent recurrence?

**Q20.4 [S] (Scenario)** One background task monopolizes thread-pool workers and HTTP requests stall.

- **Q20.4.1:** How would you separate or bound the work?
- **Q20.4.2:** What would you change?
- **Q20.4.3:** How would you test the fix?

**Q20.5 [S] (Scenario)** A thread dump shows many threads waiting on one lock.

- **Q20.5.1:** How would you identify the lock owner and reduce contention?
- **Q20.5.2:** What would you change?
- **Q20.5.3:** How would you prevent recurrence?

**Q20.6 [S] (Scenario)** Two threads acquire the same locks in different orders and occasionally freeze.

- **Q20.6.1:** How would you prove and prevent deadlock?
- **Q20.6.2:** What would you change?
- **Q20.6.3:** How would you test deadlock prevention?

**Q20.7 [S] (Scenario)** A process creates a new thread per request and fails under load.

- **Q20.7.1:** Why is pooled or asynchronous execution more scalable?
- **Q20.7.2:** What would you change?
- **Q20.7.3:** How would you test the fix?

**Q20.8 [S] (Scenario)** Thread count grows continuously while request rate remains stable.

- **Q20.8.1:** Which blocked work or lifecycle leak could cause it?
- **Q20.8.2:** What would you fix?
- **Q20.8.3:** How would you prevent recurrence?

**Q20.9 [S] (Scenario)** Managed heap size is stable, but process memory continues growing.

- **Q20.9.1:** Which native, stack, mapped-file, and buffer categories would you inspect?
- **Q20.9.2:** What tools would you use?
- **Q20.9.3:** What would you change?

**Q20.10 [S] (Scenario)** A container is OOM-killed without a managed out-of-memory exception.

- **Q20.10.1:** How does cgroup enforcement explain it?
- **Q20.10.2:** What would you change?
- **Q20.10.3:** How would you prevent recurrence?

**Q20.11 [S] (Scenario)** A service swaps heavily and latency collapses before memory is fully exhausted.

- **Q20.11.1:** Which page-fault and working-set behavior matters?
- **Q20.11.2:** What would you change?
- **Q20.11.3:** How would you detect this earlier?

**Q20.12 [S] (Scenario)** Memory spikes only during large uploads.

- **Q20.12.1:** How would streaming and bounded buffers change the profile?
- **Q20.12.2:** What would you change?
- **Q20.12.3:** How would you test the fix?

**Q20.13 [S] (Scenario)** An application reports disk full although the visible files are small.

- **Q20.13.1:** Which deleted-open files, logs, volumes, or inode limits would you inspect?
- **Q20.13.2:** What would you fix?
- **Q20.13.3:** How would you prevent recurrence?

**Q20.14 [S] (Scenario)** A process writes a configuration file and crashes midway, leaving it corrupt.

- **Q20.14.1:** How can temporary write plus atomic rename help?
- **Q20.14.2:** What would you change?
- **Q20.14.3:** How would you test the fix?

**Q20.15 [S] (Scenario)** A write call succeeds, but data is missing after a power failure.

- **Q20.15.1:** Which buffering and durability assumptions were wrong?
- **Q20.15.2:** What would you change?
- **Q20.15.3:** How would you test durability?

**Q20.16 [S] (Scenario)** A network file share becomes slow and every request thread blocks.

- **Q20.16.1:** How would async design, timeouts, and dependency isolation help?
- **Q20.16.2:** What would you change?
- **Q20.16.3:** How would you prevent recurrence?

**Q20.17 [S] (Scenario)** A service receives connection refused, timeout, and reset errors at different times.

- **Q20.17.1:** What does each reveal about the failure stage?
- **Q20.17.2:** What would you fix?
- **Q20.17.3:** How would you prevent recurrence?

**Q20.18 [S] (Scenario)** Outbound calls fail after a traffic spike despite healthy dependencies.

- **Q20.18.1:** How would ephemeral ports and connection pooling explain it?
- **Q20.18.2:** What would you fix?
- **Q20.18.3:** How would you prevent recurrence?

**Q20.19 [S] (Scenario)** A server's listen backlog fills during startup and clients time out.

- **Q20.19.1:** Which readiness and accept-rate behavior should change?
- **Q20.19.2:** What would you fix?
- **Q20.19.3:** How would you test the fix?

**Q20.20 [S] (Scenario)** Thousands of connections remain in `TIME_WAIT`.

- **Q20.20.1:** When is that normal, and when does connection churn become harmful?
- **Q20.20.2:** What would you change?
- **Q20.20.3:** How would you prevent recurrence?

**Q20.21 [S] (Scenario)** A client times out, but the server continues expensive work.

- **Q20.21.1:** How should disconnect and cancellation propagate?
- **Q20.21.2:** What would you fix?
- **Q20.21.3:** How would you test cancellation?

**Q20.22 [S] (Scenario)** A process reaches its open-file limit during a traffic burst.

- **Q20.22.1:** Which sockets, files, and configured limits would you inspect?
- **Q20.22.2:** What would you fix?
- **Q20.22.3:** How would you prevent recurrence?

**Q20.23 [S] (Scenario)** DNS resolution blocks worker threads during an outage.

- **Q20.23.1:** Which caching and asynchronous-boundary choices matter?
- **Q20.23.2:** What would you fix?
- **Q20.23.3:** How would you test the fix?

**Q20.24 [S] (Scenario)** A service receives `SIGTERM` while processing a queue message.

- **Q20.24.1:** How should cancellation, acknowledgment, and idempotency coordinate?
- **Q20.24.2:** What would you change?
- **Q20.24.3:** How would you test shutdown?

**Q20.25 [S] (Scenario)** Forced termination occurs before logs and state flush.

- **Q20.25.1:** How should termination grace and shutdown priorities be designed?
- **Q20.25.2:** What would you change?
- **Q20.25.3:** How would you test the design?

**Q20.26 [S] (Scenario)** A bounded queue is full during an outage.

- **Q20.26.1:** Should producers block, reject, shed, or persist work?
- **Q20.26.2:** What would you change?
- **Q20.26.3:** How would you test the behavior?

**Q20.27 [S] (Scenario)** A retry loop ignores cancellation and prevents deployment completion.

- **Q20.27.1:** Where should cooperative cancellation be checked?
- **Q20.27.2:** What would you fix?
- **Q20.27.3:** How would you test cancellation?

**Q20.28 [S] (Scenario)** A container runs as root and a vulnerable process writes to mounted host paths.

- **Q20.28.1:** Which user, capability, and mount controls reduce impact?
- **Q20.28.2:** What would you change?
- **Q20.28.3:** How would you verify the fix?

**Q20.29 [S] (Scenario)** A process works on a virtual machine but fails in a read-only container filesystem.

- **Q20.29.1:** Which writable paths should be explicit?
- **Q20.29.2:** What would you change?
- **Q20.29.3:** How would you test the configuration?

**Q20.30 [S] (Scenario)** The runtime sees host memory rather than the container limit and chooses unsafe settings.

- **Q20.30.1:** Which runtime and cgroup compatibility should be checked?
- **Q20.30.2:** What would you fix?
- **Q20.30.3:** How would you test the fix?

**Q20.31 [S] (Scenario)** A container reaches its process limit because an application spawns uncontrolled children.

- **Q20.31.1:** Which limit and design safeguard apply?
- **Q20.31.2:** What would you change?
- **Q20.31.3:** How would you test the safeguard?

**Q20.32 [S] (Scenario)** An attacker accesses a cloud metadata endpoint from a compromised process.

- **Q20.32.1:** Which network and workload-identity controls should contain it?
- **Q20.32.2:** What would you fix?
- **Q20.32.3:** How would you verify the fix?

**Q20.33 [S] (Scenario)** A container escape would expose workloads sharing the host kernel.

- **Q20.33.1:** When would stronger virtual-machine isolation be justified?
- **Q20.33.2:** What would you recommend?
- **Q20.33.3:** How would you sequence migration if isolation needs change?

**Q20.34 [S] (Scenario)** ASP.NET Core latency rises while CPU is low and thread-pool queue length grows.

- **Q20.34.1:** Which sync-over-async or blocking calls would you investigate?
- **Q20.34.2:** What would you fix?
- **Q20.34.3:** How would you prevent recurrence?

**Q20.35 [S] (Scenario)** Garbage-collection pauses increase after memory limits are lowered.

- **Q20.35.1:** How would heap size, allocation, and container headroom be tuned?
- **Q20.35.2:** What would you change?
- **Q20.35.3:** How would you validate the tuning?

**Q20.36 [S] (Scenario)** A dump contains many waiting tasks but few active threads.

- **Q20.36.1:** How would you distinguish normal async suspension from a stuck dependency?
- **Q20.36.2:** What would you check?
- **Q20.36.3:** What would you change?

**Q20.37 [S] (Scenario)** A service allocates large buffers per request and pressures the Large Object Heap.

- **Q20.37.1:** Would streaming or pooling be appropriate?
- **Q20.37.2:** What would you change?
- **Q20.37.3:** How would you measure improvement?

**Q20.38 [S] (Scenario)** A native library leaks memory that .NET counters do not explain.

- **Q20.38.1:** Which process-level evidence is needed?
- **Q20.38.2:** What would you fix?
- **Q20.38.3:** How would you prevent recurrence?

**Q20.39 [S] (Scenario)** Kestrel stops accepting connections before CPU or memory saturates.

- **Q20.39.1:** Which file-handle, socket, backlog, and connection limits would you inspect?
- **Q20.39.2:** What would you fix?
- **Q20.39.3:** How would you test the fix?

**Q20.40 [S] (Scenario)** A `BackgroundService` prevents graceful process shutdown.

- **Q20.40.1:** How should cancellation and bounded completion work?
- **Q20.40.2:** What would you fix?
- **Q20.40.3:** How would you test shutdown?

**Q20.41 [S] (Scenario)** Clock adjustment causes a timeout to run too long.

- **Q20.41.1:** Why should elapsed time use a monotonic clock?
- **Q20.41.2:** What would you fix?
- **Q20.41.3:** How would you audit for similar issues?

**Q20.42 [S] (Scenario)** An application can scale horizontally, but a host-level file or port limit caps each instance.

- **Q20.42.1:** How would capacity testing expose it?
- **Q20.42.2:** What would you fix?
- **Q20.42.3:** How would you prevent recurrence?

**Q20.43 [L] (Scenario)** A platform team proposes moving all services from virtual machines to containers.

- **Q20.43.1:** Which isolation, state, operations, and cost factors should drive the decision?
- **Q20.43.2:** What would you recommend?
- **Q20.43.3:** How would you sequence migration?
- **Q20.43.4:** How would you measure success?

**Q20.44 [L] (Scenario)** A shared cluster has excellent utilization but poor tail latency.

- **Q20.44.1:** How would reservations, quotas, and dedicated capacity trade off?
- **Q20.44.2:** What would you change?
- **Q20.44.3:** How would you measure improvement?

**Q20.45 [L] (Scenario)** A backend needs hundreds of thousands of mostly idle connections.

- **Q20.45.1:** Which I/O and connection architecture is required?
- **Q20.45.2:** What would you design?
- **Q20.45.3:** How would you test the design?

**Q20.46 [L] (Scenario)** A stateful service requires extremely low local latency and regional recovery.

- **Q20.46.1:** How would storage locality and replication trade off?
- **Q20.46.2:** What would you design?
- **Q20.46.3:** How would you test the design?

**Q20.47 [L] (Scenario)** Teams set resource limits without measurement, causing throttling and OOM failures.

- **Q20.47.1:** Which governance and feedback loop should replace guesswork?
- **Q20.47.2:** What would you change?
- **Q20.47.3:** How would you measure effectiveness?

**Q20.48 [L] (Scenario)** Production incidents repeatedly require privileged host access.

- **Q20.48.1:** Which platform diagnostics should become safe self-service capabilities?
- **Q20.48.2:** What would you change?
- **Q20.48.3:** How would you balance security against diagnostic capability?

**Q20.49 [A] (Scenario)** You are governing OS-level behavior across an enterprise with many teams, workloads, and regulatory obligations.

- **Q20.49.1:** What would you standardize, and what would you leave to teams?
- **Q20.49.2:** How would you handle regulated workloads?
- **Q20.49.3:** How would you measure whether the standards are succeeding?
- **Q20.49.4:** How would you evolve the standards over time without breaking teams?

**Q20.50 [A] (Scenario)** You are deciding whether containers, virtual machines, or serverless is the right platform for a new workload.

- **Q20.50.1:** What evidence would you require?
- **Q20.50.2:** What alternatives would you evaluate?
- **Q20.50.3:** How would you sequence adoption if the choice is containers?
- **Q20.50.4:** How would you measure whether the choice was right?

---

*End of question bank.*