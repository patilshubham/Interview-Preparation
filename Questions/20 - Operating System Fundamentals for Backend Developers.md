# Operating System Fundamentals for Backend Developers — Complete Interview Questions

Practical questions only. No repetition. Levels: **J** Junior · **M** Mid · **S** Senior · **L** Lead · **A** Architect. Follow-ups indented where they naturally occur in a real interview.

---

## 1. Prerequisites & OS Responsibilities

- **(J)** What is an operating system?
  - What are its main responsibilities?
- **(J)** What is process execution?
  - What is CPU scheduling?
- **(M)** What is memory management?
  - How does the OS manage memory?
- **(M)** What is file and device access?
  - How does networking work at the OS level?
- **(S)** What is isolation?
  - What are permissions?
  - Why do they matter?
- **(S)** What is resource accounting?
  - How does the OS track resources?
- **(L)** How would you explain OS responsibilities to a backend developer?
  - What misconceptions would you correct?
- **(A)** How would you design a backend that respects OS boundaries?
  - What would you consider?

---

## 2. User Mode & Kernel Mode

- **(J)** What is user mode?
  - What is kernel mode?
- **(J)** What is a privileged operation?
  - Give examples.
- **(M)** What is a system call?
  - How does it work?
- **(M)** What is context transition?
  - Why does it cost?
- **(S)** What is application responsibility?
  - What is kernel responsibility?
- **(S)** What is failure isolation?
  - How does it work?
- **(S)** Why can't user-mode code directly access hardware?
  - What protects the kernel?
- **(L)** How would you debug a system call failure?
  - What would you check?
- **(A)** How would you design for safe kernel interaction?

---

## 3. Processes

- **(J)** What is a program?
  - What is a process?
  - How do they differ?
- **(J)** What is a process identifier?
  - Why is it important?
- **(M)** What is an address space?
  - What does it contain?
- **(M)** What are executable and arguments?
  - What are environment variables?
- **(S)** What is a current working directory?
  - Why does it matter?
- **(S)** What is a parent process?
  - What is a child process?
- **(S)** What is an exit status?
  - How would you use it?
- **(S)** How does a process terminate?
  - What happens to its resources?
- **(L)** How would you design a process lifecycle?
  - What would you consider?
- **(A)** How would you govern process management across a platform?

---

## 4. Threads

- **(J)** What is a thread?
  - How does it differ from a process?
- **(J)** What is shared process memory?
  - What is per-thread stack?
- **(M)** What is a scheduling unit?
  - How does it work?
- **(M)** What is concurrency?
  - What is parallelism?
  - How do they differ?
- **(S)** What is thread safety?
  - Why is it required?
- **(S)** What are the risks of shared mutable state?
  - How would you mitigate them?
- **(S)** A process creates a new thread per request and fails under load.
  - Why is pooled or asynchronous execution more scalable?
- **(S)** Thread count grows continuously while request rate remains stable.
  - Which blocked work or lifecycle leak could cause it?
- **(L)** How would you design a threading model?
  - What would you consider?
- **(A)** How would you govern threading across a platform?

---

## 5. Process Memory

- **(J)** What is code?
  - What is static data?
- **(J)** What is the heap?
  - What is the stack?
- **(M)** What is virtual address space?
  - How does it work?
- **(M)** What is a managed heap?
  - What is native memory?
  - How do they differ?
- **(S)** What is memory layout?
  - How would you inspect it?
- **(S)** Why does a process use more memory than its managed heap?
  - What would you check?
- **(S)** Managed heap size is stable, but process memory continues growing.
  - Which native, stack, mapped-file, and buffer categories would you inspect?
- **(L)** How would you analyze process memory?
  - What tools would you use?
- **(A)** How would you design memory-efficient services?

---

## 6. CPU Scheduling Basics

- **(J)** What is a runnable state?
  - What is a running state?
  - What is a blocked state?
  - What is a terminated state?
- **(M)** What is time slicing?
  - What is preemption?
- **(M)** What is a context switch?
  - What does it cost?
- **(S)** What is CPU-bound work?
  - What is I/O-bound work?
  - How do they differ?
- **(S)** What is multicore execution?
  - How does it work?
- **(S)** A backend has low average CPU but high request latency and many runnable threads.
  - Which scheduling and queueing evidence would you inspect?
- **(S)** CPU reaches 100 percent after traffic doubles, but adding threads makes throughput worse.
  - How do context switching and contention explain it?
- **(L)** How would you design for CPU scheduling?
  - What would you measure?
- **(A)** How would you govern CPU across a platform?

---

## 7. Synchronization Basics

- **(J)** What is a race condition?
  - Give an example.
- **(J)** What is a critical section?
  - Why is it important?
- **(M)** What is mutual exclusion?
  - How would you implement it?
- **(M)** What is a lock?
  - What is a semaphore?
- **(S)** What is an atomic operation?
  - When would you use one?
- **(S)** What is a deadlock?
  - How does it occur?
- **(S)** A thread dump shows many threads waiting on one lock.
  - How would you identify the lock owner and reduce contention?
- **(S)** A concurrent dictionary is used, but a check-then-act sequence still races.
  - Which operation must become atomic?
- **(L)** How would you design for synchronization?
  - What primitives would you use?
- **(A)** How would you govern synchronization across a platform?

---

## 8. Files & Directories

- **(J)** What is a path?
  - What is a file descriptor?
- **(J)** What is open?
  - What is read?
  - What is write?
  - What is seek?
  - What is close?
- **(M)** What are file permissions?
  - How do they work?
- **(M)** What is standard input?
  - What is standard output?
  - What is standard error?
- **(S)** What is buffered I/O?
  - What is flush?
  - What is durability?
  - How do they differ?
- **(S)** A process writes a configuration file and crashes midway, leaving it corrupt.
  - How can temporary write plus atomic rename help?
- **(S)** An application reports disk full although the visible files are small.
  - Which deleted-open files, logs, volumes, or inode limits would you inspect?
- **(L)** How would you design file handling?
  - What would you consider?
- **(A)** How would you govern file access across a platform?

---

## 9. Storage Basics

- **(J)** What is block storage?
  - What is a file system?
- **(M)** What is the page cache?
  - How does it work?
- **(M)** What is sequential I/O?
  - What is random I/O?
  - How do they differ?
- **(S)** What is local storage?
  - What is network storage?
- **(S)** What is latency?
  - What is throughput?
- **(S)** A network file share becomes slow and every request thread blocks.
  - How would async design, timeouts, and dependency isolation help?
- **(S)** A database on network storage shows unpredictable latency.
  - Which storage metrics and access patterns would you analyze?
- **(L)** How would you design storage for a backend?
  - What would you consider?
- **(A)** How would you govern storage across an enterprise?

---

## 10. Sockets

- **(J)** What is an endpoint?
  - What is a listening socket?
- **(J)** What is an accepted connection?
  - How does it work?
- **(M)** What is a TCP stream?
  - What is a UDP datagram?
  - How do they differ?
- **(M)** What is a blocking read?
  - What is a blocking write?
- **(S)** What is a connection close?
  - How does it work?
- **(S)** A service receives connection refused, timeout, and reset errors at different times.
  - What does each reveal about the failure stage?
- **(S)** Outbound calls fail after a traffic spike despite healthy dependencies.
  - How would ephemeral ports and connection pooling explain it?
- **(S)** A server's listen backlog fills during startup and clients time out.
  - Which readiness and accept-rate behavior should change?
