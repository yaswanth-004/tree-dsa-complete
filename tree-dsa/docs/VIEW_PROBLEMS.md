# 👁️ Tree View Problems

> Left View, Right View, Top View, Bottom View — all with Java and Python implementations.

---

## Tree Used in Examples

```
         1
        / \
       2   3
      / \   \
     4   5   6
          \
           7
```

---

## 1️⃣ Left View

> Leftmost node at each level.

**Output:** `1 2 4 7`

### Java
```java
public List<Integer> leftView(TreeNode root) {
    List<Integer> result = new ArrayList<>();
    if (root == null) return result;
    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(root);

    while (!queue.isEmpty()) {
        int size = queue.size();
        for (int i = 0; i < size; i++) {
            TreeNode node = queue.poll();
            if (i == 0) result.add(node.val);  // first node of level
            if (node.left  != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
    }
    return result;
}
```

### Python
```python
from collections import deque

def left_view(root):
    if not root: return []
    result, queue = [], deque([root])
    while queue:
        result.append(queue[0].val)   # first of level
        for _ in range(len(queue)):
            node = queue.popleft()
            if node.left:  queue.append(node.left)
            if node.right: queue.append(node.right)
    return result
```

---

## 2️⃣ Right View

> Rightmost node at each level.

**Output:** `1 3 6 7`

### Java
```java
public List<Integer> rightView(TreeNode root) {
    List<Integer> result = new ArrayList<>();
    if (root == null) return result;
    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(root);

    while (!queue.isEmpty()) {
        int size = queue.size();
        for (int i = 0; i < size; i++) {
            TreeNode node = queue.poll();
            if (i == size - 1) result.add(node.val); // last node of level
            if (node.left  != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
    }
    return result;
}
```

### Python
```python
def right_view(root):
    if not root: return []
    result, queue = [], deque([root])
    while queue:
        result.append(queue[-1].val)   # last of level
        for _ in range(len(queue)):
            node = queue.popleft()
            if node.left:  queue.append(node.left)
            if node.right: queue.append(node.right)
    return result
```

---

## 3️⃣ Top View

> Nodes visible from top — one node per horizontal distance.

**Output:** `4 2 1 3 6`

### Java
```java
public List<Integer> topView(TreeNode root) {
    List<Integer> result = new ArrayList<>();
    if (root == null) return result;

    Map<Integer, Integer> map = new TreeMap<>();
    Queue<int[]> queue = new LinkedList<>(); // [node_val, hd]
    // Use a wrapper or pair
    Queue<TreeNode> nodeQ = new LinkedList<>();
    Queue<Integer> hdQ = new LinkedList<>();
    nodeQ.offer(root);
    hdQ.offer(0);

    while (!nodeQ.isEmpty()) {
        TreeNode node = nodeQ.poll();
        int hd = hdQ.poll();
        if (!map.containsKey(hd)) map.put(hd, node.val);
        if (node.left  != null) { nodeQ.offer(node.left);  hdQ.offer(hd - 1); }
        if (node.right != null) { nodeQ.offer(node.right); hdQ.offer(hd + 1); }
    }
    result.addAll(map.values());
    return result;
}
```

### Python
```python
from collections import deque
import sortedcontainers

def top_view(root):
    if not root: return []
    hd_map = {}
    queue = deque([(root, 0)])
    while queue:
        node, hd = queue.popleft()
        if hd not in hd_map:
            hd_map[hd] = node.val
        if node.left:  queue.append((node.left,  hd - 1))
        if node.right: queue.append((node.right, hd + 1))
    return [hd_map[k] for k in sorted(hd_map)]
```

---

## 4️⃣ Bottom View

> Nodes visible from bottom — last node seen at each horizontal distance.

**Output:** `4 2 5 3 7`

### Java
```java
public List<Integer> bottomView(TreeNode root) {
    List<Integer> result = new ArrayList<>();
    if (root == null) return result;

    Map<Integer, Integer> map = new TreeMap<>();
    Queue<TreeNode> nodeQ = new LinkedList<>();
    Queue<Integer>  hdQ   = new LinkedList<>();
    nodeQ.offer(root); hdQ.offer(0);

    while (!nodeQ.isEmpty()) {
        TreeNode node = nodeQ.poll();
        int hd = hdQ.poll();
        map.put(hd, node.val);  // always overwrite — bottom wins
        if (node.left  != null) { nodeQ.offer(node.left);  hdQ.offer(hd - 1); }
        if (node.right != null) { nodeQ.offer(node.right); hdQ.offer(hd + 1); }
    }
    result.addAll(map.values());
    return result;
}
```

### Python
```python
def bottom_view(root):
    if not root: return []
    hd_map = {}
    queue = deque([(root, 0)])
    while queue:
        node, hd = queue.popleft()
        hd_map[hd] = node.val         # overwrite — bottom wins
        if node.left:  queue.append((node.left,  hd - 1))
        if node.right: queue.append((node.right, hd + 1))
    return [hd_map[k] for k in sorted(hd_map)]
```

---

## 5️⃣ Vertical Order Traversal

### Python
```python
def vertical_order(root):
    if not root: return []
    from collections import defaultdict
    col_map = defaultdict(list)
    queue = deque([(root, 0, 0)])  # node, row, col
    while queue:
        node, row, col = queue.popleft()
        col_map[col].append((row, node.val))
        if node.left:  queue.append((node.left,  row+1, col-1))
        if node.right: queue.append((node.right, row+1, col+1))
    result = []
    for col in sorted(col_map):
        result.append([val for _, val in sorted(col_map[col])])
    return result
```
