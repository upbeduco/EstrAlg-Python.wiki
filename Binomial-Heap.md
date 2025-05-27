# The Binomial Heap

## Introduction: What is a Binomial Heap?

A **binomial heap** is a data structure that implements the **priority queue** abstract data type. Unlike a binary heap, which is a single tree, a binomial heap is structured as a **collection (or forest) of binomial trees**. Each tree in the forest must satisfy the standard **heap property** (e.g., for a max-heap, the key of a node is greater than or equal to the keys of its children).

The primary purpose of a binomial heap is to efficiently manage a dynamic set of elements with associated priorities, supporting operations like inserting elements, finding the element with the highest priority, and removing the element with the highest priority. Its unique structure, based on binomial trees, allows for a particularly efficient `Union` operation, which is fundamental to achieving its performance characteristics.

### Importance relative to Binary Heaps

Binary heaps are simpler to implement and offer good worst-case time complexity (O(log n) for insert, deleteMax, O(1) for max). However, the `Union` operation (merging two binary heaps) is relatively inefficient, typically taking O(n) or O(n log n) time depending on the approach.

Binomial heaps excel when the `Union` or `Merge` operation is frequently required. By allowing the heap to be a *forest* of trees rather than a single rigid tree, binomial heaps can merge two heaps in O(log n) time. This efficient merge operation leads to better *amortized* time complexities for operations like `Insert` and `deleteMax` compared to simple binary heaps, although the worst-case complexity for some operations can still be O(log n). They strike a balance between implementation complexity and performance, particularly valuable in algorithms that rely heavily on merging priority queues (e.g., Dijkstra's algorithm with certain graph representations).

## Structure of a Binomial Heap

A binomial heap is a collection of binomial trees. Understanding the properties of these building blocks is essential.

### Binomial Trees (Bk)

A **binomial tree of order k**, denoted as Bk, is defined recursively:
*   **B0:** A single node.
*   **Bk:** Formed by linking two Bk-1 trees. One Bk-1 tree is made the leftmost child of the root of the other Bk-1 tree. To maintain the heap property (e.g., max-heap), the tree with the smaller root is attached as the child of the tree with the larger root.

This recursive structure gives binomial trees distinct properties:
*   **Number of nodes:** A Bk tree has exactly 2^k nodes.
*   **Height:** A Bk tree has a height of k.
*   **Number of nodes at depth i:** There are exactly C(k, i) nodes at depth i (where the root is at depth 0). This is where the "binomial" name comes from.
*   **Root's degree:** The root of a Bk tree has degree k. Its children are roots of Bk-1, Bk-2, ..., B0 trees (though their order might be reversed in implementation for easier processing during `deleteMax`).

### Binomial Heap Structure

A binomial heap is a **forest** of binomial trees that satisfy two conditions:
1.  **Heap Property:** Each tree in the forest is a heap-ordered tree (parent key >= child key for max-heap).
2.  **Unique Orders:** For any non-negative integer k, there is at most *one* binomial tree of order k in the heap.

This second condition is key. It means that a binomial heap with n nodes has a structure directly analogous to the binary representation of n. If the binary representation of n has a '1' bit at position k (representing 2^k), the binomial heap contains a binomial tree of order Bk. If the bit is '0', it doesn't. For example, a heap with 13 nodes (binary 1101) will contain trees B3, B2, and B0.

The **heap property** applies within each individual tree. The roots of the different trees in the forest are *not* ordered relative to each other, except that the maximum element in the entire heap must be one of these roots.

### Representation

A binomial heap is typically represented by a list or array of pointers to the roots of the binomial trees in the forest. This list is often maintained in increasing order of tree degree.

Within each node of a binomial tree, pointers are needed to navigate the tree structure. A common setup uses:
*   A pointer to the node's parent.
*   A pointer to the node's leftmost child.
*   A pointer to the node's next sibling (allowing traversal of the children list).

The root nodes in the main list would only need a child pointer and possibly a sibling pointer to link trees of the same degree during operations like `Union`.

## Operations of the Binomial Heap

The fundamental operation in binomial heaps is `Union`. Many other operations are built upon `Union`. We will assume a max-heap implementation.

### Union / Merge

*   **Purpose:** To combine two binomial heaps, H1 and H2, into a single binomial heap H.
*   **Algorithm Idea:** The process is similar to binary addition, but instead of bits, we're combining trees of the same order. We iterate through tree orders (degrees) from 0 upwards. For each degree k, we consider the trees of order k from H1, H2, and potentially a "carry" tree resulting from linking two trees of order k-1 from the previous step.
*   **Step-by-step Explanation:**
    1.  Start with an empty result heap H and a `carry` tree set to null.
    2.  Iterate through degrees k = 0, 1, 2, ... up to the maximum possible degree (log n, where n is the total number of nodes in H1 and H2).
    3.  For each degree k, gather all trees of order k from H1, H2, and the `carry`. There can be 0, 1, 2, or 3 such trees.
    4.  Let `count` be the number of trees of order k gathered.
    5.  **Case 0 (`count` = 0):** No trees of order k. Move to degree k+1.
    6.  **Case 1 (`count` = 1):** One tree of order k. Add this tree to the result heap H. Move to degree k+1.
    7.  **Case 2 (`count` = 2):** Two trees of order k. Link these two trees using the `Link` operation (explained below). This creates a tree of order k+1. This new tree becomes the `carry` for the next degree. No tree of order k is added to H. Move to degree k+1.
    8.  **Case 3 (`count` = 3):** Three trees of order k (one from H1, one from H2, one from carry). Add *one* of these trees (arbitrarily choose one, but typically the carry tree is processed first or left behind) to the result heap H. Link the other two trees to form a tree of order k+1. This new tree becomes the `carry` for the next degree. Move to degree k+1.
    9.  After processing all degrees, if there is a remaining `carry` tree, add it to H.
    10. H is the resulting merged heap.
*   **Linking Operation (`Link(Bk-1 tree1, Bk-1 tree2)`):** Assumes tree1.root.key > tree2.root.key (for max-heap). Makes tree2.root the leftmost child of tree1.root. Update tree2.root's parent pointer to tree1.root and update tree1.root's child list (e.g., add tree2.root to its list of children).
*   **Illustration Example:** (This would require diagrams in the final document). Imagine merging a heap {B1, B0} (3 nodes) with a heap {B2} (4 nodes).
    *   Degree 0: H1 has B0, H2 has no B0, carry is null. Count = 1. Add B0 to result heap.
    *   Degree 1: H1 has B1, H2 has no B1, carry is null. Count = 1. Add B1 to result heap.
    *   Degree 2: H1 has no B2, H2 has B2, carry is null. Count = 1. Add B2 to result heap.
    *   Result heap: {B2, B1, B0}. Total nodes: 4+2+1=7 (binary 111), correct.
    *   *More complex example:* Merge {B1, B0} (3 nodes) with {B1, B0} (3 nodes).
        *   Degree 0: H1 has B0, H2 has B0, carry is null. Count = 2. Link the two B0s. Form a B1 tree (carry). Result H is empty.
        *   Degree 1: H1 has B1, H2 has B1, carry has B1. Count = 3. Add one B1 to result H. Link the other two B1s. Form a B2 tree (new carry).
        *   Degree 2: H1 has no B2, H2 has no B2, carry has B2. Count = 1. Add B2 to result H. Carry becomes null.
        *   Result heap: {B2, B1}. Total nodes: 4+2=6 (binary 110), correct.
*   **Time Complexity:** O(log n), where n is the total number of nodes in the resulting heap. This is because we iterate through at most log n degrees, and each step involves a constant number of tree manipulations.

### Insert

*   **Purpose:** To add a new element (key) into the binomial heap.
*   **How it uses Union:** The simplest way to insert a new element is to create a new binomial heap containing only this single element. This new heap consists of just one B0 tree. Then, `Union` this new heap with the existing heap.
*   **Step-by-step Explanation:**
    1.  Create a new node with the key to be inserted.
    2.  Create a new binomial heap H' containing only this node (which is a B0 tree).
    3.  Perform `Union(H, H')`, merging the original heap H with the new heap H'. The result is the updated heap H.
*   **Time Complexity:** O(log n) worst-case. The worst case occurs when inserting a node causes a ripple effect of links across all degrees, similar to adding 1 to a binary number that is all '1's. However, the **amortized** time complexity is O(1). This is because a cascade of links up to degree k only happens if all trees of smaller degrees were present. Over a sequence of insertions, the total cost is dominated by the sum of '1's in the binary representations of the number of nodes, which averages out to O(1) per insertion.

### max (Find Maximum)

*   **Purpose:** To find the element with the maximum key in the binomial heap without removing it.
*   **Algorithm Idea:** Due to the heap property within each binomial tree, the maximum element in the entire heap must reside at the root of one of the binomial trees in the forest.
*   **Step-by-step Explanation:**
    1.  Initialize a variable `maximum_key` to negative infinity (or the key of the first root).
    2.  Initialize a variable `max_root_pointer` to null.
    3.  Iterate through the list of root pointers of the binomial trees in the heap.
    4.  For each root, compare its key with `maximum_key`.
    5.  If the current root's key is greater than `maximum_key`, update `maximum_key` to the current root's key and `max_root_pointer` to the current root's pointer.
    6.  After checking all roots, `maximum_key` holds the value of the maximum element, and `max_root_pointer` points to the node containing it. Return `maximum_key`. (Note: Returning the node pointer might also be desired).
*   **Time Complexity:** O(log n). A binomial heap with n nodes has at most log n + 1 trees (one for each bit position up to log n). We need to check the root of each tree.

### deleteMax (Extract Maximum)

*   **Purpose:** To remove the element with the maximum key from the binomial heap and return its key.
*   **Step-by-step Explanation:**
    1.  Find the root node containing the maximum key using the `max` operation described above. Let this be the root of a tree Bk.
    2.  Remove this tree Bk from the list of root pointers in the main heap H.
    3.  The children of the removed root now become roots of new binomial trees. A Bk root has children that are roots of trees of orders Bk-1, Bk-2, ..., B0. These children are typically stored in reverse order (B0 first, then B1, ... Bk-1).
    4.  Separate the children of the removed root. Reverse the list of these children. They now form a new collection of trees: B0, B1, ..., Bk-1.
    5.  These newly formed trees themselves constitute a new binomial heap, let's call it H'.
    6.  Perform `Union(H, H')`, merging the *remaining* original heap H with the new heap H' formed by the children.
    7.  The maximum key is the key of the root that was removed in step 2. Return this key.
*   **Illustration Example:** (Requires diagrams). Imagine extracting the max from a B3 tree. The root is removed. Its children were roots of B2, B1, and B0 trees (say, stored in that order, or reversed). You separate them. If stored as B2, B1, B0 pointers, reversing gives B0, B1, B2. These form a new heap {B0, B1, B2}. You then merge this {B0, B1, B2} heap with the rest of the original heap (which is now empty if the original heap only had one B3 tree).
*   **Time Complexity:** O(log n). Finding the max root is O(log n). Removing the tree and separating children is O(log n) (at most log n children). Reversing the list of children is O(log n). Creating the new heap from children is O(log n). The final `Union` operation is O(log n). The overall complexity is dominated by O(log n).

### decreaseKey (or increaseKey depending on min/max heap)

*   **Purpose:** To change the key of an existing element in the heap. For a max-heap, increasing a key requires potentially bubbling up, while decreasing a key doesn't violate the heap property above it (only below it, which might require a fix, but often decreaseKey is defined such that the new key is *at least* a certain value, and you don't fix downwards). We will focus on **increaseKey** for a max-heap, as it demonstrates the bubbling process.
*   **Algorithm Idea (increaseKey, max-heap):** If you increase a node's key, it might become larger than its parent, violating the heap property. You fix this by swapping the node upwards until the heap property is restored or it reaches the root.
*   **Step-by-step Explanation (increaseKey, max-heap):**
    1.  Assume you have a pointer to the node whose key needs to be increased. (Finding this node efficiently typically requires an auxiliary data structure, like a hash map mapping element values/IDs to node pointers, which isn't part of the binomial heap structure itself, but is needed for this operation).
    2.  Update the node's key to the new, larger value.
    3.  Let `current_node` be the node whose key was increased.
    4.  While `current_node` is not the root of its tree AND its key is greater than its parent's key:
        *   Swap the key of `current_node` with the key of its parent.
        *   Update any auxiliary data structures (like the hash map) to reflect the new positions of the elements being swapped.
        *   Set `current_node` to its parent node pointer.
    5.  Continue until `current_node` is the root or its key is no longer greater than its parent's key.
*   **Time Complexity:** O(log n). In the worst case, the node might need to be bubbled up from a leaf position all the way to the root of its tree. The maximum height of any tree in the heap is log n.

## Time Complexity Analysis

Here's a summary of the time complexities for the main binomial heap operations on a heap with n elements:

| Operation      | Worst-Case Time | Amortized Time | Notes                                   |
| :------------- | :-------------- | :------------- | :-------------------------------------- |
| `Union`        | O(log n)        | O(log n)       | Fundamental operation                   |
| `Insert`       | O(log n)        | O(1)           | Based on `Union`                        |
| `max`          | O(log n)        | O(log n)       | Requires scanning roots                 |
| `deleteMax`    | O(log n)        | O(log n)       | Based on `max`, separating children, `Union` |
| `decreaseKey`/`increaseKey` | O(log n)    | O(log n)       | Requires finding the node (O(1) assuming pointer), then bubbling |

**Explanation of Amortized Complexity:**
The O(1) amortized time for `Insert` is a key advantage. While a single insertion might take O(log n) if it triggers many links (like adding 1 to a binary number 111...1), over a sequence of insertions, these expensive operations are rare. The total cost of k insertions is O(k log k) in the worst-case sequence for binary heaps, but O(k) amortized for binomial heaps. The cost of a sequence of operations is "amortized" over the operations, averaging out the cost of expensive operations with the many cheap ones.

## Conclusion

Binomial heaps are a powerful priority queue implementation, particularly well-suited for applications where merging two priority queues is a common operation. Their O(log n) `Union` operation directly contributes to efficient `Insert` (O(1) amortized) and `deleteMax` (O(log n) worst-case and amortized, based on the constituent steps). While conceptually more complex than binary heaps due to the forest structure and linking process, they offer superior performance for certain workloads. More advanced structures like Fibonacci Heaps offer even better amortized performance for some operations (`decreaseKey` in O(1) amortized) at the cost of significantly increased implementation complexity.
