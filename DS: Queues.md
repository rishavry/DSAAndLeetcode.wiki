* A <b>queue</b> is a data-structure that, <b>unlike a stack</b>, follows the <b>First-In First-Out (FIFO)</b> principle. Think of it as a <b>line to a ride at an amusement park</b>. The people in the front of the line will get to the ride <b>first, because they got to the line first</b>.

* There are five types of queues: <b>Simple, Circular, Priority, Double-ended (or Deques), & Monotonic</b>.

* Queues support the following operations: <b>enqueue(add to end), dequeue(removes and returns first element), peek(returns first element), isEmpty(checks if any elements exist), and size(gets number of elements)</b>.

### Simple Queues

* <b>Simple queues</b> are simply queues where <b>insertion</b> takes place at the <b>rear</b> and <b>removal</b> occurs at the <b>front</b>.

### Circular Queues

* <b>Circular queues</b> are queues implemented by <b>Circular Linked-Lists</b>.

### Priority Queues

* <b>Priority Queues</b> are queues where the element with the <b>most priority will be the first to get out of the queue</b>, then the one with the next highest priority, and so on. <b>Priority can be defined in many ways</b>, i.e the number that is higher/lower or an object with a higher/lower specific score, etc.

### Double-ended Queues (Deques)

* <b>Double-ended Queues (Deques)</b> are queues that allow <b>adding & removing</b> elements from both <b>front and back</b>.

### Monotonic Queues

* <b>Monotonic Queues</b> are dequeues used for <b>storing elements in a specific order</b> to solve <b>sliding-window problems</b>(i.e if you want to track the min/max of all contiguous k-sized sub-arrays of an array, etc).