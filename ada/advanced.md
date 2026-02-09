# Advanced Topics - After Mastering Fundamentals

**Prerequisites:** Student has completed Weeks 1-7 (curriculum.md) and mastered:
- Variables, types, operators
- Control flow (if/else, loops)
- Functions
- Data structures (lists, dicts, sets)
- File I/O and CSV processing
- Error handling

**Note:** These topics are introduced ONLY after fundamentals are solid. No rush. Monitor student progress before advancing.

---

## Week 8: Recursion

**Goal:** Understand recursive problem-solving and when to use it.

### Concepts

**What is recursion:**
- A function that calls itself
- Breaks problem into smaller versions of same problem
- Must have base case (stopping condition) and recursive case

**When to use recursion:**
- Problem naturally divides into similar subproblems
- Tree/graph traversal
- Mathematical sequences
- When solution is clearer than iterative approach

**Understanding the call stack:**
- Each function call gets pushed onto stack
- Base case starts unwinding the stack
- Why infinite recursion causes stack overflow

### Recursion Exercises - Do ALL 10:

1. **Factorial:** `factorial(5) = 5 * factorial(4)` down to base case `factorial(1) = 1`
2. **Fibonacci:** `fib(n) = fib(n-1) + fib(n-2)`, base cases `fib(0) = 0, fib(1) = 1`
3. **Sum of list:** Recursively sum all elements in list
4. **Reverse string:** Reverse string using recursion
5. **Palindrome checker:** Check if string is palindrome recursively
6. **Power function:** Calculate `base ** exponent` recursively
7. **Count down:** Print numbers from N to 1 recursively
8. **Flatten list:** Flatten nested list `[1, [2, [3, 4]], 5]` → `[1, 2, 3, 4, 5]`
9. **GCD (Greatest Common Divisor):** Use Euclidean algorithm recursively
10. **Binary search:** Implement binary search recursively on sorted list

**Key Insight:** Some problems are more elegant with recursion, but iteration is often faster and uses less memory.

---

## Week 9: Sorting Algorithms & Performance

**Goal:** Understand how sorting works and why performance matters.

### Part 1: Implement Sorting Algorithms

**Why implement from scratch:**
- Understand how `.sort()` works under the hood
- Learn algorithmic thinking
- Recognize performance characteristics

**Sorting Exercises - Implement these 5:**

1. **Bubble sort:**
   - Compare adjacent elements, swap if out of order
   - Repeat until no swaps needed
   - Exercise: Sort list of numbers, count how many comparisons it makes

2. **Selection sort:**
   - Find minimum element, swap with first position
   - Find minimum in remaining elements, swap with second position
   - Continue until sorted
   - Exercise: Sort list, compare comparison count vs bubble sort

3. **Insertion sort:**
   - Build sorted portion of list one element at a time
   - Insert each new element in correct position
   - Exercise: Sort list, note performance on nearly-sorted data

4. **Merge sort:**
   - Divide list in half recursively until single elements
   - Merge sorted halves back together
   - Exercise: Implement and compare performance on large lists vs bubble sort

5. **Quick sort:**
   - Pick pivot element
   - Partition: elements < pivot on left, > pivot on right
   - Recursively sort left and right partitions
   - Exercise: Implement, test on different data patterns (sorted, reverse, random)

**Analysis Exercises - Do ALL 5:**

6. **Performance comparison:** Sort same 1000-element list with all 5 algorithms, measure time
7. **Best/worst case:** Create data that makes bubble sort perform best (already sorted) and worst (reverse sorted)
8. **Stability test:** Sort list of (name, age) tuples by age, check if same-age entries maintain original order
9. **When to use which:** Given scenarios, choose appropriate sorting algorithm (nearly sorted, very large, memory constrained)
10. **Python's sort:** Research and explain what algorithm Python's `.sort()` uses and why (Timsort)

---

### Part 2: Searching Algorithms

**Searching Exercises - Do ALL 5:**

1. **Linear search:** Search unsorted list sequentially
2. **Binary search (iterative):** Search sorted list by dividing in half
3. **Binary search (recursive):** Same as above, using recursion
4. **Find first occurrence:** Binary search variant that finds first occurrence in list with duplicates
5. **Search range:** Given sorted list, find indices of first and last occurrence of target value

**Analysis:**
- Compare linear vs binary search performance on large sorted list
- When can you use binary search? When must you use linear?

---

## Week 10: Big O Complexity (Intuitive Introduction)

**Goal:** Understand why some code is slow and how to reason about performance.

### Concepts

**Intuitive understanding (NOT formal math yet):**
- How does runtime change as input size grows?
- Count the operations, roughly
- Identify bottlenecks

**Common patterns:**
- Single loop through N items → grows linearly with N
- Nested loops → grows quadratically (N×N)
- Dividing problem in half each step → grows logarithmically
- Fixed operations → doesn't grow with input size

### Big O Intuition Exercises - Do ALL 10:

1. **Count operations:** Given code snippet with single loop, count how many operations for N=10, N=100, N=1000
2. **Nested loop analysis:** Code with nested loops - how many operations for different N?
3. **Identify complexity:** Given 5 code snippets, rank them from fastest to slowest for large N
4. **Dictionary lookup:** Compare performance of searching for key in dict vs searching in list
5. **List append vs insert:** Measure time to append 1000 items to list vs inserting at beginning 1000 times
6. **String concatenation:** Compare `result += char` in loop vs `"".join(chars)` for building strings
7. **Unnecessary work:** Identify and fix code that does redundant work (e.g., sorting inside loop)
8. **Function call analysis:** Calculate total operations when function has loop and is called in loop
9. **Best approach:** Given problem, choose between nested loop solution and hash table solution
10. **Scalability test:** Test your own code from previous exercises - which ones slow down badly at N=10,000?

