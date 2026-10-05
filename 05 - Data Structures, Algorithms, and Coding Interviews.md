# Data Structures, Algorithms, and Coding Interviews

## 1. Prerequisites

- C# syntax, methods, generics, and collections
- Value types, reference types, and equality
- Basic recursion and iteration
- Unit-test and debugging fundamentals
- Binary number and arithmetic basics
- Ability to explain code while writing it

## 2. Beginner

- Coding-interview workflow
  - Clarifying requirements and constraints
  - Working through examples
  - Identifying edge cases
  - Starting with a correct baseline
  - Improving time or space complexity
  - Explaining invariants and trade-offs
  - Testing before declaring completion
- Complexity analysis
  - Time and space complexity
  - Best, average, and worst case
  - Big O, Omega, and Theta at a practical level
  - Constant, logarithmic, linear, linearithmic, quadratic, and exponential growth
  - Amortized complexity
  - Input-size definitions
  - Hidden allocation and copying costs
- Arrays and strings
  - Indexed access
  - Traversal
  - In-place modification
  - Resizing cost
  - Character counting
  - Subarrays and substrings
  - Immutable strings
  - `Span<T>` for allocation-free slicing of contiguous memory when constraints justify it
- Hash-based collections
  - Hash tables
  - Sets and dictionaries
  - Key equality and hashing
  - Average and worst-case lookup
  - Frequency maps
  - Deduplication
  - Membership testing
- Linked lists
  - Singly and doubly linked lists
  - Head and tail operations
  - Pointer or reference manipulation
  - Fast and slow pointers
  - Cycle detection
  - Array versus linked-list trade-offs
- Stacks and queues
  - Last-in, first-out behavior
  - First-in, first-out behavior
  - Expression and delimiter validation
  - Breadth-first work queues
  - Monotonic stack introduction
  - Bounded queue considerations
- Searching
  - Linear search
  - Binary search
  - Search preconditions
  - Exact match
  - First or last valid position
  - Overflow-safe midpoint
- Sorting
  - Comparison-based sorting
  - Merge sort, quicksort, and heap sort trade-offs
  - Average and worst-case sorting complexity
  - Stable versus unstable sorting
  - In-place versus additional storage
  - Built-in sorting
  - Custom comparers
  - When sorting simplifies a problem
- Recursion
  - Base case
  - Recursive state
  - Call-stack cost
  - Recursive versus iterative solutions
  - Stack-overflow risk
- Basic mathematical reasoning
  - Integer overflow
  - Modulo arithmetic
  - Divisibility
  - Greatest common divisor
  - Counting and combinatorial growth
- Core C# implementation choices
  - Arrays versus `List<T>`
  - `Dictionary<TKey,TValue>` and `HashSet<T>`
  - `Queue<T>` and `Stack<T>`
  - `PriorityQueue<TElement,TPriority>`
  - Equality comparers
  - Tuples and records for structured state
  - Avoiding unnecessary LINQ in hot interview code

## 3. Intermediate

- Two-pointer patterns
  - Opposite-direction pointers
  - Same-direction pointers
  - Partitioning
  - Removing duplicates
  - Pair-sum problems
  - Sorted-input assumptions
- Sliding-window patterns
  - Fixed-size window
  - Variable-size window
  - Frequency tracking
  - Longest or shortest valid range
  - Window invariant
  - When negative values invalidate a technique
- Prefix techniques
  - Prefix sums
  - Difference arrays
  - Range-sum queries
  - Prefix and suffix products
  - Cumulative-count maps
- Binary-search patterns
  - Lower and upper bounds
  - Rotated sorted arrays
  - Binary search on an answer
  - Monotonic predicates
  - Boundary correctness
- Intervals
  - Sorting by start or end
  - Merging intervals
  - Detecting overlaps
  - Scheduling conflicts
  - Sweep-line introduction
- Trees
  - Binary trees
  - Binary search trees
  - Depth-first traversal
  - Breadth-first traversal
  - Recursive and iterative traversal
  - Height and balance
  - Lowest common ancestor
  - Tree serialization concepts
- Heaps and priority queues
  - Min-heap and max-heap behavior
  - Top K elements
  - K-way merge
  - Running minimum or maximum
  - Heap versus sorted collection
- Graph fundamentals
  - Directed and undirected graphs
  - Weighted and unweighted graphs
  - Adjacency list and matrix
  - Breadth-first search
  - Depth-first search
  - Visited-state management
  - Connected components
  - Grid as a graph
- Topological ordering
  - Directed acyclic graphs
  - Dependency ordering
  - In-degree method
  - DFS cycle detection
  - Detecting impossible schedules
