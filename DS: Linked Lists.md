* A linked-list is a data-structure consisting of nodes with values and pointers. The first node is called the <b>head</b>.

* Linked-lists are <b>good for the following purposes</b>: when the <b>number of elements is not known in advance</b>, when there is a lot of <b>accesses/inserts/deletes near the head, tail, or a node whose reference is provided</b>, when <b>random access is not done very often</b>, for implementing <b>queues</b>, etc.

* There are <b>6 types</b> of linked-lists: <b>singly linked-lists, doubly linked-lists, circular linked-lists, doubly-circular linked-lists, multilevel linked-lists, & skip-lists.</b>

### Singly linked-lists
* <b>Singly linked-lists</b> are the simplest type of linked-lists; in this, all the nodes have <b>only one pointer: 'next'</b>, which points to the <b>next node</b> in the list.

### Doubly linked-lists
* <b>Doubly linked-lists</b> are slightly more complex than the singly ones; in this, all the nodes have <b>also have a 'prev' pointer</b>, which points to the <b>previous node</b> in the list.

### Circular linked-lists
* <b>Circular linked-lists</b> are a type of singly linked list in which the <b>last node’s next pointer points to the head, instead of null</b>.

### Doubly circular linked-lists
* <b>Doubly circular linked-lists</b> are pretty <b>self-explanatory</b> from their name- a linked-list that is <b>doubly and circular</b>.

### Multilevel linked-lists
* <b>Multilevel linked-lists</b> are trees/matrices in the form of linked-lists. Each node has two pointers: <b>'next'(same level) and 'child'(one level below)</b>.

### Skip-lists
* <b>Skip-Lists</b> are multilevel linked-lists that allow for <b>efficient search, insertion and deletion of elements in a sorted list</b>.