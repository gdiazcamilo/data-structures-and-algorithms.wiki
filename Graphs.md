Graphs represent connections between elements.
Graphs have nodes and connections between nodes, known as vertexes (nodes) and edges (lines connecting nodes).
Graphs can have cycles.

### Direction
Graphs can be directed or undirected.
Directed when the connection between nodes specifies a direction (from node 1 to node 2).
Undirected when the connection between nodes has no direction.

Directed graphs can be weakly connected or strongly connected.
Weakly: when you can't go from each to any other node.
Strongly: when you can go from each node to any other node (practically a strongly connected graph is an undirected graph)

## Graph representations

![](https://www.log2base2.com/images/ds/digraph.png)

### Edge list
Each edge is represented as a list or tuple with 2 connecting nodes.
```
[[0,1], [0, 2], [0, 3], [1,3], [1, 4], [2, 3], [3, 4]]
```
_If the graph is undirected we'd have all the reversed edges as well._

### Adjacency list
Each node has an id that maps to an index in the array. In that index is stored a list that has the IDs of the other elements that the node is connected to.
```
[[1,2,3], [0,3,4], [0,3], [0,1,2,4], [1,3]]
```

### Adjacency matrix
It's a matrix where the numbers of rows and columns are given by the highest node id.
Each row and column represent a node id.
Each row (aka node) represents the connection with another column (aka node) by putting 1 as the value of the matrix[row][column] or 0 if there's no connection with the node.
```
 Node ID   0   1   2   3   4 
                             
 0       | 0 | 1 | 1 | 1 | 0 
 1       | 0 | 0 | 0 | 1 | 1 
 2       | 0 | 0 | 0 | 1 | 0 
 3       | 0 | 0 | 0 | 0 | 1 
 4       | 0 | 0 | 0 | 0 | 0 
```