- Backtracking
  - Decision tree
  - Choose, explore, and undo
  - Permutations
  - Combinations
  - Subsets
  - Constraint pruning
  - Avoiding duplicate results
- Greedy reasoning
  - Local choice
  - Exchange argument intuition
  - Interval scheduling
  - Greedy versus dynamic programming
  - Recognizing when greedy fails
- Dynamic programming fundamentals
  - Overlapping subproblems
  - Optimal substructure
  - State definition
  - Transition
  - Base cases
  - Memoization
  - Tabulation
  - Space optimization
- Common dynamic-programming patterns
  - One-dimensional sequences
  - Grid paths
  - Knapsack-style selection
  - Longest subsequence
  - String alignment
- Union-Find
  - Parent and rank or size
  - Path compression
  - Connectivity queries
  - Cycle detection
  - When traversal is simpler
- Problem-testing strategy
  - Empty input
  - One element
  - Duplicates
  - Already sorted or reverse sorted
  - Minimum and maximum values
  - Overflow
  - Disconnected structures
  - Degenerate trees
- C# coding quality
  - Clear names
  - Small helpers
  - Nullable-state handling
  - Comparer correctness
  - Avoiding accidental multiple enumeration
  - Avoiding deferred-execution surprises
  - Choosing iterative solutions for deep input

## 4. Advanced

- Algorithm selection
  - Deriving complexity from constraints
  - Trading memory for speed
  - Preprocessing versus per-query cost
  - Online versus offline processing
  - Exact versus approximate result
  - Worst-case versus expected behavior
- Correctness reasoning
  - Loop invariants
  - Inductive reasoning
  - Proof by contradiction
  - Exchange arguments
  - Counterexample construction
  - Termination conditions
- Advanced graph patterns
  - Dijkstra shortest path
  - Negative-weight edges and Bellman-Ford
  - Multi-source breadth-first search
  - Minimum spanning tree concepts
  - Strongly connected components at a conceptual level
  - Bipartite checking
  - State-expanded graphs
  - Choosing traversal by edge weights
- Advanced tree patterns
  - Trie
  - Tree dynamic programming
  - Subtree aggregation
  - Iterative traversal for deep trees
  - Balanced-tree library choices
  - Prefix lookup and autocomplete
- Advanced dynamic programming
  - State-dimension reduction
  - Interval dynamic programming
  - State-machine dynamic programming
  - Reconstruction of a chosen solution
  - Top-down versus bottom-up trade-offs
  - Recognizing infeasible state spaces
- Monotonic structures
  - Monotonic stack
  - Monotonic queue
  - Next greater or smaller element
  - Sliding-window extrema
  - Histogram and range boundaries
- Streaming algorithms
  - One-pass processing
  - Bounded-memory aggregation
  - Running statistics
  - Top K from a stream
  - Reservoir sampling concept
  - Approximation trade-offs
- External-data considerations
  - Data larger than memory
  - Chunking
  - External sorting concepts
  - K-way merge
  - Sequential versus random I/O
  - Database or search-engine delegation
- Concurrency-aware structures
  - Immutable data
  - Thread-safe collections
  - Producer-consumer queue
  - Atomic compound operations
  - Lock contention
  - Copy-on-write trade-offs
  - Correctness before lock-free optimization
- Numerical and boundary safety
  - Integer overflow
  - Floating-point comparison
  - Precision and rounding
  - Sentinel-value risks
  - Unicode text versus characters
  - Large-input allocation limits
- Performance-aware C#
  - Enumeration and allocation cost
  - Value versus reference semantics
  - Hash-code quality
  - Boxing
  - Recursion depth
  - `Span<T>` and pooling only with evidence
  - Benchmarking versus complexity analysis
- Interview communication
  - Stating assumptions
  - Explaining the brute-force baseline
  - Naming the optimization insight
  - Maintaining a correctness invariant
  - Narrating tests and edge cases
  - Responding to changed constraints
  - Accepting hints and adapting cleanly

## 5. Expert / Senior

- Senior coding expectations
  - Correctness under ambiguity
  - Production-quality naming and structure
  - Appropriate abstraction
  - Explicit failure behavior
  - Testability
  - Complexity justified by requirements
  - Maintainability over cleverness
- Problem decomposition
  - Separating parsing, validation, algorithm, and output
  - Isolating policies from mechanics
  - Incremental implementation
  - Establishing observable checkpoints
  - Designing for changed requirements
