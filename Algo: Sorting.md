* A <b>sorting algorithm</b> is a one that deals with <b>ordering elements of a list, either in ascending or descending order</b>.

* There are <b>10 significant</b> sorting algorithms: <b>Selection, Bubble, Insertion, Merge, Quick, Heap, Cycle, Counting, Radix, & Bucket</b>.

* A <b>stable</b> sorting algorithm is one that <b>preserves the original order</b> of those that are <b>equal in value</b>. The <b>opposite</b> of this is <b>unstable</b>.

### Selection Sort

* <b>Selection sort</b> is an <b>unstable sorting algorithm</b> that sorts an list by <b>repeatedly selecting the smallest (or largest)</b> element from the unsorted portion and <b>swapping</b> it with the <b>first unsorted</b> element. This process <b>continues</b> until the <b>entire list</b> is <b>sorted</b>.

### Bubble Sort

* <b>Bubble sort</b> is a <b>stable sorting algorithm</b> that works by <b>repeatedly swapping</b> the <b>adjacent elements</b> if they are in the <b>wrong order</b>.

### Insertion Sort

* <b>Insertion sort</b> is a <b>stable sorting algorithm</b> that works by <b>iteratively inserting each element</b> of an unsorted list into its correct position in a <b>sorted portion</b> of the list. 

### Merge Sort

* <b>Merge sort</b> is a <b>recursive divide-and-conquer stable sorting algorithm</b> that, in <b>each function-call</b>, splits the list into <b>halves</b> and <b>merges</b> the sorted halves <b>into 1</b>.

### Quick Sort
 
* <b>Quick sort</b> is a <b>recursive divide-and-conquer unstable sorting algorithm</b> that, in <b>each function-call</b>, finds a random <b>pivot element</b>, and <b>partitions the list around that</b>.

### Heap Sort

* <b>Heap sort</b> is an <b>unstable sorting algorithm</b> that uses a <b>heap of all the elements</b> and then <b>pops</b> from the heap to get the <b>max or min</b> (depending on the type of heap), and then the <b>next max/min</b>, and so on.

### Cycle Sort

* <b>Cycle sort</b> is a algorithm for sorting lists that include a <b>range of elements with no gaps or duplicates</b>. The algorithm performs a <b>series of swaps</b> to place each element in its <b>correct position</b> within its cycle, <b>until all cycles are complete</b> and the <b>list is sorted</b>.

### Counting Sort

* <b>Counting sort</b> is a <b>stable sorting algorithm</b> that <b>calculates the frequency</b> of each distinct element in the input list and <b>uses that</b> info to <b>place</b> the elements in their <b>correct sorted positions</b>.

### Radix Sort

* <b>Radix sort</b> is a <b>stable sorting algorithm</b> that sorts elements by processing them <b>digit by digit</b>. This algorithm distributes the elements into <b>buckets based on each digit's value</b>. By repeatedly sorting the elements by their <b>significant digits</b>, from the <b>least significant to the most significant</b>, Radix Sort <b>achieves</b> the <b>final sorted order</b>.

### Bucket Sort

* <b>Bucket sort</b> is an algorithm that involves <b>dividing elements</b> into various <b>groups, or buckets</b>. Once the elements are divided into buckets, they can be <b>sorted using any other sorting algorithm</b>, either stable or unstable. Finally, the sorted elements are <b>gathered together</b> in an <b>ordered fashion</b>.