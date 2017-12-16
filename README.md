# Heap Sort in Java

Build a max-heap, then swap the root into the last unsorted position. Restore the heap after each extraction.

## Big O complexity

For n elements, the implementation uses O(n) time to build the heap, O(n log n) worst-case time overall, and O(1) auxiliary space.

## Run

```sh
javac HeapSort.java
java HeapSort
```

Expected output

```text
[-2, 0, 4, 4, 5]
```
