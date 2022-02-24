Trees are data structures very much like a real tree.
Trees are also similar to Linked Lists, but instead of one node having a connection to another single node, in a tree one node can have a connection to multiple nodes.

Trees start with a root node. 
Nodes can have a single parent and multiple children.
A node can be both be a parent and a child.
Obviously, the root node doesn't have any parent, and the last node does not have any children.

Trees can not have cycles, meaning that there should be only one way to reach each node in the tree.
All nodes in a tree have to be connected.

A set of trees is called a forest.

Trees and nodes have level, depth, and height.
A node could be a leaf.

A binary tree is a tree in which each node can only have 2 elements maximum.
Searching, deleting, and inserting a node are O(N) operations.

## Tree traversal
This means iterating the nodes in a Tree.

Traversal can be pre-order, in-order, post-order:

### Pre-order
Check-off (as seen) the node before check-off their children

### In-order
Check-off the node after check-off all their left children

### Post-order
Check-off the node after check-ff all of their children (both left and right)

## Binary Search Trees
BST is an ordered Binary Tree.
The nodes to the left of a specific node are smaller than the previous node.
The nodes to the right of a specific node are greater than the previous node.

Searching, deleting, and inserting in a _balanced_ Binary Search Tree is Log(N) time complexity.
If the tree is unbalanced these operations are the same as in a normal tree: O(N).