- **(S)** Thousands of connections remain in `TIME_WAIT`.
  - When is that normal, and when does connection churn become harmful?
- **(L)** How would you design socket handling?
  - What would you consider?
- **(A)** How would you govern networking across a platform?

---

## 11. Inter-Process Communication

- **(J)** What is a pipe?
  - What is a file?
  - What is a socket?
- **(M)** What is shared memory?
  - When would you use it?
- **(M)** What is a signal?
  - How does it work?
- **(S)** When would you use an explicit network protocol?
  - Why?
- **(S)** What are the trade-offs between IPC mechanisms?
  - How would you choose?
- **(S)** Two processes need to share data at high throughput.
  - Would you use shared memory, sockets, or pipes?
- **(L)** How would you design IPC?
  - What would you consider?
- **(A)** How would you govern IPC across a platform?

---

## 12. Linux Signals

- **(J)** What is a signal?
  - Give examples.
- **(M)** What is `SIGTERM`?
  - What is `SIGKILL`?
  - How do they differ?
- **(M)** What is an interrupt?
  - How does it work?
- **(S)** What is graceful shutdown?
  - How would you implement it?
- **(S)** What are signal-handling limits?
  - What can't you do in a signal handler?
- **(S)** A service receives `SIGTERM` while processing a queue message.
  - How should cancellation, acknowledgment, and idempotency coordinate?
- **(S)** A container receives `SIGTERM` but does not shut down before being killed.
  - What would you inspect in the entrypoint and application?
- **(L)** How would you design graceful shutdown?
  - What would you consider?
- **(A)** How would you govern signal handling across a platform?

---

## 13. Permissions

- **(J)** What is a user?
  - What is a group?
- **(J)** What are read, write, and execute permissions?
- **(M)** What are process credentials?
  - How do they work?
- **(M)** What is least privilege?
  - Why is it important?
- **(S)** Why run services as non-root?
  - What risks does root pose?
- **(S)** A container runs as root and a vulnerable process writes to mounted host paths.
  - Which user, capability, and mount controls reduce impact?
- **(S)** A process works on a virtual machine but fails in a read-only container filesystem.
  - Which writable paths should be explicit?
- **(L)** How would you design permissions?
  - What would you consider?
- **(A)** How would you govern permissions across an enterprise?

---

## 14. Basic Service Lifecycle

- **(J)** What is start?
  - What is readiness?
  - What is running?
- **(M)** What is graceful stop?
  - What is forced termination?
- **(M)** What is restart?
  - What is a crash loop?
- **(S)** How would you design a service lifecycle?
  - What would you consider?
- **(S)** A deployment enters a restart loop after a health check is added.
  - How would you distinguish an incorrect check from an unhealthy application?
- **(L)** How would you design service lifecycle management?
- **(A)** How would you govern service lifecycle across an enterprise?

---

## 15. Core Resource Metrics

- **(J)** What is CPU utilization?
  - What is load?
- **(J)** What is memory usage?
  - What is disk space?
- **(M)** What is disk I/O?
  - What are open files?
- **(M)** What are network connections?
  - What are process and thread counts?
- **(S)** What metrics would you monitor for a backend service?
  - Why?
- **(S)** A backend has low average CPU but high request latency and many runnable threads.
  - Which scheduling and queueing evidence would you inspect?
- **(S)** CPU reaches 100 percent after traffic doubles, but adding threads makes throughput worse.
  - How do context switching and contention explain it?
- **(L)** How would you design resource monitoring?
  - What would you measure?
- **(A)** How would you govern resource metrics across an enterprise?

---

## 16. .NET Relationship

- **(J)** What is a .NET process?
  - What is a managed thread?
- **(M)** What is the thread pool?
  - How does it work?
- **(M)** What is the managed heap?
  - What is the garbage collector?
- **(S)** What is a file handle?
  - What is a socket handle?
- **(S)** How does the runtime interact with OS primitives?
  - What does it abstract?
- **(S)** ASP.NET Core latency rises while CPU is low and thread-pool queue length grows.
  - Which sync-over-async or blocking calls would you investigate?
- **(S)** Garbage-collection pauses increase after memory limits are lowered.
  - How would heap size, allocation, and container headroom be tuned?
- **(L)** How would you design .NET services for OS efficiency?
- **(A)** How would you govern .NET runtime usage across a platform?

---

## 17. Process Creation & Execution

- **(S)** What is executable loading?
  - How does it work?
- **(S)** What is a parent-child relationship?
  - How does it work?
- **(S)** What is environment inheritance?
  - Why does it matter?
- **(S)** What is standard-stream redirection?
  - How would you use it?
- **(S)** What is exit-code handling?
  - How would you use it?
- **(S)** What is an orphan process?
  - What is a zombie process?
- **(S)** What is a service supervisor?
  - Why is it important?
- **(S)** A process exits with code 0 but is considered failed.
  - How would you investigate?
- **(L)** How would you design process execution?
- **(A)** How would you govern process creation across an enterprise?

---

## 18. Thread Scheduling

- **(S)** What is a runnable queue?
  - How does it work?
- **(S)** What is preemption?
  - Why does it matter?
- **(S)** What is priority?
  - How does it work?
- **(S)** What is scheduler fairness?
- **(S)** What is context-switch cost?
- **(S)** What is affinity?
  - When would you use it?
- **(S)** What is oversubscription?
  - How would you detect it?
- **(S)** A high-priority task waits on a lock held by lower-priority work.
  - Which scheduling issue may be involved?
- **(L)** How would you design for thread scheduling?
- **(A)** How would you govern thread scheduling across a platform?

---

## 19. Thread Pools

- **(S)** What is worker thread reuse?
  - Why is it important?
- **(S)** What is queueing work?
  - How does it work?
- **(S)** What is adaptive sizing?
  - How does it work?
- **(S)** What is starvation?
  - How would you detect it?
- **(S)** What is blocking work in async servers?
  - Why is it dangerous?
- **(S)** What is long-running work?
  - How would you handle it?
- **(S)** How would you measure queue delay?
  - What would you monitor?
- **(S)** One background task monopolizes thread-pool workers and HTTP requests stall.
  - How would you separate or bound the work?
- **(L)** How would you design thread-pool usage?
- **(A)** How would you govern thread-pool usage across a platform?

---

## 20. Virtual Memory

- **(S)** What is a virtual page?
  - What is physical memory?
- **(S)** What is a page table?
  - How does it work?
- **(S)** What is a page fault?
  - What triggers it?
- **(S)** What is demand paging?
- **(S)** What is memory mapping?
- **(S)** What are shared pages?
- **(S)** What is process isolation?
- **(S)** A service swaps heavily and latency collapses before memory is fully exhausted.
  - Which page-fault and working-set behavior matters?
- **(L)** How would you design for virtual memory?
- **(A)** How would you govern memory across a platform?

---

## 21. Memory Pressure

- **(S)** What is a working set?
  - What is resident memory?
- **(S)** What is anonymous memory?
  - What is file-backed memory?
- **(S)** What is swap?
  - What is a paging file?
- **(S)** What is a minor page fault?
  - What is a major page fault?
- **(S)** What is out-of-memory behavior?
  - How would you handle it?
- **(S)** What is a memory leak?
  - What is high allocation?
  - How do they differ?
- **(S)** A container is OOM-killed without a managed out-of-memory exception.
  - How does cgroup enforcement explain it?