- Data-structure design
  - LRU cache
  - Rate limiter
  - Scheduler or delayed queue
  - Dependency graph
  - Prefix index
  - Deduplication window
  - Bounded work queue
- Real-world algorithmic concerns
  - Memory bounds
  - Backpressure
  - Cancellation
  - Partial input
  - Malformed data
  - Concurrency
  - Observability
  - Recovery after interruption
- Scalability reasoning
  - Partitionable work
  - Hot keys
  - Skewed distributions
  - Batching
  - Parallelism overhead
  - Data locality
  - Approximation where exactness is unnecessary
- Library versus custom implementation
  - Standard-library collections
  - Database indexes
  - Search engines
  - Stream processors
  - Proven concurrency primitives
  - Build-versus-buy trade-offs
- Reviewing algorithmic code
  - Hidden quadratic behavior
  - Unbounded memory growth
  - Incorrect equality
  - Mutable keys
  - Stack-depth risk
  - Concurrency races
  - Pathological inputs
- Interview calibration
  - Coding fluency
  - Reasoning quality
  - Collaboration
  - Trade-off judgment
  - Test discipline
  - Recognition of production constraints

## 6. Senior / Architect

- Complexity budgets
  - Latency targets
  - Throughput targets
  - Memory limits
  - Data-growth assumptions
  - Worst-case protection
  - Cost per operation
- Algorithm placement
  - Client versus server
  - Application versus database
  - Synchronous versus asynchronous execution
  - Request path versus background processing
  - Edge versus origin
  - Precompute versus query time
- Large-scale data processing
  - Partitioning
  - Parallel aggregation
  - Distributed sorting and joining concepts
  - Streaming versus batch
  - Idempotent stages
  - Failure and replay boundaries
- Shared algorithmic components
  - Stable contracts
  - Correctness ownership
  - Versioning
  - Performance regression tests
  - Safe defaults
  - Avoiding premature centralization
- Architecture trade-offs
  - Exactness versus latency
  - Freshness versus computation cost
  - Memory versus network or storage
  - Simplicity versus theoretical optimality
  - Managed capability versus custom algorithm
  - Operational complexity
- Technical governance
  - Complexity review for critical paths
  - Load and adversarial testing
  - Resource limits
  - Algorithmic denial-of-service prevention
  - Performance baselines
  - Evidence before optimization

## 7. Scenario-Based Interview Questions

### Core Problem Solving

- A list may contain millions of duplicate identifiers. How would you return unique values while discussing order and memory requirements?
- A sorted array contains repeated values. How would you find the first and last occurrence in logarithmic time?
- A stream of integers is too large to retain. How would you continuously report its top 100 values?
- Two individually sorted result streams must be merged without materializing both. Which data structure and iteration model would you use?
- A recursive tree traversal over user-controlled data causes stack overflow. How would you redesign it?
- A string problem behaves incorrectly for emoji and combining characters. Which assumption about characters failed?
- A calculation over large identifiers occasionally becomes negative. How would you identify and prevent integer overflow?
- An algorithm is correct for ordinary input but becomes quadratic for already sorted data. How would you find and replace the weak assumption?

### Data-Structure Decisions

- A cache requires constant-time reads, writes, and least-recently-used eviction. Which structures would you combine?
- A service must process jobs by priority and then by creation time. How would you model stable priority ordering?
- A scheduler needs to return all jobs due before a timestamp. Would a heap, sorted collection, or database index fit best?
- A high-read configuration snapshot changes rarely but is accessed concurrently. Would immutability or locking be simpler?
- A deduplication service remembers identifiers for only ten minutes. How would time-window expiration shape the data structure?
- A prefix-search feature must support millions of terms. When would a trie help, and when would a search engine be more appropriate?
- A graph of service dependencies must detect deployment cycles. Which traversal and state representation would you use?
- A queue must remain bounded under producer overload. What behavior should occur when capacity is reached?

### Debugging and Performance

- A previously linear endpoint becomes slow after a nested lookup is added. How would you expose and remove the hidden quadratic work?
- A hash-based lookup degrades unexpectedly. Which equality, hash-code, collision, and mutable-key issues would you inspect?
- Memory grows in proportion to request count after adding deduplication. Which eviction or retention rule is missing?
- A parallel implementation is slower than the sequential one. How would partition size, synchronization, allocation, and CPU limits explain it?
- A LINQ pipeline enumerates an expensive source several times. How would you detect and restructure it?
- Report rows with equal sort keys appear in a different order after a code change. How do stable and unstable sorting explain it?
- A microbenchmark shows an optimization, but end-to-end latency is unchanged. Which bottleneck assumption was wrong?
- A binary search occasionally loops forever at adjacent boundaries. Which invariant and midpoint update should be reviewed?
- A shortest-path implementation returns incorrect results with negative edges. Which algorithm assumption was violated?

