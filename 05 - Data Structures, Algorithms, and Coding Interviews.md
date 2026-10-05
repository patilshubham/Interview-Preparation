# Data Structures, Algorithms & Coding — Complete Interview Questions

Practical questions only. No repetition. Levels: **J** Junior · **M** Mid · **S** Senior · **L** Lead · **A** Architect. Follow-ups indented where they naturally occur in a real interview.

---

## 1. Complexity & Problem-Solving Workflow

- **(J)** What does Big O represent?
  - What does Omega represent? What about Theta?
  - Why do we usually care about the worst case?
- **(J)** Difference between time and space complexity?
  - Give an example where trading one for the other is worth it.
- **(J)** What is amortized complexity?
  - Give a real example.
  - What's the difference from average complexity?
- **(M)** How do you decide input size `n` for a problem?
  - What if there are two independent inputs?
- **(M)** What is a loop invariant?
  - How would you use one to prove correctness?
- **(S)** How do you reason about the complexity of a recursive function?
  - What about a function with memoization?
  - What about one with two recursive calls?
- **(S)** What hidden costs does complexity analysis miss?
  - Allocation, copying, cache misses, branch prediction
- **(S)** How do you construct a counterexample to a proposed algorithm?
  - What edge cases do you try first?
- **(L)** How do you establish a complexity budget for a critical path?
  - What evidence would you collect?

---

## 2. Arrays & Strings

- **(J)** Difference between an array and a `List<T>`?
  - What about `LinkedList<T>`?
  - When would you pick each?
- **(J)** What is the cost of index access? Of insertion at the end? In the middle?
- **(M)** How would you reverse an array in place?
  - What about a linked list?
- **(M)** How would you find the maximum subarray sum?
  - What's the brute-force complexity?
  - What's the optimal complexity?
- **(M)** How would you rotate an array by k positions?
  - What's the space complexity of your approach?
  - Can you do it in O(1) space?
- **(S)** How would you find the first missing positive integer in an unsorted array in O(n) time and O(1) space?
  - What invariant does your algorithm maintain?
  - What if negatives are allowed?
- **(S)** Given a string, find the longest substring without repeating characters.
  - What pattern are you using?
  - How would you handle Unicode?
- **(S)** How would you check if two strings are anagrams?
  - What's the time and space complexity?
  - What if the strings are huge?
  - What if the character set is unknown?
- **(S)** A string problem behaves incorrectly for emoji and combining characters. What assumption failed?
  - What is a Unicode code point vs a grapheme cluster?
  - How would you fix the algorithm?
- **(S)** How would you implement `strstr` (substring search) efficiently?
  - What's the naive complexity?
  - What about KMP or Rabin-Karp?
- **(S)** What is `Span<T>` and when would it help in a string-heavy algorithm?
  - What are the constraints?
- **(L)** How would you process a 100 GB file of strings without loading it into memory?
  - What data structure would you use?
  - How would you parallelize?

---

## 3. Hash-Based Collections

- **(J)** What is a hash table?
  - What's the average lookup cost?
  - What's the worst case?
- **(J)** Difference between `Dictionary<TKey,TValue>` and `HashSet<T>`?
- **(M)** What properties must `Equals` and `GetHashCode` satisfy?
  - What happens if you break the contract?
- **(M)** When can a hash table degrade from O(1) to O(n)?
  - How would you detect it?
  - How would you prevent it?
- **(S)** What happens if a mutable key is used in a `Dictionary`?
  - How would you detect the bug in production?
  - How would you prevent it?
- **(S)** How would you find the first non-repeating character in a string?
  - What if the string is a stream?
  - What if the character set is unknown?
- **(S)** How would you find all pairs in an array that sum to a target?
  - What's the hash-based approach?
  - What's the two-pointer approach?
  - When would you use each?
- **(S)** How would you group items by a key?
  - What data structure would you use?
  - What about ordering?
- **(S)** How does .NET randomize string hash codes?
  - What does it mean for persisted hashes?
- **(S)** What's the difference between `ConcurrentDictionary` and `Dictionary`?
  - When would you use `ImmutableDictionary`?

---

## 4. Linked Lists

- **(J)** Difference between a singly and a doubly linked list?
  - What operations does each support?
- **(M)** How would you reverse a singly linked list?
  - Iteratively?
  - Recursively?
  - What's the space cost of each?
- **(M)** How would you detect a cycle in a linked list?
  - What's the time and space complexity?
  - What's the alternative using a set?
- **(S)** How would you find the middle of a linked list?
  - What pattern are you using?
  - What if the list is empty or has one element?
- **(S)** How would you find the starting node of a cycle?
  - Why does Floyd's algorithm work?
- **(S)** How would you merge two sorted linked lists?
  - What about k sorted lists?
- **(S)** How would you remove the nth node from the end in one pass?
- **(S)** When would you use a linked list over an array?
  - What about cache locality?
  - What about iteration?
- **(S)** How would you implement an LRU cache?
  - Which data structures would you combine?
  - What's the complexity of each operation?

---

## 5. Stacks & Queues

- **(J)** Difference between a stack and a queue?
  - What's the access order of each?
- **(J)** How would you check if parentheses are balanced?
  - What if there are multiple bracket types?
- **(M)** How would you evaluate a postfix expression?
  - What about an infix expression?
- **(M)** How would you implement a queue using two stacks?
  - What's the amortized cost?
- **(M)** How would you implement a stack with a `Min()` operation in O(1)?
  - What's the space cost?
