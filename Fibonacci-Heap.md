# The Fibonacci Heap

## 1. Introduction to Fibonacci Heaps

The Fibonacci Heap is a sophisticated data structure primarily used to implement a priority queue. It distinguishes itself from simpler heap structures like Binary Heaps and Binomial Heaps by offering particularly efficient *amortized* time complexity for a key set of operations. This guide will focus on the **min-heap** version, where the minimum key is always easily accessible (the principles for a max-heap are analogous).

Compared to other heap structures, the Fibonacci Heap presents a unique set of trade-offs:

*   **vs. Binary Heap:** A standard Binary Heap provides O(log N) worst-case time for `insert`, `deleteMin`, and `decreaseKey`, and O(N) for merging two heaps. The Fibonacci Heap improves upon this, achieving O(1) amortized time for `insert`, `decreaseKey`, and `meld`. However, its `deleteMin` is O(log N) *amortized*, but can be O(N) in the worst-case, which is less predictable than the Binary Heap's consistent O(log N). Binary Heaps are also significantly simpler to implement and have lower constant factors in practice.
*   **vs. Binomial Heap:** A Binomial Heap offers O(1) amortized `insert`, O(log N) amortized and worst-case `deleteMin`, and O(log N) worst-case `decreaseKey` and `meld`. The Fibonacci Heap matches the amortized `insert` and `deleteMin` (though with a potentially worse worst-case for `deleteMin`), but provides superior O(1) amortized time for both `decreaseKey` and `meld`. Binomial Heaps are also more complex than Binary Heaps but generally simpler than Fibonacci Heaps, and provide better worst-case guarantees for `deleteMin`.

The primary importance of the Fibonacci Heap stems from its remarkable O(1) amortized `decreaseKey` operation. This efficiency makes it the theoretically optimal choice for certain graph algorithms where `decreaseKey` is frequently used, such as:

*   **Dijkstra's Shortest Path Algorithm:** Using a Fibonacci Heap reduces the time complexity from O(E log V) (with a binary heap) to O(E + V log V).
*   **Prim's Minimum Spanning Tree Algorithm:** Similar to Dijkstra's, the complexity improves from O(E log V) to O(E + V log V).
*   Other algorithms like certain min-cost max-flow computations also benefit.

Despite these asymptotic advantages, the complexity of implementation and the higher constant factors often mean Fibonacci Heaps are not used unless the specific application heavily relies on the operations where it excels, particularly `decreaseKey`.

## 2. Structure and Representation

A Fibonacci Heap is not a single tree, but rather a **forest** (a collection) of min-heap ordered trees. The heap property holds within each individual tree: a node's key is always less than or equal to the keys of its children. There are no strict structural constraints on the shape of these trees, unlike Binomial Heaps where trees follow a specific binomial structure.

Central to the Fibonacci Heap's structure is a pointer, conventionally called `min`, which points to the node containing the smallest key among *all* nodes in the entire heap. This `min` node must always be one of the roots in the forest.

The roots of all the trees in the forest are linked together in a **circular doubly linked list** known as the **root list**. Similarly, the children of any given node are also linked together in a **circular doubly linked list**, forming a **child list** for that node. These linked lists allow for efficient insertion and deletion of nodes within the lists themselves.

Each node in a Fibonacci Heap typically stores the following information:

*   `key`: The value used for comparison and ordering within the heap.
*   `parent`: A pointer to the node's parent. This is `nil` for nodes in the root list.
*   `child`: A pointer to any one of its children (often the first one added). From this child, all other children can be accessed via the child list.
*   `left`, `right`: Pointers to its left and right siblings. These pointers facilitate navigation within the circular doubly linked lists (either the root list or a child list).
*   `degree`: An integer counting the current number of children the node has. This is crucial for operations like `deleteMin`.
*   `mark`: A boolean flag. This flag is `false` initially for all nodes and for nodes in the root list. For a non-root node, it becomes `true` if the node has lost a child since the last time it became a child of its current parent. This mark plays a vital role in the `decreaseKey` operation and the concept of cascading cuts.

Globally, the heap structure is managed by the `min` pointer (pointing to the minimum root) and an integer `n` representing the total number of nodes in the heap.

[**Diagram:** Insert a clear diagram here showing a sample Fibonacci Heap. Illustrate several trees in the forest, the root list linking their roots, the `min` pointer pointing to the smallest root, and a child list within one of the trees. Show the fields of a representative node.]

## 3. Operations of the Fibonacci Heap

Fibonacci Heap operations leverage the flexibility of the forest structure and the linked lists to achieve their time complexities. We will describe the main operations below, explaining the steps, the underlying mechanisms, and their complexities.

### 3.1 `min()`

The `min()` operation is straightforward. Since the heap maintains a pointer to the minimum node at all times, finding the minimum element is trivial.

