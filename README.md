# learn_dsa

I'm learning Data Structures and Algorithms in C#, solving questions daily, and working on perfecting my logical problem-solving skills.

All code in this repo is written by hand while learning. Concept notes, progress and revision dates are tracked in a Notion dashboard ("DSA in C# — Learning Dashboard").

## Roadmap (basic → advanced)

| # | Topic | Phase | Difficulty | Covers |
|---|---|---|---|---|
| 00 | [Big-O and Complexity Analysis](src/LearnDsa/00-BigO) | 1. Foundations | Beginner | Time/space complexity, Big-O/Θ/Ω, common growth rates, amortized analysis, analysing loops and recursion |
| 01 | [Arrays and Dynamic Arrays](src/LearnDsa/01-Arrays) | 1. Foundations | Beginner | Memory layout, indexing, insert/delete cost, List<T> internals, prefix sums, Kadane |
| 02 | [Strings](src/LearnDsa/02-Strings) | 1. Foundations | Beginner | Immutability, StringBuilder, Span<char>, palindromes, anagrams, frequency counting |
| 03 | [Recursion](src/LearnDsa/03-Recursion) | 1. Foundations | Beginner | Base case, call stack, recursion trees, tail recursion, recursion vs iteration |
| 04 | [Linked Lists](src/LearnDsa/04-LinkedLists) | 2. Linear Data Structures | Beginner | Singly/doubly linked lists, LinkedList<T>, reversal, fast/slow pointers, cycle detection |
| 05 | [Stacks](src/LearnDsa/05-Stacks) | 2. Linear Data Structures | Beginner | Stack<T>, array vs list implementation, balanced brackets, monotonic stack |
| 06 | [Queues and Deques](src/LearnDsa/06-Queues) | 2. Linear Data Structures | Beginner | Queue<T>, circular buffer, deque, sliding window maximum |
| 07 | [Hashing: Dictionary and HashSet](src/LearnDsa/07-Hashing) | 2. Linear Data Structures | Intermediate | Hash functions, collisions, GetHashCode/Equals, Dictionary<K,V> internals, frequency maps |
| 08 | [Two Pointers and Sliding Window](src/LearnDsa/08-TwoPointers-SlidingWindow) | 3. Core Techniques | Intermediate | Opposite-end pointers, fast/slow, fixed and variable windows |
| 09 | [Binary Search](src/LearnDsa/09-BinarySearch) | 3. Core Techniques | Intermediate | Classic search, lower/upper bound, search on answer, rotated arrays |
| 10 | [Sorting Algorithms](src/LearnDsa/10-Sorting) | 3. Core Techniques | Intermediate | Bubble/selection/insertion, merge, quick, heap, counting sort, Array.Sort introsort, stability |
| 11 | [Binary Trees and BST](src/LearnDsa/11-Trees-BST) | 4. Trees and Graphs | Intermediate | Traversals (DFS/BFS), height, BST insert/delete/search, SortedSet<T>, balanced trees |
| 12 | [Heaps and Priority Queues](src/LearnDsa/12-Heaps) | 4. Trees and Graphs | Intermediate | Binary heap, heapify, PriorityQueue<TElement,TPriority>, top-K, merge K lists |
| 13 | [Tries](src/LearnDsa/13-Tries) | 4. Trees and Graphs | Advanced | Prefix trees, autocomplete, word search |
| 14 | [Graphs: BFS and DFS](src/LearnDsa/14-Graphs) | 4. Trees and Graphs | Intermediate | Adjacency list/matrix, BFS, DFS, connected components, grids as graphs |
| 15 | [Graph Algorithms](src/LearnDsa/15-GraphAlgorithms) | 4. Trees and Graphs | Advanced | Topological sort, Dijkstra, Bellman-Ford, Union-Find, MST (Kruskal/Prim) |
| 16 | [Backtracking](src/LearnDsa/16-Backtracking) | 5. Advanced Techniques | Advanced | Subsets, permutations, combinations, N-Queens, Sudoku |
| 17 | [Greedy Algorithms](src/LearnDsa/17-Greedy) | 5. Advanced Techniques | Advanced | Greedy choice property, intervals, activity selection, Huffman idea |
| 18 | [Dynamic Programming](src/LearnDsa/18-DynamicProgramming) | 5. Advanced Techniques | Advanced | Memoization vs tabulation, 1D/2D DP, knapsack, LIS, LCS, edit distance |
| 19 | [Bit Manipulation](src/LearnDsa/19-BitManipulation) | 5. Advanced Techniques | Advanced | Bitwise operators, masks, XOR tricks, BitOperations class |
| 20 | [Advanced Data Structures](src/LearnDsa/20-AdvancedDataStructures) | 5. Advanced Techniques | Advanced | Segment tree, Fenwick tree, LRU cache, sparse tables |
| 21 | [Interview Patterns and Mock Interviews](src/LearnDsa/21-InterviewPrep) | 6. Interview Prep | Advanced | Pattern recognition, mixed problem sets, timed mocks, communicating solutions |

## Layout

```
src/LearnDsa/<NN-Topic>/   one folder per topic, in learning order
```

## Workflow

1. Pick the next topic in the Notion roadmap and set it to *Learning*.
2. Write the implementation and practice solutions in that topic's folder.
3. Commit with a message like `arrays: solve two sum (O(n) with Dictionary)`.
4. Mark it *Done* in Notion and set the next revision date.