- **(S)** What is a monotonic stack?
  - When would you use one?
- **(S)** How would you find the next greater element in an array?
  - What's the brute-force complexity?
  - What's the monotonic stack approach?
- **(S)** How would you find the largest rectangle in a histogram?
  - What pattern are you using?
  - What's the time and space complexity?
- **(S)** A queue must remain bounded under producer overload. What should happen when capacity is reached?
  - What about backpressure?
  - What about dropping vs blocking?
- **(S)** How would you implement a priority queue?
  - What's the cost of push and pop?
  - When would you use a heap vs a sorted collection?

---

## 6. Searching

- **(J)** What is linear search?
  - When would you use it over binary search?
- **(J)** What is binary search?
  - What precondition does it require?
- **(M)** How would you avoid integer overflow in the midpoint calculation?
  - Why does `(low + high) / 2` overflow?
- **(M)** What's the invariant in binary search?
  - How do you know when to stop?
- **(S)** How would you find the first occurrence of a value in a sorted array with duplicates?
  - What about the last occurrence?
  - What if the value isn't present?
- **(S)** How would you search in a rotated sorted array?
  - What invariant does the algorithm use?
- **(S)** What is "binary search on the answer"?
  - Give an example.
  - What makes a predicate monotonic?
- **(S)** A binary search occasionally loops forever at adjacent boundaries.
  - Which invariant or midpoint update should you review?
  - How would you fix it?
- **(S)** How would you find the square root of a number without using the sqrt function?
  - What's the binary search approach?
  - What about Newton's method?
- **(L)** When would you use interpolation search over binary search?
  - What assumptions does it require?

---

## 7. Sorting

- **(J)** What is the difference between sorting and searching?
- **(J)** What is a stable sort?
  - Why does it matter?
- **(M)** What are the average and worst-case complexities of quicksort, merge sort, and heap sort?
  - When would you pick each?
- **(M)** What's the difference between an in-place and an out-of-place sort?
  - Give an example of each.
- **(S)** When does quicksort degrade to O(n²)?
  - How would you prevent it?
- **(S)** How would you sort a nearly-sorted array efficiently?
  - What about insertion sort?
- **(S)** How would you sort a large file that doesn't fit in memory?
  - What's external sorting?
  - What about k-way merge?
- **(S)** How would you sort an array of 0s, 1s, and 2s in one pass?
  - What's the name of the algorithm?
  - What invariant does it maintain?
- **(S)** Report rows with equal sort keys appear in a different order after a code change. What happened?
  - How would a stable sort fix it?
  - What's the cost of stability?
- **(S)** What sorts does .NET provide by default?
  - Which are stable?
  - When would you implement a custom comparer?
- **(S)** How would you sort by multiple keys?
  - What's the cost of comparison-based sorting?
- **(L)** How would you sort 10 billion records distributed across many machines?
  - What are the trade-offs?
  - What about partitioning?

---

## 8. Recursion

- **(J)** What is recursion?
  - What is a base case?
  - What happens if you forget one?
- **(M)** How would you compute the factorial of n recursively?
  - What about iteratively?
  - When would you prefer each?
- **(M)** What is the cost of recursion?
  - What's on the stack?
  - What about tail recursion in C#?
- **(S)** How would you detect a stack overflow in production?
  - What would you do?
  - How would you convert a recursive algorithm to iterative?
- **(S)** A recursive tree traversal over user-controlled data causes stack overflow.
  - How would you redesign it?
  - What are the trade-offs?
- **(S)** How would you generate all permutations of a string?
  - What's the time complexity?
  - What about duplicates?
- **(S)** How would you generate all subsets of a set?
  - What's the time complexity?
  - What about memory?
- **(S)** What is backtracking?
  - When would you use it?
  - How do you prune?
- **(L)** How do you reason about the space complexity of a recursive function?
  - What about mutual recursion?

---

## 9. Math & Numerical Reasoning

- **(J)** What is integer overflow?
  - When does it happen?
  - How would you prevent it?
- **(M)** How would you compute the GCD of two numbers?
  - What's the complexity of the Euclidean algorithm?
- **(M)** What is modulo arithmetic?
  - What are common pitfalls?
- **(S)** A calculation over large identifiers occasionally becomes negative. What happened?
  - How would you detect it?
  - How would you fix it?
- **(S)** How would you compute `a^b` efficiently?
  - What's the complexity?
  - What about modular exponentiation?
- **(S)** How would you check if a number is a power of two?
  - What about a power of three?
- **(S)** How would you count the number of set bits in an integer?
  - What's the naive approach?
  - What about Brian Kernighan's algorithm?
- **(S)** How would you detect if a number is a palindrome without converting to a string?
  - What about negative numbers?
- **(S)** What are the pitfalls of floating-point comparison?
  - How would you compare two floats safely?
- **(L)** How would you design an algorithm that must not overflow for any 64-bit input?
  - What would you change?

---

## 10. Two Pointers & Sliding Window

- **(M)** What is the two-pointer technique?
  - When would you use it?
  - What preconditions does it require?
- **(M)** What is the sliding window technique?
  - What's the difference from two pointers?
- **(S)** How would you find a pair in a sorted array that sums to a target?
  - What's the two-pointer approach?
  - What about an unsorted array?
- **(S)** How would you remove duplicates from a sorted array in place?
  - What invariant does the algorithm maintain?
- **(S)** How would you find the longest substring with at most k distinct characters?
  - What pattern are you using?
  - How do you handle the window shrinking?
