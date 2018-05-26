Techniques:

- Use recursive definition of binary tree
- Use the properties of three traversal ways (in-order, post-order, pre-order)
  - in-order traversal of bst gives the increasing, sorted order of the nodes [__99__]
  - pre-order traversal = top-down DFS [__298__]
  - post-order traversal = bottom-up DFS [__124__, __298__, __366__]
- Morris Traversal to reduce space complexity to constant [__99__]
- BFS: queue + length of queue to decide when to append the level result [__107__]
- We can use the "height" property of tree to categorize nodes. Leaves have height 0 [__366__]


Common problems:

- in-order, pre-order, post-order traversal (recursive, iterative) [__144__, __145__]
- bottom-up DFS