*   **Purpose:** Retrieve the node with the minimum key in the heap.
*   **Steps:** Return the node pointed to by the global `min` pointer.
*   **Mechanism:** Direct access via the maintained `min` pointer.
*   **Complexity:** O(1) worst-case.

### 3.2 `insert(node x)`

Inserting a new node `x` into a Fibonacci Heap is a simple process that maintains the heap properties with minimal structural changes.

*   **Purpose:** Add a new node `x` to the heap.
*   **Steps:**
    1.  Initialize the new node `x`: Set its `degree` to 0, its `parent` pointer to `nil`, and its `mark` to `false`. Assign the provided `key` to `x.key`.
    2.  Add `x` to the root list: Insert `x` anywhere into the circular doubly linked root list. This involves updating the `left` and `right` pointers of `x` and its new neighbors in the list.
    3.  Update the `min` pointer: If the heap was previously empty (`min` was `nil`) or if `x.key` is less than the key of the current `min` node, update `min` to point to `x`.
    4.  Increment the total number of nodes in the heap (`n`).
*   **Mechanism:** A new node is always added as a root tree of degree 0. This trivially satisfies the heap property within its own tree. Adding it to the root list is a constant-time operation for doubly linked lists.
*   **Complexity:** O(1) amortized and worst-case.

[**Diagram/Example:** Show a heap state. Then show a new node created and inserted into the root list, potentially changing the `min` pointer.]

### 3.3 `meld(heap H1, heap H2)`

Merging two Fibonacci Heaps, `H1` and `H2`, is exceptionally efficient, taking only constant time.

*   **Purpose:** Combine all nodes from two Fibonacci Heaps into a single heap.
*   **Steps:**
    1.  Concatenate the root lists of `H1` and `H2`. This is done by splicing the two circular doubly linked lists together at arbitrary points, updating the necessary `left` and `right` pointers.
    2.  Determine the new `min` pointer for the combined heap. This will be the node with the smaller key between `H1.min` and `H2.min`. If one heap was empty, the min is the other's min. If both were empty, the new min is `nil`.
    3.  Update the total node count: The new heap's node count is the sum of the counts of `H1` and `H2`.
    4.  (Conventionally) Nullify the `min` pointers and counts of `H1` and `H2` to signify they are now empty heaps incorporated into the new one.
*   **Mechanism:** The operation simply joins the two root lists. The internal structure of the trees within each heap remains untouched, preserving the heap property.
*   **Complexity:** O(1) amortized and worst-case.

[**Diagram/Example:** Show two separate heaps with their root lists and min pointers. Then show the resulting single heap with the combined root list and the correct overall min pointer.]

### 3.4 `deleteMin()`

Removing the minimum node is one of the more complex operations in a Fibonacci Heap. It involves relocating the children of the minimum node and then consolidating the forest to maintain structural properties essential for the amortized analysis.

*   **Purpose:** Remove the node with the minimum key and return it.
*   **Steps:**
    1.  Store the current `min` node, let's call it `z`, as this is the node to be removed and returned.
    2.  If `z` exists (the heap is not empty):
        *   **Move Children to Root List:** Iterate through all children of `z`. For each child `x`, remove it from `z`'s child list, add it to the main root list, set its `parent` pointer to `nil`, and set its `mark` to `false`.
        *   Remove `z` from the root list.
        *   Decrement the total node count (`n`).
        *   If the heap is now empty (`n == 0`), set `min = nil`.
        *   If the heap is not empty, the `min` pointer is currently pointing to the node being deleted. Set `min` to any remaining node in the root list (this pointer will be corrected during the next step).
        *   **Consolidation:** This is the process of reducing the number of trees in the root list by linking roots of the same degree.
            *   Initialize an auxiliary array (or similar data structure), let's call it `A`, where `A[i]` can store a pointer to a root node of degree `i`. The necessary size of this array is related to the maximum possible degree in a Fibonacci Heap, which is logarithmic in the number of nodes (O(log N)).
            *   Iterate through the nodes currently in the root list (including the children of the old min node that were just added).
            *   For each node `w` in the root list:
                *   Let `d = w.degree`.
                *   While the array slot `A[d]` is not empty (meaning there is another tree root `y` with the same degree `d`):
                    *   Get the other root `y = A[d]`.
                    *   Determine which root has the smaller key. Let `x` be the root with the smaller key and `y'` be the root with the larger key. (If `w.key > y.key`, swap `w` and `y` conceptually so `w` always refers to the smaller-keyed tree root for linking).
                    *   **Link:** Make `y'` a child of `x`. Remove `y'` from the root list, add `y'` to `x`'s child list, set `y'.parent = x`, set `y'.mark = false`, and increment `x.degree`.
                    *   Set `A[d] = nil` (the trees of degree `d` have been merged).
                    *   Increment `d` (the new combined tree has degree `d+1`).
                    *   The node `w` now represents the root of the new larger tree. Continue the inner `while` loop using this new tree root and its updated degree `d`.
                *   Once `A[d]` is empty, place the current root `w` into the array slot: `A[d] = w`.
            *   After processing all initial roots and performing necessary links, the `A` array contains at most one root for each degree `i`.
            *   Reconstruct the root list: Clear the original root list. Iterate through the `A` array. For each non-nil entry `A[i]`, add `A[i]` to the root list and update the global `min` pointer if `A[i].key` is smaller than the current `min.key`.
    3.  Return the stored node `z`.