- **(S)** How would you find the minimum window substring containing all characters of a target?
  - What's the complexity?
  - What edge cases would you test?
- **(S)** When do negative values invalidate the sliding window technique?
  - What would you use instead?
- **(S)** How would you partition an array around a pivot?
  - What's the Dutch national flag problem?
- **(L)** How would you design an algorithm that works on a stream where you can't see the whole data?
  - What changes?

---

## 11. Prefix Techniques

- **(M)** What is a prefix sum?
  - When would you use one?
- **(M)** How would you answer multiple range-sum queries on a static array?
  - What's the preprocessing cost?
  - What's the per-query cost?
- **(S)** What is a difference array?
  - When would you use one?
- **(S)** How would you compute the product of all elements except self without division?
  - What's the prefix and suffix approach?
  - What's the space complexity?
- **(S)** How would you count subarrays with a given sum?
  - What's the prefix sum + hashmap approach?
  - What about negative numbers?
- **(S)** What is a cumulative-count map?
  - Give an example.
- **(L)** How would you answer range queries with updates on a large array?
  - What data structure would you use?
  - What's the complexity trade-off?

---

## 12. Intervals

- **(M)** How would you merge overlapping intervals?
  - What's the time complexity?
  - What precondition do you need?
- **(M)** How would you detect if two intervals overlap?
  - What if they're closed vs open?
- **(S)** How would you find the maximum number of overlapping intervals at any point?
  - What's the sweep-line approach?
- **(S)** How would you schedule the maximum number of non-overlapping intervals?
  - What's the greedy choice?
  - Why does it work?
- **(S)** How would you insert an interval into a sorted list of non-overlapping intervals?
  - What's the complexity?
  - What are the edge cases?
- **(S)** How would you find the minimum number of meeting rooms needed?
  - What's the heap-based approach?
  - What about the sweep-line approach?
- **(S)** How would you find the free time between calendar events?
  - What data structure would you use?
  - What about time zones?

---

## 13. Trees

- **(J)** What is a binary tree?
  - What's the difference from a binary search tree?
- **(J)** What is the height of a tree?
  - What's the depth of a node?
- **(M)** How would you traverse a tree in-order?
  - Pre-order? Post-order?
  - What about level-order?
- **(M)** What is the complexity of a BST search?
  - What about the worst case?
- **(S)** How would you check if a binary tree is balanced?
  - What's the complexity?
  - What's the bottom-up approach?
- **(S)** How would you find the lowest common ancestor of two nodes?
  - What if it's a BST?
  - What if it's a general tree?
- **(S)** How would you validate a binary search tree?
  - What's the pitfall with a naive check?
  - What would you do instead?
- **(S)** How would you serialize and deserialize a binary tree?
  - What format would you use?
  - What about null children?
- **(S)** How would you find the diameter of a binary tree?
  - What's the difference from height?
- **(S)** How would you convert a sorted array to a balanced BST?
  - What's the recursion structure?
- **(S)** How would you find the kth smallest element in a BST?
  - What if you can't modify the tree?
  - What about a heap-based approach?
- **(S)** How would you invert a binary tree?
  - Iteratively? Recursively?
- **(S)** How would you compare two binary trees for structural equality?
  - What about value equality?
- **(L)** How would you store a tree in a database for efficient querying?
  - What are the trade-offs?

---

## 14. Heaps & Priority Queues

- **(J)** What is a heap?
  - What's the difference from a BST?
- **(M)** What are the costs of push and pop on a heap?
  - What about peek?
- **(M)** How would you find the k largest elements in an array?
  - What's the heap-based approach?
  - What's the complexity?
- **(S)** How would you find the median of a stream of numbers?
  - What data structures would you combine?
  - What's the complexity?
- **(S)** How would you merge k sorted lists?
  - What's the heap-based approach?
  - What's the complexity?
- **(S)** How would you find the top k frequent elements in an array?
  - What's the heap-based approach?
  - What about a bucket sort?
- **(S)** How would you implement a max-heap using `PriorityQueue<TElement, TPriority>` in .NET?
  - What's the default behavior?
  - How would you invert it?
- **(S)** When would you use a heap over a sorted collection?
  - What are the trade-offs?
- **(S)** A scheduler needs to return all jobs due before a timestamp. Would a heap, sorted collection, or database index fit best?
  - What's the per-operation cost of each?
  - What about persistence?

---

## 15. Graphs

- **(J)** What is a graph?
  - What's the difference from a tree?
- **(J)** What is a directed vs undirected graph?
  - What about weighted vs unweighted?
- **(M)** How would you represent a graph?
  - Adjacency list vs matrix?
  - When would you pick each?
- **(M)** What is BFS?
  - When would you use it over DFS?
- **(M)** What is DFS?
  - What are its applications?
- **(S)** How would you find the shortest path in an unweighted graph?
  - What about a weighted graph?
- **(S)** How would you detect a cycle in a directed graph?
  - What about an undirected graph?
- **(S)** How would you find all connected components?
  - What's the complexity?
- **(S)** How would you clone a graph?
  - How would you handle cycles?
- **(S)** How would you detect a bipartite graph?
  - What's the coloring approach?
- **(S)** How would you find the shortest path in a grid with obstacles?
  - What's the BFS approach?
  - What about multi-source BFS?
- **(S)** How would you find the number of islands in a grid?
  - What's the DFS approach?
  - What about Union-Find?
