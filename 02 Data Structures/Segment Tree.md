---
aliases:
  - Segment Tree
  - Range Tree
tags:
  - data-structure
  - segment-tree
  - range-query
  - lazy-propagation
indexes:
  - "[[Data Structures]]"
---

# Segment Tree

A segment tree is a binary tree data structure used for efficiently answering range queries and performing range updates on an array.

## Key Properties

- **Structure**: A full binary tree where each leaf represents an array element, and each internal node stores the result of a function (sum, min, max, etc.) over its children's range.
- **Space**: `O(4n)` nodes for an array of size `n`.
- **Height**: `O(log n)`.

## Time Complexity

| Operation     | Complexity |
| ------------- | ---------- |
| Build         | O(n)       |
| Point Update  | O(log n)   |
| Range Query   | O(log n)   |
| Range Update (lazy) | O(log n) |

## Build

Recursively build bottom-up. Each leaf holds an array value; each internal node merges its two children.

```cpp
void build(int node, int start, int end) {
    if (start == end) {
        tree[node] = arr[start];
    } else {
        int mid = (start + end) / 2;
        build(2 * node, start, mid);
        build(2 * node + 1, mid + 1, end);
        tree[node] = tree[2 * node] + tree[2 * node + 1];
    }
}
```

## Point Update

Update a single element and propagate changes up.

```cpp
void update(int node, int start, int end, int idx, int val) {
    if (start == end) {
        arr[idx] = val;
        tree[node] = val;
    } else {
        int mid = (start + end) / 2;
        if (idx <= mid)
            update(2 * node, start, mid, idx, val);
        else
            update(2 * node + 1, mid + 1, end, idx, val);
        tree[node] = tree[2 * node] + tree[2 * node + 1];
    }
}
```

## Range Query

Query an aggregate value over `[l, r]`.

```cpp
int query(int node, int start, int end, int l, int r) {
    if (r < start || end < l) return 0;        // out of range
    if (l <= start && end <= r) return tree[node]; // fully in range
    int mid = (start + end) / 2;
    return query(2 * node, start, mid, l, r)
         + query(2 * node + 1, mid + 1, end, l, r);
}
```

## Lazy Propagation

For range updates, defer updates to children using a `lazy[]` array. When visiting a node, push pending updates down before processing.

```cpp
void pushDown(int node) {
    if (lazy[node] != 0) {
        for (int child : {2 * node, 2 * node + 1}) {
            tree[child] += lazy[node];
            lazy[child] += lazy[node];
        }
        lazy[node] = 0;
    }
}
```

## Common Applications

- **Range sum / min / max queries** with point or range updates.
- **Count of elements** in a range satisfying a condition.
- **Maintain a set over a range** by storing a bitmask and merging children with bitwise OR, as in [[luogu P1558]].
- **Interval scheduling** and coordinate compression problems.
- **Merge sort tree** (storing sorted lists at each node for order-statistic queries).

## Variants

| Variant            | Description                                     |
| ------------------ | ----------------------------------------------- |
| Persistent         | Keeps previous versions after updates           |
| Dynamic / Implicit | Creates nodes on demand for large index ranges  |
| 2D Segment Tree    | Handles 2D range queries (tree of trees)        |
| Iterative          | Bottom-up implementation, lower constant factor |
|                    |                                                 |

## Related problems

- [[luogu P1558]] — range color assignment and distinct-color queries using lazy propagation and bitmask OR.
- [[luogu P1471]] — range addition while maintaining both the interval sum and square sum for variance queries.
- [[luogu P2572]] — cover and inversion tags combined with longest-consecutive-run summaries.
