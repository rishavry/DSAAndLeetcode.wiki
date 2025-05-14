* A <b>graph</b> is a collection of <b>nodes (or vertices) connected by edges (or links)</b>, representing relationships between data elements. A <b>tree</b> is a special type of graph where there are <b>no cycles</b>.

* There are <b>fourteen</b> types of trees: <b>Full Binary Trees, Degenerate Binary Trees, Skewed Binary Trees, Complete Binary Trees, Perfect Binary Trees, Balanced Binary Trees, Binary Search Trees, Heap Trees, Segment Trees, AVL Trees, Red Black Trees, B-Trees, & Tries</b>.

* In a tree, the top most node has <b>no parents</b> and is called the <b>root-node</b>, and nodes that have <b>no children</b> are called <b>leaf-nodes</b>.

* The <b>height</b> of a tree is measured as the <b>number of edges</b> from the <b>root</b> to the furthest down <b>leaf</b>.

* A <b>binary trees</b> are trees where <b>each</b> node has <b>at most 2 children</b>.
 
### Full Binary Trees

* <b>Full binary trees</b> are binary trees where each node has <b>0 or 2 children</b>.

### Degenerate Binary Trees

* <b>Degenerate binary trees</b> are binary trees where <b>each internal node has only one child</b>.

### Skewed Binary Trees

* <b>Skewed binary trees</b> are binary trees that are <b>dominated</b> either by the <b>left nodes or the right nodes</b>.

### Complete Binary Trees

* <b>Complete binary trees</b> are binary trees where <b>all levels</b> are completely filled <b>except</b> possibly the <b>last level</b> and the last level has <b>all keys as left as possible</b>.

### Perfect Binary Trees

* <b>Perfect binary trees</b> are binary trees where <b>each level is full</b>.

### Balanced Binary Trees

* <b>Balanced binary trees</b> are binary trees whose <b>left and right subtrees' heights</b> differ by not more than <b>1</b>.

### Binary Search Trees

* <b>Binary search tree</b> are binary trees used for <b>efficient searches/insertions/deletions of sorted data</b>. In these trees, each node's value is <b>greater</b> than that of its <b>entire left subtree</b> and is <b>less</b> than that of its <b>entire right subtree</b>.

### Heap Trees

* <b>Heap trees</b> are binary trees where the value of each node is either <b>greater than or equal to (max-heap)</b> or <b>less than or equal to (min-heap)</b> the values of its children.

### Segment Trees

* <b>Segment trees</b> are binary trees that store information on <b>intervals of fixed-size arrays</b>.

### AVL Trees

* <b>AVL Trees</b> are <b>self-balancing</b> binary search trees, where the <b>difference</b> between heights of <b>left and right</b> subtrees of each node <b>doesn't exceed 1</b>. 

### Red Black Trees

* <b>Red-black trees</b> are self-balanced binary search trees where each node has an <b>extra bit</b>, denoting either <b>red or black</b>. Although the <b>balance of the tree is not perfect</b>, it is significant.

### B-Trees

* <b>B-trees</b> are self-balancing trees that allow <b>efficient search, insertion, and deletion of data items</b>. A B-tree is characterized by a <b>fixed maximum degree (or order)</b>, which determines the <b>maximum number of child nodes</b> that a parent node can have. <b>Each node</b> in a B-tree can have <b>multiple child nodes and multiple keys</b>, and the keys are used to <b>index and locate</b> data items. These <b>aren't</b> used for <b>range queries</b>, unlike <b>B+ trees</b>.

### B+ Trees

* <b>B+ trees</b> are <b>B-trees but with a major difference: each internal node</b> contains keys for <b>indexing and locating</b> data-items and each <b>leaf-nodes</b> contains the <b>actual data-items</b>. B+ trees are essentially <b>linked lists of leaf nodes</b> (where all <b>actual data</b> is stored), with a hierarchy of <b>index nodes</b> above them to <b>route</b> searches efficiently.

### Tries

* <b>Tries</b>, also known as <b>prefix trees</b>, are trees used for storing a <b>dynamic set of strings</b>, and is <b>especially efficient</b> for strings where there is a <b>lot of overlap in prefixes</b>.