### Concurrency and Reliability

- Two threads use a concurrent dictionary but still create the same expensive value twice. Which compound operation needs stronger semantics?
- A consumer crashes after producing a side effect but before acknowledging work. How should idempotency affect the algorithm?
- A work queue grows without limit during a dependency outage. How would backpressure and admission control change the design?
- A rate limiter works on one instance but exceeds the global limit across replicas. Which state and consistency trade-offs arise?
- A parallel graph traversal misses nodes or processes them repeatedly. How should visited-state updates be synchronized?
- A cancellation request arrives midway through a long computation. Where should cancellation checks and cleanup occur?
- An approximate result could meet the business need at a fraction of the cost. How would you establish an acceptable error bound?

### Senior and Architect Decisions

- A team proposes implementing search ranking, caching, and scheduling from scratch. Which capabilities should use proven systems instead?
- An exact aggregation cannot meet its latency target at current scale. Would precomputation, approximation, partitioning, or a changed requirement fit best?
- A critical algorithm has excellent average behavior but unbounded worst-case cost on user input. Which safeguards would you require?
- A shared library optimization saves CPU but makes code substantially harder to maintain. What evidence would justify adoption?
- A global service needs low-latency top K results from many regions. Where should local aggregation and final merging occur?
- A data-processing pipeline must replay after partial failure. How should stages, checkpoints, and idempotency be designed?
- Interview code is algorithmically optimal but difficult to verify and modify. How would you assess it at Senior level?

## 8. Common Interview Questions

### Complexity and Collections

- What do Big O, Omega, and Theta represent?
- How do time and space complexity differ?
- What is amortized complexity?
- What are the typical costs of array, list, hash-table, heap, and tree operations?
- How do arrays and linked lists differ?
- How do dictionaries and sets differ?
- What properties must equality and hash-code implementations satisfy?
- When can a hash table degrade from constant-time lookup?
- How do a stack, queue, deque, and priority queue differ?
- How do merge sort, quicksort, and heap sort compare?
- When is sorting first an effective optimization?

### Common Patterns

- How does binary search work, and which invariant must it preserve?
- How do two-pointer and sliding-window techniques differ?
- When are prefix sums useful?
- How do breadth-first and depth-first search differ?
- When should graph traversal track visited state?
- What is topological sorting?
- How does Union-Find work?
- What is backtracking?
- How do greedy algorithms differ from dynamic programming?
- How do memoization and tabulation differ?
- How do you define dynamic-programming state and transition?
- What are monotonic stacks and queues used for?

### Trees and Graphs

- How do binary trees and binary search trees differ?
- How do recursive and iterative tree traversals compare?
- What makes a tree balanced?
- When is a heap preferable to a sorted collection?
- How are graphs represented?
- How do directed, undirected, weighted, and unweighted graphs differ?
- When does breadth-first search find a shortest path?
- When should Dijkstra's algorithm be used?
- What is a minimum spanning tree?
- What is a trie, and when is it useful?

### Correctness and Testing

- What is a loop invariant?
- How do you demonstrate that an algorithm terminates?
- How do you construct a counterexample?
- Which edge cases should be tested routinely?
- How do overflow and Unicode affect otherwise correct algorithms?
- How do you test recursive or graph algorithms?
- When should a recursive solution become iterative?
- How do you reason about duplicate and disconnected input?

### C# Implementation

- When would you choose an array, `List<T>`, or `LinkedList<T>`?
- How do `Dictionary<TKey,TValue>` and `HashSet<T>` use equality?
- How does `PriorityQueue<TElement,TPriority>` behave?
- What risks arise from deferred execution and multiple enumeration?
- When can LINQ hide undesirable complexity or allocation?
- How do value and reference semantics affect an algorithm?
- When are immutable collections useful?
- Which built-in .NET sorts are stable, and when does that matter?
- Which thread-safe collections solve common producer-consumer problems?

### Senior-Level Questions

- How do you choose an algorithm from input size and constraints?
- When should memory be traded for lower latency?
- When should work be precomputed?
- How do you process data larger than memory?
- How do skew and hot keys affect an otherwise scalable algorithm?
- How do you introduce backpressure into an algorithmic pipeline?
- When is approximation preferable to an exact result?
- When should a database, search engine, or stream processor replace custom code?
- How do you review code for algorithmic denial-of-service risk?
- How do you balance optimal complexity against clarity and maintainability?