- **(S)** Memory spikes only during large uploads.
  - How would streaming and bounded buffers change the profile?
- **(L)** How would you diagnose memory pressure?
- **(A)** How would you govern memory across an enterprise?

---

## 22. Managed & Native Memory

- **(S)** What is a garbage-collected heap?
- **(S)** What are native allocations?
- **(S)** What are thread stacks?
- **(S)** What are memory-mapped files?
- **(S)** What are socket and file buffers?
- **(S)** What is runtime metadata?
- **(S)** What is total process memory versus managed heap?
- **(S)** A memory dump shows objects retained by event handlers.
  - How does reachability differ from allocation rate?
- **(S)** A native library leaks memory that .NET counters do not explain.
  - Which process-level evidence is needed?
- **(L)** How would you analyze managed and native memory?
- **(A)** How would you govern memory across a platform?

---

## 23. Synchronization Primitives

- **(S)** What is a mutex?
  - What is a monitor?
- **(S)** What is a semaphore?
  - When would you use one?
- **(S)** What is a reader-writer lock?
- **(S)** What is a condition variable?
  - What is an event?
- **(S)** What is compare-and-swap?
  - How does it work?
- **(S)** What is spin waiting?
  - When would you use it?
- **(S)** How would you choose by contention and ownership?
- **(S)** A thread dump shows many threads waiting on one lock.
  - How would you identify the lock owner and reduce contention?
- **(L)** How would you design synchronization?
- **(A)** How would you govern synchronization across a platform?

---

## 24. Concurrency Failures

- **(S)** What is a data race?
- **(S)** What is a lost update?
- **(S)** What is a deadlock?
- **(S)** What is a livelock?
- **(S)** What is starvation?
- **(S)** What is priority inversion?
- **(S)** What is unsafe publication?
- **(S)** Two threads acquire the same locks in different orders and occasionally freeze.
  - How would you prove and prevent deadlock?
- **(S)** Lock-free code occasionally loses updates.
  - What evidence would justify retaining it instead of using a simpler primitive?
- **(L)** How would you diagnose concurrency failures?
- **(A)** How would you govern concurrency across an enterprise?

---

## 25. Deadlock Conditions

- **(S)** What is mutual exclusion?
- **(S)** What is hold and wait?
- **(S)** What is no preemption?
- **(S)** What is circular wait?
- **(S)** What is consistent lock ordering?
- **(S)** What is reducing lock scope?
- **(S)** Two threads acquire the same locks in different orders and occasionally freeze.
  - How would you prove and prevent deadlock?
- **(L)** How would you prevent deadlock?
- **(A)** How would you govern deadlock prevention across a platform?

---

## 26. File-System Behavior

- **(S)** What is metadata?
- **(S)** What is a directory entry?
- **(S)** What is an inode?
- **(S)** What is a hard link?
  - What is a symbolic link?
- **(S)** What is atomic rename?
- **(S)** What is a temporary-file pattern?
- **(S)** What is file locking?
- **(S)** What is permission and ownership inheritance?
- **(S)** A process writes a configuration file and crashes midway, leaving it corrupt.
  - How can temporary write plus atomic rename help?
- **(L)** How would you design file-system behavior?
- **(A)** How would you govern file systems across a platform?

---

## 27. Durability

- **(S)** What is an application buffer?
- **(S)** What is a runtime buffer?
- **(S)** What is the kernel page cache?
- **(S)** What is a device cache?
- **(S)** What is flush?
  - What is sync?
- **(S)** What is atomicity?
  - What is durability?
  - How do they differ?
- **(S)** What is write-ahead logging?
- **(S)** A write call succeeds, but data is missing after a power failure.
  - Which buffering and durability assumptions were wrong?
- **(L)** How would you design for durability?
- **(A)** How would you govern durability across an enterprise?

---

## 28. I/O Models

- **(S)** What is blocking I/O?
  - What is non-blocking I/O?
- **(S)** What is readiness notification?
  - What is completion-based asynchronous I/O?
- **(S)** What is an event loop?
- **(S)** What is thread-per-request?
  - What are the trade-offs?
- **(S)** What is async I/O in .NET?
  - How does it work?
- **(S)** Thousands of connections remain in `TIME_WAIT`.
  - When is that normal, and when does connection churn become harmful?
- **(L)** How would you choose an I/O model?
- **(A)** How would you govern I/O across a platform?

---

## 29. Socket Lifecycle

- **(S)** What is bind?
- **(S)** What is listen?
- **(S)** What is accept?
- **(S)** What is connect?
- **(S)** What is read?
  - What is write?
- **(S)** What is half-close?
- **(S)** What is orderly close?
- **(S)** What is reset?
- **(S)** A service receives connection refused, timeout, and reset errors at different times.
  - What does each reveal about the failure stage?
- **(L)** How would you design socket lifecycle?
- **(A)** How would you govern sockets across an enterprise?

---

## 30. Connection Resources

- **(S)** What is a file descriptor?
  - What is a handle?
- **(S)** What are socket buffers?
- **(S)** What is a listen backlog?
- **(S)** What is an ephemeral port?
- **(S)** What is a connection state?
- **(S)** What is `TIME_WAIT`?
- **(S)** What is connection pooling?
- **(S)** What is resource exhaustion?
- **(S)** A process reaches its open-file limit during a traffic burst.
  - Which sockets, files, and configured limits would you inspect?
- **(S)** Outbound calls fail after a traffic spike despite healthy dependencies.
  - How would ephemeral ports and connection pooling explain it?
- **(L)** How would you design connection resources?
- **(A)** How would you govern connections across a platform?

---

## 31. Name Resolution

- **(S)** What is resolver configuration?
- **(S)** What is a DNS lookup?
- **(S)** What is a host file?
- **(S)** What is resolver caching?
- **(S)** What is blocking resolution?
  - Why is it dangerous?
- **(S)** What is a stale address?
  - How would you handle it?
- **(S)** DNS resolution blocks worker threads during an outage.
  - Which caching and asynchronous-boundary choices matter?
- **(L)** How would you design name resolution?
- **(A)** How would you govern DNS across an enterprise?

---

## 32. Linux Service Behavior

- **(S)** What is a foreground process?
- **(S)** What is standard-stream logging?
- **(S)** What is `systemd`?
- **(S)** What is exit and restart policy?
- **(S)** What is environment and secret injection?
- **(S)** What are resource limits?
- **(S)** A service starts but immediately exits.
  - How would you diagnose?
- **(L)** How would you design Linux service behavior?
- **(A)** How would you govern services across an enterprise?

---

## 33. Resource Limits

- **(S)** What is an open-file limit?
- **(S)** What is a process limit?
  - What is a thread limit?
- **(S)** What is an address-space limit?
  - What is a memory limit?
- **(S)** What is a CPU quota?
- **(S)** What is a core dump?
- **(S)** What is a disk quota?
- **(S)** What are failure symptoms?
- **(S)** A process reaches its open-file limit during a traffic burst.
  - Which sockets, files, and configured limits would you inspect?
- **(L)** How would you design resource limits?
- **(A)** How would you govern resource limits across a platform?

---

## 34. Containers & the OS

- **(S)** What is a container?
  - How does it work?
- **(S)** What is a Linux namespace?
- **(S)** What is a control group?
- **(S)** What is a filesystem layer?
- **(S)** What is a capability restriction?
- **(S)** What is seccomp?
- **(S)** What is a shared host kernel?
- **(S)** A container runs as root and a vulnerable process writes to mounted host paths.
  - Which user, capability, and mount controls reduce impact?
