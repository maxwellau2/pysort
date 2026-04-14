# pysort
A repository of sorting algorithms in C++

## Sorting Algorithms

### Bubble Sort
Bubble Sort is a simple sorting algorithm that repeatedly steps through the list, compares adjacent elements and swaps them if they are in the wrong order. The pass through the list is repeated until no swaps are needed, which indicates that the list is sorted.

**When to use:**
*   When the data set is small.
*   When simplicity of implementation is a priority.
*   When the data is already mostly sorted.

### Quick Sort
Quick Sort is an efficient, comparison-based, in-place sorting algorithm. It works by selecting a 'pivot' element from the array and partitioning the other elements into two sub-arrays, according to whether they are less than or greater than the pivot. The sub-arrays are then sorted recursively.

**When to use:**
*   For large data sets where average-case performance is critical.
*   When an in-place sort is required (minimal additional memory).
*   When the data is randomly ordered.

### Merge Sort
Merge Sort is an efficient, comparison-based, divide and conquer sorting algorithm. It divides the unsorted list into n sublists, each containing one element (a list of one element is considered sorted). Then, it repeatedly merges sublists to produce new sorted sublists until there is only one sublist remaining.

**When to use:**
*   When stability is required (maintains the relative order of equal elements).
*   When sorting linked lists, as it performs well with sequential access.
*   When guaranteed O(n log n) worst-case time complexity is needed.
*   For external sorting (when data is too large to fit into memory).