- **(S)** How would you find the shortest path with weights in a large graph?
  - What's Dijkstra's algorithm?
  - What's the complexity?
- **(S)** A shortest-path implementation returns incorrect results with negative edges. What assumption was violated?
  - What algorithm would you use instead?
- **(S)** How would you find the minimum spanning tree?
  - What's the difference between Kruskal and Prim?
  - When would you use each?
- **(S)** How would you find strongly connected components?
  - What's Tarjan's algorithm?
- **(L)** How would you detect deployment cycles in a service dependency graph?
  - What traversal and state representation would you use?
  - How would you visualize it?

---

## 16. Topological Ordering

- **(M)** What is a topological sort?
  - When is it applicable?
- **(M)** How would you detect a cycle in a DAG?
  - What's the in-degree approach?
  - What about DFS with state tracking?
- **(S)** How would you schedule tasks with dependencies?
  - What's the topological order approach?
  - What if dependencies are dynamic?
- **(S)** How would you find all valid course orderings?
  - What's the complexity?
  - What about the number of orderings?
- **(S)** How would you detect if a schedule is impossible?
  - What signals the impossibility?
- **(S)** How would you find the longest path in a DAG?
  - What's the topological + DP approach?

---

## 17. Backtracking

- **(M)** What is backtracking?
  - What's the structure of a backtracking algorithm?
- **(M)** How would you generate all permutations of an array?
  - What's the complexity?
  - How would you handle duplicates?
- **(S)** How would you solve N-Queens?
  - What's the state?
  - How do you prune?
- **(S)** How would you solve Sudoku?
  - What's the backtracking structure?
  - How would you optimize?
- **(S)** How would you generate all valid parentheses of n pairs?
  - What's the recursion?
  - What's the pruning condition?
- **(S)** How would you find all combinations that sum to a target?
  - How would you avoid duplicates?
  - How would you handle negative numbers?
- **(S)** What is the time complexity of a typical backtracking algorithm?
  - How do you reason about pruning's effect?
- **(S)** How would you find a word in a 2D board?
  - What's the backtracking structure?
  - How would you handle visited cells?

---

## 18. Greedy

- **(M)** What is a greedy algorithm?
  - When does it work?
  - When does it fail?
- **(M)** What's the difference between greedy and DP?
  - How do you tell them apart?
- **(S)** How would you schedule the maximum number of non-overlapping intervals?
  - What's the greedy choice?
  - Why does sorting by end time work?
- **(S)** How would you make change with the fewest coins?
  - When does greedy fail?
  - What's the DP approach?
- **(S)** How would you find the minimum number of platforms needed at a train station?
  - What's the greedy choice?
  - What's the complexity?
- **(S)** How would you find the minimum number of jumps to reach the end of an array?
  - What's the greedy approach?
  - What's the DP approach?
- **(S)** How would you prove a greedy algorithm is correct?
  - What's an exchange argument?
- **(L)** When would you prefer a greedy solution over DP, even if both work?
  - What drives the choice?

---

## 19. Dynamic Programming

- **(M)** What is dynamic programming?
  - What two properties must a problem have?
- **(M)** What's the difference between memoization and tabulation?
  - When would you use each?
- **(S)** How would you find the nth Fibonacci number efficiently?
  - What's the space-optimized DP?
  - What's the matrix exponentiation approach?
- **(S)** How would you find the length of the longest increasing subsequence?
  - What's the O(n²) DP?
  - What's the O(n log n) approach?
- **(S)** How would you solve the 0/1 knapsack problem?
  - What's the state?
  - What's the transition?
  - What's the complexity?
- **(S)** How would you find the longest common subsequence of two strings?
  - What's the DP table?
  - What's the space optimization?
- **(S)** How would you count the number of ways to climb stairs?
  - What's the DP?
  - What's the space-optimized version?
- **(S)** How would you find the minimum edit distance between two strings?
  - What's the state?
  - What's the transition?
  - What's the complexity?
- **(S)** How would you find the maximum sum subarray?
  - What's Kadane's algorithm?
  - What's the DP formulation?
- **(S)** How would you partition a string so each part is a palindrome, minimizing cuts?
  - What's the DP state?
  - What's the preprocessing?
- **(S)** How would you solve the coin change problem with minimum coins?
  - What's the state?
  - What's the transition?
- **(S)** How would you solve the word break problem?
  - What's the DP?
  - What's the complexity?
- **(S)** What is interval DP?
  - Give an example.
- **(S)** What is state-machine DP?
  - Give an example.
- **(S)** How would you reconstruct the actual solution from a DP table?
  - What's the backtracking approach?
- **(L)** How would you determine whether a problem is DP or greedy?
  - What signals tell you?
- **(A)** How do you recognize when a DP state space is too large and needs a different approach?
  - What alternatives exist?

---

## 20. Union-Find

- **(M)** What is Union-Find?
  - What operations does it support?
- **(M)** What is path compression?
  - What's the effect on complexity?
- **(S)** What is the complexity of Union-Find with path compression and union by rank?
  - What about without?
- **(S)** How would you detect a cycle in an undirected graph using Union-Find?
  - What's the complexity?
  - What's the alternative?
- **(S)** How would you find the number of connected components?
  - Union-Find vs BFS?
- **(S)** How would you find the redundant edge in a graph?
  - What's the Union-Find approach?
- **(S)** How would you implement Union-Find in C#?
  - What's the interface?
  - How would you handle equality?