- **(L)** How would you design containers for OS isolation?
- **(A)** How would you govern container isolation across an enterprise?

---

## 35. Container Namespaces

- **(S)** What is a process identifier namespace?
- **(S)** What is a network namespace?
- **(S)** What is a mount namespace?
- **(S)** What is a hostname namespace?
- **(S)** What is an IPC namespace?
- **(S)** What is a user namespace?
- **(S)** What are isolation boundaries?
- **(S)** A container escape would expose workloads sharing the host kernel.
  - When would stronger virtual-machine isolation be justified?
- **(L)** How would you design namespace isolation?
- **(A)** How would you govern namespace isolation?

---

## 36. Control Groups

- **(S)** What is a CPU quota?
- **(S)** What is a memory limit?
- **(S)** What is a process limit?
- **(S)** What is I/O accounting?
- **(S)** What is out-of-memory termination?
- **(S)** What is runtime awareness of limits?
- **(S)** A container reaches its process limit because an application spawns uncontrolled children.
  - Which limit and design safeguard apply?
- **(S)** The runtime sees host memory rather than the container limit and chooses unsafe settings.
  - Which runtime and cgroup compatibility should be checked?
- **(L)** How would you design control-group behavior?
- **(A)** How would you govern control groups across a platform?

---

## 37. Basic Diagnostics

- **(S)** How would you list processes?
- **(S)** How would you monitor resources?
- **(S)** How would you inspect open files?
- **(S)** How would you inspect listening ports?
- **(S)** How would you inspect connections?
- **(S)** How would you inspect disk space and inodes?
- **(S)** How would you read system and application logs?
- **(S)** How would you correlate timestamps?
- **(S)** A service is slow but CPU and memory are normal.
  - What would you check first?
- **(L)** How would you design diagnostics?
- **(A)** How would you govern diagnostics across an enterprise?

---

## 38. .NET Diagnostics

- **(S)** What are thread-pool counters?
- **(S)** What are garbage-collection counters?
- **(S)** What is allocation rate?
- **(S)** What is exception rate?
- **(S)** What is process CPU and memory?
- **(S)** What is a dump?
  - What is a trace?
- **(S)** What are runtime counters?
- **(S)** A dump contains many waiting tasks but few active threads.
  - How would you distinguish normal async suspension from a stuck dependency?
- **(S)** A service allocates large buffers per request and pressures the Large Object Heap.
  - Would streaming or pooling be appropriate?
- **(L)** How would you design .NET diagnostics?
- **(A)** How would you govern .NET diagnostics across a platform?

---

## 39. CPU Behavior

- **(S)** What is user time?
  - What is system time?
- **(S)** What is I/O wait?
- **(S)** What is steal time?
- **(S)** What is run-queue pressure?
- **(S)** What is context-switch rate?
- **(S)** What is cache locality?
- **(S)** What is false sharing?
- **(S)** A backend has low average CPU but high request latency and many runnable threads.
  - Which scheduling and queueing evidence would you inspect?
- **(L)** How would you analyze CPU behavior?
- **(A)** How would you govern CPU across an enterprise?

---

## 40. Scheduling & Latency

- **(S)** What is CPU saturation?
- **(S)** What is tail latency?
- **(S)** What is a long-running thread?
- **(S)** What is lock-holder preemption?
- **(S)** What is timer resolution?
- **(S)** What is a noisy neighbor?
- **(S)** What is CPU throttling?
- **(S)** A service performs well on a developer machine but is heavily throttled in a container.
  - Which CPU quota and runtime metrics would you compare?
- **(L)** How would you analyze scheduling latency?
- **(A)** How would you govern scheduling across an enterprise?

---

## 41. Memory Internals

- **(S)** What is copy-on-write?
- **(S)** What is a memory-mapped file?
- **(S)** What is shared memory?
- **(S)** What is page-cache interaction?
- **(S)** What is fragmentation?
- **(S)** What are large pages?
- **(S)** What is NUMA awareness?
- **(S)** What is memory overcommit?
- **(S)** A large page cache makes host memory look full.
  - How would you distinguish reclaimable cache from application pressure?
- **(L)** How would you analyze memory internals?
- **(A)** How would you govern memory across an enterprise?

---

## 42. Out-of-Memory Behavior

- **(S)** What is allocation failure?
- **(S)** What is kernel OOM selection?
- **(S)** What is container-scoped OOM?
- **(S)** What is a managed exception?
  - What is a process kill?
- **(S)** What is crash evidence?
- **(S)** What is headroom?
  - What are limits?
- **(S)** What is recovery strategy?
- **(S)** A container is OOM-killed without a managed out-of-memory exception.
  - How does cgroup enforcement explain it?
- **(L)** How would you design OOM handling?
- **(A)** How would you govern OOM across a platform?

---

## 43. Advanced Synchronization

- **(S)** What is memory ordering?
- **(S)** What is visibility?
- **(S)** What are acquire and release semantics?
- **(S)** What are lock-free data-structure risks?
- **(S)** What is the ABA problem?
- **(S)** What is contention profiling?
- **(S)** What is immutability?
  - What is message passing?
- **(S)** Lock-free code occasionally loses updates.
  - What evidence would justify retaining it instead of using a simpler primitive?
- **(L)** How would you design advanced synchronization?
- **(A)** How would you govern synchronization across an enterprise?

---

## 44. I/O Multiplexing

- **(S)** What is `select`?
  - What is `poll`?
- **(S)** What is `epoll`?
  - What is `kqueue`?
- **(S)** What is an I/O completion port?
- **(S)** What is async runtime integration?
- **(S)** How would you avoid one blocked thread per connection?
- **(S)** What is readiness?
  - What is completion?
- **(S)** Thousands of connections remain in `TIME_WAIT`.
  - When is that normal, and when does connection churn become harmful?
- **(L)** How would you design I/O multiplexing?
- **(A)** How would you govern I/O across an enterprise?

---

## 45. Backpressure

- **(S)** What is a bounded queue?
- **(S)** What is producer throttling?
- **(S)** What is a slow consumer?
- **(S)** What are partial reads and writes?
- **(S)** What is streaming?
- **(S)** What is admission control?
- **(S)** What is failure instead of unbounded buffering?
- **(S)** A bounded queue is full during an outage.
  - Should producers block, reject, shed, or persist work?
- **(L)** How would you design backpressure?
- **(A)** How would you govern backpressure across a platform?

---

## 46. File & Storage Failure Modes

- **(S)** What is disk full?
- **(S)** What is inode exhaustion?
- **(S)** What is a read-only filesystem?
- **(S)** What is a permission change?
- **(S)** What is a slow network mount?
  - What is a failed network mount?
- **(S)** What is a partial write?
- **(S)** What is corrupt data?
  - What is stale data?
- **(S)** What is safe temporary-file replacement?
- **(S)** An application reports disk full although the visible files are small.
  - Which deleted-open files, logs, volumes, or inode limits would you inspect?
- **(L)** How would you design for storage failure?
- **(A)** How would you govern storage failure across an enterprise?

---

## 47. Socket Failure Modes

- **(S)** What is connection refused?
- **(S)** What is connect timeout?
- **(S)** What is read timeout?
- **(S)** What is reset by peer?
- **(S)** What is broken pipe?
- **(S)** What is DNS failure?
- **(S)** What is port exhaustion?
- **(S)** What is backlog overflow?
- **(S)** A service receives connection refused, timeout, and reset errors at different times.
  - What does each reveal about the failure stage?
