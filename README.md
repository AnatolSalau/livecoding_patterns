# Algorithmic Livecoding Plan

Four tasks per pattern: **2 Easy**, then **2 Medium**.

No Hard problems. No dynamic programming.

Each name is the **specific case**. When that case is not an exact chapter match, the relation line also names the **closest general case**.

| Mark | Meaning |
| --- | --- |
| E | Easy |
| M | Medium |

## Index

| # | Pattern | Relation |
| ---: | --- | --- |
| 1 | [Hash Map / Hash Set](#hash-map) | exact |
| 2 | [Two Pointers](#two-pointers) | exact |
| 3 | [Prefix Sum](#prefix-sum) | closest: array |
| 4 | [Sliding Window](#sliding-window) | closest: deque |
| 5 | [Stack](#stack) | exact |
| 6 | [Binary Search](#binary-search) | exact |
| 7 | [Fast & Slow Pointers](#fast-slow-pointers) | closest: linked list |
| 8 | [Linked List In-place Reversal](#linked-list-reversal) | exact |
| 9 | [Tree DFS](#tree-dfs) | exact |
| 10 | [Tree / Graph BFS](#tree-graph-bfs) | exact |
| 11 | [Graph DFS / Matrix Traversal](#graph-dfs) | exact |
| 12 | [Heap / Top K](#heap-top-k) | exact |
| 13 | [Greedy](#greedy) | exact |
| 14 | [Overlapping Intervals](#overlapping-intervals) | closest: sorting |
| 15 | [Backtracking](#backtracking) | exact |
| 16 | [Monotonic Stack](#monotonic-stack) | closest: stack |
| 17 | [Cyclic Sort](#cyclic-sort) | closest: array |
| 18 | [Bit Manipulation](#bit-manipulation) | exact (bit counting exercise) |
| 19 | [Matrix Simulation](#matrix-simulation) | closest: array |
| 20 | [K-way Merge](#k-way-merge) | exact (merge + heap) |
| 21 | [Union Find](#union-find) | closest: graph |
| 22 | [Topological Sort](#topological-sort) | closest: graph traversal |
| 23 | [Trie](#trie) | closest: tree |
| 24 | [Design](#design) | exact (stack + queue + hashmap) |

<a id="hash-map"></a>

## 1. Hash Map / Hash Set

**exact** · [Hash map](https://www.hello-algo.com/en/chapter_hashing/hash_map/) · [Replace linear search by hashing](https://www.hello-algo.com/en/chapter_searching/replace_linear_by_hashing/)

| Level | # | Problem |
| :---: | ---: | --- |
| E | 217 | [Contains Duplicate](https://leetcode.com/problems/contains-duplicate/) |
| E | 1 | [Two Sum](https://leetcode.com/problems/two-sum/) |
| M | 49 | [Group Anagrams](https://leetcode.com/problems/group-anagrams/) |
| M | 128 | [Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/) |

<a id="two-pointers"></a>

## 2. Two Pointers

**exact** · [Max capacity](https://www.hello-algo.com/en/chapter_greedy/max_capacity_problem/) · [Quick sort](https://www.hello-algo.com/en/chapter_sorting/quick_sort/)

| Level | # | Problem |
| :---: | ---: | --- |
| E | 125 | [Valid Palindrome](https://leetcode.com/problems/valid-palindrome/) |
| E | 283 | [Move Zeroes](https://leetcode.com/problems/move-zeroes/) |
| M | 167 | [Two Sum II](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) |
| M | 11 | [Container With Most Water](https://leetcode.com/problems/container-with-most-water/) |

<a id="prefix-sum"></a>

## 3. Prefix Sum

**closest: array** · [Array](https://www.hello-algo.com/en/chapter_array_and_linkedlist/array/) · [Algorithm visualizer](https://semicolony.dev/simulators/algorithm-visualizer)

| Level | # | Problem |
| :---: | ---: | --- |
| E | 1480 | [Running Sum of 1d Array](https://leetcode.com/problems/running-sum-of-1d-array/) |
| E | 303 | [Range Sum Query - Immutable](https://leetcode.com/problems/range-sum-query-immutable/) |
| M | 238 | [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/) |
| M | 560 | [Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) |

<a id="sliding-window"></a>

## 4. Sliding Window

**closest: deque** · [Deque](https://www.hello-algo.com/en/chapter_stack_and_queue/deque/) · [Sliding window visualizer](https://leetcopilot.dev/tool/sliding-window-visualizer)

| Level | # | Problem |
| :---: | ---: | --- |
| E | 643 | [Maximum Average Subarray I](https://leetcode.com/problems/maximum-average-subarray-i/) |
| E | 219 | [Contains Duplicate II](https://leetcode.com/problems/contains-duplicate-ii/) |
| M | 209 | [Minimum Size Subarray Sum](https://leetcode.com/problems/minimum-size-subarray-sum/) |
| M | 3 | [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/) |

<a id="stack"></a>

## 5. Stack

**exact** · [Stack](https://www.hello-algo.com/en/chapter_stack_and_queue/stack/)

| Level | # | Problem |
| :---: | ---: | --- |
| E | 20 | [Valid Parentheses](https://leetcode.com/problems/valid-parentheses/) |
| E | 1047 | [Remove All Adjacent Duplicates In String](https://leetcode.com/problems/remove-all-adjacent-duplicates-in-string/) |
| M | 155 | [Min Stack](https://leetcode.com/problems/min-stack/) |
| M | 394 | [Decode String](https://leetcode.com/problems/decode-string/) |

<a id="binary-search"></a>

## 6. Binary Search

**exact** · [Binary search](https://www.hello-algo.com/en/chapter_searching/binary_search/) · [Binary search edges](https://www.hello-algo.com/en/chapter_searching/binary_search_edge/)

| Level | # | Problem |
| :---: | ---: | --- |
| E | 704 | [Binary Search](https://leetcode.com/problems/binary-search/) |
| E | 35 | [Search Insert Position](https://leetcode.com/problems/search-insert-position/) |
| M | 34 | [Find First and Last Position of Element in Sorted Array](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/) |
| M | 33 | [Search in Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/) |

<a id="fast-slow-pointers"></a>

## 7. Fast & Slow Pointers

**closest: linked list** · [Linked list](https://www.hello-algo.com/en/chapter_array_and_linkedlist/linked_list/) · [Fast and slow pointers (YouTube)](https://www.youtube.com/watch?v=gBTe7lFR3vc)

| Level | # | Problem |
| :---: | ---: | --- |
| E | 141 | [Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/) |
| E | 876 | [Middle of the Linked List](https://leetcode.com/problems/middle-of-the-linked-list/) |
| M | 142 | [Linked List Cycle II](https://leetcode.com/problems/linked-list-cycle-ii/) |
| M | 143 | [Reorder List](https://leetcode.com/problems/reorder-list/) |

<a id="linked-list-reversal"></a>

## 8. Linked List In-place Reversal

**exact** · [Linked list](https://www.hello-algo.com/en/chapter_array_and_linkedlist/linked_list/)

| Level | # | Problem |
| :---: | ---: | --- |
| E | 206 | [Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/) |
| E | 21 | [Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/) |
| M | 24 | [Swap Nodes in Pairs](https://leetcode.com/problems/swap-nodes-in-pairs/) |
| M | 2 | [Add Two Numbers](https://leetcode.com/problems/add-two-numbers/) |

<a id="tree-dfs"></a>

## 9. Tree DFS

**exact** · [Binary tree traversal](https://www.hello-algo.com/en/chapter_tree/binary_tree_traversal/) · [Binary search tree](https://www.hello-algo.com/en/chapter_tree/binary_search_tree/)

| Level | # | Problem |
| :---: | ---: | --- |
| E | 226 | [Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/) |
| E | 104 | [Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/) |
| M | 98 | [Validate Binary Search Tree](https://leetcode.com/problems/validate-binary-search-tree/) |
| M | 230 | [Kth Smallest Element in a BST](https://leetcode.com/problems/kth-smallest-element-in-a-bst/) |

<a id="tree-graph-bfs"></a>

## 10. Tree / Graph BFS

**exact** · [Binary tree traversal](https://www.hello-algo.com/en/chapter_tree/binary_tree_traversal/) · [Graph traversal](https://www.hello-algo.com/en/chapter_graph/graph_traversal/)

| Level | # | Problem |
| :---: | ---: | --- |
| E | 637 | [Average of Levels in Binary Tree](https://leetcode.com/problems/average-of-levels-in-binary-tree/) |
| E | 111 | [Minimum Depth of Binary Tree](https://leetcode.com/problems/minimum-depth-of-binary-tree/) |
| M | 102 | [Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/) |
| M | 994 | [Rotting Oranges](https://leetcode.com/problems/rotting-oranges/) |

<a id="graph-dfs"></a>

## 11. Graph DFS / Matrix Traversal

**exact** · [Graph traversal](https://www.hello-algo.com/en/chapter_graph/graph_traversal/) · [Graph](https://www.hello-algo.com/en/chapter_graph/graph/)

| Level | # | Problem |
| :---: | ---: | --- |
| E | 733 | [Flood Fill](https://leetcode.com/problems/flood-fill/) |
| E | 463 | [Island Perimeter](https://leetcode.com/problems/island-perimeter/) |
| M | 200 | [Number of Islands](https://leetcode.com/problems/number-of-islands/) |
| M | 695 | [Max Area of Island](https://leetcode.com/problems/max-area-of-island/) |

<a id="heap-top-k"></a>

## 12. Heap / Top K

**exact** · [Heap](https://www.hello-algo.com/en/chapter_heap/heap/) · [Top-k](https://www.hello-algo.com/en/chapter_heap/top_k/)

| Level | # | Problem |
| :---: | ---: | --- |
| E | 1046 | [Last Stone Weight](https://leetcode.com/problems/last-stone-weight/) |
| E | 703 | [Kth Largest Element in a Stream](https://leetcode.com/problems/kth-largest-element-in-a-stream/) |
| M | 215 | [Kth Largest Element in an Array](https://leetcode.com/problems/kth-largest-element-in-an-array/) |
| M | 347 | [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/) |

<a id="greedy"></a>

## 13. Greedy

**exact** · [Greedy algorithm](https://www.hello-algo.com/en/chapter_greedy/greedy_algorithm/)

| Level | # | Problem |
| :---: | ---: | --- |
| E | 121 | [Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) |
| E | 455 | [Assign Cookies](https://leetcode.com/problems/assign-cookies/) |
| M | 55 | [Jump Game](https://leetcode.com/problems/jump-game/) |
| M | 763 | [Partition Labels](https://leetcode.com/problems/partition-labels/) |

<a id="overlapping-intervals"></a>

## 14. Overlapping Intervals

**closest: sorting** · [Sorting](https://www.hello-algo.com/en/chapter_sorting/sorting_algorithm/) · [Merge intervals](https://emre.me/coding-patterns/merge-intervals/)

| Level | # | Problem |
| :---: | ---: | --- |
| E | 228 | [Summary Ranges](https://leetcode.com/problems/summary-ranges/) |
| E | 2446 | [Determine if Two Events Have Conflict](https://leetcode.com/problems/determine-if-two-events-have-conflict/) |
| M | 56 | [Merge Intervals](https://leetcode.com/problems/merge-intervals/) |
| M | 57 | [Insert Interval](https://leetcode.com/problems/insert-interval/) |

<a id="backtracking"></a>

## 15. Backtracking

**exact** · [Backtracking](https://www.hello-algo.com/en/chapter_backtracking/backtracking_algorithm/) · [Permutations](https://www.hello-algo.com/en/chapter_backtracking/permutations_problem/)

| Level | # | Problem |
| :---: | ---: | --- |
| E | 1863 | [Sum of All Subset XOR Totals](https://leetcode.com/problems/sum-of-all-subset-xor-totals/) |
| E | 401 | [Binary Watch](https://leetcode.com/problems/binary-watch/) |
| M | 78 | [Subsets](https://leetcode.com/problems/subsets/) |
| M | 46 | [Permutations](https://leetcode.com/problems/permutations/) |

<a id="monotonic-stack"></a>

## 16. Monotonic Stack

**closest: stack** · [Stack](https://www.hello-algo.com/en/chapter_stack_and_queue/stack/) · [Monotonic stack (YouTube)](https://www.youtube.com/watch?v=cTBiBSnjO3c)

| Level | # | Problem |
| :---: | ---: | --- |
| E | 496 | [Next Greater Element I](https://leetcode.com/problems/next-greater-element-i/) |
| E | 1475 | [Final Prices With a Special Discount in a Shop](https://leetcode.com/problems/final-prices-with-a-special-discount-in-a-shop/) |
| M | 739 | [Daily Temperatures](https://leetcode.com/problems/daily-temperatures/) |
| M | 503 | [Next Greater Element II](https://leetcode.com/problems/next-greater-element-ii/) |

<a id="cyclic-sort"></a>

## 17. Cyclic Sort

**closest: array** · [Array](https://www.hello-algo.com/en/chapter_array_and_linkedlist/array/) · [Cyclic sort](https://emre.me/coding-patterns/cyclic-sort/)

| Level | # | Problem |
| :---: | ---: | --- |
| E | 268 | [Missing Number](https://leetcode.com/problems/missing-number/) |
| E | 448 | [Find All Numbers Disappeared in an Array](https://leetcode.com/problems/find-all-numbers-disappeared-in-an-array/) |
| M | 442 | [Find All Duplicates in an Array](https://leetcode.com/problems/find-all-duplicates-in-an-array/) |
| M | 287 | [Find the Duplicate Number](https://leetcode.com/problems/find-the-duplicate-number/) |

<a id="bit-manipulation"></a>

## 18. Bit Manipulation

**exact (bit counting exercise)** · [Number encoding](https://www.hello-algo.com/en/chapter_data_structure/number_encoding/) · [Exercises](https://www.hello-algo.com/en/chapter_data_structure/exercises/)

| Level | # | Problem |
| :---: | ---: | --- |
| E | 136 | [Single Number](https://leetcode.com/problems/single-number/) |
| E | 191 | [Number of 1 Bits](https://leetcode.com/problems/number-of-1-bits/) |
| M | 371 | [Sum of Two Integers](https://leetcode.com/problems/sum-of-two-integers/) |
| M | 260 | [Single Number III](https://leetcode.com/problems/single-number-iii/) |

<a id="matrix-simulation"></a>

## 19. Matrix Simulation

**closest: array** · [Array](https://www.hello-algo.com/en/chapter_array_and_linkedlist/array/) · [Matrix simulation (YouTube)](https://www.youtube.com/watch?v=1ZGJzvkcLsA)

| Level | # | Problem |
| :---: | ---: | --- |
| E | 867 | [Transpose Matrix](https://leetcode.com/problems/transpose-matrix/) |
| E | 832 | [Flipping an Image](https://leetcode.com/problems/flipping-an-image/) |
| M | 73 | [Set Matrix Zeroes](https://leetcode.com/problems/set-matrix-zeroes/) |
| M | 54 | [Spiral Matrix](https://leetcode.com/problems/spiral-matrix/) |

<a id="k-way-merge"></a>

## 20. K-way Merge

**exact (merge + heap)** · [Merge sort](https://www.hello-algo.com/en/chapter_sorting/merge_sort/) · [Top-k](https://www.hello-algo.com/en/chapter_heap/top_k/)

| Level | # | Problem |
| :---: | ---: | --- |
| E | 88 | [Merge Sorted Array](https://leetcode.com/problems/merge-sorted-array/) |
| E | 2570 | [Merge Two 2D Arrays by Summing Values](https://leetcode.com/problems/merge-two-2d-arrays-by-summing-values/) |
| M | 373 | [Find K Pairs with Smallest Sums](https://leetcode.com/problems/find-k-pairs-with-smallest-sums/) |
| M | 378 | [Kth Smallest Element in a Sorted Matrix](https://leetcode.com/problems/kth-smallest-element-in-a-sorted-matrix/) |

<a id="union-find"></a>

## 21. Union Find

**closest: graph** · [Graph](https://www.hello-algo.com/en/chapter_graph/graph/) · [Union-find visualizer](https://visualgo.net/en/ufds)

| Level | # | Problem |
| :---: | ---: | --- |
| E | 1971 | [Find if Path Exists in Graph](https://leetcode.com/problems/find-if-path-exists-in-graph/) |
| E | 1791 | [Find Center of Star Graph](https://leetcode.com/problems/find-center-of-star-graph/) |
| M | 547 | [Number of Provinces](https://leetcode.com/problems/number-of-provinces/) |
| M | 684 | [Redundant Connection](https://leetcode.com/problems/redundant-connection/) |

<a id="topological-sort"></a>

## 22. Topological Sort

**closest: graph traversal** · [Graph traversal](https://www.hello-algo.com/en/chapter_graph/graph_traversal/) · [Topological sort visualizer](https://www.cs.usfca.edu/~galles/visualization/TopoSortIndegree.html)

| Level | # | Problem |
| :---: | ---: | --- |
| E | 997 | [Find the Town Judge](https://leetcode.com/problems/find-the-town-judge/) |
| E | 1791 | [Find Center of Star Graph](https://leetcode.com/problems/find-center-of-star-graph/) |
| M | 207 | [Course Schedule](https://leetcode.com/problems/course-schedule/) |
| M | 210 | [Course Schedule II](https://leetcode.com/problems/course-schedule-ii/) |

<a id="trie"></a>

## 23. Trie

**closest: tree** · [Binary tree](https://www.hello-algo.com/en/chapter_tree/binary_tree/) · [Trie visualizer](https://www.cs.usfca.edu/~galles/visualization/Trie.html)

| Level | # | Problem |
| :---: | ---: | --- |
| E | 14 | [Longest Common Prefix](https://leetcode.com/problems/longest-common-prefix/) |
| E | 1455 | [Check If a Word Occurs As a Prefix of Any Word in a Sentence](https://leetcode.com/problems/check-if-a-word-occurs-as-a-prefix-of-any-word-in-a-sentence/) |
| M | 208 | [Implement Trie (Prefix Tree)](https://leetcode.com/problems/implement-trie-prefix-tree/) |
| M | 211 | [Design Add and Search Words Data Structure](https://leetcode.com/problems/design-add-and-search-words-data-structure/) |

<a id="design"></a>

## 24. Design

**exact (stack + queue + hashmap)** · [Queue](https://www.hello-algo.com/en/chapter_stack_and_queue/queue/) · [Hash map](https://www.hello-algo.com/en/chapter_hashing/hash_map/)

| Level | # | Problem |
| :---: | ---: | --- |
| E | 232 | [Implement Queue using Stacks](https://leetcode.com/problems/implement-queue-using-stacks/) |
| E | 706 | [Design HashMap](https://leetcode.com/problems/design-hashmap/) |
| M | 146 | [LRU Cache](https://leetcode.com/problems/lru-cache/) |
| M | 380 | [Insert Delete GetRandom O(1)](https://leetcode.com/problems/insert-delete-getrandom-o1/) |