- **(S)** When would you use Union-Find over BFS/DFS?
  - What are the trade-offs?

---

## 21. Tries & Prefix Structures

- **(M)** What is a trie?
  - When would you use one?
- **(S)** How would you implement autocomplete?
  - What's the trie structure?
  - What about ranking?
- **(S)** How would you find all words with a given prefix?
  - What's the traversal?
  - What's the complexity?
- **(S)** How would you implement a word dictionary with wildcard search?
  - What's the trie approach?
  - What about a `.` wildcard?
- **(S)** What's the space cost of a trie?
  - How would you reduce it?
- **(S)** A prefix-search feature must support millions of terms. When would a trie help, and when would a search engine be more appropriate?
  - What's the trade-off?
- **(S)** How would you find the longest common prefix of a set of strings?
  - What's the trie approach?
  - What's the simpler approach?

---

## 22. Monotonic Structures

- **(S)** What is a monotonic stack?
  - When would you use one?
- **(S)** How would you find the next greater element?
  - What's the stack approach?
  - What's the complexity?
- **(S)** How would you find the largest rectangle in a histogram?
  - What's the monotonic stack approach?
- **(S)** What is a monotonic queue?
  - When would you use one?
- **(S)** How would you find the maximum in every sliding window?
  - What's the deque approach?
  - What's the complexity?
- **(S)** How would you find the sum of subarray minimums?
  - What's the monotonic stack approach?

---

## 23. Streaming Algorithms

- **(S)** What is a streaming algorithm?
  - What constraints does it operate under?
- **(S)** A stream of integers is too large to retain. How would you continuously report its top 100 values?
  - What's the heap approach?
  - What about approximate algorithms?
- **(S)** How would you estimate the number of distinct elements in a stream?
  - What's HyperLogLog?
  - What's the trade-off?
- **(S)** What is reservoir sampling?
  - When would you use it?
- **(S)** How would you compute a running median?
  - What data structures would you use?
- **(S)** How would you count the frequency of elements in a stream with bounded memory?
  - What's the trade-off?
- **(S)** How would you detect heavy hitters in a stream?
  - What's the Misra-Gries algorithm?
- **(L)** What's the difference between exact and approximate streaming algorithms?
  - When would you use each?

---

## 24. External Data & Large-Scale Processing

- **(S)** How would you sort a file larger than memory?
  - What's external sorting?
  - How would you merge the chunks?
- **(S)** How would you find duplicates in a 1 TB dataset?
  - What's the hash-based approach?
  - What about multiple passes?
- **(S)** How would you join two large tables without loading both into memory?
  - What's the sort-merge join?
  - What's the hash join?
- **(S)** How would you find the most frequent element in a huge dataset?
  - What's the streaming approach?
  - What about MapReduce?
- **(S)** How would you deduplicate a stream of events where you can't store all IDs?
  - What's a Bloom filter?
  - What's the trade-off?
- **(L)** When would you delegate computation to a database or search engine instead of implementing it yourself?
  - What are the trade-offs?

---

## 25. Concurrency-Aware Structures

- **(S)** What is a thread-safe collection?
  - What guarantees does it provide?
- **(S)** What's the difference between `ConcurrentDictionary` and a locked `Dictionary`?
  - When would you use each?
- **(S)** How would you implement a producer-consumer queue?
  - What's a bounded channel?
  - What happens when the queue is full?
- **(S)** Two threads use a `ConcurrentDictionary` but still create the same expensive value twice.
  - What compound operation needs stronger semantics?
  - How would you fix it?
- **(S)** How would you implement a rate limiter?
  - What's the token bucket approach?
  - What's the sliding window approach?
- **(S)** A rate limiter works on one instance but exceeds the global limit across replicas.
  - What state and consistency trade-offs arise?
  - How would you coordinate?
- **(S)** A parallel graph traversal misses nodes or processes them repeatedly.
  - How should visited-state updates be synchronized?
  - What are the trade-offs?
- **(S)** How would you parallelize a merge sort?
  - What's the partition strategy?
  - When does parallelism stop helping?
- **(L)** When would you use a lock-free structure over a locked one?
  - What's the complexity cost?

---

## 26. Numerical & Boundary Safety

- **(M)** What's the safe way to compare two doubles?
  - Why is `==` dangerous?
- **(S)** How would you detect a near-overflow before it happens?
  - What's the checked arithmetic approach?
- **(S)** How would you handle floating-point precision in a financial calculation?
  - What about decimal?
- **(S)** What is a sentinel value?
  - When is it dangerous?
- **(S)** How would you handle Unicode text correctly?
  - What's the difference between chars and code points?
  - What about grapheme clusters?
- **(S)** What's the maximum safe size for a buffer allocated per request?
  - What would you do if input is larger?
- **(L)** How would you design an algorithm that must be safe for arbitrary untrusted input?
  - What bounds would you set?

---

## 27. Performance-Aware C#

- **(S)** How does boxing affect a data-structure-heavy algorithm?
  - How would you avoid it?
- **(S)** When does LINQ introduce allocation in a hot loop?
  - How would you rewrite it?
- **(S)** When would you use `Span<T>` in an algorithm?
  - What are the constraints?
- **(S)** When would you use `ArrayPool<T>`?
  - What's the reset requirement?
- **(S)** How does recursion depth affect stack usage?
  - When would you convert to iteration?
- **(S)** What's the cost of a hash collision on a `Dictionary`?
  - How would you reduce it?
- **(S)** How would you choose a hash function?
  - What properties should it have?