- **(S)** A client times out, but the server continues expensive work.
  - How should disconnect and cancellation propagate?
- **(L)** How would you design for socket failure?
- **(A)** How would you govern socket failure across a platform?

---

## 48. Signals & Shutdown

- **(S)** What are signal-safe constraints?
- **(S)** What is cooperative cancellation?
- **(S)** How would you stop accepting new work?
- **(S)** How would you drain in-flight work?
- **(S)** How would you flush essential state?
- **(S)** What is a deadline before forced termination?
- **(S)** What is idempotent cleanup?
- **(S)** A service receives `SIGTERM` while processing a queue message.
  - How should cancellation, acknowledgment, and idempotency coordinate?
- **(S)** Forced termination occurs before logs and state flush.
  - How should termination grace and shutdown priorities be designed?
- **(L)** How would you design shutdown?
- **(A)** How would you govern shutdown across an enterprise?

---

## 49. Container Resource Behavior

- **(S)** What is a CPU request?
  - What is a CPU quota?
- **(S)** What is throttling?
- **(S)** What is a memory working set?
- **(S)** What is page cache charged to cgroups?
- **(S)** What is a process limit?
- **(S)** What is a read-only filesystem?
- **(S)** What is ephemeral storage?
- **(S)** What is runtime detection of container limits?
- **(S)** The runtime sees host memory rather than the container limit and chooses unsafe settings.
  - Which runtime and cgroup compatibility should be checked?
- **(L)** How would you design container resource behavior?
- **(A)** How would you govern container resources across a platform?

---

## 50. Isolation & Security

- **(S)** What is user and kernel attack surface?
- **(S)** What are Linux capabilities?
- **(S)** What is privilege escalation?
- **(S)** What are mount permissions?
- **(S)** What is device access?
- **(S)** What are host networking risks?
- **(S)** What is container escape?
- **(S)** An attacker accesses a cloud metadata endpoint from a compromised process.
  - Which network and workload-identity controls should contain it?
- **(L)** How would you design isolation?
- **(A)** How would you govern isolation across an enterprise?

---

## 51. Virtual Machines vs Containers

- **(S)** What is a hypervisor boundary?
- **(S)** What is a separate guest kernel?
- **(S)** What is startup?
  - What is density?
- **(S)** What is isolation strength?
- **(S)** What is operational model?
- **(S)** What is nested container workload?
- **(S)** A container escape would expose workloads sharing the host kernel.
  - When would stronger virtual-machine isolation be justified?
- **(L)** How would you choose between VMs and containers?
- **(A)** How would you govern runtime platform selection?

---

## 52. Performance Diagnostics

- **(S)** What is CPU profiling?
- **(S)** What is off-CPU analysis?
- **(S)** What is a thread dump?
- **(S)** What is a memory dump?
- **(S)** What is allocation profiling?
- **(S)** What is system-call tracing?
- **(S)** What is disk latency?
  - What is network latency?
- **(S)** What is a flame graph?
- **(S)** A backend has low average CPU but high request latency and many runnable threads.
  - Which scheduling and queueing evidence would you inspect?
- **(L)** How would you lead performance diagnostics?
- **(A)** How would you govern performance diagnostics?

---

## 53. Capacity Reasoning

- **(S)** What are CPU cores?
- **(S)** What is memory headroom?
- **(S)** What are file descriptors?
- **(S)** What are connection limits?
- **(S)** What is queue length?
- **(S)** What is disk throughput?
  - What is disk latency?
- **(S)** What is network bandwidth?
- **(S)** What is per-instance concurrency?
- **(S)** An application can scale horizontally, but a host-level file or port limit caps each instance.
  - How would capacity testing expose it?
- **(L)** How would you reason about capacity?
- **(A)** How would you govern capacity across an enterprise?

---

## 54. Time & Clocks

- **(S)** What is wall clock?
- **(S)** What is monotonic clock?
- **(S)** What is clock synchronization?
- **(S)** What is time-zone separation?
- **(S)** What is timeout measurement?
- **(S)** What are distributed timestamp limitations?
- **(S)** What is leap adjustment?
  - What is clock adjustment?
- **(S)** Clock adjustment causes a timeout to run too long.
  - Why should elapsed time use a monotonic clock?
- **(L)** How would you design time handling?
- **(A)** How would you govern time across a platform?

---

## 55. .NET Runtime Interactions

- **(S)** What is thread-pool starvation?
- **(S)** What is sync-over-async?
- **(S)** What is server garbage collection?
- **(S)** What is the Large Object Heap?
- **(S)** What is pinned memory?
- **(S)** What is native interop lifetime?
- **(S)** What is a socket pool?
  - What is an HTTP connection pool?
- **(S)** What are container-aware runtime settings?
- **(S)** ASP.NET Core latency rises while CPU is low and thread-pool queue length grows.
  - Which sync-over-async or blocking calls would you investigate?
- **(S)** Kestrel stops accepting connections before CPU or memory saturates.
  - Which file-handle, socket, backlog, and connection limits would you inspect?
- **(S)** A `BackgroundService` prevents graceful process shutdown.
  - How should cancellation and bounded completion work?
- **(L)** How would you design .NET runtime interactions?
- **(A)** How would you govern .NET runtime across a platform?

---

## 56. Backend Resource Model

- **(S)** What is request concurrency?
- **(S)** What are threads?
- **(S)** What are connections?
- **(S)** What is memory per request?
- **(S)** What is queueing?
- **(S)** What are file handles?
- **(S)** What are downstream pools?
- **(S)** What is bottleneck identification?
- **(S)** A service performs well initially but degrades under sustained load.
  - What would you measure first?
- **(L)** How would you design a backend resource model?
- **(A)** How would you govern resource modeling across an enterprise?

---

## 57. Application Lifecycle Design

- **(S)** What are startup dependencies?
- **(S)** What is readiness?
- **(S)** What is graceful degradation?
- **(S)** What is graceful shutdown?
- **(S)** What is crash recovery?
- **(S)** What is idempotent restart?
- **(S)** What is state externalization?
- **(S)** A service crashes and restarts with inconsistent state.
  - How would you design idempotent recovery?
- **(L)** How would you design application lifecycle?
- **(A)** How would you govern lifecycle across an enterprise?

---

## 58. Concurrency Architecture

- **(S)** What is shared-memory synchronization?
- **(S)** What is message passing?
- **(S)** What is actor-based ownership?
- **(S)** What is queue-based ownership?
- **(S)** What is immutability?
- **(S)** What is bounded parallelism?
- **(S)** What is backpressure?
- **(S)** What is cancellation?
- **(S)** Two threads acquire the same locks in different orders and occasionally freeze.
  - How would you prove and prevent deadlock?
- **(L)** How would you design concurrency architecture?
- **(A)** How would you govern concurrency across an enterprise?

---

## 59. Performance Engineering

- **(S)** What is a baseline workload?
- **(S)** What is CPU time?
  - What is wait time?
- **(S)** What is allocation and retention?
- **(S)** What is I/O latency?
- **(S)** What is queue saturation?
- **(S)** What is tail latency?
- **(S)** What is evidence-driven tuning?
- **(S)** A service performs well on a developer machine but is heavily throttled in a container.
  - Which CPU quota and runtime metrics would you compare?
- **(L)** How would you lead performance engineering?
- **(A)** How would you govern performance across an enterprise?

---

