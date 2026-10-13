# Data Structures, Algorithms & Coding — Interview Question Bank

**Purpose:** A curated, interview-ready question bank covering data structures, algorithms, complexity reasoning, and coding problems for software engineers, senior engineers, technical leads, and software architects. Questions are organized by topic, progress from fundamentals to architect-level reasoning, and include realistic scenario-based questions with structured follow-ups. Main questions are independently understandable; follow-ups explore depth, trade-offs, edge cases, and production implications.

**How to use:** Levels indicate the depth of reasoning expected — [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Questions marked **(Scenario)** describe a realistic engineering situation. Questions marked **(Code)** include a snippet to read and critique. Short alternatives are optional, more conversational ways to open the same topic.

---

## Table of Contents

1. [Complexity & Problem-Solving Workflow](#1-complexity--problem-solving-workflow)
2. [Arrays, Strings & Unicode](#2-arrays-strings--unicode)
3. [Hash-Based Collections](#3-hash-based-collections)
4. [Linked Lists](#4-linked-lists)
5. [Stacks & Queues](#5-stacks--queues)
6. [Searching](#6-searching)
7. [Sorting](#7-sorting)
8. [Recursion & Backtracking](#8-recursion--backtracking)
9. [Math & Numerical Reasoning](#9-math--numerical-reasoning)
10. [Two Pointers, Sliding Window & Prefix Techniques](#10-two-pointers-sliding-window--prefix-techniques)
11. [Intervals](#11-intervals)
12. [Trees](#12-trees)
13. [Heaps & Priority Queues](#13-heaps--priority-queues)
14. [Graphs & Topological Ordering](#14-graphs--topological-ordering)
15. [Greedy & Dynamic Programming](#15-greedy--dynamic-programming)
16. [Union-Find, Tries & Monotonic Structures](#16-union-find-tries--monotonic-structures)
17. [Streaming, External Data & Large-Scale Processing](#17-streaming-external-data--large-scale-processing)
18. [Concurrency-Aware Structures](#18-concurrency-aware-structures)
19. [Performance-Aware C# & Boundary Safety](#19-performance-aware-c--boundary-safety)
20. [Code Reading & Debugging](#20-code-reading--debugging)
21. [Scenario-Based Interviews](#21-scenario-based-interviews)

---

## 1. Complexity & Problem-Solving Workflow

**Q1.1 [J]** What does Big O represent, and why do we usually focus on the worst case?

- **Q1.1.1:** What do Omega and Theta represent, and how do they differ from Big O?

**Q1.2 [J]** What is the difference between time complexity and space complexity?

- **Q1.2.1:** Give an example where trading one for the other is worth it.

**Q1.3 [J–M]** What is amortized complexity, and how does it differ from average complexity?

- **Q1.3.1:** Give a real example of an amortized bound, such as dynamic array growth.

**Q1.4 [M]** How do you decide what `n` represents for a given problem?

- **Q1.4.1:** What do you do when a problem has two independent input sizes?

**Q1.5 [M]** What is a loop invariant, and how would you use one to argue that an algorithm is correct?

**Q1.6 [S]** How do you reason about the complexity of a recursive function?

- **Q1.6.1:** What changes when the function is memoized?
- **Q1.6.2:** What about a function that makes two recursive calls, such as naive Fibonacci?

**Q1.7 [S]** What hidden costs does asymptotic complexity analysis miss in real hardware?

- **Q1.7.1:** Consider allocation, cache misses, and branch prediction.

**Q1.8 [S]** How do you construct a counterexample to a proposed algorithm?

- **Q1.8.1:** Which edge cases do you try first?

**Q1.9 [L]** How do you establish a complexity budget for a critical path in a real system?

- **Q1.9.1:** What evidence would you collect to show the budget is respected?

---

## 2. Arrays, Strings & Unicode

**Q2.1 [J]** What is the difference between an array, `List<T>`, and `LinkedList<T>` in C#?

- **Q2.1.1:** When would you pick each?

**Q2.2 [J]** What is the cost of index access on an array?

- **Q2.2.1:** What about insertion at the end versus in the middle?

**Q2.3 [M]** How would you reverse an array in place?

- **Q2.3.1:** How would you reverse a linked list instead?

**Q2.4 [M]** How would you find the maximum subarray sum?

- **Q2.4.1:** What is the brute-force complexity?
- **Q2.4.2:** What is the optimal complexity, and what algorithm achieves it?

**Q2.5 [M]** How would you rotate an array by `k` positions?

- **Q2.5.1:** What is the space complexity of your approach?
- **Q2.5.2:** How would you do it in O(1) extra space?

**Q2.6 [S]** How would you find the first missing positive integer in an unsorted array in O(n) time and O(1) space?

- **Q2.6.1:** What invariant does your algorithm maintain?
- **Q2.6.2:** What changes if the array can contain negatives?

**Q2.7 [S]** Given a string, how would you find the longest substring without repeating characters?

- **Q2.7.1:** Which technique are you using?
- **Q2.7.2:** How would you adapt the algorithm to handle Unicode correctly?

**Q2.8 [S]** How would you check whether two strings are anagrams?

- **Q2.8.1:** What are the time and space complexities of your approach?
- **Q2.8.2:** What changes if the strings are too large to load into memory?
- **Q2.8.3:** What if the character set is unknown or unbounded?

**Q2.9 [S]** How would you implement `strstr` (substring search) efficiently?

- **Q2.9.1:** What is the naive complexity?
- **Q2.9.2:** When would KMP or Rabin-Karp be justified over the naive approach?

**Q2.10 [S]** What is `Span<T>`, and when would it help in a string-heavy algorithm?

- **Q2.10.1:** What constraints does using `Span<T>` impose on the algorithm?

**Q2.11 [L] (Scenario)** You need to process a 100 GB file of newline-separated strings without loading it into memory. How would you design the processing pipeline?

- **Q2.11.1:** What data structure would you use for deduplication or aggregation?
- **Q2.11.2:** How would you parallelize the work without introducing correctness problems?

**Q2.12 [S] (Scenario)** A string algorithm behaves incorrectly for emoji and combining characters. What assumption failed?

- **Q2.12.1:** What is a Unicode code point, and how does it differ from a `char` in C#?
- **Q2.12.2:** What is a grapheme cluster, and how would you fix the algorithm to handle it?

---

## 3. Hash-Based Collections

**Q3.1 [J]** What is a hash table, and what is its average-case lookup cost?

- **Q3.1.1:** What is the worst-case cost, and what causes it?

**Q3.2 [J]** What is the difference between `Dictionary<TKey,TValue>` and `HashSet<T>`?

**Q3.3 [M]** What properties must `Equals` and `GetHashCode` satisfy?

- **Q3.3.1:** What happens if the contract is broken?

**Q3.4 [M]** When can a hash table degrade from O(1) to O(n), and how would you detect it?

- **Q3.4.1:** How would you prevent degradation?

**Q3.5 [S] (Scenario)** A type used as a dictionary key has a mutable property included in `GetHashCode`. Lookups intermittently fail for keys that are present. What is happening, and how would you detect it in production?

- **Q3.5.1:** How would you prevent this class of bug structurally?

**Q3.6 [S]** How does .NET randomize string hash codes, and what does that mean for hashes you intend to persist or share across processes?

**Q3.7 [S]** What is the difference between `ConcurrentDictionary<TKey,TValue>` and a `Dictionary<TKey,TValue>` protected by a lock?

- **Q3.7.1:** When would you prefer `ImmutableDictionary<TKey,TValue>`?

**Q3.8 [S]** How would you find the first non-repeating character in a string?

- **Q3.8.1:** What changes if the string is a stream you can only read once?
- **Q3.8.2:** What if the character set is unknown?

**Q3.9 [S]** How would you find all pairs in an array that sum to a target?

- **Q3.9.1:** What is the hash-based approach?
- **Q3.9.2:** What is the two-pointer approach, and what precondition does it require?
- **Q3.9.3:** When would you use each?

**Q3.10 [S]** How would you group items by a key while preserving insertion order?

- **Q3.10.1:** What data structure would you use?

---

## 4. Linked Lists

**Q4.1 [J]** What is the difference between a singly linked list and a doubly linked list?

- **Q4.1.1:** What operations does each support efficiently?

**Q4.2 [S]** When would you use a linked list over an array or `List<T>`?

- **Q4.2.1:** How does cache locality affect the choice?
- **Q4.2.2:** What about sequential iteration?

**Q4.3 [M]** How would you reverse a singly linked list?

- **Q4.3.1:** What is the iterative approach, and what is its space cost?
- **Q4.3.2:** What is the recursive approach, and what is its space cost?

**Q4.4 [M]** How would you detect a cycle in a linked list?

- **Q4.4.1:** What are the time and space complexities of the Floyd's cycle detection approach?
- **Q4.4.2:** What is the alternative using a `HashSet<T>`?

**Q4.5 [S]** How would you find the middle of a linked list?

- **Q4.5.1:** Which pattern are you using?
- **Q4.5.2:** What edge cases would you handle for an empty list or a single-node list?

**Q4.6 [S]** How would you find the starting node of a cycle in a linked list, and why does the algorithm work?

**Q4.7 [S]** How would you merge two sorted linked lists?

- **Q4.7.1:** How would you merge `k` sorted lists?

**Q4.8 [S]** How would you remove the `n`th node from the end of a linked list in a single pass?

**Q4.9 [S] (Scenario)** You need to implement an LRU cache with constant-time reads, writes, and eviction.

- **Q4.9.1:** Which data structures would you combine, and why?
- **Q4.9.2:** What is the complexity of each operation?
- **Q4.9.3:** How would you make it thread-safe, and what changes if eviction policy must be configurable?

---

## 5. Stacks & Queues

**Q5.1 [J]** What is the difference between a stack and a queue?

- **Q5.1.1:** What is the access order of each?

**Q5.2 [M]** How would you implement a priority queue, and what is the cost of push and pop?

- **Q5.2.1:** When would you use a heap versus a sorted collection?

**Q5.3 [J]** How would you check whether parentheses in a string are balanced?

- **Q5.3.1:** What changes if there are multiple bracket types?

**Q5.4 [M]** How would you evaluate a postfix expression?

- **Q5.4.1:** How would you evaluate an infix expression, and how does that differ?

**Q5.5 [M]** How would you implement a queue using two stacks?

- **Q5.5.1:** What is the amortized cost of each operation?

**Q5.6 [M]** How would you implement a stack with a `Min()` operation in O(1) time?

- **Q5.6.1:** What is the space cost of your approach?

**Q5.7 [S]** How would you find the next greater element in an array?

- **Q5.7.1:** What is the brute-force complexity?
- **Q5.7.2:** What is the monotonic stack approach, and what is its complexity?

**Q5.8 [S]** How would you find the largest rectangle in a histogram?

- **Q5.8.1:** Which pattern are you using?
- **Q5.8.2:** What are the time and space complexities?

**Q5.9 [S] (Scenario)** A queue must remain bounded under producer overload, and you cannot allow unbounded memory growth.

- **Q5.9.1:** What should happen when capacity is reached?
- **Q5.9.2:** What are the trade-offs between dropping, blocking, and applying backpressure?
- **Q5.9.3:** How would you surface the overload condition to callers or operators?

---

## 6. Searching

**Q6.1 [J]** What is linear search, and when would you use it over binary search?

**Q6.2 [J]** What is binary search, and what precondition does it require?

**Q6.3 [M]** What is the invariant in binary search, and how do you know when to stop?

**Q6.4 [M]** How would you avoid integer overflow in the midpoint calculation, and why does `(low + high) / 2` overflow for large arrays?

**Q6.5 [S]** How would you find the first occurrence of a value in a sorted array with duplicates?

- **Q6.5.1:** What about the last occurrence?
- **Q6.5.2:** What if the value is not present?

**Q6.6 [S]** How would you search in a rotated sorted array, and what invariant does the algorithm rely on?

**Q6.7 [S]** What is "binary search on the answer," and what makes a predicate monotonic enough for this technique?

- **Q6.7.1:** Give an example where it applies.

**Q6.8 [S]** How would you find the square root of a number without using the `sqrt` function?

- **Q6.8.1:** What is the binary search approach?
- **Q6.8.2:** What is Newton's method, and how does it compare?

**Q6.9 [L]** When would you use interpolation search over binary search, and what assumptions does it require?

**Q6.10 [S] (Scenario)** A binary search occasionally loops forever at adjacent boundaries.

- **Q6.10.1:** Which invariant or midpoint update should you review?
- **Q6.10.2:** How would you fix it?
- **Q6.10.3:** What tests would catch this class of bug?

---

## 7. Sorting

**Q7.1 [J]** What is the difference between sorting and searching?

**Q7.2 [J]** What is a stable sort, and why does stability matter?

**Q7.3 [M]** What are the average and worst-case complexities of quicksort, merge sort, and heap sort?

- **Q7.3.1:** When would you pick each?

**Q7.4 [M]** What is the difference between an in-place and an out-of-place sort?

- **Q7.4.1:** Give an example of each.

**Q7.5 [S]** When does quicksort degrade to O(n²), and how would you prevent it?

**Q7.6 [S]** How would you sort a nearly sorted array efficiently?

- **Q7.6.1:** Why does insertion sort perform well here?

**Q7.7 [S]** How would you sort a file larger than memory?

- **Q7.7.1:** What is external sorting, and how does k-way merge fit in?

**Q7.8 [S]** How would you sort an array of 0s, 1s, and 2s in one pass?

- **Q7.8.1:** What is the name of the algorithm, and what invariant does it maintain?

**Q7.9 [S]** What sorting does .NET provide by default, and which of its sorts are stable?

- **Q7.9.1:** When would you implement a custom comparer?

**Q7.10 [S]** How would you sort by multiple keys?

- **Q7.10.1:** What is the cost of comparison-based sorting versus a counting-based approach?

**Q7.11 [L] (Scenario)** You need to sort 10 billion records distributed across many machines. How would you approach it?

- **Q7.11.1:** What partitioning strategy would you use?
- **Q7.11.2:** What are the trade-offs compared to a centralized sort?

**Q7.12 [S] (Scenario)** Report rows with equal sort keys appear in a different order after a code change, and users notice the change.

- **Q7.12.1:** What changed?
- **Q7.12.2:** How would a stable sort fix the issue, and what is the cost of stability?

---

## 8. Recursion & Backtracking

**Q8.1 [J]** What is recursion, and what is a base case?

- **Q8.1.1:** What happens if you forget the base case?

**Q8.2 [M]** How would you compute the factorial of `n` recursively versus iteratively, and when would you prefer each?

**Q8.3 [M]** What is the cost of recursion?

- **Q8.3.1:** What is on the stack at each call?
- **Q8.3.2:** Does C# support tail-call optimization, and what does that mean for deep recursion?

**Q8.4 [S]** What is backtracking, and when would you use it?

- **Q8.4.1:** How do you prune a backtracking search?

**Q8.5 [L]** How do you reason about the space complexity of a recursive function?

- **Q8.5.1:** What changes with mutual recursion?

**Q8.6 [S] (Scenario)** A recursive tree traversal over user-controlled data causes a stack overflow in production.

- **Q8.6.1:** How would you redesign it?
- **Q8.6.2:** What is the iterative approach?
- **Q8.6.3:** What are the trade-offs of the redesign?

**Q8.7 [S]** How would you generate all permutations of a string?

- **Q8.7.1:** What is the time complexity?
- **Q8.7.2:** How would you avoid duplicate permutations when the string contains repeated characters?

**Q8.8 [S]** How would you generate all subsets of a set?

- **Q8.8.1:** What is the time complexity?
- **Q8.8.2:** What about memory?

**Q8.9 [S]** How would you solve N-Queens?

- **Q8.9.1:** What is the state?
- **Q8.9.2:** How do you prune?

**Q8.10 [S]** How would you solve Sudoku?

- **Q8.10.1:** What is the backtracking structure, and how would you optimize it?

**Q8.11 [S]** How would you generate all valid parentheses of `n` pairs?

- **Q8.11.1:** What is the recursion, and what is the pruning condition?

**Q8.12 [S]** How would you find all combinations that sum to a target?

- **Q8.12.1:** How would you avoid duplicate combinations?
- **Q8.12.2:** How would you handle negative numbers?

**Q8.13 [S]** How would you search for a word in a 2D board?

- **Q8.13.1:** What is the backtracking structure?
- **Q8.13.2:** How would you handle visited cells?

---

## 9. Math & Numerical Reasoning

**Q9.1 [J]** What is integer overflow, and when does it happen?

- **Q9.1.1:** How would you prevent it?

**Q9.2 [M]** How would you compute the GCD of two numbers, and what is the complexity of the Euclidean algorithm?

**Q9.3 [M]** What is modular arithmetic, and what are the common pitfalls when using it?

**Q9.4 [M]** What is the safe way to compare two doubles?

- **Q9.4.1:** Why is `==` dangerous for floating-point values?

**Q9.5 [S]** How would you compute `a^b` efficiently?

- **Q9.5.1:** What is the complexity of the approach?
- **Q9.5.2:** What changes when you need modular exponentiation?

**Q9.6 [S]** How would you check whether a number is a power of two?

- **Q9.6.1:** What about a power of three?

**Q9.7 [S]** How would you count the number of set bits in an integer?

- **Q9.7.1:** What is the naive approach?
- **Q9.7.2:** What is Brian Kernighan's algorithm, and how does it improve on the naive approach?

**Q9.8 [S]** How would you determine whether a number is a palindrome without converting it to a string?

- **Q9.8.1:** How would you handle negative numbers?

**Q9.9 [S]** What are the pitfalls of floating-point comparison, and how would you compare two floats safely?

**Q9.10 [S]** How would you detect a near-overflow before it happens?

- **Q9.10.1:** What is the `checked` arithmetic approach, and when would you use it?

**Q9.11 [S]** How would you handle floating-point precision in a financial calculation?

- **Q9.11.1:** When would `decimal` be the right type?

**Q9.12 [S]** What is a sentinel value, and when is it dangerous?

**Q9.13 [S]** What is the maximum safe size for a buffer allocated per request?

- **Q9.13.1:** What would you do when input exceeds that size?

**Q9.14 [L] (Scenario)** You must design an algorithm that is safe for arbitrary untrusted input, including hostile input intended to cause denial of service.

- **Q9.14.1:** What bounds would you set on time, memory, and recursion depth?
- **Q9.14.2:** How would you enforce them?

**Q9.15 [S] (Scenario)** A calculation over large identifiers occasionally becomes negative in production.

- **Q9.15.1:** What happened?
- **Q9.15.2:** How would you detect and fix it?
- **Q9.15.3:** How would you design the algorithm so it cannot overflow for any 64-bit input?

---

## 10. Two Pointers, Sliding Window & Prefix Techniques

**Q10.1 [M]** What is the two-pointer technique, and what preconditions does it require?

**Q10.2 [M]** What is the sliding window technique, and how does it differ from two pointers?

**Q10.3 [M]** What is a prefix sum, and when would you use one?

**Q10.4 [S]** What is a difference array, and when would you use one?

**Q10.5 [S]** What is a cumulative-count map, and when would you use one? Give an example.

**Q10.6 [S]** How would you find a pair in a sorted array that sums to a target?

- **Q10.6.1:** What is the two-pointer approach?
- **Q10.6.2:** What about an unsorted array?

**Q10.7 [S]** How would you remove duplicates from a sorted array in place?

- **Q10.7.1:** What invariant does the algorithm maintain?

**Q10.8 [S]** How would you find the longest substring with at most `k` distinct characters?

- **Q10.8.1:** Which technique are you using?
- **Q10.8.2:** How do you handle the window shrinking correctly?

**Q10.9 [S]** How would you find the minimum window substring containing all characters of a target string?

- **Q10.9.1:** What is the complexity of the approach?
- **Q10.9.2:** What edge cases would you test?

**Q10.10 [S]** How would you partition an array around a pivot?

- **Q10.10.1:** What is the Dutch national flag problem, and how does it relate?

**Q10.11 [M]** How would you answer multiple range-sum queries on a static array?

- **Q10.11.1:** What is the preprocessing cost, and what is the per-query cost?

**Q10.12 [S]** How would you compute the product of all elements except self, without using division?

- **Q10.12.1:** What is the prefix-and-suffix approach?
- **Q10.12.2:** What is the space complexity, and how would you reduce it?

**Q10.13 [S]** How would you count subarrays with a given sum?

- **Q10.13.1:** What is the prefix-sum-with-hashmap approach?
- **Q10.13.2:** What changes if the array can contain negative numbers?

**Q10.14 [L]** How would you answer range queries with updates on a large array?

- **Q10.14.1:** What data structure would you use, and what is the complexity trade-off?

**Q10.15 [S] (Scenario)** A sliding-window algorithm gives incorrect results when the input contains negative values.

- **Q10.15.1:** Why do negative values invalidate the sliding window technique?
- **Q10.15.2:** What would you use instead?

**Q10.16 [L] (Scenario)** You must design an algorithm that works on a stream where you cannot see the whole data at once.

- **Q10.16.1:** What changes about the algorithmic approach?
- **Q10.16.2:** What guarantees can and cannot be provided?

---

## 11. Intervals

**Q11.1 [M]** How would you detect whether two intervals overlap?

- **Q11.1.1:** What changes if the intervals are closed versus open?

**Q11.2 [M]** How would you merge overlapping intervals?

- **Q11.2.1:** What is the time complexity, and what precondition do you need?

**Q11.3 [S]** How would you find the maximum number of overlapping intervals at any point in time?

- **Q11.3.1:** What is the sweep-line approach?

**Q11.4 [S]** How would you schedule the maximum number of non-overlapping intervals?

- **Q11.4.1:** What is the greedy choice, and why does it work?

**Q11.5 [S]** How would you insert an interval into a sorted list of non-overlapping intervals?

- **Q11.5.1:** What is the complexity?
- **Q11.5.2:** What edge cases would you handle?

**Q11.6 [S]** How would you find the minimum number of meeting rooms needed?

- **Q11.6.1:** What is the heap-based approach?
- **Q11.6.2:** What is the sweep-line approach, and how do they compare?

**Q11.7 [S]** How would you find the free time between calendar events across multiple calendars?

- **Q11.7.1:** What data structure would you use?
- **Q11.7.2:** What changes when events are in different time zones?

---

## 12. Trees

**Q12.1 [J]** What is a binary tree, and how does it differ from a binary search tree?

**Q12.2 [J]** What is the height of a tree, and how does it differ from the depth of a node?

**Q12.3 [M]** How would you traverse a tree in-order, pre-order, post-order, and level-order?

**Q12.4 [M]** What is the complexity of a BST search, including the worst case?

**Q12.5 [S]** How would you check whether a binary tree is balanced?

- **Q12.5.1:** What is the complexity of the naive approach?
- **Q12.5.2:** What is the bottom-up approach, and how does it improve the complexity?

**Q12.6 [S]** How would you find the lowest common ancestor of two nodes?

- **Q12.6.1:** What changes if the tree is a BST?
- **Q12.6.2:** What changes if the tree is a general tree?

**Q12.7 [S]** How would you validate a binary search tree?

- **Q12.7.1:** What is the pitfall with a naive check that only compares each node to its immediate children?
- **Q12.7.2:** What approach would you use instead?

**Q12.8 [S]** How would you serialize and deserialize a binary tree?

- **Q12.8.1:** What format would you use, and how would you represent null children?

**Q12.9 [S]** How would you find the diameter of a binary tree?

- **Q12.9.1:** How does the diameter differ from the height?

**Q12.10 [S]** How would you convert a sorted array to a balanced BST?

- **Q12.10.1:** What is the recursion structure?

**Q12.11 [S]** How would you find the kth smallest element in a BST?

- **Q12.11.1:** What if you cannot modify the tree?
- **Q12.11.2:** What about a heap-based approach?

**Q12.12 [S]** How would you invert a binary tree iteratively and recursively?

**Q12.13 [S]** How would you compare two binary trees for structural and value equality?

**Q12.14 [L]** How would you store a tree in a database for efficient querying?

- **Q12.14.1:** What are the trade-offs of the approaches you would consider?

---

## 13. Heaps & Priority Queues

**Q13.1 [J]** What is a heap, and how does it differ from a binary search tree?

**Q13.2 [M]** What are the costs of push, pop, and peek on a heap?

**Q13.3 [S]** When would you use a heap over a sorted collection?

- **Q13.3.1:** What are the trade-offs between the two?

**Q13.4 [M]** How would you find the `k` largest elements in an array?

- **Q13.4.1:** What is the heap-based approach, and what is its complexity?

**Q13.5 [S]** How would you find the median of a stream of numbers?

- **Q13.5.1:** What data structures would you combine?
- **Q13.5.2:** What is the complexity of each operation?

**Q13.6 [S]** How would you merge `k` sorted lists?

- **Q13.6.1:** What is the heap-based approach, and what is its complexity?

**Q13.7 [S]** How would you find the top `k` frequent elements in an array?

- **Q13.7.1:** What is the heap-based approach?
- **Q13.7.2:** What about a bucket-sort approach?

**Q13.8 [S]** How would you implement a max-heap using `PriorityQueue<TElement, TPriority>` in .NET?

- **Q13.8.1:** What is the default behavior, and how would you invert it?

**Q13.9 [S] (Scenario)** A scheduler needs to return all jobs due before a given timestamp.

- **Q13.9.1:** Would a heap, a sorted collection, or a database index fit best?
- **Q13.9.2:** What is the per-operation cost of each?
- **Q13.9.3:** What changes if the schedule must survive a process restart?

---

## 14. Graphs & Topological Ordering

**Q14.1 [J]** What is a graph, and how does it differ from a tree?

**Q14.2 [J]** What is the difference between a directed and undirected graph?

- **Q14.2.1:** What about weighted versus unweighted graphs?

**Q14.3 [M]** How would you represent a graph, and when would you choose an adjacency list versus a matrix?

**Q14.4 [M]** What is BFS, and when would you use it over DFS?

**Q14.5 [M]** What is DFS, and what are its common applications?

**Q14.6 [M]** What is a topological sort, and when is it applicable?

**Q14.7 [S]** How would you find the shortest path in an unweighted graph?

- **Q14.7.1:** What changes for a weighted graph?

**Q14.8 [S]** How would you detect a cycle in a directed graph?

- **Q14.8.1:** What about an undirected graph, and how does the approach differ?

**Q14.9 [S]** How would you find all connected components in a graph, and what is the complexity?

**Q14.10 [S]** How would you clone a graph, and how would you handle cycles?

**Q14.11 [S]** How would you determine whether a graph is bipartite?

- **Q14.11.1:** What is the coloring approach?

**Q14.12 [S]** How would you find the shortest path in a grid with obstacles?

- **Q14.12.1:** What is the BFS approach, and what about multi-source BFS?

**Q14.13 [S]** How would you count the number of islands in a grid?

- **Q14.13.1:** What is the DFS approach?
- **Q14.13.2:** What about Union-Find?

**Q14.14 [S]** How would you find the shortest path with weights in a large graph?

- **Q14.14.1:** What is Dijkstra's algorithm, and what is its complexity?

**Q14.15 [S]** How would you find the minimum spanning tree?

- **Q14.15.1:** What is the difference between Kruskal and Prim, and when would you use each?

**Q14.16 [S]** How would you find strongly connected components in a directed graph?

- **Q14.16.1:** What is Tarjan's algorithm, and how does it work?

**Q14.17 [M]** How would you detect a cycle in a DAG?

- **Q14.17.1:** What is the in-degree approach?
- **Q14.17.2:** What about DFS with state tracking?

**Q14.18 [S]** How would you schedule tasks with dependencies?

- **Q14.18.1:** What is the topological order approach?
- **Q14.18.2:** What changes if dependencies are added or removed dynamically?

**Q14.19 [S]** How would you find all valid course orderings given a set of prerequisites?

- **Q14.19.1:** What is the complexity of the approach, and what happens as the number of orderings grows?

**Q14.20 [S]** How would you determine whether a schedule is impossible given a set of dependencies?

**Q14.21 [S]** How would you find the longest path in a DAG?

- **Q14.21.1:** What is the topological-sort-plus-DP approach?

**Q14.22 [S] (Scenario)** A shortest-path implementation returns incorrect results on graphs that include negative edges.

- **Q14.22.1:** What assumption was violated?
- **Q14.22.2:** What algorithm would you use instead?
- **Q14.22.3:** What is the complexity trade-off?

**Q14.23 [L] (Scenario)** You need to detect deployment cycles in a service dependency graph that spans dozens of services.

- **Q14.23.1:** What traversal and state representation would you use?
- **Q14.23.2:** How would you visualize the graph so operators can act on it?

---

## 15. Greedy & Dynamic Programming

**Q15.1 [M]** What is a greedy algorithm, and when does it work?

- **Q15.1.1:** When does it fail?

**Q15.2 [M]** What is the difference between greedy and dynamic programming, and how do you tell them apart for a new problem?

**Q15.3 [M]** What is dynamic programming, and what two properties must a problem have for it to apply?

**Q15.4 [M]** What is the difference between memoization and tabulation, and when would you use each?

**Q15.5 [S]** What is interval DP, and when would you use it?

**Q15.6 [S]** What is state-machine DP, and when would you use it?

**Q15.7 [S]** How would you schedule the maximum number of non-overlapping intervals?

- **Q15.7.1:** What is the greedy choice, and why does sorting by end time work?

**Q15.8 [S]** How would you make change with the fewest coins?

- **Q15.8.1:** When does greedy fail, and what is the DP approach?

**Q15.9 [S]** How would you find the minimum number of platforms needed at a train station given arrival and departure times?

- **Q15.9.1:** What is the greedy choice, and what is its complexity?

**Q15.10 [S]** How would you find the minimum number of jumps to reach the end of an array?

- **Q15.10.1:** What is the greedy approach?
- **Q15.10.2:** What is the DP approach?

**Q15.11 [S]** How would you prove a greedy algorithm is correct?

- **Q15.11.1:** What is an exchange argument?

**Q15.12 [L]** When would you prefer a greedy solution over DP, even when both are correct?

**Q15.13 [S]** How would you find the nth Fibonacci number efficiently?

- **Q15.13.1:** What is the space-optimized DP?
- **Q15.13.2:** What is the matrix-exponentiation approach?

**Q15.14 [S]** How would you find the length of the longest increasing subsequence?

- **Q15.14.1:** What is the O(n²) DP?
- **Q15.14.2:** What is the O(n log n) approach?

**Q15.15 [S]** How would you solve the 0/1 knapsack problem?

- **Q15.15.1:** What is the state, what is the transition, and what is the complexity?

**Q15.16 [S]** How would you find the longest common subsequence of two strings?

- **Q15.16.1:** What is the DP table, and how would you optimize its space?

**Q15.17 [S]** How would you count the number of ways to climb stairs?

- **Q15.17.1:** What is the DP formulation?
- **Q15.17.2:** What is the space-optimized version?

**Q15.18 [S]** How would you find the minimum edit distance between two strings?

- **Q15.18.1:** What is the state, the transition, and the complexity?

**Q15.19 [S]** How would you find the maximum sum subarray?

- **Q15.19.1:** What is Kadane's algorithm, and how does it relate to the DP formulation?

**Q15.20 [S]** How would you partition a string so that every part is a palindrome, minimizing the number of cuts?

- **Q15.20.1:** What is the DP state, and what preprocessing helps?

**Q15.21 [S]** How would you solve the coin-change problem with minimum coins?

- **Q15.21.1:** What is the state, and what is the transition?

**Q15.22 [S]** How would you solve the word-break problem?

- **Q15.22.1:** What is the DP formulation, and what is the complexity?

**Q15.23 [S]** How would you reconstruct the actual solution from a DP table?

- **Q15.23.1:** What is the backtracking approach?

**Q15.24 [L]** How would you determine whether a new problem is DP or greedy?

- **Q15.24.1:** What signals tell you?

**Q15.25 [A] (Scenario)** A DP state space grows large enough that the algorithm no longer meets its time or memory budget. What alternatives would you consider?

- **Q15.25.1:** How would you decide between approximation, a different formulation, or a change in requirements?

---

## 16. Union-Find, Tries & Monotonic Structures

### Union-Find

**Q16.1 [M]** What is Union-Find, and what operations does it support?

**Q16.2 [M]** What is path compression, and what effect does it have on complexity?

**Q16.3 [S]** What is the complexity of Union-Find with path compression and union by rank?

- **Q16.3.1:** What about without either optimization?

**Q16.4 [S]** How would you detect a cycle in an undirected graph using Union-Find?

- **Q16.4.1:** What is the complexity, and what is the alternative approach?

**Q16.5 [S]** How would you find the number of connected components in a graph?

- **Q16.5.1:** How do Union-Find and BFS compare for this task?

**Q16.6 [S]** How would you find the redundant edge in a graph that should be a tree but has one extra edge?

**Q16.7 [S]** How would you implement Union-Find in C#?

- **Q16.7.1:** What is the interface, and how would you handle equality of elements?

**Q16.8 [S]** When would you use Union-Find over BFS or DFS?

- **Q16.8.1:** What are the trade-offs?

### Tries & Prefix Structures

**Q16.9 [M]** What is a trie, and when would you use one?

**Q16.10 [S]** How would you implement autocomplete?

- **Q16.10.1:** What is the trie structure, and how would you rank results?

**Q16.11 [S]** How would you find all words with a given prefix?

- **Q16.11.1:** What is the traversal, and what is the complexity?

**Q16.12 [S]** How would you implement a word dictionary with wildcard search, including `.` matching any character?

**Q16.13 [S]** What is the space cost of a trie, and how would you reduce it?

**Q16.14 [S] (Scenario)** A prefix-search feature must support millions of terms with low latency.

- **Q16.14.1:** When would a trie be the right choice, and when would a search engine be more appropriate?
- **Q16.14.2:** What is the trade-off between the two?

**Q16.15 [S]** How would you find the longest common prefix of a set of strings?

- **Q16.15.1:** What is the trie approach?
- **Q16.15.2:** What is a simpler approach, and when is it preferable?

### Monotonic Structures

**Q16.16 [S]** What is a monotonic stack, and when would you use one?

**Q16.17 [S]** How would you find the next greater element using a monotonic stack, and what is the complexity?

**Q16.18 [S]** How would you find the largest rectangle in a histogram using a monotonic stack?

**Q16.19 [S]** What is a monotonic queue, and when would you use one?

**Q16.20 [S]** How would you find the maximum in every sliding window of an array?

- **Q16.20.1:** What is the deque-based approach, and what is its complexity?

**Q16.21 [S]** How would you find the sum of subarray minimums efficiently?

- **Q16.21.1:** What is the monotonic stack approach?

---

## 17. Streaming, External Data & Large-Scale Processing

### Streaming Algorithms

**Q17.1 [S]** What is a streaming algorithm, and what constraints does it operate under?

**Q17.2 [S] (Scenario)** A stream of integers is too large to retain in memory, and you must continuously report the top 100 values.

- **Q17.2.1:** What is the heap approach, and what is the cost per element?
- **Q17.2.2:** What about an approximate algorithm, and when would that be acceptable?

**Q17.3 [S]** How would you estimate the number of distinct elements in a stream?

- **Q17.3.1:** What is HyperLogLog, and what is the trade-off?

**Q17.4 [S]** What is reservoir sampling, and when would you use it?

**Q17.5 [S]** How would you compute a running median over a stream?

- **Q17.5.1:** What data structures would you use?

**Q17.6 [S]** How would you count the frequency of elements in a stream with bounded memory?

- **Q17.6.1:** What is the trade-off between exact and approximate counting?

**Q17.7 [S]** How would you detect heavy hitters in a stream?

- **Q17.7.1:** What is the Misra-Gries algorithm?

**Q17.8 [L]** What is the difference between exact and approximate streaming algorithms, and when would you use each?

### External Data & Large-Scale Processing

**Q17.9 [S]** How would you sort a file larger than available memory?

- **Q17.9.1:** What is external sorting, and how would you merge the sorted chunks?

**Q17.10 [S]** How would you find duplicates in a 1 TB dataset?

- **Q17.10.1:** What is the hash-based approach?
- **Q17.10.2:** When would multiple passes be required?

**Q17.11 [S]** How would you join two large tables without loading both into memory?

- **Q17.11.1:** What is the sort-merge join, and what is the hash join?

**Q17.12 [S]** How would you find the most frequent element in a huge dataset?

- **Q17.12.1:** What is the streaming approach, and what about MapReduce?

**Q17.13 [S]** How would you deduplicate a stream of events when you cannot store all identifiers?

- **Q17.13.1:** What is a Bloom filter, and what is the trade-off?

**Q17.14 [L]** When would you delegate computation to a database or search engine instead of implementing it yourself?

- **Q17.14.1:** What are the trade-offs of doing so?

---

## 18. Concurrency-Aware Structures

**Q18.1 [S]** What is a thread-safe collection, and what guarantees does it provide?

**Q18.2 [S]** What is the difference between `ConcurrentDictionary<TKey,TValue>` and a locked `Dictionary<TKey,TValue>`?

- **Q18.2.1:** When would you use each?

**Q18.3 [S]** How would you implement a producer-consumer queue?

- **Q18.3.1:** What is a bounded channel, and what happens when the queue is full?

**Q18.4 [S] (Scenario)** Two threads use a `ConcurrentDictionary<TKey,TValue>` but still create the same expensive value twice under load.

- **Q18.4.1:** Which compound operation needs stronger semantics?
- **Q18.4.2:** How would you fix it, and what is the cost of the fix?

**Q18.5 [S]** How would you implement a rate limiter?

- **Q18.5.1:** What is the token-bucket approach?
- **Q18.5.2:** What is the sliding-window approach?

**Q18.6 [S] (Scenario)** A rate limiter enforces limits correctly on one instance, but the fleet as a whole exceeds the intended global limit.

- **Q18.6.1:** What state and consistency trade-offs arise?
- **Q18.6.2:** How would you coordinate limits across replicas?

**Q18.7 [S] (Scenario)** A parallel graph traversal misses nodes or processes some nodes repeatedly.

- **Q18.7.1:** How should visited-state updates be synchronized?
- **Q18.7.2:** What are the trade-offs of the synchronization approach?

**Q18.8 [S]** How would you parallelize merge sort?

- **Q18.8.1:** What is the partition strategy?
- **Q18.8.2:** When does adding parallelism stop helping?

**Q18.9 [L]** When would you use a lock-free structure over a locked one?

- **Q18.9.1:** What is the complexity cost of the choice?

---

## 19. Performance-Aware C# & Boundary Safety

### Performance-Aware C#

**Q19.1 [S]** How does boxing affect a data-structure-heavy algorithm, and how would you avoid it?

**Q19.2 [S]** When does LINQ introduce allocation in a hot loop, and how would you rewrite it?

**Q19.3 [S]** When would you use `Span<T>` in an algorithm, and what constraints does it impose?

**Q19.4 [S]** When would you use `ArrayPool<T>`, and what is the reset requirement?

**Q19.5 [S]** How does recursion depth affect stack usage, and when would you convert to iteration?

**Q19.6 [S]** What is the cost of a hash collision on a `Dictionary<TKey,TValue>`, and how would you reduce it?

**Q19.7 [S]** How would you choose a hash function, and what properties should it have?

**Q19.8 [S]** What is the cost of a comparison-based sort versus a counting sort, and when would you use each?

**Q19.9 [S] (Scenario)** A microbenchmark shows a speedup after an optimization, but end-to-end latency is unchanged.

- **Q19.9.1:** Which bottleneck assumption was wrong?
- **Q19.9.2:** How would you find the real bottleneck?

**Q19.10 [L]** How would you decide between optimizing an algorithm and changing the data structure?

- **Q19.10.1:** What evidence would you collect to justify the choice?

### Boundary Safety

**Q19.11 [M]** What is the safe way to compare two doubles?

- **Q19.11.1:** Why is `==` dangerous for floating-point values?

**Q19.12 [S]** How would you detect a near-overflow before it happens?

- **Q19.12.1:** What is the checked-arithmetic approach?

**Q19.13 [S]** How would you handle floating-point precision in a financial calculation?

- **Q19.13.1:** When would `decimal` be the right type?

**Q19.14 [S]** What is a sentinel value, and when is it dangerous?

**Q19.15 [S]** How would you handle Unicode text correctly?

- **Q19.15.1:** What is the difference between `char` values and code points?
- **Q19.15.2:** What is a grapheme cluster, and why does it matter?

**Q19.16 [S]** What is the maximum safe size for a buffer allocated per request?

- **Q19.16.1:** What would you do if input is larger?

**Q19.17 [L] (Scenario)** You must design an algorithm that is safe for arbitrary untrusted input, including hostile input intended to cause denial of service.

- **Q19.17.1:** What bounds would you set on time, memory, and recursion depth?
- **Q19.17.2:** How would you enforce them?

---

## 20. Code Reading & Debugging

For each snippet: state what it does, identify what is wrong or risky, and propose the fix.

**Q20.1 [S] (Code)** What is wrong with this binary search, how would you fix it, and what tests would catch the bug?

```csharp
int BinarySearch(int[] arr, int target) {
    int lo = 0, hi = arr.Length;
    while (lo < hi) {
        int mid = (lo + hi) / 2;
        if (arr[mid] == target) return mid;
        if (arr[mid] < target) lo = mid + 1;
        else hi = mid;
    }
    return -1;
}
```

- **Q20.1.1:** Which invariant is being violated, and how would you restate it correctly?

**Q20.2 [S] (Code)** What assumption is missing from this sliding-window implementation, and how would you fix it?

```csharp
int LongestSubstring(string s, int k) {
    var count = new Dictionary<char, int>();
    int left = 0, max = 0;
    for (int right = 0; right < s.Length; right++) {
        count[s[right]] = count.GetValueOrDefault(s[right]) + 1;
        while (count.Count > k) {
            count[s[left]]--;
            if (count[s[left]] == 0) count.Remove(s[left]);
            left++;
        }
        max = Math.Max(max, right - left + 1);
    }
    return max;
}
```

- **Q20.2.1:** What edge cases would you test?

**Q20.3 [S] (Code)** What precondition does this two-pointer sum assume, and what happens if it is violated?

```csharp
bool HasPair(int[] arr, int target) {
    int left = 0, right = arr.Length - 1;
    while (left < right) {
        int sum = arr[left] + arr[right];
        if (sum == target) return true;
        if (sum < target) left++;
        else right--;
    }
    return false;
}
```

- **Q20.3.1:** How would you fix it for an unsorted input?

**Q20.4 [S] (Code)** Is this cycle-detection implementation correct, what is its space complexity, and how would you improve it?

```csharp
bool HasCycle(Node head) {
    var visited = new HashSet<Node>();
    while (head != null) {
        if (visited.Contains(head)) return true;
        visited.Add(head);
        head = head.Next;
    }
    return false;
}
```

- **Q20.4.1:** What is the Floyd's cycle-detection alternative, and when would it be preferable?

**Q20.5 [S] (Code)** What edge case does this interval-merge implementation mishandle, and how would you fix it?

```csharp
int[][] Merge(int[][] intervals) {
    Array.Sort(intervals, (a, b) => a[0].CompareTo(b[0]));
    var result = new List<int[]>();
    foreach (var i in intervals) {
        if (result.Count == 0 || result[^1][1] < i[0]) result.Add(i);
        else result[^1][1] = Math.Max(result[^1][1], i[1]);
    }
    return result.ToArray();
}
```

- **Q20.5.1:** What tests would catch the missing case?

**Q20.6 [S] (Code)** Is this top-k-frequent-elements implementation efficient enough, and how would you improve it?

```csharp
int[] TopK(int[] nums, int k) {
    var freq = new Dictionary<int, int>();
    foreach (var n in nums) freq[n] = freq.GetValueOrDefault(n) + 1;
    return freq.OrderByDescending(p => p.Value).Take(k).Select(p => p.Key).ToArray();
}
```

- **Q20.6.1:** What is the complexity, and what alternative would you use?

**Q20.7 [S] (Code)** What is wrong with this LRU cache implementation, and what data structure is missing?

```csharp
class LRU {
    private Dictionary<int, int> _map = new();
    private int _cap;
    public LRU(int cap) { _cap = cap; }
    public int Get(int key) => _map.GetValueOrDefault(key, -1);
    public void Put(int key, int value) {
        if (_map.Count >= _cap && !_map.ContainsKey(key)) _map.Remove(_map.Keys.First());
        _map[key] = value;
    }
}
```

- **Q20.7.1:** What operations must be constant-time for a correct LRU, and how would you achieve them?

**Q20.8 [S] (Code)** What is the complexity of this balance-check implementation, and how would you optimize it?

```csharp
bool IsBalanced(Node root) {
    if (root == null) return true;
    int lh = Height(root.Left);
    int rh = Height(root.Right);
    return Math.Abs(lh - rh) <= 1 && IsBalanced(root.Left) && IsBalanced(root.Right);
}
int Height(Node n) => n == null ? 0 : 1 + Math.Max(Height(n.Left), Height(n.Right));
```

- **Q20.8.1:** What is the bottom-up approach that reduces the complexity?

**Q20.9 [S] (Code)** What is missing from this BFS implementation, and how would you fix it?

```csharp
int ShortestPath(int[][] graph, int start, int end) {
    var queue = new Queue<int>();
    queue.Enqueue(start);
    int dist = 0;
    while (queue.Count > 0) {
        int size = queue.Count;
        for (int i = 0; i < size; i++) {
            int node = queue.Dequeue();
            if (node == end) return dist;
            foreach (var n in graph[node]) queue.Enqueue(n);
        }
        dist++;
    }
    return -1;
}
```

- **Q20.9.1:** What happens with a graph that contains cycles?

**Q20.10 [S] (Code)** What is the complexity of this TwoSum implementation, and how would you optimize it?

```csharp
int[] TwoSum(int[] nums, int target) {
    for (int i = 0; i < nums.Length; i++)
        for (int j = i + 1; j < nums.Length; j++)
            if (nums[i] + nums[j] == target) return new[] { i, j };
    return new int[0];
}
```

- **Q20.10.1:** What is the hash-based alternative, and what are the trade-offs?

**Q20.11 [S] (Code)** Is this recursive linked-list reversal correct, and what is its space complexity?

```csharp
Node Reverse(Node head) {
    if (head == null || head.Next == null) return head;
    var newHead = Reverse(head.Next);
    head.Next.Next = head;
    head.Next = null;
    return newHead;
}
```

- **Q20.11.1:** How would you do it iteratively, and when would the iterative approach be preferable?

---

## 21. Scenario-Based Interviews

Long-form scenarios for a 20–40 minute interview conversation. Each opens with a realistic situation; follow-ups explore diagnosis, trade-offs, and prevention.

**Q21.1 [S] (Scenario)** A list may contain millions of duplicate identifiers, and you must return unique values while preserving the first occurrence of each.

*Short alternative (optional):* "How would you deduplicate a large collection while preserving order?"

- **Q21.1.1:** What data structure would you use, and what is the memory cost?
- **Q21.1.2:** What changes if the list does not fit in memory?

**Q21.2 [S] (Scenario)** A sorted array contains repeated timestamps, and you must find the first and last occurrence of a given timestamp in logarithmic time.

- **Q21.2.1:** What is the binary search variant?
- **Q21.2.2:** What if the value is not present?
- **Q21.2.3:** What boundary cases would you test?

**Q21.3 [S] (Scenario)** A stream of integers is too large to retain, and you must continuously report the top 100 values.

- **Q21.3.1:** What is the heap-based approach, and what is the complexity per element?
- **Q21.3.2:** How would you handle duplicates?

**Q21.4 [S] (Scenario)** Two individually sorted result streams must be merged without materializing both.

- **Q21.4.1:** What data structure would you use?
- **Q21.4.2:** What is the iteration model?
- **Q21.4.3:** What changes with `k` streams?

**Q21.5 [S] (Scenario)** A recursive tree traversal over user-controlled data causes stack overflow in production.

- **Q21.5.1:** How would you redesign it?
- **Q21.5.2:** What is the iterative approach?
- **Q21.5.3:** What are the trade-offs of the redesign?

**Q21.6 [S] (Scenario)** A string algorithm behaves incorrectly for emoji and combining characters.

- **Q21.6.1:** What assumption failed?
- **Q21.6.2:** What is a code point, and what is a grapheme cluster?
- **Q21.6.3:** How would you fix the algorithm?

**Q21.7 [S] (Scenario)** A calculation over large identifiers occasionally becomes negative in production.

- **Q21.7.1:** What happened?
- **Q21.7.2:** How would you detect it?
- **Q21.7.3:** How would you prevent it?

**Q21.8 [S] (Scenario)** An algorithm is correct for ordinary input but becomes quadratic for already-sorted data.

- **Q21.8.1:** Where is the weak assumption?
- **Q21.8.2:** How would you find and replace it?
- **Q21.8.3:** What tests would catch this class of bug?

**Q21.9 [S] (Scenario)** A cache requires constant-time reads, writes, and least-recently-used eviction.

- **Q21.9.1:** Which structures would you combine?
- **Q21.9.2:** What is the complexity of each operation?
- **Q21.9.3:** How would you make it thread-safe?
- **Q21.9.4:** What changes if the eviction policy becomes configurable?

**Q21.10 [S] (Scenario)** A service must process jobs ordered by priority, then by creation time within the same priority.

- **Q21.10.1:** How would you model stable priority ordering?
- **Q21.10.2:** What data structure would you use?
- **Q21.10.3:** How does `PriorityQueue<TElement, TPriority>` in .NET affect the design?

**Q21.11 [S] (Scenario)** A scheduler must return all jobs due before a given timestamp.

- **Q21.11.1:** Would a heap, a sorted collection, or a database index fit best?
- **Q21.11.2:** What is the per-operation cost of each?
- **Q21.11.3:** What changes if the schedule must survive a process restart?

**Q21.12 [S] (Scenario)** A high-read configuration snapshot changes rarely but is accessed concurrently by many threads.

- **Q21.12.1:** Would immutability or locking be simpler?
- **Q21.12.2:** What is the publication mechanism?
- **Q21.12.3:** What about a versioned snapshot that readers can pin?

**Q21.13 [S] (Scenario)** A deduplication service must remember identifiers for only ten minutes, and the volume is high.

- **Q21.13.1:** How would the time-window expiration shape the data structure?
- **Q21.13.2:** What about a ring buffer?
- **Q21.13.3:** What about a cleanup thread or timing wheel?

**Q21.14 [S] (Scenario)** A prefix-search feature must support millions of terms with low latency.

- **Q21.14.1:** When would a trie help?
- **Q21.14.2:** When would a search engine be more appropriate?
- **Q21.14.3:** What is the trade-off?

**Q21.15 [S] (Scenario)** A graph of service dependencies must detect deployment cycles across dozens of services.

- **Q21.15.1:** Which traversal and state representation would you use?
- **Q21.15.2:** How would you detect a cycle during DFS?
- **Q21.15.3:** What about a topological-sort approach?

**Q21.16 [S] (Scenario)** A queue must remain bounded under producer overload.

- **Q21.16.1:** What behavior should occur when capacity is reached?
- **Q21.16.2:** What are the trade-offs between dropping, blocking, and applying backpressure?
- **Q21.16.3:** How would you surface the overload condition to operators?

**Q21.17 [S] (Scenario)** A previously linear endpoint becomes slow after a nested lookup is added.

- **Q21.17.1:** How would you expose the hidden quadratic work?
- **Q21.17.2:** What would you profile?
- **Q21.17.3:** How would you fix it?

**Q21.18 [S] (Scenario)** A hash-based lookup degrades unexpectedly under load.

- **Q21.18.1:** Which equality, hash-code, collision, and mutable-key issues would you inspect?
- **Q21.18.2:** How would you test for the issue?
- **Q21.18.3:** How would you fix it?

**Q21.19 [S] (Scenario)** Memory grows in proportion to request count after adding deduplication to a service.

- **Q21.19.1:** Which eviction or retention rule is missing?
- **Q21.19.2:** What is the fix, and what is the trade-off?

**Q21.20 [S] (Scenario)** A parallel implementation is slower than the sequential one.

- **Q21.20.1:** How would partition size, synchronization, allocation, and CPU limits explain it?
- **Q21.20.2:** What would you measure?
- **Q21.20.3:** How would you fix it?

**Q21.21 [S] (Scenario)** A LINQ pipeline enumerates an expensive source several times.

- **Q21.21.1:** How would you detect it?
- **Q21.21.2:** How would you restructure it?
- **Q21.21.3:** When is multiple enumeration actually acceptable?

**Q21.22 [S] (Scenario)** Report rows with equal sort keys appear in a different order after a code change, and users notice the change.

- **Q21.22.1:** What changed?
- **Q21.22.2:** How would a stable sort fix it?
- **Q21.22.3:** What is the cost of stability?

**Q21.23 [S] (Scenario)** A microbenchmark shows a speedup, but end-to-end latency is unchanged.

- **Q21.23.1:** Which bottleneck assumption was wrong?
- **Q21.23.2:** How would you find the real bottleneck?
- **Q21.23.3:** What would you measure next?

**Q21.24 [S] (Scenario)** A binary search occasionally loops forever at adjacent boundaries.

- **Q21.24.1:** Which invariant or midpoint update should you review?
- **Q21.24.2:** How would you fix it?
- **Q21.24.3:** What tests would catch this class of bug?

**Q21.25 [S] (Scenario)** A shortest-path implementation returns incorrect results on graphs with negative edges.

- **Q21.25.1:** Which assumption was violated?
- **Q21.25.2:** What algorithm would you use instead?
- **Q21.25.3:** What is the complexity trade-off?

**Q21.26 [S] (Scenario)** Two threads use a `ConcurrentDictionary<TKey,TValue>` but still create the same expensive value twice.

- **Q21.26.1:** What compound operation needs stronger semantics?
- **Q21.26.2:** How would you fix it?
- **Q21.26.3:** What is the cost of the fix?

**Q21.27 [S] (Scenario)** A consumer crashes after producing a side effect but before acknowledging the work.

- **Q21.27.1:** How should idempotency affect the algorithm?
- **Q21.27.2:** Where would you store the idempotency key?
- **Q21.27.3:** What should the retry behavior be?

**Q21.28 [S] (Scenario)** A work queue grows without limit during a dependency outage.

- **Q21.28.1:** How would backpressure and admission control change the design?
- **Q21.28.2:** What would you drop, and how would you decide?
- **Q21.28.3:** How would you surface the problem to operators?

**Q21.29 [S] (Scenario)** A rate limiter works on one instance but exceeds the global limit across replicas.

- **Q21.29.1:** What state and consistency trade-offs arise?
- **Q21.29.2:** How would you coordinate?
- **Q21.29.3:** What is the alternative if strict global limits are too costly?

**Q21.30 [S] (Scenario)** A parallel graph traversal misses nodes or processes them repeatedly.

- **Q21.30.1:** How should visited-state updates be synchronized?
- **Q21.30.2:** What is the trade-off?
- **Q21.30.3:** What about a lock-free approach?

**Q21.31 [S] (Scenario)** A cancellation request arrives midway through a long computation.

- **Q21.31.1:** Where should cancellation checks occur?
- **Q21.31.2:** What cleanup is needed?
- **Q21.31.3:** How would you handle partial results?

**Q21.32 [S] (Scenario)** An approximate result could meet the business need at a fraction of the cost of an exact one.

- **Q21.32.1:** How would you establish an acceptable error bound?
- **Q21.32.2:** What would you measure?
- **Q21.32.3:** When would you still prefer an exact result?

**Q21.33 [L] (Scenario)** A team proposes implementing search ranking, caching, and scheduling from scratch rather than using proven systems.

- **Q21.33.1:** Which capabilities should use proven systems instead?
- **Q21.33.2:** What is the cost of building, and what is the cost of buying?

**Q21.34 [L] (Scenario)** An exact aggregation cannot meet its latency target at current scale.

- **Q21.34.1:** Would precomputation, approximation, partitioning, or a changed requirement fit best?
- **Q21.34.2:** What is the trade-off of each?
- **Q21.34.3:** What would you measure to know the choice was right?

**Q21.35 [L] (Scenario)** A critical algorithm has excellent average behavior but unbounded worst-case cost on user input.

- **Q21.35.1:** Which safeguards would you require?
- **Q21.35.2:** What is the algorithmic denial-of-service risk?
- **Q21.35.3:** How would you bound it?

**Q21.36 [L] (Scenario)** A shared library optimization saves CPU but makes the code substantially harder to maintain.

- **Q21.36.1:** What evidence would justify adoption?
- **Q21.36.2:** What would you measure?
- **Q21.36.3:** What is the readability cost, and how would you decide it is worth paying?

**Q21.37 [L] (Scenario)** A global service needs low-latency top-`k` results from many regions.

- **Q21.37.1:** Where should local aggregation and final merging occur?
- **Q21.37.2:** What is the network cost?
- **Q21.37.3:** What consistency trade-offs arise?

**Q21.38 [L] (Scenario)** A data-processing pipeline must be able to replay after partial failure.

- **Q21.38.1:** How should stages, checkpoints, and idempotency be designed?
- **Q21.38.2:** What is the recovery boundary?
- **Q21.38.3:** What about exactly-once semantics?

**Q21.39 [L] (Scenario)** Interview code is algorithmically optimal but difficult to verify and modify.

- **Q21.39.1:** How would you assess it at a Senior level?
- **Q21.39.2:** What would you ask the candidate to change?
- **Q21.39.3:** What trade-offs would you expect them to articulate?

**Q21.40 [A] (Scenario)** You need to decide whether an algorithmic optimization is worth its operational and maintenance cost across multiple teams.

- **Q21.40.1:** What evidence would you require?
- **Q21.40.2:** How would you govern adoption without suppressing justified local choices?

**Q21.41 [A] (Scenario)** You suspect that a problem requires a different computational model rather than a better algorithm.

- **Q21.41.1:** What signals tell you?
- **Q21.41.2:** What alternatives would you consider?

---

*End of question bank.*