*   **Mechanism:** The consolidation process is the core of `deleteMin`. By iteratively linking trees of the same degree, it reduces the number of trees in the forest significantly. This reduction in the number of trees, and the specific degree properties of the resulting trees, is what allows for the O(log N) amortized time bound. Moving children to the root list before consolidation ensures that the heap property is maintained relative to the removed minimum node.
*   **Complexity:** O(D) amortized, O(N) worst-case (where D is the maximum degree, which is O(log N)). The high worst-case occurs if many trees are in the root list requiring extensive linking.

[**Diagram/Example:** Show a heap with its min node. Illustrate moving the min node's children to the root list. Then, show the consolidation process step-by-step, using the auxiliary array concept and showing trees being linked and degrees increasing.]

### 3.5 `decreaseKey(node x, newKey k)`

This operation is where the Fibonacci Heap truly shines, offering O(1) amortized time. It involves potentially cutting a node from its parent and a process called cascading cuts.

*   **Purpose:** Decrease the key of a node `x` to a new value `k`, where `k` must be less than or equal to the current `x.key`.
*   **Steps:**
    1.  If `k > x.key`, this is an invalid operation; report an error.
    2.  Update the key of node `x`: `x.key = k`.
    3.  If the new key `k` is smaller than the current `min.key`, update the global `min` pointer to point to `x`.
    4.  Let `y = x.parent`.
    5.  If `y` is not `nil` (meaning `x` is not a root) AND `x.key < y.key` (meaning the decrease violates the heap property with respect to the parent):
        *   **Cut Operation:** Remove `x` from its parent `y`'s child list. Decrement `y.degree`. Add `x` to the root list, set `x.parent = nil`, and set `x.mark = false`.
        *   **Cascading Cut Operation (starting from parent `y`):**
            *   Let `current_node = y`.
            *   While `current_node` is not `nil` (not a root) AND `current_node` is `marked`:
                *   Let `parent_of_current = current_node.parent`.
                *   **Cut `current_node` from `parent_of_current`:** Remove `current_node` from `parent_of_current`'s child list, decrement `parent_of_current.degree`, add `current_node` to the root list, set `current_node.parent = nil`, and set `current_node.mark = false`.
                *   Set `current_node = parent_of_current`. (Move up one level).
            *   If `current_node` is not `nil` (we stopped at a root or an unmarked node) AND `current_node` is *not* a root (i.e., `current_node.parent` is not `nil`) AND `current_node` is currently *not* marked:
                *   Set `current_node.mark = true`.
    6.  If `x` was a root or `x.key` is still greater than or equal to its parent's key after the update, no structural change is needed, as the heap property relative to the parent is maintained (other than potentially updating the `min` pointer already handled).
*   **Mechanism:** When a key decrease violates the parent-child heap property, the node is *cut* from its parent and moved to the root list. To bound the maximum degree and ensure the O(1) amortized time, we use the `mark`. A non-root node gets *marked* the first time it loses a child via a cut. If it loses a *second* child (meaning it's already marked), it is also cut and moved to the root list, and this decision to cut propagates upwards to its parent (a *cascading cut*). This process stops when it reaches a root or an unmarked node, which then becomes marked if it's not a root. This system limits how many children a non-root node can lose before being moved to the root list.
*   **Complexity:** O(1) amortized, O(N) worst-case (a single decreaseKey could potentially cause a cascade that travels up a path of O(N) nodes).

[**Diagram/Example:** This requires multiple diagrams. Show a node, decrease its key, show it being cut and moved to the root list, show its parent getting marked. Then, show a marked node losing another child, show it being cut, show the cascading cut moving up its parent, and so on, until a root or unmarked node is reached.]

### 3.6 `delete(node x)`

Deleting an arbitrary node `x` is accomplished by utilizing the highly efficient `decreaseKey` and `deleteMin` operations.

*   **Purpose:** Remove a specific node `x` from the heap.
*   **Steps:**
    1.  Call `decreaseKey(x, -infinity)`. A value representing negative infinity (or some value smaller than any possible key in the heap) is used. This ensures that `x` now has the minimum key in the entire heap and will be moved to the root list (potentially triggering cuts/cascading cuts).
    2.  Call `deleteMin()`. Since `x` now holds the minimum key, this operation will identify and remove `x` from the heap.
*   **Mechanism:** The key is reduced to the minimum possible value, forcing the node to become the unique minimum, which can then be efficiently removed by the standard `deleteMin` operation.
*   **Complexity:** O(D) amortized, O(N) worst-case (inherits the complexity of `decreaseKey` and `deleteMin`). As D is O(log N), the amortized complexity is O(log N).

[**Diagram/Example:** Show a heap, select a node to delete. Show `decreaseKey` making it the min and moving it to the root list (maybe reference the decreaseKey diagrams). Then, show `deleteMin` identifying and removing this node.]

## 4. Time Complexity of Fibonacci Heap Operations

As we've seen, several Fibonacci Heap operations are described using *amortized* time complexity. This is a crucial concept for understanding the efficiency of this data structure. Amortized analysis averages the cost of a sequence of operations, showing that while a single operation might be expensive in the worst-case, a sequence of operations is guaranteed to be efficient on average. This is because the expensive operations in a Fibonacci Heap (like consolidation in `deleteMin` or cascading cuts in `decreaseKey`) perform structural changes that make future operations less expensive, effectively "paying" for their cost over time.

A common technique for amortized analysis is the **Potential Method**. This method uses a potential function, Φ(H), that maps the state of a data structure H to a real number. The amortized cost of an operation is defined as its actual cost plus the change in potential caused by the operation. For a Fibonacci Heap H, a standard potential function is:

`Φ(H) = t(H) + 2 * m(H)`

where `t(H)` is the number of trees in the root list of H, and `m(H)` is the number of marked nodes in H.

The intuition behind this potential function is that:
*   Each tree in the root list (`t`) represents a potential unit of work for the consolidation step in `deleteMin`.
*   Each marked node (`m`) represents potential future work for cascading cuts in `decreaseKey`. A marked node indicates it's "owed" a cut if it loses another child. The factor of 2 accounts for the fact that a node can be marked at most once before being cut and becoming a root (losing its mark), and a cascading cut effectively "pays" for this potential future cut.

Analyzing the change in this potential function during each operation, alongside the actual cost, demonstrates the amortized bounds. For instance, `insert` increases `t` by 1 (potential increases by 1), offsetting its O(1) actual cost to yield O(1) amortized. `deleteMin` has a high actual cost, but significantly decreases the number of trees (`t`) during consolidation and unmarked nodes (reducing `m`), leading to a large drop in potential that offsets the actual cost to achieve O(log N) amortized time. `decreaseKey`'s O(1) amortized time arises because each O(1) actual cost cut either moves a marked node (decreasing `m` and potential) or marks an unmarked node (increasing `m` by 1, increasing potential by 2, effectively "paying" for a future cut).

Here is a summary table of the time complexities for Fibonacci Heap operations:

| Operation    | Amortized Time | Worst-Case Time |
| :----------- | :------------- | :-------------- |
| `min`        | O(1)           | O(1)            |
| `insert`     | O(1)           | O(1)            |
| `meld`       | O(1)           | O(1)            |
| `decreaseKey`| O(1)           | O(N)            |
| `deleteMin`  | O(log N)       | O(N)            |
| `delete`     | O(log N)       | O(N)            |

Note that the maximum degree D in a Fibonacci Heap with N nodes is O(log N). Thus, operations with O(D) complexity are often stated as O(log N).

The O(1) amortized time for `decreaseKey` is the key feature, enabling faster performance in algorithms that frequently update priorities. The O(log N) amortized `deleteMin` is achieved because the consolidation process efficiently reduces the number of trees, and the maximum degree is logarithmic. The O(N) worst-case times for `decreaseKey` and `deleteMin` highlight that a single operation *can* be very expensive if it triggers a large number of structural changes (a long chain of cascading cuts or consolidating many trees), although these expensive occurrences are infrequent enough over a sequence to maintain the better amortized bounds.

## 5. Conclusion

The Fibonacci Heap is a powerful and complex priority queue structure that offers significant improvements in *amortized* time complexity for `insert`, `decreaseKey`, and `meld` operations, achieving an impressive O(1) for all three. While its `deleteMin` and `delete` operations have a higher worst-case bound of O(N), their amortized time remains competitive at O(log N).

This makes Fibonacci Heaps particularly well-suited for theoretical applications and specific algorithms like Dijkstra's and Prim's, where the total number of `decreaseKey` operations can be large relative to other operations.

However, the complexity of implementing Fibonacci Heaps correctly and their relatively high constant factors mean they are less commonly used in practice compared to the simpler Binary Heap unless the asymptotic gains are critical for performance. Understanding the Fibonacci Heap provides valuable insight into advanced data structure design and the power of amortized analysis.