## 60. Production Debugging

- **(S)** What is a timeline?
- **(S)** What is resource saturation?
- **(S)** What is process evidence?
  - What is runtime evidence?
- **(S)** What is OS evidence?
- **(S)** What are recent changes?
- **(S)** What is mitigation?
- **(S)** What is reproduction?
  - What is regression prevention?
- **(S)** A service is slow but CPU and memory are normal.
  - What would you check first?
- **(L)** How would you lead production debugging?
- **(A)** How would you govern production debugging across an enterprise?

---

## 61. Container Workload Design

- **(S)** What are resource requests?
  - What are resource limits?
- **(S)** What is non-root execution?
- **(S)** What are writable-path requirements?
- **(S)** What are signals and shutdown?
- **(S)** What are health probes?
- **(S)** What is ephemeral state?
- **(S)** What is runtime telemetry?
- **(S)** A container runs as root and a vulnerable process writes to mounted host paths.
  - Which user, capability, and mount controls reduce impact?
- **(L)** How would you design container workloads?
- **(A)** How would you govern container workloads across an enterprise?

---

## 62. Stateful-Service Decisions

- **(S)** What is local disk?
- **(S)** What is network block storage?
- **(S)** What is shared file storage?
- **(S)** What is a managed database?
- **(S)** What is replication?
  - What is durability?
- **(S)** What is backup?
  - What is recovery?
- **(S)** What is operational ownership?
- **(S)** A database on network storage shows unpredictable latency.
  - Which storage metrics and access patterns would you analyze?
- **(L)** How would you design stateful services?
- **(A)** How would you govern stateful services across an enterprise?

---

## 63. Reliability Safeguards

- **(S)** What are resource limits?
- **(S)** What is admission control?
- **(S)** What are timeouts?
- **(S)** What are bounded queues?
- **(S)** What are bulkheads?
- **(S)** What is process supervision?
- **(S)** What are health alerts?
  - What are saturation alerts?
- **(S)** A bounded queue is full during an outage.
  - Should producers block, reject, shed, or persist work?
- **(L)** How would you design reliability safeguards?
- **(A)** How would you govern reliability across an enterprise?

---

## 64. Security Hardening

- **(S)** What is a least-privilege user?
- **(S)** What is capability reduction?
- **(S)** What is a read-only filesystem?
- **(S)** What is secret handling?
- **(S)** What is patch lifecycle?
- **(S)** What are audit logs?
- **(S)** What is isolation appropriate to risk?
- **(S)** An attacker accesses a cloud metadata endpoint from a compromised process.
  - Which network and workload-identity controls should contain it?
- **(L)** How would you harden a backend?
- **(A)** How would you govern security hardening across an enterprise?

---

## 65. Runtime Platform Selection

- **(S)** What is a virtual machine?
  - What is a container?
  - What is a function?
- **(S)** What are isolation requirements?
- **(S)** What is operational control?
- **(S)** What is startup behavior?
  - What is scaling behavior?
- **(S)** What is cost?
  - What is team capability?
- **(S)** A platform team proposes moving all services from virtual machines to containers.
  - Which isolation, state, operations, and cost factors should drive the decision?
- **(L)** How would you select a runtime platform?
- **(A)** How would you govern platform selection across an enterprise?

---

## 66. Host & Cluster Capacity

- **(S)** What are workload resource profiles?
- **(S)** What is overcommit policy?
- **(S)** What are noisy-neighbor controls?
- **(S)** What is reserved headroom?
- **(S)** What is failure-domain capacity?
- **(S)** What is autoscaling lag?
- **(S)** What is cost efficiency?
- **(S)** A shared cluster has excellent utilization but poor tail latency.
  - How would reservations, quotas, and dedicated capacity trade off?
- **(L)** How would you manage host and cluster capacity?
- **(A)** How would you govern capacity across an enterprise?

---

## 67. Process-Isolation Architecture

- **(S)** What are service boundaries?
- **(S)** What are privilege boundaries?
- **(S)** What is tenant isolation?
- **(S)** What is sandboxing?
- **(S)** What are dedicated hosts?
  - What are dedicated nodes?
- **(S)** What is kernel-sharing risk?
- **(S)** What are compliance requirements?
- **(S)** A container escape would expose workloads sharing the host kernel.
  - When would stronger virtual-machine isolation be justified?
- **(L)** How would you design process isolation?
- **(A)** How would you govern isolation across an enterprise?

---

## 68. Storage Architecture

- **(S)** What is a durability target?
- **(S)** What is consistency?
- **(S)** What is locality?
- **(S)** What is throughput?
  - What is latency?
- **(S)** What is failover?
- **(S)** What is backup?
  - What is restore?
- **(S)** What is data ownership?
- **(S)** A database on network storage shows unpredictable latency.
  - Which storage metrics and access patterns would you analyze?
- **(L)** How would you design storage architecture?
- **(A)** How would you govern storage across an enterprise?

---

## 69. Network & Connection Architecture

- **(S)** What is a connection budget?
- **(S)** What is pool ownership?
- **(S)** What are long-lived connections?
- **(S)** What are egress limits?
- **(S)** What is load-balancer behavior?
- **(S)** What is regional routing?
- **(S)** What are failure and retry semantics?
- **(S)** Outbound calls fail after a traffic spike despite healthy dependencies.
  - How would ephemeral ports and connection pooling explain it?
- **(L)** How would you design network and connection architecture?
- **(A)** How would you govern networking across an enterprise?

---

## 70. Platform Observability

- **(S)** What are host metrics?
- **(S)** What are runtime metrics?
- **(S)** What are workload metrics?
- **(S)** What are saturation signals?
- **(S)** What are process diagnostics?
  - What are kernel diagnostics?
- **(S)** What is retention?
  - What is privacy?
- **(S)** What is incident tooling?
- **(S)** Production incidents repeatedly require privileged host access.
  - Which platform diagnostics should become safe self-service capabilities?
- **(L)** How would you design platform observability?
- **(A)** How would you govern observability across an enterprise?

---

## 71. Architecture Outcomes

- **(S)** What is predictable performance?
- **(S)** What is isolation?
- **(S)** What is availability?
- **(S)** What is recoverability?
- **(S)** What is security?
- **(S)** What is diagnosability?
- **(S)** What is cost?
- **(S)** A platform team proposes moving all services from virtual machines to containers.
  - Which isolation, state, operations, and cost factors should drive the decision?
- **(L)** How would you define architecture outcomes?
- **(A)** How would you measure architecture success?

---

## 72. Scenario-Based Questions — Processes, Threads & CPU

**S1. High Latency with Low CPU**
A backend has low average CPU but high request latency and many runnable threads.
- Which scheduling and queueing evidence would you inspect?
- What would you fix?

**S2. Adding Threads Makes It Worse**
CPU reaches 100 percent after traffic doubles, but adding threads makes throughput worse.
- How do context switching and contention explain it?
- What would you change?

**S3. Container CPU Throttling**
A service performs well on a developer machine but is heavily throttled in a container.
- Which CPU quota and runtime metrics would you compare?
- What would you change?

**S4. Background Task Starves Thread Pool**
One background task monopolizes thread-pool workers and HTTP requests stall.
- How would you separate or bound the work?
- What would you change?

**S5. Noisy Neighbor Scheduling**
A process is alive but never scheduled enough to meet latency targets because of noisy neighbors.
- Which isolation or reservation controls apply?
- What would you change?