- **(S)** What's the cost of a comparison-based sort vs a counting sort?
  - When would you use each?
- **(S)** A microbenchmark shows an optimization, but end-to-end latency is unchanged.
  - Which bottleneck assumption was wrong?
  - How would you find the real bottleneck?
- **(L)** How would you decide between optimizing an algorithm and changing the data structure?
  - What evidence would you collect?

---

## 28. Scenario-Based Interview Questions — Core Problem Solving

**S1. Millions of Duplicate Identifiers**
A list may contain millions of duplicate identifiers. How would you return unique values?
- What data structure would you use?
- What about order preservation?
- What's the memory cost?
- What if the list doesn't fit in memory?

**S2. First and Last Occurrence**
A sorted array contains repeated values. How would you find the first and last occurrence in logarithmic time?
- What's the binary search variant?
- What if the value isn't present?
- What are the boundary cases?

**S3. Top 100 From a Stream**
A stream of integers is too large to retain. How would you continuously report its top 100 values?
- What's the heap approach?
- What's the complexity per element?
- What about duplicates?

**S4. Merging Sorted Streams**
Two individually sorted result streams must be merged without materializing both.
- What data structure would you use?
- What's the iteration model?
- What about k streams?

**S5. Stack Overflow on User Data**
A recursive tree traversal over user-controlled data causes stack overflow.
- How would you redesign it?
- What's the iterative approach?
- What are the trade-offs?

**S6. Emoji Breaks the String Algorithm**
A string problem behaves incorrectly for emoji and combining characters.
- What assumption failed?
- What's a code point? A grapheme cluster?
- How would you fix it?

**S7. Overflow in an ID Calculation**
A calculation over large identifiers occasionally becomes negative.
- What happened?
- How would you detect it?
- How would you prevent it?

**S8. Quadratic on Sorted Data**
An algorithm is correct for ordinary input but becomes quadratic for already sorted data.
- Where's the weak assumption?
- How would you find and replace it?
- What tests would catch it?

---

## 29. Scenario-Based Interview Questions — Data Structures

**S9. LRU Cache**
A cache requires constant-time reads, writes, and least-recently-used eviction.
- Which structures would you combine?
- What's the complexity of each operation?
- How would you make it thread-safe?
- What about eviction policy changes?

**S10. Priority Queue With Stable Ordering**
A service must process jobs by priority, then by creation time.
- How would you model stable priority ordering?
- What data structure would you use?
- What about `PriorityQueue<TElement, TPriority>` in .NET?

**S11. Scheduler With Timestamp Queries**
A scheduler needs to return all jobs due before a timestamp.
- Would a heap, sorted collection, or database index fit best?
- What's the per-operation cost?
- What about persistence?

**S12. Concurrent Configuration Snapshot**
A high-read configuration snapshot changes rarely but is accessed concurrently.
- Would immutability or locking be simpler?
- What's the publication mechanism?
- What about a versioned snapshot?

**S13. Time-Windowed Deduplication**
A deduplication service remembers identifiers for only ten minutes.
- How would time-window expiration shape the data structure?
- What about a ring buffer?
- What about a cleanup thread?

**S14. Prefix Search at Scale**
A prefix-search feature must support millions of terms.
- When would a trie help?
- When would a search engine be more appropriate?
- What's the trade-off?

**S15. Cycle Detection in Dependencies**
A graph of service dependencies must detect deployment cycles.
- Which traversal and state representation would you use?
- How would you detect a cycle during DFS?
- What about a topological sort?

**S16. Bounded Queue Under Overload**
A queue must remain bounded under producer overload.
- What behavior should occur when capacity is reached?
- What about dropping vs blocking?
- How would you surface backpressure?

---

## 30. Scenario-Based Interview Questions — Debugging & Performance

**S17. Hidden Quadratic Endpoint**
A previously linear endpoint becomes slow after a nested lookup is added.
- How would you expose the hidden quadratic work?
- What would you profile?
- How would you fix it?

**S18. Degraded Hash Lookup**
A hash-based lookup degrades unexpectedly under load.
- Which equality, hash-code, collision, and mutable-key issues would you inspect?
- How would you test?
- How would you fix it?

**S19. Unbounded Deduplication Memory**
Memory grows in proportion to request count after adding deduplication.
- Which eviction or retention rule is missing?
- What's the fix?
- What's the trade-off?

**S20. Slower in Parallel**
A parallel implementation is slower than the sequential one.
- How would partition size, synchronization, allocation, and CPU limits explain it?
- What would you measure?
- How would you fix it?

**S21. Multiple Enumeration of Expensive Source**
A LINQ pipeline enumerates an expensive source several times.
- How would you detect it?
- How would you restructure?
- When is multiple enumeration acceptable?

**S22. Unstable Sort Order**
Report rows with equal sort keys appear in a different order after a code change.
- What changed?
- How would a stable sort fix it?
- What's the cost of stability?

**S23. Benchmark vs End-to-End**
A microbenchmark shows a speedup, but end-to-end latency is unchanged.
- Which bottleneck assumption was wrong?
- How would you find the real bottleneck?
- What would you measure?

**S24. Infinite Binary Search Loop**
A binary search occasionally loops forever at adjacent boundaries.
- Which invariant or midpoint update should you review?
- How would you fix it?
- What tests would catch it?

**S25. Negative Edges Break Shortest Path**
A shortest-path implementation returns incorrect results with negative edges.
- Which assumption was violated?
- What algorithm would you use instead?
- What's the complexity trade-off?

