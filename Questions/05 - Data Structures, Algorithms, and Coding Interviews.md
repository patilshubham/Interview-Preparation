# Data Structures, Algorithms & Coding — Interview Preparation Guide

**Purpose.** A practical interview-preparation reference for learning core data structures, recognizing algorithmic patterns, solving canonical coding problems, and reasoning about correctness, complexity, runtime behavior, and production constraints. It is designed for junior through senior engineers, technical leads, and architects who may need to demonstrate both hands-on coding ability and engineering judgment.

**How this guide is organized.** The book progresses from foundations to data structures, algorithmic techniques, optimization, scale, and applied interview practice. Within a chapter, questions are grouped by the skill they assess rather than by a rigid template. Related ideas are combined only when they share one problem contract; independent tasks are separated so a candidate is never asked to solve several unrelated problems under one heading. Difficulty markers indicate expected depth, not a fixed years-of-experience threshold: [J] Junior · [M] Mid-level · [S] Senior · [L] Lead · [A] Architect.

**How to practice.** For a coding prompt, restate the input/output contract, ask only the clarifying questions that can change the solution, work a small example, describe a correct baseline, improve it when the constraints justify doing so, state the key invariant, analyze time and auxiliary space, implement, and test boundary cases. For an applied scenario, separate observed facts from assumptions, identify the binding constraint, compare credible options, and define how you would verify the result. Do not memorize a named technique without understanding its preconditions.

**Mock-interview mode.** Hide the question title and difficulty label when practicing cold. Ask a partner to read only the problem statement or scenario. Do not request hints immediately; first explain your assumptions, attempt a solution, and use follow-ups only after you have committed to an approach. In self-study mode, use the topic labels as a navigation aid.

**Question formats.** Conceptual prompts test explanation and trade-off reasoning. Coding prompts state a concrete task and expected result. Code-review exercises ask you to inspect behavior rather than guess what the author intended. Scenarios describe an observable symptom or meaningful constraint, then ask one direct question. No separate `Question:` label is used because it adds no information. A scenario label appears only when context materially helps assess judgment; straightforward coding problems are not dressed up as stories.

**Difficulty and follow-ups.** A [J] question should be answerable with core concepts. [M] adds implementation and common edge cases. [S] expects invariants, trade-offs, debugging, or non-trivial constraints. [L] emphasizes workload, operational impact, and design choices. [A] emphasizes system-wide constraints, measurable outcomes, and when to change the computational model. Follow-up bullets are optional interviewer probes, not mandatory sub-questions. A topic may have several coding problems or scenarios when they test distinct skills; the guide does not impose one scenario per chapter.

**Scope note.** The coding exercises include concise restatements of widely used public interview-preparation problems. They are representative practice prompts, not claims that a particular company used the exact wording in a private interview. See the reference collections in the appendix for further practice.

## Contents

**Part I — Foundations & Core Data Structures**