**S6. Lock Contention Thread Dump**
A thread dump shows many threads waiting on one lock.
- How would you identify the lock owner and reduce contention?
- What would you change?

**S7. New Thread Per Request**
A process creates a new thread per request and fails under load.
- Why is pooled or asynchronous execution more scalable?
- What would you change?

**S8. Priority Inversion**
A high-priority task waits on a lock held by lower-priority work.
- Which scheduling issue may be involved?
- What would you change?

---

## 73. Scenario-Based Questions — Memory & Resource Failures

**S9. Managed Heap Stable, Process Memory Grows**
Managed heap size is stable, but process memory continues growing.
- Which native, stack, mapped-file, and buffer categories would you inspect?
- What would you change?

**S10. OOM Without Exception**
A container is OOM-killed without a managed out-of-memory exception.
- How does cgroup enforcement explain it?
- What would you change?

**S11. Swap Collapses Latency**
A service swaps heavily and latency collapses before memory is fully exhausted.
- Which page-fault and working-set behavior matters?
- What would you change?

**S12. Upload Memory Spike**
Memory spikes only during large uploads.
- How would streaming and bounded buffers change the profile?
- What would you change?

**S13. File Handle Leak**
A process leaks file handles and eventually cannot open sockets.
- How would you identify handle ownership and missing disposal?
- What would you fix?

**S14. Thread Count Grows Continuously**
Thread count grows continuously while request rate remains stable.
- Which blocked work or lifecycle leak could cause it?
- What would you fix?

**S15. Objects Retained by Event Handlers**
A memory dump shows objects retained by event handlers.
- How does reachability differ from allocation rate?
- What would you fix?

**S16. Page Cache Looks Like Memory Pressure**
A large page cache makes host memory look full.
- How would you distinguish reclaimable cache from application pressure?
- What would you check?

---

## 74. Scenario-Based Questions — Files, Disk & Persistence

**S17. Disk Full but Files Small**
An application reports disk full although the visible files are small.
- Which deleted-open files, logs, volumes, or inode limits would you inspect?
- What would you fix?

**S18. Corrupt Config After Crash**
A process writes a configuration file and crashes midway, leaving it corrupt.
- How can temporary write plus atomic rename help?
- What would you change?

**S19. Missing Data After Power Failure**
A write call succeeds, but data is missing after a power failure.
- Which buffering and durability assumptions were wrong?
- What would you change?

**S20. Slow Network Mount Blocks Threads**
A network file share becomes slow and every request thread blocks.
- How would async design, timeouts, and dependency isolation help?
- What would you change?

**S21. Interleaved File Writes**
Multiple processes append to one file and records interleave.
- Which synchronization or logging architecture should replace it?
- What would you change?

**S22. State Lost in Container Layer**
A container writes important state to its writable layer and loses it on replacement.
- Where should durable state live?
- What would you change?

**S23. Unpredictable Network Storage Latency**
A database on network storage shows unpredictable latency.
- Which storage metrics and access patterns would you analyze?
- What would you change?

---

## 75. Scenario-Based Questions — Sockets & Network Resources

**S24. Connection Refused, Timeout, Reset**
A service receives connection refused, timeout, and reset errors at different times.
- What does each reveal about the failure stage?
- What would you fix?

**S25. Ephemeral Port Exhaustion**
Outbound calls fail after a traffic spike despite healthy dependencies.
- How would ephemeral ports and connection pooling explain it?
- What would you fix?

**S26. Backlog Fills at Startup**
A server's listen backlog fills during startup and clients time out.
- Which readiness and accept-rate behavior should change?
- What would you fix?

**S27. TIME_WAIT Accumulation**
Thousands of connections remain in `TIME_WAIT`.
- When is that normal, and when does connection churn become harmful?
- What would you change?

**S28. Client Timeout, Server Still Working**
A client times out, but the server continues expensive work.
- How should disconnect and cancellation propagate?
- What would you fix?

**S29. Open-File Limit Reached**
A process reaches its open-file limit during a traffic burst.
- Which sockets, files, and configured limits would you inspect?
- What would you fix?

**S30. DNS Blocks Worker Threads**
DNS resolution blocks worker threads during an outage.
- Which caching and asynchronous-boundary choices matter?
- What would you fix?

**S31. Partial Socket Write Corrupts Protocol**
Partial socket writes corrupt a custom protocol.
- Which assumption about write completion was wrong?
- What would you change?

---

## 76. Scenario-Based Questions — Concurrency & Shutdown

**S32. Deadlock from Lock Ordering**
Two threads acquire the same locks in different orders and occasionally freeze.
- How would you prove and prevent deadlock?
- What would you change?

**S33. Check-Then-Act Race**
A concurrent dictionary is used, but a check-then-act sequence still races.
- Which operation must become atomic?
- What would you change?

**S34. SIGTERM During Queue Processing**
A service receives `SIGTERM` while processing a queue message.
- How should cancellation, acknowledgment, and idempotency coordinate?
- What would you change?

**S35. Forced Termination Before Flush**
Forced termination occurs before logs and state flush.
- How should termination grace and shutdown priorities be designed?
- What would you change?

**S36. Bounded Queue Full**
A bounded queue is full during an outage.
- Should producers block, reject, shed, or persist work?
- What would you change?

**S37. Retry Loop Ignores Cancellation**
A retry loop ignores cancellation and prevents deployment completion.
- Where should cooperative cancellation be checked?
- What would you fix?

**S38. Lock-Free Code Loses Updates**
Lock-free code occasionally loses updates.
- What evidence would justify retaining it instead of using a simpler primitive?
- What would you change?

**S39. Clock Adjustment Causes Long Timeout**
Clock adjustment causes a timeout to run too long.
- Why should elapsed time use a monotonic clock?
- What would you fix?

---

## 77. Scenario-Based Questions — Containers & Security

**S40. Root Container Writes to Host**
A container runs as root and a vulnerable process writes to mounted host paths.
- Which user, capability, and mount controls reduce impact?
- What would you change?

**S41. Read-Only Filesystem Failure**
A process works on a virtual machine but fails in a read-only container filesystem.
- Which writable paths should be explicit?
- What would you change?

**S42. Runtime Sees Host Memory**
The runtime sees host memory rather than the container limit and chooses unsafe settings.
- Which runtime and cgroup compatibility should be checked?
- What would you fix?

**S43. Process Limit Reached**
A container reaches its process limit because an application spawns uncontrolled children.
- Which limit and design safeguard apply?
- What would you change?

**S44. Cloud Metadata Access**
An attacker accesses a cloud metadata endpoint from a compromised process.
- Which network and workload-identity controls should contain it?
- What would you fix?

**S45. Container Escape Risk**
A container escape would expose workloads sharing the host kernel.
- When would stronger virtual-machine isolation be justified?
- What would you recommend?

---

## 78. Scenario-Based Questions — .NET Diagnostics

**S46. Thread-Pool Queue Grows**
ASP.NET Core latency rises while CPU is low and thread-pool queue length grows.
- Which sync-over-async or blocking calls would you investigate?
- What would you fix?

**S47. GC Pauses After Limit Lowered**
Garbage-collection pauses increase after memory limits are lowered.
- How would heap size, allocation, and container headroom be tuned?
- What would you change?

**S48. Many Waiting Tasks in Dump**
A dump contains many waiting tasks but few active threads.
- How would you distinguish normal async suspension from a stuck dependency?
- What would you check?