---

## 31. Scenario-Based Interview Questions — Concurrency & Reliability

**S26. Duplicate Expensive Value in ConcurrentDictionary**
Two threads use a concurrent dictionary but still create the same expensive value twice.
- What compound operation needs stronger semantics?
- How would you fix it?
- What's the cost of the fix?

**S27. Side Effect Before Acknowledgment**
A consumer crashes after producing a side effect but before acknowledging work.
- How should idempotency affect the algorithm?
- Where would you store the idempotency key?
- What's the retry behavior?

**S28. Unbounded Work Queue During Outage**
A work queue grows without limit during a dependency outage.
- How would backpressure and admission control change the design?
- What would you drop?
- How would you surface the problem?

**S29. Rate Limiter Across Replicas**
A rate limiter works on one instance but exceeds the global limit across replicas.
- What state and consistency trade-offs arise?
- How would you coordinate?
- What's the alternative?

**S30. Parallel Graph Traversal Misses Nodes**
A parallel graph traversal misses nodes or processes them repeatedly.
- How should visited-state updates be synchronized?
- What's the trade-off?
- What about a lock-free approach?

**S31. Cancellation Mid-Computation**
A cancellation request arrives midway through a long computation.
- Where should cancellation checks occur?
- What cleanup is needed?
- How would you handle partial results?

**S32. Approximate Result Meets Business Need**
An approximate result could meet the business need at a fraction of the cost.
- How would you establish an acceptable error bound?
- What would you measure?
- When would you prefer exact?

---

## 32. Scenario-Based Interview Questions — Senior & Architect

**S33. Build vs Buy for Search, Cache, Scheduler**
A team proposes implementing search ranking, caching, and scheduling from scratch.
- Which capabilities should use proven systems instead?
- What's the cost of building?
- What's the cost of buying?

**S34. Exact Aggregation Can't Meet Latency**
An exact aggregation cannot meet its latency target at current scale.
- Would precomputation, approximation, partitioning, or a changed requirement fit best?
- What's the trade-off of each?
- What would you measure?

**S35. Unbounded Worst-Case on User Input**
A critical algorithm has excellent average behavior but unbounded worst-case cost on user input.
- Which safeguards would you require?
- What's the algorithmic DoS risk?
- How would you bound it?

**S36. Shared Library Optimization Cost**
A shared library optimization saves CPU but makes code substantially harder to maintain.
- What evidence would justify adoption?
- What would you measure?
- What's the readability cost?

**S37. Global Low-Latency Top K**
A global service needs low-latency top K results from many regions.
- Where should local aggregation and final merging occur?
- What's the network cost?
- What about consistency?

**S38. Replaying a Failed Pipeline**
A data-processing pipeline must replay after partial failure.
- How should stages, checkpoints, and idempotency be designed?
- What's the recovery boundary?
- What about exactly-once semantics?

**S39. Optimal but Unverifiable Interview Code**
Interview code is algorithmically optimal but difficult to verify and modify.
- How would you assess it at Senior level?
- What would you ask the candidate to change?
- What trade-offs would you expect them to articulate?

---

## 33. Code Reading & Debugging

Read each snippet. What's wrong, and how would you fix it?

**(S)** Binary search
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

**(S)** Sliding window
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

**(S)** Two-pointer sum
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

**(S)** Linked list cycle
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

**(S)** Merge intervals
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

**(S)** Top K frequent
```csharp
int[] TopK(int[] nums, int k) {
    var freq = new Dictionary<int, int>();
    foreach (var n in nums) freq[n] = freq.GetValueOrDefault(n) + 1;
    return freq.OrderByDescending(p => p.Value).Take(k).Select(p => p.Key).ToArray();
}
```

**(S)** LRU cache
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

**(S)** Tree balance
```csharp
bool IsBalanced(Node root) {
    if (root == null) return true;
    int lh = Height(root.Left);
    int rh = Height(root.Right);
    return Math.Abs(lh - rh) <= 1 && IsBalanced(root.Left) && IsBalanced(root.Right);
}
int Height(Node n) => n == null ? 0 : 1 + Math.Max(Height(n.Left), Height(n.Right));
```

**(S)** Graph BFS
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

**(S)** Two sum
```csharp
int[] TwoSum(int[] nums, int target) {
    for (int i = 0; i < nums.Length; i++)
        for (int j = i + 1; j < nums.Length; j++)
            if (nums[i] + nums[j] == target) return new[] { i, j };
    return new int[0];
}
```

**(S)** Reverse linked list
```csharp
Node Reverse(Node head) {
    if (head == null || head.Next == null) return head;
    var newHead = Reverse(head.Next);
    head.Next.Next = head;
    head.Next = null;
    return newHead;
}
```

---

## 34. Real-World Scenario Scripts

**S40. The Duplicate Detector**
A list may contain millions of duplicate identifiers.
- What data structure?
- Order preservation?
- Memory considerations?
- What if it doesn't fit in memory?

**S41. The Log Search**
A sorted array contains repeated timestamps. Find the first and last occurrence of a given timestamp.
- Binary search variant?
- If not present?
- Boundary cases?

**S42. The Top-K Stream**
A stream of integers is too large to retain. Report the top 100 continuously.
- Heap approach?
- Per-element complexity?
- Handling duplicates?

**S43. The Merge Stream**
Two sorted streams must be merged without materializing both.
- Data structure?
- Iteration model?
- K streams?