1. [Complexity & Problem-Solving Workflow](#1-complexity--problem-solving-workflow)
2. [Arrays, Strings & Unicode](#2-arrays-strings--unicode)
3. [Hash-Based Collections](#3-hash-based-collections)
4. [Linked Lists](#4-linked-lists)
5. [Stacks & Queues](#5-stacks--queues)

**Part II — Core Algorithmic Techniques**

6. [Searching](#6-searching)
7. [Sorting](#7-sorting)
8. [Recursion & Backtracking](#8-recursion--backtracking)
9. [Math & Numerical Reasoning](#9-math--numerical-reasoning)
10. [Two Pointers, Sliding Window & Prefix Techniques](#10-two-pointers-sliding-window--prefix-techniques)
11. [Intervals](#11-intervals)

**Part III — Nonlinear Structures & Optimization**

12. [Trees](#12-trees)
13. [Heaps & Priority Queues](#13-heaps--priority-queues)
14. [Graphs & Topological Ordering](#14-graphs--topological-ordering)
15. [Greedy & Dynamic Programming](#15-greedy--dynamic-programming)
16. [Union-Find, Tries & Monotonic Structures](#16-union-find-tries--monotonic-structures)

**Part IV — Scale, Concurrency & C# Runtime**

17. [Streaming, External Data & Large-Scale Processing](#17-streaming-external-data--large-scale-processing)
18. [Concurrency-Aware Structures](#18-concurrency-aware-structures)
19. [Performance-Aware C# & Boundary Safety](#19-performance-aware-c--boundary-safety)

**Part V — Canonical Coding Practice**

20. [Arrays, Hashing & Prefix Techniques — Coding Drills](#20-arrays-hashing--prefix-techniques--coding-drills)
21. [Strings, Two Pointers & Sliding Windows — Coding Drills](#21-strings-two-pointers--sliding-windows--coding-drills)
22. [Linked Lists, Stacks & Queues — Coding Drills](#22-linked-lists-stacks--queues--coding-drills)
23. [Searching, Sorting & Intervals — Coding Drills](#23-searching-sorting--intervals--coding-drills)
24. [Trees, Heaps, Graphs & Prefix Structures — Coding Drills](#24-trees-heaps-graphs--prefix-structures--coding-drills)
25. [Backtracking, Greedy & Dynamic Programming — Coding Drills](#25-backtracking-greedy--dynamic-programming--coding-drills)
26. [Streaming & Stateful Data Structures — Coding Drills](#26-streaming--stateful-data-structures--coding-drills)

**Part VI — Applied Interview Practice**

27. [Code Reading & Debugging](#27-code-reading--debugging)
28. [Scenario-Based Interviews](#28-scenario-based-interviews)

**Appendix**

- [Sources and Further Practice](#appendix-a--sources-and-further-practice)

**Quick navigation by technique**

- **Complexity, invariants and correctness:** Chapter 1
- **Arrays, strings, hashing and Unicode:** Chapters 2–3; coding drills in Chapters 20–21
- **Linked lists, stacks, queues and cache structures:** Chapters 4–5 and 22
- **Binary search, sorting, two pointers and intervals:** Chapters 6–7 and 10–11; coding drills in Chapter 23
- **Trees, heaps, graphs, tries and connectivity:** Chapters 12–14 and 16; coding drills in Chapter 24
- **Backtracking, greedy methods and dynamic programming:** Chapters 8 and 15; coding drills in Chapter 25
- **Streaming, stateful structures and concurrency:** Chapters 17–18 and 26
- **C# runtime, memory and boundary safety:** Chapter 19
- **Inspecting flawed implementations and production trade-offs:** Chapters 27–28

---

## Part I — Foundations & Core Data Structures

### 1. Complexity & Problem-Solving Workflow

#### Complexity Fundamentals

**Q1.1 [J] — Big O and Asymptotic Bounds**

**What does Big O describe, and how do upper, lower, and tight asymptotic bounds differ?**
- Why is Big O often used to discuss an algorithm's worst-case growth, even though Big O itself is an upper-bound notation?
- Give examples of constant, logarithmic, linear, linearithmic, quadratic, and exponential growth.

**Q1.2 [J] — Time vs. Space Complexity**

**How do you analyze an algorithm's time and space complexity?**
- Distinguish auxiliary space from the space occupied by the input and output.
- Give an example where spending extra memory reduces execution time, and explain when the trade-off is worthwhile.

**Q1.3 [J–M] — Amortized vs. Average Complexity**

**What is amortized complexity, and how does it differ from expected or average-case complexity?**
- Explain dynamic-array growth as an example of an amortized bound.
- What sequence of operations does an amortized guarantee cover?

**Q1.4 [M] — Defining Input Size**

**How do you define `n` when analyzing a problem with multiple independent input dimensions?**
- Express complexity in terms of separate sizes, such as `n` records and `m` queries.
- How can hiding a second dimension make a complexity claim misleading?

**Q1.5 [M] — Loop Invariants and Correctness**

**What is a loop invariant, and how do you use it to reason about an algorithm's correctness?**
- Explain initialization, preservation, and termination.
- Which invariant would you state for binary search or a two-pointer algorithm?

#### Reasoning About Algorithms

**Q1.6 [S] — Recursive Complexity**

**How do you derive time and space complexity for a recursive algorithm?**
- Discuss recurrence relations, recursion depth, and work performed per call.
- How do memoization and repeated overlapping subproblems change the analysis?
- Use naive Fibonacci as a counterexample to assuming that a short recursive function is efficient.

**Q1.7 [S] — Beyond Big O**

**Which important runtime costs are not captured by asymptotic complexity alone?**
- Consider allocation and garbage collection, cache locality, branch prediction, I/O, synchronization, and constant factors.
- How would you use profiling and representative workloads to decide whether a theoretically better algorithm is actually faster?

**Q1.8 [S] — Adversarial Cases and Counterexamples**

**How do you challenge an algorithm's correctness or complexity claim with a counterexample?**
- Start with empty, singleton, duplicate-heavy, sorted, reverse-sorted, boundary, overflow, and worst-case-shaped inputs where relevant.
- How do property-based testing and differential testing help?

**Q1.9 [L] — Complexity Budgets in Production**

**How would you define and enforce a complexity budget for a latency- or resource-critical path?**
- Relate input limits to worst-case work, memory, concurrency, and service-level objectives.
- What evidence would show the budget is respected in production and under hostile input?

---

### 2. Arrays, Strings & Unicode

#### Arrays and Array Algorithms

**Q2.1 [J] — Choosing a Collection**

**How do arrays, `List<T>`, and `LinkedList<T>` differ in C#, and which workload characteristics would justify each choice?**
- Compare index access, insertion/removal, contiguous storage, allocation, and cache locality.
- Why is a linked list not automatically faster for frequent insertions if the node must first be found?

**Q2.2 [J–M] — Array Operation Costs**

**What are the costs of reading, updating, inserting, and removing elements in an array or dynamic array?**
- Distinguish amortized append from insertion in the middle.
- What happens when a dynamic array must grow its backing storage?

**Q2.3 [M] — Reverse an Array In Place**

**Given an array, reverse its elements in place without allocating another array.**
- State the invariant maintained by the two-pointer approach.
- How would you test empty, singleton, odd-length, and even-length arrays?

**Q2.4 [M] — Rotate an Array**

**Given an array and an integer `k`, rotate the array by `k` positions according to a clearly stated direction.**
- Compare a temporary-buffer approach with an in-place approach.
- How should negative `k` and `k` larger than the array length be handled if the API permits them?

**Q2.5 [M] — Maximum Subarray Sum**

**How would you find the maximum-sum contiguous subarray?**
- Compare brute force with Kadane's algorithm and state each complexity.
- What must the implementation return when every value is negative?
- If the subarray itself is required, how would you track its boundaries?

**Q2.6 [S] — First Missing Positive**

**Given an unsorted integer array, how would you find the smallest missing positive integer in O(n) time and O(1) auxiliary space?**
- State the placement or marking invariant used by the algorithm.
- How do negatives, duplicates, values larger than the array length, and an empty input affect the implementation?

#### String Algorithms

**Q2.7 [S] — Longest Substring Without Repetition**

**How would you find the longest substring containing no repeated text units?**
- Explain the sliding-window invariant and the role of the last-seen index or frequency map.
- Clarify whether “character” means UTF-16 code unit, Unicode scalar value, or grapheme cluster; how does that affect correctness and complexity?

**Q2.8 [M–S] — Anagrams and Character Frequency**

**How would you determine whether two strings are anagrams under a defined text-comparison policy?**
- Compare sorting with frequency counting.
- Define case sensitivity, normalization, culture, and whether spaces or punctuation count.
- How would the design change for a one-pass stream or a character domain too large for a fixed-size counter array?

**Q2.9 [S] — Substring Search**

**How would you implement substring search, and when would you choose a linear-time algorithm such as KMP or a hash-based approach over a straightforward scan?**
- State the worst-case complexity and auxiliary-space cost of each candidate.
- What must be considered about collisions and verification in Rabin–Karp?

**Q2.10 [S] — `Span<T>` for Text Processing**

**When can `Span<T>` or `ReadOnlySpan<T>` improve a string-heavy algorithm in C#?**
- Discuss slicing without copying, lifetime and ref-struct restrictions, and APIs that accept spans.
- When would clarity or the need to retain data make ordinary strings preferable?

#### Unicode and Large Inputs

**Q2.11 [S] — Unicode Text Semantics**

**Why can iterating a C# string one `char` at a time produce incorrect results for some user-visible text?**
- Explain UTF-16 code units, surrogate pairs, Unicode scalar values, combining marks, and grapheme clusters.
- Which Unicode normalization and comparison rules should be explicit in the requirement?

**Q2.12 [L] (Scenario) — Processing a File Larger Than Memory**

**Scenario:** A newline-delimited file is about 100 GB, and each record must be normalized and deduplicated without loading the full file into memory.

**How would you design the processing pipeline under explicit memory, throughput, and correctness constraints?**
- Would you use streaming, bounded batches, partitioning, external sorting, or an on-disk index?
- How would you preserve order if required and parallelize safely?
- What happens after malformed input, cancellation, or a partial failure?

---

### 3. Hash-Based Collections

#### Hashing Contracts and Behavior

**Q3.1 [J] — Hash Tables**

**How does a hash table support lookup, and why is O(1) lookup an average-case rather than an unconditional guarantee?**
- Explain hashing, buckets, collisions, and worst-case degradation.

**Q3.2 [J] — Dictionary vs. HashSet**

**When would you use `Dictionary<TKey,TValue>` versus `HashSet<T>`?**
- Compare key-to-value lookup with membership and uniqueness checks.
- What role do equality comparers play?

**Q3.3 [M] — Equality and Hash-Code Contracts**

**What must a type's equality implementation and `GetHashCode()` satisfy when the type is used as a key?**
- What relationship must hold between equality and hash codes, and are unequal values required to have different hash codes?
- What can fail if equality or the hash code changes while a key is stored in a hash-based collection?
- Why should custom types generally provide a comparer aligned with their equality semantics?

**Q3.4 [S] — Mutable Keys**

**A dictionary contains a key, but lookup fails after one of its properties changes. What may have happened, and how would you prevent the defect?**
- Explain how mutation of equality-relevant state can make an entry unreachable through normal lookup.
- How would you confirm the cause from a minimal reproduction or production diagnostics?
- Prefer immutable key types or stable key projections where possible.

**Q3.5 [S] — Hash Randomization and Persistence**

**Why must you not treat a runtime hash code as a durable identifier or serialized value?**
- Distinguish a process/runtime hash from a stable application-defined digest.
- How would you generate a stable identifier when data must be compared across processes or persisted?

#### Collection Selection and Algorithms

**Q3.6 [S] — First Non-Repeating Item**

**How would you find the first non-repeating character in a string?**
- Compare a frequency pass followed by an order-preserving scan with an ordered one-pass streaming design.
- What must change if the source can only be read once and memory is bounded?

**Q3.7 [S] — Two Sum and Pair Search**

**How would you find a pair whose values sum to a target?**
- Compare a hash-based O(n)-expected-time approach with a two-pointer approach on sorted input.
- Clarify whether the result needs values, indices, all pairs, or unique pairs.
- Consider arithmetic overflow and duplicate values.

**Q3.8 [S] — Preserving Insertion Order**

**How would you group or deduplicate items by key while preserving first-seen order?**
- Explain why observable ordering should rely on a data structure or explicit sequence contract, not on undocumented implementation behavior.
- What are the memory and lookup trade-offs?

---

### 4. Linked Lists

#### Core Operations

**Q4.1 [J] — Singly vs. Doubly Linked Lists**

**How do singly and doubly linked lists differ, and which operations can each perform efficiently?**
- Include the requirement to already have a node reference for constant-time insertion or removal.
- Discuss per-node memory and locality costs compared with arrays.

**Q4.2 [M] — Reversing a Linked List**

**How would you reverse a singly linked list iteratively and recursively?**
- State time and auxiliary-space complexity, including recursive call-stack space.
- What null and one-node cases must be handled?

**Q4.3 [M] — Cycle Detection**

**How would you detect a linked-list cycle, and how do Floyd's algorithm and a `HashSet<Node>` approach compare?**
- Explain time and space costs.
- What assumptions about node identity/equality does the set-based approach require?

**Q4.4 [S] — Find the Entry Point of a Cycle**

**Given the head of a singly linked list, return the node where a cycle begins, or report that no cycle exists.**
- Explain why the two-pointer method can locate the entry after detecting a collision.
- What should the API return for an empty list or an acyclic list?

**Q4.5 [S] — Find the Middle Node**

**Given the head of a singly linked list, return its middle node using one traversal and O(1) auxiliary space.**
- Define which middle node should be returned when the list has an even number of nodes.
- How do the fast and slow pointers advance to meet that contract?

**Q4.6 [S] — Merging Sorted Lists**

**How would you merge two sorted linked lists, and how would the strategy scale to `k` sorted lists?**
- Compare pairwise merging with a min-heap approach.
- State complexity in terms of the total number of nodes and `k`.

**Q4.7 [S] — Removing the Nth Node from the End**

**How would you remove the nth node from the end in one traversal?**
- Explain the lead/lag pointer gap and use of a sentinel node.
- Define behavior when `n` is invalid or exceeds the list length.

#### Composite Data Structures

**Q4.8 [S] (Scenario) — LRU Cache**

**Scenario:** A cache must provide O(1)-expected lookup and update, while evicting the least recently used item at capacity.

**Which structures would you combine, and what invariants must they maintain?**
- Explain the dictionary-plus-doubly-linked-list design and the cost of `Get`, `Put`, and eviction.
- What behavior is required for zero capacity, updating an existing key, and a miss?
- How would thread safety, expiration, and a configurable eviction policy change the design?

---

### 5. Stacks & Queues

#### Stack and Queue Fundamentals

**Q5.1 [J] — Stack vs. Queue**

**How do a stack and a queue differ, and which problems naturally fit each access order?**
- Give examples involving parsing, traversal, buffering, and scheduling.

**Q5.2 [J–M] — Balanced Brackets**

**Given a string containing bracket characters, determine whether every opening bracket is correctly closed in the correct order.**
- How does the solution change when there are several bracket types or non-bracket characters?
- What should happen when a closing bracket appears before any opening bracket?

**Q5.3 [M] — Evaluate a Postfix Expression**

**Given a postfix arithmetic expression, compute its result using a stack. State whether valid input is guaranteed.**
- How should operand order be handled for subtraction and division?
- How would you handle malformed input, division by zero, and numeric overflow?

**Q5.4 [S] — Evaluate an Infix Expression**

**Given an arithmetic expression containing parentheses and supported operators, evaluate it according to a stated precedence and associativity table.**
- Would you use operator and operand stacks, convert to postfix first, or use a parser?
- How should unary operators, whitespace, malformed expressions, and division by zero be handled?

**Q5.5 [M] — Queue Using Two Stacks**

**How can two stacks implement a FIFO queue, and what is the amortized cost of each operation?**
- What transfer rule prevents repeated movement of the same element, and what amortized cost follows from that rule?

**Q5.6 [M] — Stack with Constant-Time Minimum**

**How would you design a stack that returns its minimum in O(1) time?**
- Compare an auxiliary minimum stack with storing additional state per entry.
- What happens when duplicate minimum values are pushed and popped?

#### Queue Capacity and Overload

**Q5.7 [S] (Scenario) — Bounded Producer–Consumer Queue**

**Scenario:** Producers can outpace consumers during spikes, and the queue must not grow without bound.

**How would you choose behavior when capacity is reached?**
- Compare waiting/backpressure, rejecting new work, dropping or coalescing work, and durable buffering.
- How would cancellation, fairness, overload metrics, and recovery be handled?

---

## Part II — Core Algorithmic Techniques

### 6. Searching

#### Binary Search and Variants

**Q6.1 [J] — Linear vs. Binary Search**

**How do linear and binary search differ, and what preconditions does binary search require?**
- Consider input size, sortedness, random access, and whether sorting cost is amortized over many searches.

**Q6.2 [M] — Binary Search Invariants**

**How do you state the invariant for binary search and select correct boundary updates?**
- Compare closed and half-open intervals.
- How do you guarantee progress and prevent an infinite loop at adjacent bounds?
- How do you calculate the midpoint without overflowing an integer addition?

**Q6.3 [S] — First and Last Occurrence**

**How would you find the first and last occurrence of a value in a sorted array containing duplicates?**
- How should the result represent “not found”?
- What boundary and duplicate-heavy tests would you write?

**Q6.4 [S] — Rotated Sorted Array**

**How would you search a rotated sorted array, with and without duplicates?**
- Which half can be proven sorted at each step?
- Why can duplicates degrade the worst-case complexity?

**Q6.5 [S] — Binary Search on the Answer**

**What does “binary search on the answer” mean, and when is it valid?**
- Define the monotonic feasibility predicate and explain how it is proven.
- Give a scheduling, allocation, or capacity example.

**Q6.6 [S] — Numerical Search**

**How would you compute a square root without calling a library square-root function?**
- Compare binary search with Newton's method.
- Define termination tolerance, behavior for negative inputs, and overflow-safe comparisons.

**Q6.7 [L] — Interpolation Search**

**Under what data-distribution assumptions can interpolation search outperform binary search, and what are its risks?**
- Discuss expected and worst-case complexity and whether the distribution assumption is supported by evidence.

**Q6.8 [S] (Scenario) — Non-Terminating Binary Search**

**Scenario:** A binary search sometimes loops indefinitely when the remaining interval contains only adjacent candidates.

**How would you identify the broken invariant and correct the update rules?**
- Trace a minimal failing input by hand.
- Add tests for empty arrays, a singleton, absent targets, duplicates, and both endpoints.

---

### 7. Sorting

#### Sorting Fundamentals and Algorithms

**Q7.1 [J] — Stable Sorting**

**What does sort stability guarantee, and when does it matter to callers?**
- Distinguish stability from deterministic ordering; equal keys need a tie-breaker if a repeatable total order is required.

**Q7.2 [M] — Sorting Algorithm Trade-Offs**

**Compare quicksort, merge sort, and heapsort in time complexity, auxiliary space, stability, and typical use cases.**
- Explain how a quicksort-family implementation can guard against its quadratic worst case.
- Which properties matter when sorting large objects or expensive-to-compare keys?

**Q7.3 [M] — In-Place vs. Out-of-Place Sorting**

**What does it mean for a sort to be in-place, and what does that say—and not say—about its total memory use?**
- Give examples and discuss recursion stack, temporary buffers, and mutation of caller-owned data.

**Q7.4 [S] — Nearly Sorted Input**

**Which algorithms are effective for nearly sorted data, and why can insertion sort be competitive?**
- How could you use a heap if each element is at most `k` positions from its final location?

**Q7.5 [S] — External Sorting**

**How would you sort a dataset larger than available memory?**
- Explain sorted runs, bounded-memory chunking, and k-way merge.
- How do disk I/O, fan-in, temporary storage, and failure recovery influence the design?

**Q7.6 [S] — Linear-Time Partitioning**

**How would you sort an array containing only 0s, 1s, and 2s in one pass?**
- Explain the Dutch National Flag invariant and boundary handling.

**Q7.7 [S] — .NET Sorting APIs**

**How do the stability guarantees of common .NET sorting APIs affect implementation choices?**
- Compare `Array.Sort`/`List<T>.Sort` with LINQ `OrderBy` when stability matters.
- When should a custom `IComparer<T>` or explicit secondary key be used?

**Q7.8 [S] — Multi-Key Sorting**

**How would you sort by multiple keys, and when might counting or radix-style sorting be preferable to comparison sorting?**
- State the assumptions about key ranges and types required by non-comparison sorts.

**Q7.9 [L] (Scenario) — Distributed Sort**

**Scenario:** Ten billion records must be sorted across a cluster while meeting a defined completion time and output-order requirement.

**How would you partition, sort locally, and merge or range-partition the output?**
- How would you detect and mitigate skew, and keep partition boundaries correct?
- Compare network shuffle cost, centralized sorting, and parallelism overhead.

**Q7.10 [S] (Scenario) — Equal-Key Order Changes**

**Scenario:** Report rows with equal sort keys appear in a different order after an implementation change.

**How would you determine whether stability was assumed and choose a reliable ordering contract?**
- Would a stable sort alone be sufficient, or is an explicit tie-breaker required?
- What regression test would capture the intended behavior?

---
### 8. Recursion & Backtracking

#### Recursion Fundamentals

**Q8.1 [J] — Base Cases and Progress**

**What makes a recursive function terminate, and what can happen when its base case or progress condition is wrong?**
- Explain how each recursive call moves toward a base case.
- Which smallest inputs would you trace by hand?

**Q8.2 [M] — Recursive vs. Iterative Algorithms**

**How would you compute a factorial recursively and iteratively, and how would you choose between the two implementations?**
- Compare time, auxiliary space, readability, overflow behavior, and maximum safe input.

**Q8.3 [M–S] — Call-Stack Cost and Tail Calls**

**What is stored during a recursive call, and how does call depth affect space use and reliability?**
- Distinguish recursion depth from total number of calls.
- C# does not guarantee that tail-recursive code will be optimized into a loop; how should that affect deep-recursion decisions?

**Q8.4 [S] — Backtracking and Pruning**

**How does backtracking explore a search space, and how can pruning reduce work without eliminating valid solutions?**
- Identify the decision state, available choices, constraints, and undo step.
- How does pruning differ from memoization?

**Q8.5 [L] — Recursive Space Analysis**

**How do you analyze stack and heap space for recursive or mutually recursive algorithms?**
- Include maximum call depth, state retained per frame, intermediate allocations, and memoization tables.
- When is an explicit stack or queue preferable?

#### Canonical Backtracking Problems

**Q8.6 [S] — Generate All Permutations**

Given `n` distinct values, return every possible ordering. The output must contain all permutations exactly once.
- Compare in-place swapping with a used-index array.
- What are the output-sensitive time and space costs, and what changes when input values are repeated?

**Q8.7 [S] — Generate All Subsets**

Given a set of `n` distinct values, return every subset, including the empty subset and the full set. For empty input, return a collection containing the empty subset.
- Compare include/exclude recursion with iterative bitmask enumeration.
- Why must the output size be included in the complexity analysis?

**Q8.8 [S] — N-Queens**

Place `n` queens on an `n × n` chessboard so that no two attack each other. Return one solution, all solutions, or a defined no-solution result according to the contract.
- What state supports fast column and diagonal checks?
- Which pruning and variable-ordering choices reduce search?

**Q8.9 [S] — Sudoku Solver**

Given a partially filled Sudoku board, fill the empty cells so every row, column, and required subgrid satisfies the rules, or report that no solution exists.
- How would you validate the initial board before searching?
- How can candidate sets or bit masks reduce repeated constraint checks?
- What changes if the task is to determine uniqueness or enumerate all solutions?

**Q8.10 [S] — Generate Valid Parentheses**

Given `n` pairs of parentheses, generate every well-formed sequence.
- Under what conditions may an opening or closing parenthesis be added?
- What is the output size, and why can it dominate total runtime?

**Q8.11 [S] — Combinations Summing to a Target**

Enumerate unique combinations whose values sum to a target. State whether each candidate may be reused, whether order matters, and whether negative or zero values are allowed.
- How can the recursion avoid generating the same combination in a different order?
- Which common pruning rules stop being valid when negative values are permitted?

**Q8.12 [S] — Word Search on a Grid**

Given a character board and a word, determine whether the word can be formed by moving horizontally or vertically to adjacent cells without reusing a cell in the same path.
- How will visited state be marked and restored when a branch fails?
- Which safe pruning checks can reduce search work?

#### Robust Traversal

**Q8.13 [S] (Scenario) — Deep User-Controlled Tree**

**Scenario:** A recursive traversal of externally supplied tree-shaped data causes stack overflow in production. Some valid inputs are deeply nested, and the service must continue processing other requests.

**How would you redesign traversal and bound resource use without rejecting ordinary valid inputs unnecessarily?**
- Describe an iterative traversal and the memory it still requires.
- Which depth, node-count, cancellation, and time limits are appropriate?
- How would you test deeply nested, malformed, and oversized input?

### 9. Math & Numerical Reasoning

#### Integer and Numeric Safety

**Q9.1 [J–M] — Integer Overflow**

**What is integer overflow, under what C# arithmetic contexts can it occur, and how can it invalidate an otherwise correct algorithm?**
- Explain checked versus unchecked arithmetic and when explicit `checked` operations are appropriate.
- How would you guard an addition or multiplication before performing it?

**Q9.2 [M] — Greatest Common Divisor**

**How would you compute the greatest common divisor using the Euclidean algorithm?**
- State the complexity and handle zero and negative inputs according to an explicit contract.

**Q9.3 [M] — Modular Arithmetic**

**What is modular arithmetic, and which implementation details commonly cause bugs?**
- Consider negative remainders, multiplication overflow, exponentiation, and normalization of results.

**Q9.4 [S] — Fast Exponentiation**

**How would you compute `a^b` efficiently, and how does modular exponentiation change the implementation?**
- Explain exponentiation by squaring and its O(log b) multiplication count for non-negative `b`.
- Define behavior for negative exponents, zero, overflow, and large integer domains.

**Q9.5 [M–S] — Power of Two**

**How would you determine whether an integer is a power of two using bitwise operations?**
- Why must zero and negative values be handled explicitly?
- What representation assumptions are you making about the integer type?

**Q9.6 [S] — Counting Set Bits**

**How would you count the set bits in an integer, and when would each approach be useful?**
- Compare a bit-by-bit scan, Brian Kernighan's algorithm, and available runtime intrinsics.
- How do signed values and fixed-width representations affect the contract?

**Q9.7 [S] — Integer Palindrome Without String Conversion**

**Determine whether an integer reads the same forward and backward without converting it to a string.**
- How do you handle negative values and avoid overflow while reversing digits?
- Can the algorithm reverse only part of the number, and what invariant justifies that?

**Q9.8 [S] — Sentinel Values in Numeric Algorithms**

**When are sentinel values useful, and when can they make an algorithm incorrect or unsafe?**
- Consider legitimate inputs colliding with a sentinel and overflow when a sentinel represents infinity.
- When would an explicit result type or validity flag be clearer?

#### Floating Point and Financial Calculations

**Q9.9 [M–S] — Floating-Point Equality**

**Why can exact equality be unsuitable for computed floating-point values, and how should the comparison rule be selected?**
- Discuss absolute and relative tolerances and why one universal epsilon is usually wrong.
- Account for `NaN`, infinities, numeric scale, and domain-specific tolerance.

**Q9.10 [S] — Financial Precision**

**How would you represent and calculate financial values without unacceptable rounding errors?**
- When is `decimal` appropriate, and what does it not solve automatically?
- Where should scale, rounding mode, and the point at which rounding occurs be specified?

**Q9.11 [S] (Scenario) — Negative Identifier Arithmetic**

**Scenario:** A calculation over large identifiers occasionally produces a negative result, although the inputs are non-negative.

**How would you determine whether overflow, an invalid conversion, or an incorrect intermediate type caused the result, then prevent recurrence?**
- Reproduce with boundary values and inspect every intermediate operation.
- Which wider or checked representation matches the domain, and what if the exact result cannot fit in the selected type?

### 10. Two Pointers, Sliding Window & Prefix Techniques

#### Core Patterns

**Q10.1 [M] — Two Pointers vs. Sliding Window**

**How do two-pointer algorithms and sliding-window algorithms differ, and what properties make them valid?**
- Explain how sorted order, monotonicity, and the problem's constraint determine whether a pointer can move without revisiting previous choices.

**Q10.2 [M] — Prefix Sums and Range Queries**

**How do prefix sums support multiple range-sum queries over a static array?**
- State preprocessing and per-query costs.
- What changes when prefix sums can overflow or array values are updated?

**Q10.3 [S] — Difference Arrays**

**Given a set of range updates to an array, how can a difference array reduce the cost of applying the updates before reconstructing the final values?**
- What are the preprocessing, update, and reconstruction costs?
- What changes when updates arrive online and results must be queried between updates?

**Q10.4 [S] — Prefix-Sum Frequency Maps**

**How can a map of cumulative-sum frequencies count the number of contiguous subarrays whose sum equals a target?**
- Why must the initial zero-prefix be represented?
- Why does this method still work when array values can be negative, while many ordinary sliding-window rules do not?

#### Common Problems

**Q10.5 [S] — Pair Sum in Sorted and Unsorted Input**

**How would you find a pair that sums to a target in sorted input and in unsorted input?**
- Compare two pointers with a hash-based approach.
- Clarify whether indices, all pairs, and distinct values are required; consider overflow in the sum.

**Q10.6 [S] — In-Place Deduplication**

**How would you remove duplicates from a sorted array in place?**
- State the write-pointer invariant and what the returned length means.

**Q10.7 [S] — Longest Substring with at Most K Distinct Values**

**How would you find the longest substring containing at most `k` distinct characters or text units?**
- State what the frequency map represents and when the left boundary must advance.
- Define Unicode semantics and behavior for `k <= 0`.

**Q10.8 [S] — Minimum Window Substring**

**How would you find the smallest window containing all required characters from a target string, including required multiplicities?**
- What does it mean for the window to be valid, and when can it be shrunk?
- How would you test empty targets, repeated characters, and no-solution inputs?

**Q10.9 [S] — Product Except Self**

**How would you compute the product of all array elements except the current one without using division?**
- Explain prefix and suffix products and the zero-value cases.
- What can overflow, and how could you reduce auxiliary space?

**Q10.10 [S] — Counting Subarrays with a Target Sum**

**How would you count contiguous subarrays whose sum equals a target?**
- Explain the prefix-sum frequency-map technique.
- Why does the usual sliding-window solution fail when negative values are allowed?
- Consider overflow and the initial count for a zero-length prefix.

**Q10.11 [L] — Range Queries with Updates**

**Which structures support range queries when array values also change?**
- Compare a Fenwick tree, segment tree, difference array, and periodic rebuilding by query/update frequency and supported operations.

**Q10.12 [L] (Scenario) — Processing an Unbounded Stream**

**Scenario:** Events arrive continuously, and the full input cannot be stored or revisited.

**How would you adapt the algorithm to bounded memory and streaming constraints?**
- Which outputs can be computed exactly with fixed memory, and which need retained state or approximation?
- How do event order, late arrivals, duplicates, and checkpointing affect correctness?

---

### 11. Intervals

#### Interval Semantics and Algorithms

**Q11.1 [M] — Overlap Rules**

**How do you determine whether two intervals overlap?**
- Define whether intervals are closed, open, or half-open; endpoint equality can change the result.
- How should invalid or zero-length intervals be treated?

**Q11.2 [M] — Merge Intervals**

**How would you merge overlapping intervals, and what is the complexity?**
- Explain sorting by start point and the invariant for the end of the current merged interval.
- State whether touching endpoints count as overlapping.

**Q11.3 [S] — Maximum Concurrent Intervals**

**How would you find the maximum number of intervals active at the same time?**
- Compare a sweep-line event list with a min-heap.
- How should simultaneous start and end events be ordered for the selected interval convention?

**Q11.4 [S] — Maximum Non-Overlapping Set**

**How would you select the largest number of mutually non-overlapping intervals?**
- Explain the earliest-finish-time greedy strategy and the condition under which it is valid.
- Distinguish maximizing the number selected from maximizing total weight or value.

**Q11.5 [S] — Insert an Interval**

**How would you insert one interval into an already sorted list of non-overlapping intervals?**
- Aim for linear time if the existing list is sorted and non-overlapping.
- What edge cases arise at the beginning, end, and exact boundaries?

**Q11.6 [S] — Minimum Meeting Rooms**

**Given meeting intervals, return the minimum number of rooms needed so that no overlapping meetings share a room.**
- Compare a min-heap of end times with a sweep-line algorithm.
- State whether an interval ending at time `t` releases a room for a meeting starting at `t`.

**Q11.7 [S] — Common Free Time Across Calendars**

**Given multiple employees' sorted, non-overlapping schedules, find the finite intervals during a defined workday when everyone is free.**
- How would you merge the schedules without flattening every event unnecessarily?
- What additional semantics are required for time zones, daylight-saving changes, and open-ended events?

---

## Part III — Nonlinear Structures & Optimization

### 12. Trees

#### Tree Properties and Traversal

**Q12.1 [J] — Binary Tree vs. BST**

**What is a binary tree, and what additional ordering invariant defines a binary search tree?**
- Define height and node depth and state the convention for an empty tree.

**Q12.2 [M] — Tree Traversals**

**How do in-order, pre-order, post-order, and level-order traversals differ, and when is each useful?**
- Compare recursive traversal with an explicit stack or queue.
- What changes for a highly skewed tree?

**Q12.3 [M–S] — BST Search Complexity**

**What is the complexity of searching a BST, and why can it degrade to O(n)?**
- Explain how balancing changes worst-case height.
- When is a sorted array or a balanced library collection a better fit?

#### Tree Algorithms

**Q12.4 [S] — Balanced Tree Check**

**How would you check whether a binary tree is height-balanced?**
- Compare a repeated-height approach with a bottom-up approach that returns height or a failure sentinel.
- State time and space complexity for balanced and skewed trees.

**Q12.5 [S] — Lowest Common Ancestor**

**How would you find the lowest common ancestor of two nodes?**
- Compare BST-specific ordering with a general binary-tree traversal.
- Clarify whether both target nodes are guaranteed to exist and whether parent pointers are available.

**Q12.6 [S] — Validate a BST**

**How would you validate that a binary tree obeys BST ordering throughout the entire tree?**
- Why is comparing a node only with its immediate children insufficient?
- Use lower/upper bounds or in-order ordering, and define duplicate-key policy without overflowing boundary arithmetic.

**Q12.7 [S] — Serialize and Deserialize a Tree**

**How would you serialize a binary tree so that it can be reconstructed unambiguously?**
- Compare preorder with null markers, level-order, and compact domain-specific representations.
- How would the format be versioned and protected against malformed or oversized input?

**Q12.8 [S] — Binary Tree Diameter**

**Given a binary tree, compute the number of edges (or, if specified, nodes) on its longest path between any two nodes.**
- How can one traversal compute subtree heights while updating the best diameter?
- Clarify the return value for an empty tree and the units used for the diameter.

**Q12.9 [M] — Invert a Binary Tree**

**Given a binary tree, swap the left and right subtrees at every node.**
- Implement an iterative or recursive traversal.
- What happens to complexity and stack usage on a highly skewed tree?

**Q12.10 [S] — Kth Smallest in a BST**

**How would you find the kth smallest element in a BST?**
- Explain iterative in-order traversal and its auxiliary space.
- How could subtree-size metadata support repeated order-statistic queries, and what update cost would that introduce?

**Q12.11 [S] — Compare Two Trees**

**Determine whether two binary trees have the same structure and equal corresponding node values.**
- How should null children be treated?
- What changes if values require a custom equality comparer?

**Q12.12 [S] — Build a Balanced BST from a Sorted Array**

**Given a sorted array of distinct values, build a height-balanced binary search tree.**
- Which element should be selected at each recursive step, and what is the time complexity?
- How would duplicate values change the tree's ordering policy?

**Q12.13 [L] — Tree Storage in a Database**

**How would you model hierarchical data in a relational database for the expected read and update patterns?**
- Compare adjacency lists, closure tables, materialized paths, and nested-set approaches.
- Which approach fits frequent subtree queries, frequent moves, or very deep hierarchies?

---

### 13. Heaps & Priority Queues

#### Heap Fundamentals

**Q13.1 [J] — Heap vs. BST**

**What invariant does a binary heap maintain, and how does it differ from a binary search tree?**
- Explain why a heap supports efficient access to its root but not general ordered lookup.

**Q13.2 [M] — Heap Operation Costs**

**What are the typical costs of heap insertion, peek, removal of the root, and building a heap from an array?**
- Distinguish O(n) heap construction from inserting all `n` items one at a time.

**Q13.3 [S] — Heap vs. Sorted Collection**

**When is a heap better than a fully sorted collection?**
- Compare priority access, ordered iteration, deleting arbitrary elements, and range queries.

#### Top-K and Streaming Problems

**Q13.4 [M–S] — K Largest Elements**

**How would you find the `k` largest elements in an array?**
- Compare sorting, a size-`k` min-heap, and selection/quickselect where order requirements differ.
- State complexity in terms of both `n` and `k`.

**Q13.5 [S] — Running Median**

**How would you maintain the median as numbers arrive one at a time?**
- Explain the two-heap invariant and the costs of insertion and querying the median.
- How do duplicates, even counts, and numeric overflow affect the result calculation?

**Q13.6 [S] — Merge K Sorted Streams**

**How would you merge `k` sorted lists or streams without materializing every input?**
- If a min-heap tracks the current head of each source, what are the time and frontier-space costs in terms of total item count `N` and source count `k`?
- What happens if one source is slow or can fail?

**Q13.7 [S] — Top-K Frequent Items**

**How would you find the `k` most frequent elements?**
- Compare full sorting, a bounded heap, and bucket-based grouping.
- How do ties, deterministic results, and frequency-count memory affect the choice?

**Q13.8 [S] — .NET `PriorityQueue<TElement,TPriority>`**

**How would you use .NET's `PriorityQueue<TElement,TPriority>` for a max-priority workload?**
- Explain that the standard queue removes the element with the lowest priority according to its comparer; how can priority ordering be inverted safely?
- Do not assume equal-priority entries are stable: how could you add an explicit sequence number as a tie-breaker?

**Q13.9 [S] (Scenario) — Persistent Job Scheduler**

**Scenario:** A scheduler must fetch all jobs due before a timestamp, preserve priority within due jobs, and recover after a process restart.

**Would a heap, sorted collection, or database index be the best primary structure?**
- Compare in-memory operation costs, range retrieval, update/cancellation needs, durability, and multi-instance coordination.
- How would you prevent two workers from claiming the same job?

---

### 14. Graphs & Topological Ordering

#### Graph Representation and Traversal

**Q14.1 [J] — Graph Fundamentals**

**How does a graph differ from a tree, and how do directed, undirected, weighted, and unweighted graphs differ?**
- What data structure would represent a sparse graph versus a dense graph?

**Q14.2 [M] — BFS vs. DFS**

**How do breadth-first search and depth-first search differ, and what problems fit each?**
- Compare shortest paths in unweighted graphs, reachability, components, cycle detection, and traversal memory.
- When is iterative traversal safer than recursion?

**Q14.3 [M] — Topological Ordering**

**What is a topological ordering, and for which graphs does it exist?**
- Explain Kahn's in-degree algorithm and DFS finishing order.
- How does the algorithm reveal a cycle when not all vertices can be ordered?

#### Core Graph Problems

**Q14.4 [S] — Shortest Paths**

**Which shortest-path algorithm would you choose for an unweighted graph, non-negative weighted graph, or graph that may contain negative edges?**
- Compare BFS, Dijkstra, and Bellman–Ford by preconditions and complexity.
- How should a reachable negative cycle affect the result?

**Q14.5 [S] — Cycle Detection**

**How would you detect cycles in directed and undirected graphs?**
- Explain DFS color/state tracking for directed graphs and parent tracking or Union-Find for undirected graphs.
- What assumptions about parallel edges and self-loops matter?

**Q14.6 [S] — Connected Components**

**Given an undirected graph, return its connected components, including isolated vertices.**
- Compare BFS/DFS with Union-Find when edges arrive incrementally.
- State the complexity in terms of vertices and edges.

**Q14.7 [S] — Clone a Graph**

**Given a node in a graph that may contain cycles, create an independent copy of every node reachable from that node and preserve every edge.**
- Why must the original-to-copy map be populated before recursively or iteratively exploring neighbors?
- How do self-loops and duplicate edges affect the implementation?

**Q14.8 [S] — Test Whether a Graph Is Bipartite**

**Determine whether an undirected graph's vertices can be colored with two colors so every edge connects different colors.**
- How would BFS/DFS coloring detect a conflict?
- What should happen for disconnected graphs, self-loops, and an empty graph?

**Q14.9 [S] — Shortest Path Through a Grid**

**Given a grid with blocked and traversable cells, find the minimum number of moves from a specified start to a destination, or report that no path exists.**
- What movement rules and path-length convention must the contract define?
- Why is BFS appropriate for equal-cost moves, and what changes when moves have different costs?
- How does multi-source BFS solve distance-to-nearest-source variants?

**Q14.10 [S] — Number of Islands**

**Given a grid of land and water, count connected land components using horizontal and vertical adjacency.**
- Compare DFS, BFS, and Union-Find.
- Can the input be mutated to mark visited cells, or must it remain unchanged?

**Q14.11 [S] — Minimum Spanning Tree**

**How do Kruskal's and Prim's algorithms find a minimum spanning tree, and when would you choose each?**
- Explain the role of Union-Find in Kruskal's algorithm.
- Clarify behavior for disconnected graphs and equal-weight edges.

**Q14.12 [S] — Strongly Connected Components**

**How would you find strongly connected components in a directed graph?**
- Compare Tarjan's and Kosaraju's algorithms at a high level.
- What does the condensed component graph tell you?

**Q14.13 [S] — Dependencies and All Valid Orders**

**How would you schedule tasks with prerequisites and determine whether the schedule is impossible?**
- Which graph algorithm can determine whether a valid order exists?
- Why can enumerating all valid orders become factorial or exponential in the number of tasks?
- What changes if dependencies are added or removed dynamically?

**Q14.14 [S] — Longest Path in a DAG**

**How would you find a longest path in a directed acyclic graph?**
- Explain topological order plus dynamic programming and how to reconstruct the path.
- Why is the general longest simple path problem not solved by the same polynomial-time technique for arbitrary graphs?

**Q14.15 [L] (Scenario) — Deployment Dependency Cycles**

**Scenario:** A deployment system needs to identify cycles across dozens of interdependent services and explain them to operators.

**How would you detect cycles and present actionable diagnostics?**
- What graph model and traversal state would you use?
- How would you return a concrete cycle rather than only “cycle exists”?
- How would you handle optional dependencies and dynamic changes?

---

### 15. Greedy & Dynamic Programming

#### Greedy Reasoning

**Q15.1 [M] — When Greedy Works**

**What makes a greedy algorithm correct, and how can you recognize when a locally optimal choice may fail?**
- Discuss the greedy-choice property and optimal substructure.
- Use a counterexample to demonstrate a plausible but incorrect greedy rule.

**Q15.2 [M] — Greedy vs. Dynamic Programming**

**How do you decide whether a problem calls for a greedy algorithm, dynamic programming, or another technique?**
- Compare the information each decision needs from the remaining problem.
- Explain how you would test a greedy conjecture before attempting a proof.

**Q15.3 [M] — Dynamic Programming Prerequisites**

**What problem properties make dynamic programming useful?**
- Explain overlapping subproblems and optimal substructure.
- Why are those properties useful clues, but not by themselves a complete design for a DP solution?

**Q15.4 [M] — Memoization vs. Tabulation**

**How do top-down memoization and bottom-up tabulation differ, and how do you choose between them?**
- Compare reachable-state work, call-stack usage, memory layout, and implementation clarity.

**Q15.5 [S] — Interval DP**

**What is interval dynamic programming, and what kinds of problems naturally fit it?**
- Explain how smaller intervals combine to solve larger intervals.
- What determines the iteration order and state complexity?

**Q15.6 [S] — State-Machine DP**

**How can DP model a problem whose legal decisions depend on a mode or state, such as holding versus not holding a stock?**
- Define the state, transitions, and base cases before optimizing memory.

**Q15.7 [S] — Interval Scheduling: Greedy vs. Weighted DP**

**Why does selecting the next interval with the earliest finish time maximize the number of non-overlapping intervals, and what changes when each interval has a value?**
- Explain the greedy proof idea for unweighted scheduling.
- Contrast it with weighted interval scheduling, which needs a predecessor relation and DP.

**Q15.8 [S] — Minimum-Coin Change**

**How would you find the fewest coins needed to make a target amount, and why can the greedy strategy fail?**
- State the DP formulation and its time and space costs.
- What assumptions about denominations and target size affect feasibility?

**Q15.9 [S] — Minimum Platforms / Concurrent Resources**

**Given arrival and departure times, how would you find the minimum number of platforms or resources required to handle all intervals?**
- Compare sorted event arrays, a sweep line, and a min-heap.
- State explicitly how equal arrival/departure times are treated.

**Q15.10 [S] — Minimum Jumps**

**How would you find the minimum number of jumps to reach the end of an array when each value bounds the next jump length?**
- Explain the linear-time greedy frontier approach when jumps are always non-negative reach limits.
- When would a DP formulation be easier to generalize?

**Q15.11 [S] — Proving Greedy Correctness**

**How would you prove a greedy algorithm correct rather than relying on examples?**
- Explain an exchange argument and how to identify the decision to exchange.
- What other proof strategies can apply?

**Q15.12 [L] — Choosing Greedy for Engineering Reasons**

**When would you choose a greedy solution over a correct DP solution?**
- Consider asymptotic cost, proof confidence, operational constraints, and whether approximation is acceptable.

#### Canonical Dynamic-Programming Problems

**Q15.13 [S] — Fibonacci and State Compression**

**How would you compute the nth Fibonacci number without exponential recursion?**
- Compare iterative state compression with matrix exponentiation.
- What numeric overflow constraints must the implementation handle?

**Q15.14 [S] — Longest Increasing Subsequence**

**How would you find the length of the longest increasing subsequence?**
- Compare the O(n²) DP with the O(n log n) tails-based method.
- Why does the tails array not necessarily represent the final subsequence itself?

**Q15.15 [S] — 0/1 Knapsack**

**How would you formulate and solve the 0/1 knapsack problem?**
- Define the state and transition, and state time/space complexity.
- Why must a one-dimensional capacity array be traversed in descending order for 0/1 choices?

**Q15.16 [S] — Longest Common Subsequence**

**How would you find the longest common subsequence of two strings?**
- Explain the DP recurrence, reconstruction, and possible space optimization.

**Q15.17 [S] — Counting Ways to Climb Stairs**

**How would you count the ways to reach step `n` when each move may advance one or two steps?**
- State the base cases and recurrence.
- How does the formulation change when allowed step sizes or obstacles vary?

**Q15.18 [S] — Edit Distance**

**How would you compute the minimum edit distance between two strings?**
- Define the operations allowed and the corresponding transitions.
- What optimizations are possible when only the distance, not the edit script, is required?

**Q15.19 [S] — Maximum Subarray as DP**

**How can Kadane’s algorithm be derived as a dynamic-programming recurrence?**
- Explain why the best subarray ending at the current index depends on the previous ending state.
- Handle all-negative input and optional boundary reconstruction.

**Q15.20 [S] — Palindrome Partitioning**

**How would you partition a string into palindromic substrings while minimizing the number of cuts?**
- Define the DP state and transition.
- How can palindrome preprocessing reduce repeated work, and what is its space cost?

**Q15.21 [S] — Counting Change vs. Minimizing Coins**

**How does a DP formulation change when the task is to count combinations that make an amount rather than minimize the number of coins?**
- Explain why loop order can change whether permutations or combinations are counted.
- How do you represent unreachable states and avoid integer overflow in counts?

**Q15.22 [S] — Word Break**

**How would you determine whether a string can be segmented into dictionary words?**
- Compare prefix DP with trie-assisted transitions for a large dictionary.
- What affects the actual complexity beyond the number of characters?

**Q15.23 [S] — Reconstructing a DP Solution**

**How would you reconstruct an actual choice sequence, not just the optimal value, from a DP computation?**
- Compare storing predecessor decisions with recomputing choices during traceback.
- What additional memory or tie-breaking rules may be required?

**Q15.24 [L] — Diagnosing Greedy vs. DP**

**What evidence would you gather to determine whether a new optimization problem admits a greedy solution or requires DP?**
- Explore exchange arguments, counterexamples, state design, and small exhaustive comparisons.

**Q15.25 [A] (Scenario) — DP Exceeds Its Resource Budget**

**Scenario:** A dynamic-programming solution is correct, but its state space has grown beyond the available memory and latency budget.

**How would you decide whether to reformulate the state, exploit sparsity, use approximation, partition the problem, or revisit the business requirement?**
- What accuracy or completeness guarantees are mandatory?
- Which workload measurements would inform the decision?

---

### 16. Union-Find, Tries & Monotonic Structures

#### Disjoint Sets and Connectivity

**Q16.1 [M] — Union-Find Operations**

**What problem does Union-Find solve, and what are the roles of `Find` and `Union`?**

**Q16.2 [M] — Path Compression and Union by Rank**

**How do path compression and union by rank or size improve Union-Find?**
- Explain why the amortized bound is near-constant, commonly expressed with the inverse Ackermann function.

**Q16.3 [S] — Union-Find Complexity**

**What are the time costs of Union-Find with both optimizations, and how does it behave without them?**
- Distinguish an amortized sequence bound from a strict per-operation worst-case claim.

**Q16.4 [S] — Cycle Detection in an Undirected Graph**

**How can Union-Find detect whether adding an edge creates a cycle in an undirected graph?**
- Compare with DFS/BFS and clarify assumptions about graph initialization.

**Q16.5 [S] — Connected Components**

**How would you count connected components using Union-Find, and when would traversal be simpler?**
- Compare the costs for a static graph and for a sequence of edge additions.

**Q16.6 [S] — Redundant Edge**

**Given a graph that was a tree before one edge was added, how would you identify the redundant edge?**

**Q16.7 [S] — Implementing Union-Find in C#**

**How would you implement Union-Find for integer IDs and, separately, for arbitrary objects?**
- Discuss dense integer indexing, equality comparers, parent-array representation, and invalid IDs.

**Q16.8 [S] — Union-Find vs. Traversal**

**When is Union-Find a better fit than BFS or DFS, and when is it the wrong tool?**
- Consider dynamic connectivity, need for actual paths, deletions, and directed graphs.

#### Prefix Search and Tries

**Q16.9 [M] — Trie Fundamentals**

**How does a trie represent prefixes, and which workloads benefit from it?**
- Compare lookup cost by key length with memory overhead and alphabet representation.

**Q16.10 [S] — Autocomplete**

**How would you design an autocomplete feature using a trie or another prefix index?**
- How would you rank results and update popular terms without traversing every descendant on each request?

**Q16.11 [S] — Prefix Enumeration**

**How would you return all terms beginning with a given prefix?**
- State complexity in terms of prefix length and number/length of returned terms.

**Q16.12 [S] — Wildcard Dictionary Search**

**How would you support dictionary queries where `.` matches any one character?**
- What is the worst-case branching behavior, and how would you limit pathological searches?

**Q16.13 [S] — Trie Memory Optimization**

**How would you reduce the memory cost of a trie storing millions of terms?**
- Consider sparse child maps, compact arrays, radix/compressed tries, and static search indexes.

**Q16.14 [S] (Scenario) — Prefix Search at Scale**

**Scenario:** A prefix-search feature must support millions of terms with predictable low latency.

**When would you use a trie, a radix tree, a database index, or a search engine?**
- How do update frequency, ranking, fuzzy matching, memory limits, and operational ownership affect the choice?

**Q16.15 [S] — Longest Common Prefix**

**How would you find the longest common prefix of a set of strings?**
- Compare a trie with sorting or a character-by-character scan, and explain when the simplest method wins.

#### Monotonic Stacks and Queues

**Q16.16 [S] — Monotonic Stack Invariant**

**What does it mean for a stack to be monotonic, and how does that invariant reduce repeated comparisons?**
- Explain the choice between strictly increasing/decreasing and non-strict variants when duplicate values occur.

**Q16.17 [S] — Next Greater Element**

**How would you use a monotonic stack to find the next greater element for every position in an array?**
- Explain when each index is pushed and popped and why each is processed O(1) times amortized.

**Q16.18 [S] — Histogram Rectangle**

**How would you derive the largest-rectangle-in-a-histogram algorithm from nearest-smaller boundaries?**
- How do sentinel processing and equal-height handling affect correctness?

**Q16.19 [S] — Monotonic Queue**

**How does a monotonic deque support queries such as a sliding-window maximum?**
- Why are elements removed from the front and back, and what guarantees O(n) total work?

**Q16.20 [S] — Sliding-Window Maximum**

**How would you find the maximum in every window of width `k`?**
- State the deque invariant, output timing, and behavior for invalid values of `k`.

**Q16.21 [S] — Sum of Subarray Minimums**

**How can a monotonic stack count the contribution of each element to the sum of all subarray minimums?**
- How should duplicate values be assigned consistently to avoid double-counting?
- What numeric type or modular arithmetic may be required for large inputs?

---

## Part IV — Scale, Concurrency & C# Runtime

### 17. Streaming, External Data & Large-Scale Processing

#### Streaming Algorithms

**Q17.1 [S] — Streaming Constraints**

**What makes an algorithm a streaming algorithm, and which constraints does it need to satisfy?**
- Distinguish one-pass input, bounded memory, latency, update rate, and whether the answer must be exact.

**Q17.2 [S] (Scenario) — Top 100 in a Stream**

**Scenario:** A stream contains far more integers than can be retained in memory, but the system must continuously report the 100 largest values.

**How would you maintain the result with bounded memory?**
- Explain the size-100 min-heap, complexity per input item, duplicate semantics, and how the result is emitted.
- When would an approximate answer be acceptable?

**Q17.3 [S] — Estimating Distinct Values**

**How would you estimate the number of distinct elements in a large stream without storing each element?**
- Explain HyperLogLog at a high level, error bounds, and mergeability.

**Q17.4 [S] — Reservoir Sampling**

**How can reservoir sampling maintain a uniform random sample of fixed size from a stream of unknown length?**
- What assumptions about randomness and stream access are required?

**Q17.5 [S] — Frequency Estimation with Bounded Memory**

**How would you estimate item frequencies when exact counters for every distinct value do not fit in memory?**
- Compare exact partition-and-aggregate approaches with approximate sketches.

**Q17.6 [S] — Heavy Hitters**

**How would you identify items that account for a significant fraction of a stream?**
- Explain the Misra–Gries algorithm and what it guarantees versus what it only estimates.

**Q17.7 [L] — Exact vs. Approximate Streaming**

**How would you decide whether an exact result or an approximation is acceptable for a streaming workload?**
- Define the error metric, confidence, impact of false positives/negatives, and verification approach.

#### Data Beyond Memory

**Q17.8 [S] — External Merge Sort**

**How would you sort a file larger than available memory?**
- Explain sorted runs, disk I/O, multiway merge, buffer sizing, and the impact of temporary storage.

**Q17.9 [S] — Deduplicating a Terabyte Dataset**

**How would you find exact duplicates in a dataset too large for memory?**
- Compare hash partitioning, external sorting, multi-pass processing, and the risk of skewed partitions.
- If approximate filtering is used, how would you ensure it cannot silently remove a unique record?

**Q17.10 [S] — Joining Large Datasets**

**How would you join two large datasets without loading both into memory?**
- Compare hash join and sort-merge join, accounting for memory budget, sorted inputs, skew, and disk I/O.

**Q17.11 [S] — Most Frequent Item at Scale**

**How would you find the most frequent element in a huge dataset?**
- Compare external aggregation, streaming summaries, and distributed map/reduce aggregation.
- How do you merge partial counts correctly?

**Q17.12 [S] — Approximate Membership for Event Deduplication**

**How can a Bloom filter help identify possible duplicate events, and why is it not a complete deduplication store?**
- Which kinds of membership errors can occur, and how do capacity, insertion, and deletion requirements affect the design?
- What correctness risk arises if a possible match causes the system to discard an event without an authoritative check?

**Q17.13 [L] — Use a Database or Search Engine?**

**When should computation be delegated to a database, search engine, or distributed processing platform instead of being implemented in application code?**
- Compare data locality, indexing, operational complexity, consistency, cost, and the limits of the chosen engine.

---

### 18. Concurrency-Aware Structures

#### Concurrent Access and Coordination

**Q18.1 [S] — Thread-Safe Collection Contracts**

**What does thread safety guarantee for a collection, and which guarantees must still be established by the caller?**
- Distinguish thread-safe individual operations from atomic multi-step workflows and snapshots.

**Q18.2 [S] — ConcurrentDictionary vs. Locking**

**When would you choose `ConcurrentDictionary<TKey,TValue>` rather than a dictionary protected by a lock?**
- Compare operation patterns, contention, compound invariants, iteration needs, and implementation simplicity.

**Q18.3 [S] — Producer–Consumer Queue**

**How would you implement a producer–consumer pipeline with bounded memory and orderly shutdown?**
- Consider `Channel<T>`, bounded capacity, full-queue behavior, cancellation, and completion.

**Q18.4 [S] (Scenario) — Duplicate Value Construction**

**Scenario:** Two threads call `GetOrAdd` for the same key, and both execute an expensive value factory even though only one value is stored.

**How would you avoid redundant construction if it is materially expensive?**
- Explain the delegate invocation semantics, `Lazy<T>` composition or keyed single-flight coordination, exception caching, and cleanup.
- Why must the value factory avoid irreversible side effects unless they are independently coordinated?

**Q18.5 [S] — Rate-Limiting Data Structures**

**Which state and data structures would you need for a token-bucket or sliding-window rate limiter?**
- Compare burst handling, clock use, memory cost, and approximate versus exact accounting.

**Q18.6 [S] (Scenario) — Global Limit Across Replicas**

**Scenario:** A rate limiter respects its limit on each application instance, but the fleet exceeds the intended global allowance.

**How would you enforce a fleet-wide limit, and what consistency/cost trade-offs would you accept?**
- Compare centralized coordination, partitioned quotas, leases, and eventual accounting.
- What happens when the coordination service is unavailable?

**Q18.7 [S] (Scenario) — Parallel Graph Traversal**

**Scenario:** A parallel graph traversal sometimes misses nodes and sometimes processes the same node multiple times.

**How would you make claiming a node atomic while preserving useful parallelism?**
- Compare a concurrent visited set, atomic state transition, partition ownership, and synchronization contention.

**Q18.8 [S] — Parallel Merge Sort**

**How would you parallelize merge sort, and when might the parallel version be slower?**
- Consider granularity, merge bottlenecks, task scheduling, allocation, and available CPU cores.

**Q18.9 [L] — Lock-Free vs. Lock-Based Structures**

**When is a lock-free structure worth the complexity over a lock-based structure?**
- Discuss contention profiles, progress guarantees, memory reclamation, ABA hazards, and the need for measurements and specialized expertise.

---

### 19. Performance-Aware C# & Boundary Safety

#### Runtime Costs and Memory Use

**Q19.1 [S] — Boxing in Algorithms**

**How can boxing introduce allocation or dispatch overhead in a data-structure-heavy C# algorithm?**
- Look at non-generic APIs, value types used through `object` or interfaces, and generic alternatives.
- How would you verify that boxing is a real bottleneck?

**Q19.2 [S] — LINQ in Hot Paths**

**When can a LINQ pipeline add allocations, delegates, iterator layers, or repeated enumeration to a hot loop?**
- Explain when a simple loop improves control or efficiency and when changing readable LINQ is unjustified.

**Q19.3 [S] — Span-Based Processing**

**When would `Span<T>` or `ReadOnlySpan<T>` improve an algorithm, and what lifetime constraints do they impose?**
- Consider slicing without copying, stack-only usage restrictions, and APIs that retain data asynchronously.

**Q19.4 [S] — ArrayPool<T> Ownership**

**When should an algorithm rent buffers from `ArrayPool<T>`, and what correctness and security rules apply when returning them?**
- Explain ownership, valid length versus array capacity, exception-safe return, and clearing sensitive data when appropriate.

**Q19.5 [S] — Recursion and Stack Usage**

**How would you decide when to replace recursion with iteration in C#?**
- Account for worst-case depth, explicit-stack memory, clarity, and the fact that tail-call optimization is not guaranteed by the C# language.

**Q19.6 [S] — Hash-Collision Costs**

**How do collisions affect hash-based collection performance, and which parts of the issue can application code control?**
- Consider key distribution, equality-comparer cost, adversarial inputs, and library/runtime defenses.

**Q19.7 [S] — Choosing a Hash Function**

**What properties should a hash function have for a particular use case?**
- Distinguish an in-memory hash code from a cryptographic hash or stable identifier.
- When are collision resistance and keyed hashing security requirements rather than performance concerns?

**Q19.8 [S] — Comparison Sort vs. Counting Sort**

**When is counting sort preferable to comparison-based sorting, and what constraints does it impose?**
- Consider key-range size, memory consumption, stability needs, and whether keys are integral or can be mapped to a small domain.

**Q19.9 [S] (Scenario) — Microbenchmark Gains, No User Impact**

**Scenario:** A microbenchmark shows a meaningful speedup after an optimization, but end-to-end latency and throughput remain unchanged.

**How would you locate the actual bottleneck and decide whether to keep the optimization?**
- Compare profiling results, request-level traces, CPU time, allocation, I/O waits, contention, and production-like workload shapes.

**Q19.10 [L] — Algorithm vs. Data-Structure Optimization**

**How do you decide whether a performance problem needs a better algorithm, a different data structure, or a broader system change?**
- Require evidence that identifies the dominant cost, and state how the change will be validated and monitored.

#### Numeric, Text, and Resource Boundaries

**Q19.11 [S] — Overflow-Safe Arithmetic**

**How would you detect or prevent integer overflow in an algorithm?**
- Discuss checked arithmetic, wider intermediates, precondition checks, and safe rearrangement of expressions.
- What differs between signed and unsigned arithmetic and between checked and unchecked contexts in C#?

**Q19.12 [S] — Text Semantics in Lookup Keys**

**A deduplication or lookup feature treats two visually identical strings as different keys. What should you clarify before changing its equality comparer?**
- How do Unicode normalization, case folding, culture-sensitive comparison, and ordinal comparison differ for this use case?
- If keys are persisted or exchanged between services, where must canonicalization occur, and how would you test compatibility with existing data?

**Q19.13 [S] — Per-Request Buffer Limits**

**How would you establish a safe maximum buffer size per request?**
- Consider worst-case concurrency, LOH and GC pressure, pooled-buffer ownership, input limits, and incremental processing.
- What should happen when input exceeds the limit?

**Q19.14 [L] (Scenario) — Hostile Input and Resource Exhaustion**

**Scenario:** An algorithm processes untrusted user input, and an attacker may choose inputs intended to maximize CPU time, memory, recursion depth, or allocation.

**How would you establish and enforce resource bounds?**
- Identify worst-case algorithmic behavior, input-size caps, deadlines, cancellation points, and admission control.
- What telemetry and adversarial tests would demonstrate that the bounds hold?

---

## Part V — Canonical Coding Practice

These seven chapters contain implementation drills grouped by problem family. They revisit ideas from Parts I–IV on purpose: explaining an algorithm and producing a correct implementation under interview constraints test different skills. Each prompt states the core contract; clarify only assumptions that are genuinely unspecified, then work a small example before coding.

For each exercise, aim to present a correct baseline, justify any improvement, state the invariant, analyze time and auxiliary space, implement readable code, and test edge cases. Follow-ups may change a constraint; treat that as a new contract and explain which parts of the design must change. The tasks are original concise restatements of widely used public practice problems, not claims of verbatim private questions from specific employers.

### 20. Arrays, Hashing & Prefix Techniques — Coding Drills

**Q20.1 [J] — Two Sum**

Given an integer array `nums` and an integer `target`, return the indices of two distinct elements whose values sum to `target`. For the baseline, assume exactly one valid pair exists and each index may be used at most once.
- How would the return contract change if no solution or several valid pairs were possible?
- How do duplicates, input order, and integer overflow affect the implementation?

**Q20.2 [J] — Contains Duplicate**

Given an integer array, determine whether any value occurs at least twice.
- Compare sorting with a hash set in time, extra space, and mutation of the input.

**Q20.3 [M] — Group Anagrams**

Given a list of strings made from lowercase English letters, group strings that are anagrams of one another. The order of groups and members within each group may be arbitrary.
- Compare sorted-string keys with character-count signatures.
- How would the key design change for general Unicode text with an explicit normalization and case-comparison policy?

**Q20.4 [M] — Best Time to Buy and Sell Stock**

Given an array of non-negative daily prices, choose one day to buy and a later day to sell to maximize profit. Return zero if no positive profit is possible.
- How can one pass track the best answer?
- What changes if multiple transactions or a transaction fee are allowed?

**Q20.5 [M] — Product of Array Except Self**

Given an integer array, return an output array where each position contains the product of all other elements, without using division.
- How do zeros and multiple zeros affect the result?
- Can you use O(1) auxiliary space apart from the returned output?

**Q20.6 [S] — Three Sum**

Given an integer array, return every distinct triplet of values whose sum is zero. A triplet is unique by its values, so permutations and duplicate index combinations must not produce duplicate output triplets.
- How would sorting and two pointers reduce the search cost?
- What duplicate-skipping rule is required at each pointer?

**Q20.7 [S] — Longest Consecutive Sequence**

Given an unsorted integer array, return the length of its longest run of consecutive values. Aim for expected O(n) time.
- How can you avoid extending the same run from every element?
- How should integer-boundary values be handled when checking adjacent values?

**Q20.8 [S] — Subarray Sum Equals K**

Given an integer array and target `k`, return the number of contiguous, non-empty subarrays whose sum is exactly `k`.
- Why is a prefix-sum frequency map useful?
- What breaks in a sliding-window solution when negative values are allowed?

**Q20.9 [S] — Maximum Product Subarray**

Given an integer array, return the maximum product of any non-empty contiguous subarray.
- Why can the minimum product ending at an index matter as much as the maximum?
- How do zeros and overflow affect the contract?

**Q20.10 [S] — Trapping Rain Water**

Given non-negative bar heights representing an elevation map, calculate how much water can be trapped after rainfall.
- Compare prefix/suffix maxima, two pointers, and a monotonic stack.
- What invariant justifies advancing one pointer in the two-pointer approach?

**Q20.11 [M] — Move Zeroes**

Move every zero in an array to the end while preserving the relative order of non-zero elements. Perform the transformation in place.
- What is the simplest linear-time approach?
- How would you verify stability of the non-zero elements?

**Q20.12 [S] — Set Matrix Zeroes**

Given an `m × n` matrix, if any cell is zero, set its entire row and column to zero. Apply the updates in place.
- Why can updating cells immediately corrupt the information needed for later decisions?
- Can the extra space be reduced to O(1)?

**Q20.13 [S] — Rotate Image**

Given an `n × n` matrix, rotate it 90 degrees clockwise in place.
- How does the solution differ if the matrix is not square or a new matrix is permitted?
- Which transformations preserve the required mapping of coordinates?

**Q20.14 [M–S] — Majority Element**

Given a non-empty integer array, return the value that occurs more than `n / 2` times; assume such a value is guaranteed to exist.
- Compare frequency counting with the constant-space candidate-cancellation approach.
- If the guarantee is removed, what verification pass is required?

**Q20.15 [M] — Missing Number**

Given `n` distinct values drawn from the range `[0, n]`, return the one missing value.
- Compare a sum-based solution, XOR, and a set-based solution.
- How do integer overflow and the input constraints affect the choice?

**Q20.16 [M] — Merge Sorted Array In Place**

Given two sorted arrays `nums1` and `nums2`, with valid element counts `m` and `n`, where `nums1` has length `m + n` and its final `n` slots are unused, merge the first `m` values of `nums1` and all `n` values of `nums2` in place into `nums1`.
- Why is merging from the end useful when the first array stores the output?
- How do you handle empty inputs and equal values?

**Q20.17 [M] — Maximum Subarray**

Given an integer array, return the largest sum of any non-empty contiguous subarray.
- How does Kadane's algorithm decide whether to extend the current subarray or start a new one?
- How do all-negative input, overflow, and returning the actual subarray change the implementation?

**Q20.18 [M] — Rotate Array In Place**

Given an integer array and a non-negative step count `k`, rotate the array to the right by `k` positions in place. An empty array remains empty.
- Compare a temporary buffer with a sequence of reversals.
- Why should `k` be normalized by the array length, and what happens when `k` is larger than the length?

**Q20.19 [M–S] — Valid Sudoku Board**

Given a partially completed 9 × 9 Sudoku board containing digits `1`–`9` and `.` for empty cells, determine whether the filled cells violate any row, column, or 3 × 3 subgrid rule. Empty cells do not count as duplicates.
- How can sets or bit masks track the three constraints efficiently?
- How would you distinguish a valid partial board from a board that is guaranteed to have a solution?

**Q20.20 [M] — Single Number**

Given a non-empty integer array in which every value occurs exactly twice except one value that occurs once, return the value that occurs once.
- How does XOR exploit the cancellation properties of duplicate values?
- What are the time and auxiliary-space costs, and which assumptions make the technique valid?
- How would the problem change if every other value occurred three times?

### 21. Strings, Two Pointers & Sliding Windows — Coding Drills

**Q21.1 [J–M] — Valid Anagram**

Given two strings containing lowercase English letters, determine whether they are anagrams.
- Compare sorting and frequency counting.
- How would the contract and implementation change for case-insensitive or general Unicode text?

**Q21.2 [M] — Longest Substring Without Repeating Characters**

Given a C# string, return the length in UTF-16 code units of its longest contiguous substring with no repeated code unit.
- How do the last-seen index and sliding-window invariants differ from a frequency-count solution?
- If the requirement is based on Unicode scalar values or grapheme clusters rather than UTF-16 code units, what must change?

**Q21.3 [S] — Longest Repeating Character Replacement**

Given a string containing uppercase English letters and a non-negative integer `k`, find the length of the longest substring that can be made of one repeated letter by replacing at most `k` characters.
- State the validity condition for the current window.
- Which optimization allows the highest-frequency count to be retained without recomputing the maximum at each step, and what reasoning is needed to justify it?

**Q21.4 [S] — Minimum Window Substring**

Given strings `s` and `t`, return the shortest substring of `s` containing every UTF-16 code unit required by `t`, including repeated occurrences. Return an empty string when no such window exists.
- How should the algorithm track required versus current frequencies?
- What should happen when `t` is empty, `s` is empty, or no valid window exists?
- What would change if matching were defined in terms of Unicode scalar values or grapheme clusters?

**Q21.5 [M] — Valid Palindrome**

Determine whether a string is a palindrome after ignoring ASCII non-alphanumeric characters and comparing letters without case sensitivity.
- Can two pointers solve the problem without allocating a normalized copy?
- What changes if the required definition uses Unicode letters, normalization, or culture-specific case handling?

**Q21.6 [S] — Longest Palindromic Substring**

Given a string, return any one longest contiguous substring that is a palindrome; return an empty string for empty input.
- Compare expanding around centers with a dynamic-programming solution.
- What is the time/space trade-off, and how do you handle ties?

**Q21.7 [M–S] — Container With Most Water**

Given an array of non-negative heights, choose two distinct indices that maximize the area formed by the two heights and the distance between them. Return the maximum area.
- Why can the shorter boundary be moved without discarding a potentially better answer?
- How would you guard the area calculation against integer overflow, and what is the brute-force baseline?

**Q21.8 [M] — Reverse Words in a String**

Given a string containing words separated by ASCII spaces, return the words in reverse order, separated by one space. Ignore leading, trailing, and repeated spaces in the output.
- Can you solve it without using a stack of all words?
- Compare splitting and rebuilding with an in-place approach over a mutable character buffer.
- What would change if whitespace included tabs or all Unicode whitespace characters?

**Q21.9 [S] — Encode and Decode a List of Strings**

Design `Encode(IReadOnlyList<string>)` and `Decode(string)` so that decoding an encoded list reproduces every original string, including empty strings and strings containing any delimiter characters.
- Why is joining values with a separator insufficient without escaping or framing?
- Compare length-prefix encoding with delimiter escaping. What makes the format unambiguous?
- How would you validate malformed or truncated encoded input?

**Q21.10 [M] — Longest Common Prefix**

Given a list of strings, return their longest common prefix, or an empty string if no non-empty prefix is shared. An empty list also returns an empty string.
- Compare vertical scanning, sorting the strings, and a trie.
- What are the time and auxiliary-space costs, and how do empty strings affect the result?

### 22. Linked Lists, Stacks & Queues — Coding Drills

**Q22.1 [J–M] — Merge Two Sorted Lists**

Given the heads of two sorted singly linked lists, merge them into one sorted list by relinking the existing nodes; do not allocate a replacement node for each value.
- How would you avoid allocating a replacement node for every element?
- What tests cover empty input and equal values?

**Q22.2 [M] — Remove Nth Node from the End**

Given the head of a singly linked list and `n` with `1 <= n <=` the list length, remove the nth node from the end and return the possibly changed head.
- Can the list be processed in one pass?
- Define behavior when `n` exceeds the list length and when the head is removed.

**Q22.3 [S] — Reorder List**

Given `L0 → L1 → … → Ln`, rearrange the same nodes into `L0 → Ln → L1 → Ln−1 → …` without changing node values.
- Which list operations can be combined to do this in O(n) time and O(1) auxiliary space?
- How do you prevent accidentally leaving a cycle at the split point?

**Q22.4 [S] — Add Two Numbers as Linked Lists**

Two non-empty singly linked lists store non-negative integers in reverse digit order, one decimal digit (`0`–`9`) per node. Return a linked list representing their sum in the same format; the output may contain one zero node.
- How do carry propagation and unequal list lengths work?
- How would the representation change if digits were stored most-significant-first?

**Q22.5 [J–M] — Valid Parentheses**

Given a string containing only the bracket characters `()[]{}`, determine whether it is valid: each opening bracket must close with the correct type and in the correct order. The empty string is valid.
- What is the time and auxiliary-space complexity?
- How would you adapt the contract if non-bracket characters were allowed?

**Q22.6 [M] — Min Stack**

Design a stack supporting `Push`, `Pop`, `Top`, and `GetMin`, each in O(1) time. Assume `Pop`, `Top`, and `GetMin` are called only when the stack is non-empty.
- What additional state is required?
- Compare storing a minimum per entry with storing only changes to the minimum.

**Q22.7 [S] — Daily Temperatures**

Given daily temperatures, return for each day how many days must pass until a warmer temperature; return zero when none exists.
- Why is a monotonic stack appropriate?
- State precisely what an index remaining on the stack represents.

**Q22.8 [S] — Largest Rectangle in a Histogram**

Given non-negative bar heights, return the area of the largest rectangle contained in the histogram.
- Explain how each bar's maximal width is determined.
- How do equal heights and end-of-array processing affect correctness?

**Q22.9 [S] — Implement an LRU Cache**

Design a cache with a fixed positive capacity and `TryGet(key, out value)`/`Put(key, value)` operations. Both operations should have O(1)-expected time complexity. A successful read updates recency, and a missing key must be distinguishable from any valid stored value. When full, the cache evicts the least recently used entry.
- Which data structures make lookup, recency updates, insertion, and eviction O(1)-expected?
- What changes are required for thread safety, expiration, or weighted capacity?

**Q22.10 [M] — Implement a Queue Using Two Stacks**

Implement `Enqueue`, `Dequeue`, `Peek`, and `Empty` using only stack operations. The queue must preserve FIFO behavior.
- When should elements transfer between the input and output stacks?
- What is the amortized cost per operation, and how can an incorrect implementation accidentally transfer elements too often?

**Q22.11 [M] — Implement a Stack Using Queues**

Implement `Push`, `Pop`, `Top`, and `Empty` using one or more queues while preserving LIFO behavior.
- Which queue operations must be used, and where is the cost paid: on push or on pop?
- Compare the one-queue and two-queue approaches and state their operation costs.

**Q22.12 [M] — Reverse a Linked List**

Given the head of a singly linked list, reverse the node links in place and return the new head.
- Walk through the iterative pointer invariant and explain why no nodes are lost.
- What is the auxiliary-space cost of the recursive version, and when is iteration safer?
- How would you test empty, single-node, and multi-node lists?

**Q22.13 [M–S] — Detect a Linked-List Cycle**

Determine whether a singly linked list contains a cycle, using O(1) auxiliary space.
- Explain why slow and fast pointers meet if a cycle exists.
- How would you find the cycle's entry node as a separate operation?
- What changes if node equality is value-based rather than reference-based?

**Q22.14 [S] — Palindrome Linked List**

Determine whether a singly linked list reads the same forward and backward. Aim for O(n) time and O(1) auxiliary space.
- How can fast/slow pointers locate the midpoint and the second half be reversed temporarily?
- Must the original list be restored before returning? State how that affects the implementation contract.

### 23. Searching, Sorting & Intervals — Coding Drills

#### Binary Search and Selection

**Q23.1 [J] — Binary Search**

Given an ascending sorted array and a target, return any index containing the target, or `-1` if it is absent. The solution should run in O(log n) time.
- State the interval convention and invariant before writing the loop.
- What tests cover empty input, duplicates, a missing target, and both boundaries?

**Q23.2 [M–S] — First and Last Position**

Given an ascending sorted array that may contain duplicates, return the first and last index of a target. Return `[-1, -1]` when it is absent, and run in O(log n) time.
- How do lower-bound and upper-bound searches differ?
- What happens when the target is absent or occurs at either endpoint?

**Q23.3 [S] — Search in a Rotated Sorted Array**

A strictly increasing array has been rotated at an unknown pivot. Given a target, return its index or a not-found result in O(log n) time.
- What changes if duplicates are permitted?
- Which ambiguity can force worst-case linear behavior?

**Q23.4 [S] — Find the Minimum in a Rotated Array**

A non-empty, strictly increasing array has been rotated an unknown number of positions. Return its minimum value in O(log n) time.
- How does the pivot invariant guide the search?
- What changes if duplicate values are allowed, and when can worst-case time degrade to O(n)?

**Q23.5 [S] — Search a Sorted Matrix**

Given a matrix and a target, determine whether the target is present. Compare two distinct contracts: (1) rows are individually sorted and each row starts after the previous row ends; (2) every row and every column is sorted, but row ranges may overlap.
- How does each ordering guarantee change the search algorithm and complexity?
- How would you handle empty rows, empty matrices, and safe index conversion?

**Q23.6 [S] — Median of Two Sorted Arrays**

Given two sorted arrays, at least one of which is non-empty, return the median of their combined multiset as a `double` without fully merging them. Target O(log(min(m, n) + 1)) time, treating the shorter array as the partition search space.
- What partition invariant makes the result correct?
- How do empty inputs, duplicates, unequal lengths, and overflow in the median calculation affect the implementation?

**Q23.7 [S] — Kth Largest Element**

Given an unsorted array and valid `k`, return the kth largest value, counting duplicates by position.
- Compare full sorting, a size-`k` heap, and Quickselect.
- What are their expected and worst-case costs, and how can input shape influence the choice?

**Q23.8 [S] — Find a Peak Element**

Given a non-empty array whose adjacent elements are unequal, return an index whose value is strictly greater than its existing neighbors. Target O(log n) time.
- Why does a directional argument permit binary-search-style narrowing without global sortedness?
- What should happen for a singleton array and a peak at either boundary?

#### Sorting and Interval Problems

**Q23.9 [M–S] — Merge Intervals**

Given valid closed intervals `[start, end]`, return a collection with every overlapping or touching interval merged.
- What ordering is required before the merge pass, and what comparison follows from the closed-interval contract?
- How should empty input, nested intervals, and identical intervals be handled?
- If the API instead uses half-open intervals, what changes about whether `[a, b)` and `[b, c)` overlap?

**Q23.10 [S] — Insert Interval**

Given a sorted list of non-overlapping closed intervals and one valid new interval, insert it and merge intervals that overlap or touch it, preserving order.
- Can this be done in one pass without sorting the existing list again?
- Which correctness guarantees follow from the preconditions?

**Q23.11 [S] — Meeting Rooms II**

Given valid non-empty half-open meeting intervals `[start, end)` with `start < end`, return the minimum number of rooms required to host every meeting. A meeting ending at time `t` does not overlap one starting at time `t`.
- Compare a min-heap of end times with a sweep-line count.
- How would the room count change if the business instead treated both endpoints as occupied?

**Q23.12 [S] — Sort Colors / Three-Way Partition**

Given an array containing only `0`, `1`, and `2`, reorder it in place so the values are grouped in ascending order, using one pass and O(1) auxiliary space.
- State the regions represented by the low, current, and high pointers.
- Why must the current index not advance after swapping an unclassified value from the high end?

### 24. Trees, Heaps, Graphs & Prefix Structures — Coding Drills

#### Trees

**Q24.1 [J–M] — Maximum Depth of a Binary Tree**

Given the root of a binary tree, return its maximum depth measured in nodes from root to leaf.
- Compare DFS and BFS implementations.
- How does a highly skewed tree affect recursive stack use?

**Q24.2 [M] — Binary Tree Level-Order Traversal**

Return the values of a binary tree grouped by depth from left to right. Return an empty list for an empty tree.
- What queue invariant separates one level from the next?
- How would you adapt the output for zigzag order?

**Q24.3 [S] — Validate a Binary Search Tree**

Determine whether every node in a binary tree satisfies strict BST ordering; duplicate values are not allowed.
- Why is comparing each node only with its immediate children insufficient?
- How can lower and upper bounds be represented without a sentinel that can collide with a valid integer value? What if the domain permits duplicates on one specified side?

**Q24.4 [S] — Lowest Common Ancestor**

Given two node references that are guaranteed to exist in a binary tree, find their lowest common ancestor.
- How does the solution differ for a BST and a general binary tree?
- What additional validation would be needed if either target might be absent?

**Q24.5 [S] — Serialize and Deserialize a Binary Tree**

Design an encoding that converts a binary tree into a string or byte sequence and reconstructs the same structure and values.
- How will null children and delimiters be represented unambiguously?
- What validation and resource limits are needed for untrusted serialized input?

**Q24.6 [S] — Kth Smallest Element in a BST**

Given a strict binary search tree with unique values and `1 <= k <=` the number of nodes, return the kth smallest value.
- How can in-order traversal solve the problem without sorting all values?
- What changes if the tree is augmented with subtree sizes or if repeated queries must be fast?

**Q24.7 [S] — Construct a Tree from Traversals**

Given preorder and inorder traversals of a binary tree with unique values, reconstruct the tree.
- How do you identify the root and split the left and right subproblems?
- Why should a value-to-index map be used, and what changes if values are not unique?

**Q24.8 [S] — Maximum Path Sum in a Binary Tree**

Given a non-empty binary tree with possibly negative node values, return the maximum sum along any non-empty path whose edges connect parent and child nodes. The path need not pass through the root.
- What value should recursion return to its parent, and what value should be tracked globally?
- How do negative values and empty input affect the contract?

#### Heaps and Ordered Selection

**Q24.9 [M–S] — Top K Frequent Elements**

Given an integer array and `k` where `0 <= k <=` the number of distinct values, return the `k` most frequent values. The order may be arbitrary when frequencies tie.
- Compare full sorting, a size-`k` heap, and bucket grouping.
- What are the costs in terms of input length `n` and distinct-value count `u`?

**Q24.10 [S] — Find Median from a Data Stream**

Design a structure with `AddNum(x)` and `FindMedian()` for a stream of integers. Assume `FindMedian()` is called only after at least one value has been added. Return the median as a `double`, so an even-sized input may produce a half-integer.
- What balancing invariant keeps the two partitions valid?
- How should the median be computed for an even number of values without integer overflow?

**Q24.11 [S] — Merge K Sorted Lists**

Given `k` sorted linked lists, merge them into one sorted list by reusing the original nodes; empty input lists are allowed.
- Compare pairwise divide-and-conquer merging with a heap-based merge.
- Express complexity in terms of total node count `N` and number of lists `k`.

#### Graphs

**Q24.12 [S] — Number of Islands**

Given an `m × n` grid where `1` represents land and `0` represents water, count connected islands using horizontal and vertical adjacency only.
- Compare DFS, BFS, and Union-Find.
- Can the input grid be modified to mark visited cells, or must it remain unchanged?

**Q24.13 [S] — Clone Graph**

Given a node in a graph that may contain cycles, create an independent copy of every reachable node and edge.
- How do you prevent infinite recursion and preserve cross-edges?
- Which equality semantics should the node map use?

**Q24.14 [S] — Course Schedule**

Given `numCourses` and prerequisite pairs `(course, prerequisite)`, return `true` if every course can be completed and `false` if the dependencies contain a cycle. Course IDs are in `[0, numCourses)` and each pair means the prerequisite must be completed first.
- Model the directed graph and explain how cycle detection applies.
- How can the same analysis return one valid course order when possible?

**Q24.15 [S] — Rotting Oranges / Multi-Source BFS**

A grid contains fresh, rotten, and empty cells. At each minute, all cells that were already rotten at the start of that minute affect adjacent fresh cells simultaneously. Return the minimum minutes until no fresh cells remain, or `-1` if any fresh cell can never rot.
- Why does the initial queue contain every rotten cell?
- How do you detect fresh cells that cannot be reached?

**Q24.16 [S] — Network Delay Time**

Given a directed weighted graph with non-negative edge weights, a source, and a node count, compute the time required for the signal to reach every node, or report that some nodes are unreachable.
- Which shortest-path algorithm fits the contract, and what is its complexity with the chosen priority queue?
- How do you distinguish the farthest reachable distance from an unreachable node?

**Q24.17 [S] — Word Ladder**

Given `beginWord`, `endWord`, and a dictionary of same-length words, return the number of words in the shortest transformation sequence, including both endpoints. Each step changes exactly one character, and every word after the start must be in the dictionary; return `0` if no sequence exists.
- How could you generate neighbors without comparing every pair of words?
- When is bidirectional BFS worthwhile, and how would you ensure the stopping condition is correct?

#### Prefix Trees

**Q24.18 [M–S] — Implement a Trie**

Design a trie with `Insert(word)`, `Search(word)`, and `StartsWith(prefix)` operations. State the alphabet and case/normalization policy.
- How does a fixed child array compare with a dictionary of children in memory use and lookup cost?
- How would deletion, prefix enumeration, and wildcard search change the design?

**Q24.19 [S] — Number of Connected Components**

Given `n` vertices labeled `0` through `n - 1` and an undirected edge list, return the number of connected components. Isolated vertices count as components.
- Compare DFS/BFS with Union-Find in implementation, complexity, and usefulness when edges arrive incrementally.
- How would you handle duplicate edges and self-loops?

**Q24.20 [S] — Redundant Connection**

An undirected graph starts as a tree, then one additional edge is added. Return the edge whose addition first creates a cycle according to the input-order contract.
- How would Union-Find detect that the two endpoints are already connected?
- What changes if the input may contain more than one cycle-producing edge or is not guaranteed to start from a tree?

**Q24.21 [M–S] — Binary Tree Right Side View**

Given the root of a binary tree, return the value visible at each depth when looking at the tree from the right side, ordered from the root level downward.
- Compare level-order traversal with depth-first traversal that visits the right child first.
- What changes for an empty tree or a tree whose rightmost node at one level is in the left subtree?

**Q24.22 [M–S] — Root-to-Leaf Path Sum**

Given a binary tree and a target sum, determine whether any root-to-leaf path has values that add to the target. A leaf has no children.
- Why is reaching an internal node with the target remainder insufficient?
- Compare depth-first recursion with an explicit stack, including overflow and deep-tree considerations.

**Q24.23 [S] — Alien Dictionary**

A list of words is sorted according to an unknown alphabet. Infer any valid ordering of all distinct characters present in the words, or report that the input is inconsistent. If several orderings are valid, return any one of them.
- How do the first differing characters between adjacent words create directed edges?
- Why is a longer word appearing before its own prefix a contradiction?
- How would topological sorting detect a cycle, and how would you represent multiple valid orders?

**Q24.24 [M] — Invert a Binary Tree**

Given the root of a binary tree, swap the left and right child of every node and return the root. Modify the existing tree in place.
- Compare recursive DFS, iterative DFS, and level-order traversal.
- What are the time, auxiliary-space, and call-stack costs for a skewed tree?

### 25. Backtracking, Greedy & Dynamic Programming — Coding Drills

**Q25.1 [M] — Generate All Subsets**

Given a set of distinct integers, return every subset, including the empty subset and the full set.
- Compare include/exclude recursion with iterative bitmask enumeration.
- What lower bound does the output size impose?

**Q25.2 [M] — Generate All Permutations**

Given a sequence of distinct values, return all possible orderings.
- How do in-place swapping and a used-index array compare?
- How would duplicate input values change the problem contract?

**Q25.3 [S] — Combination Sum**

Given distinct positive integer candidate values and a non-negative target, return all unique combinations whose values sum to the target; each candidate may be reused any number of times.
- How does the recursion avoid generating the same combination in a different order?
- What changes if candidates may be negative or zero?

**Q25.4 [S] — Word Search**

Given a character grid and a word, determine whether the word can be formed by moving horizontally or vertically to adjacent cells without reusing a cell within the same path.
- What state must be restored after exploring a branch?
- How can search ordering or frequency checks prune work safely?

**Q25.5 [S] — Generate Parentheses**

Given `n` pairs of parentheses, generate every well-formed sequence.
- State the prefix-validity conditions that allow a branch to continue.
- How does the output size affect the achievable total time complexity?

**Q25.6 [M] — House Robber**

Given non-negative values arranged in a row, select a subset with maximum total value such that no two selected positions are adjacent.
- Define the DP state and recurrence.
- How can the solution reduce auxiliary space to O(1)?

**Q25.7 [S] — Coin Change: Minimum Number of Coins**

Given positive coin denominations and a non-negative amount, return the minimum number of coins required to form that amount, or `-1` if the amount cannot be formed.
- Why can a greedy strategy fail for arbitrary denominations?
- How should impossible states and overflow be represented?

**Q25.8 [S] — Word Break**

Given a string and a dictionary of words, determine whether the string can be segmented into a sequence of dictionary entries.
- Formulate a DP state over string prefixes.
- How do dictionary lookup cost, maximum word length and a trie affect performance?

**Q25.9 [S] — Longest Increasing Subsequence**

Given an integer array, return the length of its longest strictly increasing subsequence; the selected elements need not be contiguous.
- Compare the O(n²) DP and the O(n log n) method.
- If the actual subsequence is required, what extra information is needed?

**Q25.10 [S] — Edit Distance**

Given two strings, compute the minimum number of insertions, deletions and substitutions needed to transform one into the other.
- State the DP recurrence and base cases.
- What memory reduction is possible if only the numeric distance is needed?

**Q25.11 [S] — Partition Equal Subset Sum**

Given positive integers, determine whether they can be split into two subsets with equal total sum.
- How does the target-sum transformation work?
- Why must a one-dimensional 0/1 DP update direction prevent reusing the same item in the same iteration?

**Q25.12 [S] — Weighted Interval Scheduling**

Given jobs with start times, end times and values, select a maximum-value subset of mutually compatible jobs. For this exercise, a job ending at time `t` is compatible with another job starting at time `t`.
- Why is the earliest-finish greedy rule no longer sufficient in general?
- How do sorting, predecessor search and DP combine, and what is the complexity?

**Q25.13 [M–S] — Unique Paths in a Grid**

A robot starts in the top-left cell of an `m × n` grid and may move only right or down. Return the number of distinct paths to the bottom-right cell.
- Define the DP state and base cases, including a one-row or one-column grid.
- How can auxiliary space be reduced, and when can the path count overflow the selected numeric type?

**Q25.14 [S] — Decode Ways**

Given a string containing only digits, count its valid decodings using values `1` through `26`. A decoding cannot start with `0`, and `0` is valid only as part of `10` or `20`; return zero if no valid decoding exists.
- How do one-digit and two-digit transitions contribute to the state?
- Why do zeros require explicit handling, and how would you prevent counting invalid pairs?

**Q25.15 [S] — Combination Sum II**

Given a multiset of positive candidate integers and a target, return every distinct combination that sums to the target. Each input element may be used at most once, and duplicate value-combinations must appear only once.
- How do sorting, skipping equal candidates at the same recursion depth, and backtracking work together?
- Why is skipping duplicates at every depth incorrect for some valid combinations?

**Q25.16 [S] — Palindrome Partitioning**

Given a string, return every partition in which each substring is a palindrome.
- How would backtracking enumerate partitions without missing or duplicating a cut sequence?
- When is preprocessing palindrome validity useful, and how does the output size affect the complexity?

**Q25.17 [M–S] — Jump Game**

Given an array of non-negative integers where each value is the maximum jump length from that index, determine whether the last index is reachable from the first index.
- What greedy invariant tracks the farthest reachable position?
- How does this differ from finding the minimum number of jumps, and when would DP be useful instead?

### 26. Streaming & Stateful Data Structures — Coding Drills

**Q26.1 [S] — Moving Average from a Data Stream**

Design a structure that accepts a sequence of numbers and returns the average of the most recent `w` values after each insertion. Before `w` values have arrived, average all values received so far.
- How can the window sum be updated without rescanning the window?
- What should happen before `w` values have arrived, and how would you manage floating-point drift in a long-running stream?

**Q26.2 [S] — Time-Based Key-Value Store**

Design `Set(key, value, timestamp)` and `Get(key, timestamp)` so a lookup returns the value associated with the greatest stored timestamp not exceeding the requested timestamp, or a defined missing result. Assume writes for each key arrive in non-decreasing timestamp order for the baseline.
- What ordering invariant must hold within each key's history for binary search to work?
- How would out-of-order writes change the storage and insertion costs?

**Q26.3 [S] — Top K Values from a Stream**

Maintain the `k` largest values seen so far without retaining every input item, counting repeated values as separate occurrences. If fewer than `k` values have arrived, return all values seen so far.
- How much memory is needed as a function of `k`, and what is the update cost?
- What changes if `k` changes at runtime or previously observed values can be retracted?

**Q26.4 [S] — Sliding-Window Rate Counter**

Design a counter that reports the number of events in the trailing window `(now - T, now]`; an event exactly at `now - T` is expired. Use event timestamps as the source of time and state whether arrivals must be time-ordered.
- Compare an exact timestamp queue with bucketed or ring-buffer counters in precision, memory, and update cost.
- How should the contract handle out-of-order event timestamps and wall-clock adjustments?

**Q26.5 [L] — Exact Deduplication with a Retention Window**

Design a deduplication component that rejects repeated event IDs for a configurable retention period while bounding memory usage. An ID is considered seen for the interval `[firstAcceptedAt, firstAcceptedAt + retention)`; after its expiry it may be accepted again.
- How will membership and expiration be represented, and what happens when an ID expires while processing is in flight?
- What persistence and consistency guarantees are required across restarts or replicas?
- Where, if anywhere, could a Bloom filter reduce work without becoming the authority that drops valid events?

**Q26.6 [S] — Snapshot Array**

Design a versioned array whose indexes initially contain zero. Support `Set(index, value)`, `Snap()` to create a snapshot ID, and `Get(index, snapshotId)` to retrieve the value at that index when the snapshot was taken.
- How can the implementation store only changes rather than copy the entire array at every snapshot?
- What ordering property enables binary search within an index's history, and how should reads before the first write behave?

**Q26.7 [M–S] — Logger Rate Limiter**

Implement `ShouldPrintMessage(timestamp, message)`, which returns whether a message may be printed. A message may be accepted when it has never been printed or at least `interval` time units have elapsed since its last accepted occurrence.
- What state must be stored per message, and how can expired entries be removed without scanning the entire map on every request?
- What changes when timestamps arrive out of order or the process restarts?

**Q26.8 [S] — Insert, Delete and Get Random in Expected O(1)**

Design a set with `Insert(value)`, `Remove(value)`, and `GetRandom()` operations. `Insert` and `Remove` report whether the set changed; `GetRandom` returns one stored value with equal probability for each value. Each operation should have expected O(1) time, and duplicate values are not stored.
- Which structures must stay synchronized to support both direct lookup and random selection?
- How can deletion preserve the representation, and how would you test approximate uniformity statistically?

## Part VI — Applied Interview Practice

### 27. Code Reading & Debugging

The snippets are independent exercises. Any referenced `Node` type has the members used in that snippet; list-node and tree-node types may differ between exercises. Ask the candidate to establish the input contract, reason about correctness, identify complexity and edge cases, and propose the smallest defensible fix. Do not assume that a snippet is incorrect simply because its implementation is unfamiliar.

#### Search and Window Invariants

**Q27.1 [S] (Code) — Binary Search with a Half-Open Range**

```csharp
int BinarySearch(int[] arr, int target)
{
    int lo = 0, hi = arr.Length;
    while (lo < hi)
    {
        int mid = (lo + hi) / 2;
        if (arr[mid] == target) return mid;
        if (arr[mid] < target) lo = mid + 1;
        else hi = mid;
    }
    return -1;
}
```

**Is this implementation correct for a sorted array? State its interval invariant and identify any assumptions or robustness issues.**
- Why is `[lo, hi)` a valid convention here?
- What tests cover empty input, duplicates, a missing target, and extreme array bounds?

**Q27.2 [S] (Code) — Longest Substring with at Most K Distinct UTF-16 Code Units**

```csharp
int LongestSubstringAtMostKDistinct(string s, int k)
{
    var count = new Dictionary<char, int>();
    int left = 0, best = 0;

    for (int right = 0; right < s.Length; right++)
    {
        char c = s[right];
        count[c] = count.GetValueOrDefault(c) + 1;

        while (count.Count > k)
        {
            char first = s[left++];
            if (--count[first] == 0) count.Remove(first);
        }

        best = Math.Max(best, right - left + 1);
    }

    return best;
}
```

**What is the algorithm's invariant, and what input semantics does it implement?**
- What happens for negative `k`, `k == 0`, and empty input?
- Why does `char` count UTF-16 code units rather than necessarily Unicode scalar values or grapheme clusters?
- How would you change the representation if the product requirement is based on user-perceived characters?

**Q27.3 [S] (Code) — Two-Sum with Two Pointers**

```csharp
bool HasPair(int[] arr, int target)
{
    int left = 0, right = arr.Length - 1;
    while (left < right)
    {
        long sum = (long)arr[left] + arr[right];
        if (sum == target) return true;
        if (sum < target) left++;
        else right--;
    }
    return false;
}
```

**What precondition makes the pointer movements valid, and what changes for an unsorted array?**
- Could `arr[left] + arr[right]` overflow before the comparison? What numeric type should the implementation use, and why?
- What changes if the caller needs indices or all distinct pairs?

#### Data-Structure Correctness

**Q27.4 [S] (Code) — Linked-List Cycle Detection**

```csharp
bool HasCycle(Node head)
{
    var visited = new HashSet<Node>();
    while (head != null)
    {
        if (!visited.Add(head)) return true;
        head = head.Next;
    }
    return false;
}
```

**Is this implementation correct, and what are its time and space costs?**
- What node equality semantics does `HashSet<Node>` use?
- What alternative detects cycles without storing every visited node, and what are its space and correctness trade-offs?

**Q27.5 [S] (Code) — Interval Merge Semantics**

```csharp
int[][] Merge(int[][] intervals)
{
    Array.Sort(intervals, (a, b) => a[0].CompareTo(b[0]));
    var result = new List<int[]>();

    foreach (var current in intervals)
    {
        if (result.Count == 0 || result[^1][1] < current[0])
            result.Add(current);
        else
            result[^1][1] = Math.Max(result[^1][1], current[1]);
    }

    return result.ToArray();
}
```

**Which interval-boundary convention does the merge condition implement, and what should be clarified before calling it correct?**
- How do closed and half-open interval contracts change the comparison at a shared endpoint?
- What tests should cover empty input, nested intervals, identical intervals, touching boundaries, and invalid intervals?

**Q27.6 [S] (Code) — Top-K Frequent Elements**

```csharp
int[] TopK(int[] nums, int k)
{
    var freq = new Dictionary<int, int>();
    foreach (int n in nums)
        freq[n] = freq.GetValueOrDefault(n) + 1;

    return freq.OrderByDescending(p => p.Value)
               .Take(k)
               .Select(p => p.Key)
               .ToArray();
}
```

**What is the complexity in terms of `n` input items and `u` distinct values, and when is a different selection strategy worthwhile?**
- Compare full sorting, a size-`k` heap, and bucket-based grouping.
- What tie-breaking contract, if any, does the caller require?

**Q27.7 [S] (Code) — LRU Cache Missing Recency State**

```csharp
class LruCache
{
    private readonly Dictionary<int, int> _map = new();
    private readonly int _capacity;

    public LruCache(int capacity) => _capacity = capacity;
    public int Get(int key) => _map.GetValueOrDefault(key, -1);

    public void Put(int key, int value)
    {
        if (_map.Count >= _capacity && !_map.ContainsKey(key))
            _map.Remove(_map.Keys.First());
        _map[key] = value;
    }
}
```

**Why is this not a correct LRU cache, and which state is missing?**
- Why can dictionary enumeration not represent recency reliably?
- What additional state would allow lookup and eviction to meet the required complexity?
- What should happen when capacity is zero or negative, and what should `Get` return for a stored value equal to `-1`?

**Q27.8 [S] (Code) — Repeated Height Computation**

```csharp
bool IsBalanced(Node root)
{
    if (root == null) return true;
    int leftHeight = Height(root.Left);
    int rightHeight = Height(root.Right);
    return Math.Abs(leftHeight - rightHeight) <= 1
        && IsBalanced(root.Left)
        && IsBalanced(root.Right);
}

int Height(Node node) => node == null
    ? 0
    : 1 + Math.Max(Height(node.Left), Height(node.Right));
```

**What is the worst-case complexity, and how can a bottom-up traversal reduce repeated work?**
- How could a single post-order traversal communicate that a subtree is unbalanced without recomputing its height?
- What are the stack-depth risks for a highly skewed tree?

**Q27.9 [S] (Code) — BFS Without a Visited Set**

```csharp
int ShortestPath(int[][] graph, int start, int end)
{
    var queue = new Queue<int>();
    queue.Enqueue(start);
    int distance = 0;

    while (queue.Count > 0)
    {
        int size = queue.Count;
        for (int i = 0; i < size; i++)
        {
            int node = queue.Dequeue();
            if (node == end) return distance;
            foreach (int next in graph[node]) queue.Enqueue(next);
        }
        distance++;
    }
    return -1;
}
```

**What happens when the graph contains cycles or multiple paths to the same node, and how would you fix it?**
- What state is needed to prevent repeated enqueues, and at what point in traversal should that state be updated?
- What input validation is needed for vertex indexes, and what does the returned distance mean?

**Q27.10 [S] (Code) — Quadratic Two-Sum**

```csharp
int[] TwoSum(int[] nums, int target)
{
    for (int i = 0; i < nums.Length; i++)
        for (int j = i + 1; j < nums.Length; j++)
            if ((long)nums[i] + nums[j] == target)
                return new[] { i, j };

    return Array.Empty<int>();
}
```

**What is the time complexity, and how would a hash-based solution improve expected performance?**
- State the extra-space cost and how duplicates are handled.
- Why is widening the sum important for integer inputs?

**Q27.11 [S] (Code) — Recursive Linked-List Reversal**

```csharp
Node Reverse(Node head)
{
    if (head == null || head.Next == null) return head;
    Node newHead = Reverse(head.Next);
    head.Next.Next = head;
    head.Next = null;
    return newHead;
}
```

**Is this reversal correct, what is its auxiliary-space cost, and when would an iterative implementation be preferable?**
- Trace the pointer changes for a three-node list.
- What happens if the list is extremely long or malformed with a cycle?

**Q27.12 [S] (Code) — 0/1 Knapsack Update Direction**

```csharp
int MaxValue(int[] weight, int[] value, int capacity)
{
    var dp = new int[capacity + 1];
    for (int i = 0; i < weight.Length; i++)
    {
        for (int c = weight[i]; c <= capacity; c++)
        {
            dp[c] = Math.Max(dp[c], dp[c - weight[i]] + value[i]);
        }
    }
    return dp[capacity];
}
```

**For the 0/1 knapsack problem, what behavior does this loop order implement, and what must change to ensure each item is used at most once?**
- What input assumptions are needed for `weight`, `value`, and `capacity`?
- How would you construct a minimal test that distinguishes 0/1 knapsack from unbounded knapsack?

**Q27.13 [S] (Code) — Local Checks Mistaken for a Global BST Invariant**

```csharp
bool IsBst(Node node)
{
    if (node == null) return true;

    if (node.Left != null && node.Left.Value >= node.Value) return false;
    if (node.Right != null && node.Right.Value <= node.Value) return false;

    return IsBst(node.Left) && IsBst(node.Right);
}
```

**Why can this function accept a tree that violates strict BST ordering, and how would you redesign the validation contract?**
- Construct a counterexample where a descendant violates an ancestor's bound but satisfies its parent's local comparison.
- How would the solution handle duplicate keys without overflowing numeric boundary sentinels?

---

### 28. Scenario-Based Interviews

Use these as extended interview exercises rather than as unrelated trivia questions. A scenario should provide an observable symptom or constraint and ask for a decision, diagnosis, or design. Start by clarifying what is known, let the candidate establish a baseline, and introduce one changed constraint at a time. Multiple scenarios belong in a topic when they test genuinely different failure modes; do not ask every follow-up mechanically or repeat the same problem with new wording.

#### Data Handling and Search

**Q28.1 [S] — Deduplication While Preserving Order**

**Scenario:** A collection contains millions of repeated identifiers; output must preserve the first occurrence of each identifier.

**Which structure would you use, what is the memory cost, and how would the approach change if the data no longer fits in memory?**

**Q28.2 [S] — Merging Sorted Streams**

**Scenario:** Several sorted sources must be merged without materializing all input records.

**How would you implement a streaming two-way merge and generalize it to `k` sources?**
- Consider a min-heap, iterator advancement, source failures, and stable tie-breaking.

**Q28.3 [S] — A Deduplication Window with Expiration**

**Scenario:** A service must remember event identifiers for ten minutes, then safely forget them, while processing a high event rate.

**How would you model expiration and bound memory without allowing stale entries to grow indefinitely?**
- Compare expiration queues/ring buffers, timing wheels, periodic cleanup, and time-partitioned keys.
- How will out-of-order events and clock behavior affect correctness?

**Q28.4 [S] — Prefix Search at Scale**

**Scenario:** A product search feature must support millions of terms with low latency, ranking, and frequent updates.

**Would you use a trie, radix tree, database index, or search engine, and what measurements would decide?**

#### Data Structures Under Load

**Q28.5 [S] — LRU Cache Under Concurrency**

**Scenario:** A cache needs expected O(1) reads, writes, and least-recently-used eviction, while requests access it concurrently.

**How would you combine the data structures, make their updates atomic, and verify that the lock or synchronization strategy is worth its cost?**
- What changes if eviction policy becomes configurable or the cache is distributed?

**Q28.6 [S] — Stable Priority Scheduling**

**Scenario:** A scheduler orders jobs by priority and then by arrival time for jobs with equal priority.

**How would you preserve deterministic order when the priority-queue API does not promise FIFO behavior for equal priorities?**
- Consider a monotonic sequence number in the priority key, overflow, cancellation, and restart behavior.

**Q28.7 [S] — Bounded Queue Under Overload**

**Scenario:** Producers can briefly outpace consumers, but unbounded buffering would exhaust memory.

**What should happen at capacity, and how do dropping, blocking, backpressure, and rejection affect correctness and latency?**
- How will overload be visible to callers and operators?

**Q28.8 [S] — Configuration Snapshot for Concurrent Readers**

**Scenario:** Configuration is read by many threads and changes infrequently; readers must see a coherent version.

**Would you use immutable snapshots, locking, or another publication mechanism?**
- Explain atomic publication, version pinning, and how updates avoid exposing partially mutated state.

**Q28.9 [S] — Shared Work and Caller Cancellation**

**Scenario:** Requests for the same key share one expensive asynchronous computation. One caller disconnects, and its cancellation token cancels the shared operation even though other callers are still waiting.

**How would you separate the lifetime of the shared computation from each caller's willingness to wait?**
- How should the design behave when all callers cancel, the computation faults, or the key is evicted while work is running?
- How would you prevent a new generation of work from racing with cleanup of the previous generation?

#### Performance and Correctness Investigations

**Q28.10 [S] — Hidden Quadratic Work**

**Scenario:** An endpoint that used to run in linear time slows sharply after a nested lookup is added.

**How would you locate the repeated work, establish the actual complexity, and choose between pre-indexing, sorting, hashing, or changing the algorithm?**

**Q28.11 [S] — Input-Dependent Worst-Case Behavior**

**Scenario:** An algorithm performs well on ordinary data but becomes quadratic on already-sorted or adversarial input.

**Which algorithmic assumption is failing, and how would you reproduce, bound, and fix the worst case?**

**Q28.12 [S] — Hash Lookup Degrades in Production**

**Scenario:** A hash-based lookup becomes unexpectedly slow as traffic rises.

**How would you distinguish collisions, expensive equality, mutable keys, hot-key contention, and an incorrect capacity assumption?**
- What instrumentation or controlled tests would isolate the cause without exposing sensitive input data?

**Q28.13 [S] — False Positives in Event Deduplication**

**Scenario:** A high-throughput event consumer uses a Bloom filter as the final authority for deduplication. Operators notice missing events, but duplicate processing has decreased.

**How would you investigate whether approximate membership is discarding legitimate events, and what design would preserve correctness while controlling storage cost?**
- Which events should be confirmed against an authoritative store, and what is the performance cost?
- How do retention, filter saturation, partitioning, and rebuilding affect behavior over time?

**Q28.14 [S] — Parallel Code Slower Than Sequential**

**Scenario:** A parallel implementation benchmarks slower than the sequential version.

**How would you investigate partition size, task overhead, synchronization, allocation, memory bandwidth, and CPU limits before redesigning it?**

**Q28.15 [S] — Repeated Enumeration of an Expensive Source**

**Scenario:** A LINQ pipeline evaluates a database-backed or otherwise expensive enumerable several times during one request.

**How would you detect the repeated work and decide between materialization, a single-pass transformation, and retaining deferred execution?**

**Q28.16 [S] — Equal Sort Keys Change Visible Order**

**Scenario:** Report rows with identical sort keys appear in a different order after a refactor, affecting users or downstream comparisons.

**Was stable sorting, a total ordering, or an explicit tie-breaker part of the required contract?**
- Distinguish sort stability from deterministic ordering across independently generated datasets.

**Q28.17 [S] — Shortest Path with Negative Edges**

**Scenario:** A shortest-path implementation returns incorrect answers when some edges have negative weights.

**Which algorithm precondition has been violated, and how would you select between Bellman–Ford, DAG shortest paths, or another suitable method?**
- How would negative cycles affect the meaning of the result?

**Q28.18 [S] — Cancellation During Long Computation**

**Scenario:** A cancellation request arrives during a long-running algorithm that has already allocated buffers and produced partial results.

**Where should cancellation be checked, what cleanup is required, and when should partial results be returned versus discarded?**

#### Distributed and Large-Scale Decisions

**Q28.19 [S] — Exactly-Once Expectations in a Data Pipeline**

**Scenario:** A consumer crashes after applying a side effect but before acknowledging the message, so the message is delivered again.

**How would you make the processing safely retryable using idempotency keys, durable state, transactions, or deduplication?**
- Clarify which exactly-once guarantees are realistic across the relevant system boundaries.

**Q28.20 [S] — Backlog and Retry Storm After an Outage**

**Scenario:** A downstream dependency becomes unavailable. Requests continue entering the system, queued work grows, and clients retry. When the dependency recovers, the accumulated retries overload it again.

**How would you redesign admission control, bounded buffering, retry behavior, and recovery so the service can fail safely and recover gradually?**
- Which operations can be rejected, deferred, coalesced, or dead-lettered without violating business guarantees?
- How would jitter, retry budgets, concurrency limits, and queue-age metrics affect recovery?

**Q28.21 [S] — Approximation with an Explicit Error Budget**

**Scenario:** An approximate aggregation could meet business needs at a fraction of the cost of an exact calculation.

**How would you define acceptable error, validate the estimator, and determine which decisions still require exact results?**

**Q28.22 [L] — Global Top-K Across Regions**

**Scenario:** A global service needs low-latency top-`k` results from many regions with large local datasets.

**Where should local aggregation and final merging happen, and how do network cost, skew, freshness, and consistency influence the design?**

**Q28.23 [L] — Replayable Data-Processing Pipeline**

**Scenario:** A multi-stage pipeline must recover after partial failure and replay work without duplicating effects.

**How would you define stage boundaries, checkpoints, idempotency, output commits, and recovery behavior?**
- What can and cannot be promised about exactly-once processing?

**Q28.24 [L] — Build vs. Use a Proven Platform**

**Scenario:** A team proposes implementing search ranking, caching, and job scheduling from scratch rather than using proven systems or libraries.

**How would you compare building with adopting existing technology?**
- Consider scale, correctness, operability, security, maintenance burden, portability, and strategic differentiation.

**Q28.25 [L] — Exact Aggregation Misses Its SLO**

**Scenario:** An exact aggregation no longer meets latency goals at the current data volume.

**How would you evaluate precomputation, incremental maintenance, partitioning, approximation, or changing the requirement?**
- What evidence and acceptance criteria would make the decision reversible and defensible?

**Q28.26 [L] — Pathological Search Input**

**Scenario:** A search endpoint accepts user-controlled patterns. Most requests complete quickly, but a small number of crafted inputs consume CPU for seconds and tie up request workers.

**How would you establish whether input-dependent algorithmic behavior is the cause, contain the risk, and decide between limits, a different algorithm, and a changed feature contract?**
- What bounded-execution, cancellation, input-size, and concurrency controls are appropriate?
- How would you create adversarial regression tests and monitor the risk without logging sensitive user input?

**Q28.27 [L] — Optimization vs. Maintainability**

**Scenario:** A shared-library optimization saves CPU but materially increases code complexity and makes future changes harder.

**What repeatable evidence would justify keeping it, and how would you document and guard the trade-off?**

**Q28.28 [L] — Architectural Change to the Computational Model**

**Scenario:** Repeated local optimizations cannot meet the workload's latency, throughput, or memory targets.

**What signals indicate that the system needs precomputation, incremental processing, partitioning, a specialized engine, or a changed contract rather than another algorithm tweak?**

**Q28.29 [A] — Organization-Wide Optimization Standard**

**Scenario:** An optimization or specialized data structure is proposed for adoption across several teams and services.

**How would you evaluate benefits, operational risks, maintainability, portability, and local workload differences before standardizing it?**
- What evidence would justify adoption, and what escape mechanism would allow justified exceptions?

**Q28.30 [A] — Interview Code That Is Optimal but Opaque**

**Scenario:** A candidate presents an asymptotically optimal implementation that is difficult to validate, explain, or maintain.

**How would you assess its engineering quality at senior level, and what change would you ask the candidate to make to test clarity and judgment?**


**Q28.31 [S] — Dependency Graph Changes During a Deployment**

**Scenario:** A deployment planner has already calculated a valid order when a new service dependency is added. The new edge may create a cycle, and deployment must not begin with a stale ordering.

**How would you validate the update and decide between recomputing the order and maintaining graph state incrementally?**
- What information should the planner return when the update creates a cycle?
- How would you make the result explainable to an operator and safe under concurrent updates?

**Q28.32 [S] — Stable Pagination While Records Change**

**Scenario:** An API sorts records by creation time and returns pages. As new records are inserted, clients see duplicates or skip records when moving between pages.

**How would you define the ordering and pagination contract so that page traversal is predictable?**
- Compare offset pagination with keyset/cursor pagination and a composite ordering key.
- What consistency guarantee is possible while concurrent inserts and deletes continue?

**Q28.33 [S] — Cache Expiration Spike**

**Scenario:** Thousands of cache entries share similar expiration times. When they expire, cleanup work causes CPU spikes and a burst of requests recompute the same values.

**How would you spread expiration work and prevent a cache-stampede effect without serving data beyond its allowed freshness?**
- Compare lazy expiration, periodic sweep, expiration queues or timing wheels, jitter, and per-key single-flight work.
- How would cancellation, failures, and stale-while-revalidate behavior change the contract?

**Q28.34 [S] — Event-Time Aggregation with Late Arrivals**

**Scenario:** A streaming aggregation reports counts per time window, but events can arrive several minutes late and may be replayed after a retry.

**How would you define window membership and correct the aggregate without retaining the full event history?**
- What role do event time, processing time, watermarks, deduplication, and allowed lateness play?
- When would you emit provisional results, and how would downstream consumers learn that a result was corrected?

**Q28.35 [S] — Booking Conflicts at Time Boundaries**

**Scenario:** A booking service occasionally rejects two appointments that should fit back-to-back, while another code path allows overlapping appointments. Events are stored with local times from multiple time zones.

**How would you define interval semantics consistently and validate them across API, storage, and conflict detection?**
- How do closed versus half-open intervals affect a meeting ending exactly when another begins?
- How should daylight-saving transitions and conversion to a canonical time representation be handled?

---