**S49. Large Object Heap Pressure**
A service allocates large buffers per request and pressures the Large Object Heap.
- Would streaming or pooling be appropriate?
- What would you change?

**S50. Native Library Leak**
A native library leaks memory that .NET counters do not explain.
- Which process-level evidence is needed?
- What would you fix?

**S51. Kestrel Stops Accepting**
Kestrel stops accepting connections before CPU or memory saturates.
- Which file-handle, socket, backlog, and connection limits would you inspect?
- What would you fix?

**S52. BackgroundService Blocks Shutdown**
A `BackgroundService` prevents graceful process shutdown.
- How should cancellation and bounded completion work?
- What would you fix?

---

## 79. Scenario-Based Questions — Senior & Architect Decisions

**S53. VM to Container Migration**
A platform team proposes moving all services from virtual machines to containers.
- Which isolation, state, operations, and cost factors should drive the decision?
- What would you recommend?

**S54. Utilization vs Tail Latency**
A shared cluster has excellent utilization but poor tail latency.
- How would reservations, quotas, and dedicated capacity trade off?
- What would you change?

**S55. Hundreds of Thousands of Idle Connections**
A backend needs hundreds of thousands of mostly idle connections.
- Which I/O and connection architecture is required?
- What would you design?

**S56. Low-Latency Stateful Service**
A stateful service requires extremely low local latency and regional recovery.
- How would storage locality and replication trade off?
- What would you design?

**S57. Limits Without Measurement**
Teams set resource limits without measurement, causing throttling and OOM failures.
- Which governance and feedback loop should replace guesswork?
- What would you change?

**S58. Host-Level Limit Caps Horizontal Scaling**
An application can scale horizontally, but a host-level file or port limit caps each instance.
- How would capacity testing expose it?
- What would you fix?

**S59. Privileged Host Access for Diagnostics**
Production incidents repeatedly require privileged host access.
- Which platform diagnostics should become safe self-service capabilities?
- What would you change?

---

## 80. Code Reading & Debugging

Read each snippet. What is wrong, and how would you fix it?

**(S)** Thread per request
```csharp
public void HandleRequest()
{
    var thread = new Thread(() => ProcessRequest());
    thread.Start();
}
```

**(S)** Sync-over-async
```csharp
public IActionResult Get()
{
    var result = _service.GetDataAsync().Result;
    return Ok(result);
}
```

**(S)** Blocking DNS resolution
```csharp
var hostEntry = Dns.GetHostEntry("api.example.com");
```

**(S)** Unbounded thread creation
```csharp
for (int i = 0; i < 10000; i++)
{
    Task.Run(() => ProcessItem(i));
}
```

**(S)** Missing cancellation
```csharp
public async Task ProcessAsync()
{
    while (true)
    {
        await DoWorkAsync();
    }
}
```

**(S)** Lock ordering inconsistency
```csharp
// Thread 1
lock (a) { lock (b) { } }
// Thread 2
lock (b) { lock (a) { } }
```

**(S)** File write without atomic rename
```csharp
File.WriteAllText("config.json", json);
```

**(S)** File handle leak
```csharp
public void ProcessFile(string path)
{
    var stream = File.OpenRead(path);
    // stream never disposed
}
```

**(S)** Socket without timeout
```csharp
var socket = new Socket(AddressFamily.InterNetwork, SocketType.Stream, ProtocolType.Tcp);
socket.Connect(endpoint);
```

**(S)** No graceful shutdown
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

**(S)** Memory-mapped file without disposal
```csharp
var mmf = MemoryMappedFile.CreateFromFile("data.bin");
// mmf never disposed
```

**(S)** Thread pool starvation
```csharp
public async Task<IActionResult> Get()
{
    var result = _service.GetDataAsync().Result;
    return Ok(result);
}
```

**(S)** Container runs as root
```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:10.0
COPY . /app
WORKDIR /app
USER root
ENTRYPOINT ["dotnet", "app.dll"]
```

**(S)** No resource limits
```yaml
services:
  api:
    image: myapp:latest
    # No memory or CPU limits
```

**(S)** Swap enabled in container
```yaml
services:
  api:
    image: myapp:latest
    mem_limit: 512m
    memswap_limit: 1g
```

**(S)** Host network mode
```yaml
services:
  api:
    network_mode: host
```

**(S)** No health check
```yaml
services:
  api:
    image: myapp:latest
    ports:
      - "8080:8080"
```

**(S)** Environment secrets
```yaml
environment:
  - DB_PASSWORD=secret123
```

**(S)** Read-write root filesystem
```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:10.0
COPY . /app
WORKDIR /app
ENTRYPOINT ["dotnet", "app.dll"]
```

**(S)** No file descriptor limit
```bash
ulimit -n 1024
```

**(S)** Page cache not considered
```csharp
var memory = GC.GetTotalMemory(true);
// Used to determine container memory limit
```

**(S)** Clock uses wall time
```csharp
var start = DateTime.UtcNow;
await Task.Delay(1000);
var elapsed = DateTime.UtcNow - start;
```

**(S)** No backpressure
```csharp
while (true)
{
    var message = await _queue.ReceiveAsync();
    await _processor.ProcessAsync(message);
}
```

**(S)** Signal handler does heavy work
```csharp
AppDomain.CurrentDomain.ProcessExit += (s, e) =>
{
    Thread.Sleep(5000); // Heavy work in signal handler
};
```

---

## 81. Real-World Scenario Scripts

**S60. The Slow Service**
A backend service is slow despite low CPU and memory.
- How would you investigate?
- What would you measure?
- What would you fix?

**S61. The Memory Leak**
Process memory grows until OOM.
- How would you diagnose?
- What tools would you use?
- What would you fix?

**S62. The Thread Starvation**
Requests time out while CPU is low.
- How would you diagnose?
- What would you change?
- How would you prevent?

**S63. The Disk Full**
An application reports disk full.
- How would you investigate?
- What would you fix?
- How would you prevent?

**S64. The Connection Exhaustion**
A service cannot open new connections.
- How would you diagnose?
- What would you fix?
- How would you prevent?

**S65. The Deadlock**
Two threads freeze intermittently.
- How would you investigate?
- What would you fix?
- How would you prevent?

**S66. The Graceful Shutdown Failure**
A service does not shut down cleanly.
- How would you diagnose?
- What would you change?
- How would you test?

**S67. The Container OOM**
A container is killed without an exception.
- How would you investigate?
- What would you fix?
- How would you prevent?

**S68. The DNS Failure**
DNS resolution fails during an outage.
- How would you investigate?
- What would you fix?
- How would you prevent?

**S69. The File Permission Error**
A process cannot access its files.
- How would you diagnose?
- What would you fix?
- How would you prevent?

**S70. The Security Hardening**
A container runs as root.
- How would you fix?
- What would you change?
- How would you verify?

**S71. The Resource Limit Problem**
A container is throttled or OOM-killed.
- How would you diagnose?
- What would you change?
- How would you tune?

**S72. The Diagnostics Gap**
You cannot diagnose a production issue.
- What would you add?
- How would you collect it?
- How would you govern it?

**S73. The Platform Migration**
Services move from VMs to containers.
- How would you plan?
- What would you change?
- How would you validate?

**S74. The Capacity Problem**
Horizontal scaling is capped by a host limit.
- How would you diagnose?
- What would you fix?
- How would you prevent?

**S75. The Tail Latency Problem**
A shared cluster has poor tail latency.
- How would you investigate?
- What would you change?
- How would you govern?

---