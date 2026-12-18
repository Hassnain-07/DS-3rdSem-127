# Data Structures Lab Experiments in C

A collection of 40 beginner-friendly C programs based on the **Data Structures, 3rd Semester** lab manual.

## Experiments
1. `01_array_creation_display.c` — Array Creation Display
2. `02_array_insertion_end.c` — Array Insertion End
3. `03_array_deletion_end.c` — Array Deletion End
4. `04_array_insertion_beginning.c` — Array Insertion Beginning
5. `05_array_deletion_kth.c` — Array Deletion Kth
6. `06_string_operations.c` — String Operations
7. `07_all_occurrences_search.c` — All Occurrences Search
8. `08_substring_search.c` — Substring Search
9. `09_indirect_recursion.c` — Indirect Recursion
10. `10_array_deletion_beginning.c` — Array Deletion Beginning
11. `11_singly_linked_list.c` — Singly Linked List
12. `12_doubly_linked_list.c` — Doubly Linked List
13. `13_circular_singly_linked_list.c` — Circular Singly Linked List
14. `14_ackermann_recursion.c` — Ackermann Recursion
15. `15_fibonacci_recursion.c` — Fibonacci Recursion
16. `16_factorial_recursion.c` — Factorial Recursion
17. `17_stack_array.c` — Stack Array
18. `18_stack_linked_list.c` — Stack Linked List
19. `19_queue_linked_list.c` — Queue Linked List
20. `20_circular_queue_array.c` — Circular Queue Array
21. `21_linear_search.c` — Linear Search
22. `22_binary_search.c` — Binary Search
23. `23_circular_list_alternate.c` — Circular List Alternate
24. `24_binary_tree_array.c` — Binary Tree Array
25. `25_binary_tree_linked_nodes.c` — Binary Tree Linked Nodes
26. `26_binary_search_tree.c` — Binary Search Tree
27. `27_graph_adjacency_list.c` — Graph Adjacency List
28. `28_graph_incidence_matrix.c` — Graph Incidence Matrix
29. `29_graph_bfs_dfs.c` — Graph Bfs Dfs
30. `30_selection_sort.c` — Selection Sort
31. `31_insertion_sort.c` — Insertion Sort
32. `32_quick_sort.c` — Quick Sort
33. `33_merge_sort.c` — Merge Sort
34. `34_shell_sort.c` — Shell Sort
35. `35_radix_sort.c` — Radix Sort
36. `36_bucket_sort.c` — Bucket Sort
37. `37_heap_sort.c` — Heap Sort
38. `38_prims_mst.c` — Prims Mst
39. `39_kruskals_mst.c` — Kruskals Mst
40. `40_dijkstra.c` — Dijkstra

## Compile and run

Compile any experiment with a C compiler, for example:

```bash
gcc 01_array_creation_display.c -o experiment
./experiment
```

On macOS, Linux, or Windows with GCC installed, the same command structure works (run the executable appropriately on your platform).

Each `.c` file is a separate program and has its own `main()` function. Compile one file at a time.

## Notes
- The programs are written in standard C and use simple console input/output.
- Binary search expects sorted input.
- Radix sort accepts non-negative integers.
- Bucket sort in this collection accepts floating-point values in the range `[0, 1)`.
- Prim's and Dijkstra's programs use a weight matrix where `0` means there is no edge (except on the diagonal); Dijkstra requires non-negative edge weights.
- Ackermann and recursive Fibonacci grow quickly; use small inputs.
