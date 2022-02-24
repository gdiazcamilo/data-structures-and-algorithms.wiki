Heaps are a type of tree.
They could be a binary tree or not.

The characteristic of a heap is that always the children of a parent will be higher or lower than the parent.
In a max heap: the root in the higher element.
In a min-heap: the root is the minimum element.

When inserting an element in a heap, we look for an empty spot, then we Heapify. This means reordering, thus comparing the newly inserted node with the parent node and swapping it if necessary. In a max heap, we'll swap it if the new node is lower than the parent node and vice-versa for min-heap.
Insert is log(N) time complexity since we don't need to go through each node, only find the appropriate level.