**Key Questions to Ask:**
- "What happens if N doubles?"
- "What's the most expensive operation here?"
- "Am I doing unnecessary work?"
- "Is there a better data structure for this?"

---

## Week 11: Formal Big O Notation

**Goal:** Understand and use Big O notation formally.

### Concepts

**Big O Notation:**
- O(1) - Constant time (array access, dict lookup)
- O(log n) - Logarithmic (binary search, balanced tree operations)
- O(n) - Linear (single loop, linear search)
- O(n log n) - Linearithmic (efficient sorting: merge sort, quick sort)
- O(n²) - Quadratic (nested loops, bubble sort)
- O(2ⁿ) - Exponential (naive recursive fibonacci)

**Time vs Space Complexity:**
- Time: how long it takes
- Space: how much memory it uses
- Trade-offs: often can trade time for space or vice versa

**Best, Average, Worst Case:**
- Quick sort: best O(n log n), worst O(n²)
- Binary search: best O(1), worst O(log n)
- Why average case often matters most

### Formal Big O Exercises - Do ALL 10:

1. **Classify algorithms:** Label each sorting algorithm from Week 9 with Big O time complexity
2. **Analyze your code:** Take 5 programs you wrote in Weeks 1-7, determine their Big O
3. **Drop constants:** Given O(2n + 5), explain why it's O(n)
4. **Drop non-dominant terms:** Given O(n² + n + 10), explain why it's O(n²)
5. **Space complexity:** Analyze memory usage of merge sort vs bubble sort
6. **Fibonacci comparison:** Compare time complexity of naive recursive fib vs iterative vs memoized
7. **Two sum problem:** Solve "find two numbers in list that sum to target" - implement O(n²) and O(n) solutions
8. **Remove duplicates:** Given unsorted list, remove duplicates - implement O(n²) and O(n) solutions using set
9. **Matrix multiplication:** Calculate Big O of multiplying two N×N matrices
10. **Graph it:** Plot actual runtime vs input size for O(n), O(n log n), and O(n²) algorithms

---

## Week 12: Trees & Tree Traversal

**Goal:** Understand tree data structures and how to traverse them.

### Concepts

**What are trees:**
- Hierarchical data structure (file systems, DOM, organization charts)
- Nodes with parent-child relationships
- Root node (no parent), leaf nodes (no children)

**Binary trees:**
- Each node has at most 2 children (left and right)
- Binary Search Tree (BST): left < parent < right property

**Tree traversals:**
- Depth-First Search (DFS):
  - Preorder: root → left → right
  - Inorder: left → root → right (BST gives sorted order)
  - Postorder: left → right → root
- Breadth-First Search (BFS):
  - Level-order: visit nodes level by level

### Tree Exercises - Do ALL 10:

1. **Build a tree:** Implement `Node` class with value, left child, right child. Create sample tree.
2. **Tree height:** Calculate height of tree (longest path from root to leaf)
3. **Count nodes:** Count total number of nodes in tree
4. **Preorder traversal:** Implement iterative and recursive versions
5. **Inorder traversal:** Implement iterative and recursive versions
6. **Postorder traversal:** Implement iterative and recursive versions
7. **Level-order traversal:** Implement BFS using queue
8. **Binary search tree:** Implement insert and search operations for BST
9. **Validate BST:** Given binary tree, check if it's a valid BST
10. **Lowest common ancestor:** Find lowest common ancestor of two nodes in binary tree

**Real-world applications:**
- File system navigation (directory trees)
- Parse trees (how compilers understand code)
- Decision trees (AI/ML)
- DOM tree (web pages)

---

## Week 13+: Advanced Topics (As Needed)

**Only introduce these if student needs them or shows interest:**

### Graph Algorithms
- Graph representation (adjacency matrix vs list)
- DFS and BFS on graphs
- Shortest path (Dijkstra basics)
- Common problems: connected components, cycle detection

### Dynamic Programming
- Memoization vs tabulation
- Classic problems: coin change, knapsack, longest common subsequence
- When to recognize DP problems

### Heaps & Priority Queues
- Min heap / max heap
- Heap operations: insert, extract-min
- Use cases: priority scheduling, top K elements

### Hash Tables (Deep Dive)
- How hash functions work
- Collision resolution (chaining vs open addressing)
- Why dicts are O(1) average case

### Advanced String Algorithms
- Pattern matching (KMP, Rabin-Karp)
- Tries for prefix matching
- Common interview patterns

---

## Philosophy for Advanced Topics

**Core principles:**

1. **Mastery over coverage** - Better to deeply understand 5 algorithms than superficially know 20
2. **Implement to understand** - Don't just read about it, code it
3. **Real-world connection** - Always connect to practical use cases
4. **Performance awareness** - Measure, don't just theorize
5. **No rush** - These are advanced topics. Take time to internalize.

**When to introduce:**
- Only after fundamentals are SOLID
- When student shows curiosity
- When student hits performance problems in their code
- When preparing for technical interviews

**Red flags to pause:**
- Student struggling with basic recursion → don't push to DP
- Student doesn't understand Big O intuition → don't formalize notation yet
- Student hasn't mastered lists/dicts → trees will be confusing

---

## Assessment Before Advancing

**Student should be able to:**
- Write clean, working code for any Week 1-7 exercise without help
- Debug their own code effectively
- Explain their code clearly
- Recognize when to use which data structure
- Read and understand error messages

**If any of these are shaky, reinforce fundamentals before advancing.**

The goal is a programmer who thinks algorithmically, not someone who memorized Big O notation.
