## Techniques:

- Use recursive definition of binary tree
- Use the properties of three traversal ways
  - pre-order:
    - pre-order traversal = top-down DFS [__298__]
    - Infer a node's parent from pre-order traversal sequence using stack [__255__]
  - in-order:
    - in-order traversal of bst gives the increasing, sorted order of the nodes [__99__]
  - post-order:
    - post-order traversal = bottom-up DFS [__124__, __298__, __366__]
- Morris Traversal to reduce space complexity to constant [__99__]
- BFS: queue + length of queue to decide when to append the level result [__107__]
- We can use the "height" property of tree to categorize nodes. Leaves have height 0 [__366__]
- DFS traversal and return vector of something (the same idea as top-down DFS but the tricky part is to construct
result vecotr)[__257__]
- BST definition (see 98 about the technique; see 333 for the common pitfall) [__98__, __333__]


## Common problems:

- in-order, pre-order, post-order traversal (recursive, iterative) [__144__, __145__, __669__]
- DFS [__257__, __298__, __124__, __366__, __663__]
- valid BST [__98__, __333__]