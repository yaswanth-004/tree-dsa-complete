# 🔺 Heap Tree — Min Heap, Max Heap, Heapify

---

## What is a Heap?

A **Heap** is a complete binary tree satisfying the **heap property**:

- **Max Heap:** Parent ≥ Children (root is maximum)
- **Min Heap:** Parent ≤ Children (root is minimum)

```
Max Heap:          Min Heap:
     90                 1
    /  \               /  \
   70   80             3    5
  / \  / \            / \  / \
 50 60 10 20         7   9  6  8
```

---

## Array Representation

For node at index `i`:
- Left child  → `2*i + 1`
- Right child → `2*i + 2`
- Parent      → `(i-1) / 2`

```
Heap: [90, 70, 80, 50, 60, 10, 20]
Index:  0   1   2   3   4   5   6
```

---

## Max Heap Implementation

### Java
```java
class MaxHeap {
    private int[] heap;
    private int size;
    private int capacity;

    MaxHeap(int capacity) {
        this.capacity = capacity;
        this.size = 0;
        heap = new int[capacity];
    }

    private int parent(int i) { return (i - 1) / 2; }
    private int left(int i)   { return 2 * i + 1; }
    private int right(int i)  { return 2 * i + 2; }

    private void swap(int i, int j) {
        int temp = heap[i];
        heap[i] = heap[j];
        heap[j] = temp;
    }

    // INSERT
    public void insert(int val) {
        heap[size] = val;
        int i = size++;
        // Bubble up
        while (i > 0 && heap[parent(i)] < heap[i]) {
            swap(i, parent(i));
            i = parent(i);
        }
    }

    // HEAPIFY DOWN (Max)
    public void heapifyDown(int i) {
        int largest = i;
        int l = left(i), r = right(i);
        if (l < size && heap[l] > heap[largest]) largest = l;
        if (r < size && heap[r] > heap[largest]) largest = r;
        if (largest != i) {
            swap(i, largest);
            heapifyDown(largest);
        }
    }

    // EXTRACT MAX
    public int extractMax() {
        int max = heap[0];
        heap[0] = heap[--size];
        heapifyDown(0);
        return max;
    }

    // BUILD HEAP from array
    public void buildHeap(int[] arr) {
        heap = arr;
        size = arr.length;
        for (int i = size / 2 - 1; i >= 0; i--)
            heapifyDown(i);
    }

    public int peek() { return heap[0]; }
}
```

### Python
```python
class MaxHeap:
    def __init__(self):
        self.heap = []

    def parent(self, i): return (i - 1) // 2
    def left(self, i):   return 2 * i + 1
    def right(self, i):  return 2 * i + 2

    def insert(self, val):
        self.heap.append(val)
        i = len(self.heap) - 1
        # Bubble up
        while i > 0 and self.heap[self.parent(i)] < self.heap[i]:
            p = self.parent(i)
            self.heap[i], self.heap[p] = self.heap[p], self.heap[i]
            i = p

    def heapify_down(self, i):
        n = len(self.heap)
        largest = i
        l, r = self.left(i), self.right(i)
        if l < n and self.heap[l] > self.heap[largest]: largest = l
        if r < n and self.heap[r] > self.heap[largest]: largest = r
        if largest != i:
            self.heap[i], self.heap[largest] = self.heap[largest], self.heap[i]
            self.heapify_down(largest)

    def extract_max(self):
        if not self.heap: return None
        self.heap[0], self.heap[-1] = self.heap[-1], self.heap[0]
        max_val = self.heap.pop()
        self.heapify_down(0)
        return max_val

    def peek(self):
        return self.heap[0] if self.heap else None
```

---

## Min Heap Implementation

### Python
```python
import heapq

# Python's heapq is a MIN heap by default
heap = []
heapq.heappush(heap, 5)
heapq.heappush(heap, 1)
heapq.heappush(heap, 3)

print(heapq.heappop(heap))  # 1 (min)

# For MAX heap — negate values
max_heap = []
heapq.heappush(max_heap, -5)
heapq.heappush(max_heap, -1)
print(-heapq.heappop(max_heap))  # 5 (max)
```

### Java (using PriorityQueue)
```java
// Min Heap (default)
PriorityQueue<Integer> minHeap = new PriorityQueue<>();
minHeap.offer(5);
minHeap.offer(1);
minHeap.offer(3);
System.out.println(minHeap.poll()); // 1

// Max Heap
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());
maxHeap.offer(5);
maxHeap.offer(1);
System.out.println(maxHeap.poll()); // 5
```

---

## Heapify Operation

> **Build a heap from an unsorted array in O(n) time.**

### Python
```python
def build_max_heap(arr):
    n = len(arr)
    # Start from last non-leaf node
    for i in range(n // 2 - 1, -1, -1):
        heapify_down(arr, n, i)

def heapify_down(arr, n, i):
    largest = i
    l, r = 2*i+1, 2*i+2
    if l < n and arr[l] > arr[largest]: largest = l
    if r < n and arr[r] > arr[largest]: largest = r
    if largest != i:
        arr[i], arr[largest] = arr[largest], arr[i]
        heapify_down(arr, n, largest)
```

---

## Heap Sort

```python
def heap_sort(arr):
    n = len(arr)
    # Build max heap
    for i in range(n // 2 - 1, -1, -1):
        heapify_down(arr, n, i)
    # Extract elements one by one
    for i in range(n - 1, 0, -1):
        arr[0], arr[i] = arr[i], arr[0]
        heapify_down(arr, i, 0)
    return arr
```

---

## ⏱️ Complexity

| Operation | Min/Max Heap |
|-----------|-------------|
| Insert | O(log n) |
| Extract Min/Max | O(log n) |
| Peek | O(1) |
| Build Heap | O(n) |
| Heap Sort | O(n log n) |
