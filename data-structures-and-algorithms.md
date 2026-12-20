# Data structures and search/sort algorithms

[Back to the field guide](README.md) · [Princeton Algorithms companion](https://algs4.cs.princeton.edu/home/) · [Mermaid documentation](https://mermaid.js.org/)

## Choose by the operation you do most

| Structure | Useful operations | Choose it for |
| --- | --- | --- |
| Dynamic array | Index O(1); append amortized O(1); insert/delete in middle O(n) | Ordered, indexable collections. |
| Singly linked list | Insert after a known node O(1); find node/index O(n) | Cheap rewiring when you already have the node. |
| Stack | Push/pop typically amortized O(1) | Undo history and iterative DFS. |
| Queue (deque-backed) | Enqueue/dequeue O(1) at opposite ends | FIFO work and BFS; avoid shifting an entire array. |
| Hash map/set | Lookup, insert, delete expected O(1) with suitable hashing; worst-case can be O(n) | Membership and key lookup without ordering. |
| Balanced search tree | Lookup/insert/delete O(log n); range reporting O(log n + k) for k results | Ordered keys and range queries. |
| Binary heap | Peek O(1); push/pop O(log n); search arbitrary item O(n) | Priority queues or keeping the top k items. |
| Adjacency list | Space O(V+E); enumerate neighbors proportional to degree | Sparse graphs and traversals. |

~~~mermaid
flowchart TD
    Start{"Primary operation?"}
    Start -->|"Direct lookup by key"| Map["Hash map"]
    Start -->|"Ordered keys or ranges"| Tree["Balanced search tree"]
    Start -->|"Next highest priority"| Heap["Heap"]
    Start -->|"Oldest item first"| Queue["Queue"]
    Start -->|"Newest item first"| Stack["Stack"]
    Start -->|"Index by position"| Array["Dynamic array"]
~~~

## Searching

| Method | Time | Auxiliary space | Prerequisite |
| --- | --- | --- | --- |
| Linear search | O(n) worst case | O(1) | None. |
| Binary search | O(log n) worst case | O(1) iterative | Sorted input and efficient midpoint indexing. |
| BFS | O(V+E) | O(V) | Adjacency list, queue and visited set. Finds fewest edges in an unweighted graph. |
| DFS | O(V+E) | O(V) | Adjacency list, stack and visited set. Useful for reachability, not shortest paths. |

**Binary search trace:** Look for 12 in `[2, 4, 7, 9, 12, 16, 23]` with inclusive bounds. When the list has duplicates, this implementation returns any matching index.

~~~mermaid
flowchart LR
    A["lo=0, hi=6; mid=3; value=9"] -->|"9 < 12, lo=4"| B["lo=4, hi=6; mid=5; value=16"]
    B -->|"16 > 12, hi=4"| C["lo=4, hi=4; mid=4; value=12"]
    C --> D["Found at index 4"]
~~~

~~~python
def binary_search(items, target):
    lo, hi = 0, len(items) - 1
    while lo <= hi:
        mid = lo + (hi - lo) // 2
        if items[mid] == target:
            return mid
        if items[mid] < target:
            lo = mid + 1
        else:
            hi = mid - 1
    return -1
~~~

**Graph trace:** Using alphabetical neighbor order on this undirected graph, BFS from A visits A, B, C, D, E; recursive-order DFS visits A, B, D, C, E. Mark nodes visited to avoid revisiting the cycle.

~~~mermaid
flowchart LR
    A --- B
    A --- C
    B --- D
    C --- D
    C --- E
~~~

## Sorting

| Algorithm | Best | Average | Worst | Extra space | Stable? |
| --- | --- | --- | --- | --- | --- |
| Insertion sort | O(n) | O(n²) | O(n²) | O(1) | Yes, with strict comparison when shifting |
| Merge sort (array) | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes, by taking the left item first on ties |
| Quicksort (in-place partition) | O(n log n) | O(n log n) | O(n²) | O(log n) average / O(n) worst for straightforward recursion | Usually no |
| Heapsort | O(n log n) for standard distinct-key analysis | O(n log n) | O(n log n) | O(1) with iterative sift-down | No |
| Counting sort (stable form) | O(n+k) | O(n+k) | O(n+k) | O(n+k) | Yes |

Here `k` is the span of possible integer keys. Stable means equal keys retain their input order. Use the language’s built-in sort in production unless a measured constraint calls for a different choice. When the input is large and already almost sorted, a sort that exploits existing runs can help.

~~~mermaid
flowchart TD
    A["8, 3, 5, 1"] --> B["8, 3"]
    A --> C["5, 1"]
    B --> D["3, 8"]
    C --> E["1, 5"]
    D --> F["Merge smallest remaining: 1, 3, 5, 8"]
    E --> F
~~~

For the merge above, split each pair to singletons before merging into sorted pairs. To implement quicksort, partition around a pivot, then sort the partitions; randomizing the pivot reduces the risk of consistently unbalanced partitions, not the worst-case bound. To implement insertion sort, keep a sorted prefix and shift greater items right to insert the next one.

**Practice:** Which structure gives fast email lookup? Which gives the next earliest event? Why is sorting once before many binary searches better than re-sorting for each lookup?