**S44. The Stack Overflow Tree**
A recursive tree traversal over user-controlled data causes stack overflow.
- Redesign?
- Iterative approach?
- Trade-offs?

**S45. The Emoji Bug**
A string problem behaves incorrectly for emoji and combining characters.
- What assumption failed?
- Code point vs grapheme cluster?
- Fix?

**S46. The Overflow Bug**
A calculation over large identifiers occasionally becomes negative.
- What happened?
- Detect?
- Prevent?

**S47. The Quad Bug**
An algorithm is correct for ordinary input but becomes quadratic for already sorted data.
- Weak assumption?
- Find and replace?
- Tests?

**S48. The LRU Cache**
A cache requires constant-time reads, writes, and LRU eviction.
- Structures?
- Complexity?
- Thread safety?
- Eviction policy changes?

**S49. The Stable Priority Scheduler**
Jobs must be processed by priority, then by creation time.
- Data structure?
- Stable priority ordering?
- .NET's `PriorityQueue`?

**S50. The Timestamp Scheduler**
Return all jobs due before a timestamp.
- Heap vs sorted collection vs database?
- Per-operation cost?
- Persistence?

**S51. The Concurrent Config**
A high-read config snapshot changes rarely but is accessed concurrently.
- Immutability vs locking?
- Publication?
- Versioning?

**S52. The Time-Windowed Dedup**
Remember identifiers for only ten minutes.
- Data structure?
- Ring buffer?
- Cleanup?

**S53. The Prefix Search**
Millions of terms with prefix search.
- Trie?
- Search engine?
- Trade-off?

**S54. The Cycle Detector**
Detect deployment cycles in a service dependency graph.
- Traversal?
- State representation?
- Cycle detection?

**S55. The Bounded Queue**
Queue must remain bounded under overload.
- Capacity behavior?
- Drop vs block?
- Backpressure?

**S56. The Hidden Quadratic Endpoint**
An endpoint became slow after a nested lookup.
- Find the quadratic work?
- Profile?
- Fix?

**S57. The Degraded Hash Lookup**
Hash lookup degrades unexpectedly.
- Equality, hash code, collisions, mutable keys?
- Test?
- Fix?

**S58. The Unbounded Dedup Memory**
Memory grows with request count after adding deduplication.
- Missing eviction rule?
- Fix?
- Trade-off?

**S59. The Slower Parallel**
Parallel implementation is slower than sequential.
- Partition size, synchronization, allocation, CPU?
- Measure?
- Fix?

**S60. The Multiple Enumeration**
LINQ pipeline enumerates an expensive source several times.
- Detect?
- Restructure?
- When is multiple enumeration OK?

**S61. The Unstable Sort**
Rows with equal sort keys appear in different order.
- What changed?
- Stable sort fix?
- Cost?

**S62. The Benchmark Gap**
Microbenchmark shows speedup, but end-to-end unchanged.
- Wrong bottleneck?
- Find the real bottleneck?
- Measure?

**S63. The Infinite Binary Search**
Binary search loops forever at boundaries.
- Invariant or midpoint?
- Fix?
- Tests?

**S64. The Negative Edges Bug**
Shortest path returns wrong results with negative edges.
- Assumption violated?
- Algorithm?
- Complexity?

**S65. The Duplicate Expensive Value**
Two threads create the same expensive value twice with `ConcurrentDictionary`.
- Compound operation?
- Fix?
- Cost?

**S66. The Side Effect Before Ack**
Consumer crashes after side effect, before ack.
- Idempotency?
- Idempotency key?
- Retry?

**S67. The Unbounded Queue During Outage**
Work queue grows without limit during dependency outage.
- Backpressure and admission control?
- Drop?
- Surface?

**S68. The Rate Limiter Across Replicas**
Rate limiter works on one instance, exceeds global limit across replicas.
- State and consistency?
- Coordination?
- Alternative?

**S69. The Parallel Graph Traversal**
Parallel traversal misses nodes or repeats them.
- Visited-state sync?
- Trade-off?
- Lock-free?

**S70. The Cancellation Mid-Compute**
Cancellation request arrives mid-computation.
- Where to check?
- Cleanup?
- Partial results?

**S71. The Approximate Result**
Approximate result meets business need at a fraction of cost.
- Acceptable error bound?
- Measure?
- When exact?

**S72. The Build vs Buy**
Team proposes building search, cache, and scheduler from scratch.
- Which use proven systems?
- Build cost?
- Buy cost?

**S73. The Exact Aggregation**
Exact aggregation can't meet latency at scale.
- Precompute, approximate, partition, or change requirement?
- Trade-offs?
- Measure?

**S74. The Unbounded Worst Case**
Algorithm has excellent average behavior but unbounded worst case on user input.
- Safeguards?
- Algorithmic DoS?
- Bound?

**S75. The Costly Optimization**
Shared library optimization saves CPU but hurts maintainability.
- Evidence needed?
- Measure?
- Readability cost?

**S76. The Global Top K**
Global service needs low-latency top K from many regions.
- Local aggregation and final merge?
- Network cost?
- Consistency?

**S77. The Replayable Pipeline**
Data-processing pipeline must replay after partial failure.
- Stages, checkpoints, idempotency?
- Recovery boundary?
- Exactly-once?

**S78. The Unverifiable Interview Code**
Interview code is optimal but hard to verify and modify.
- Assess at Senior level?
- Ask candidate to change?
- Trade-offs?

---