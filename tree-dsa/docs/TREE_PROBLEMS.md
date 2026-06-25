# 🧩 Tree Problems — Height, Depth, Zigzag, Balance

---

## 1️⃣ Height of a Tree

> Height = number of edges on longest path from root to leaf.

```
        1          Height = 3
       / \
      2   3
     / \
    4   5
   /
  6
```

### Java
```java
public int height(TreeNode root) {
    if (root == null) return 0;
    int leftHeight  = height(root.left);
    int rightHeight = height(root.right);
    return 1 + Math.max(leftHeight, rightHeight);
}
```

### Python
```python
def height(root):
    if root is None:
        return 0
    return 1 + max(height(root.left), height(root.right))
```

---

## 2️⃣ Depth of a Node

> Depth = distance from root to that node.

### Java
```java
public int depth(TreeNode root, int target, int d) {
    if (root == null) return -1;
    if (root.val == target) return d;
    int left = depth(root.left, target, d + 1);
    if (left != -1) return left;
    return depth(root.right, target, d + 1);
}
// Call: depth(root, target, 0)
```

### Python
```python
def depth(root, target, d=0):
    if root is None:
        return -1
    if root.val == target:
        return d
    left = depth(root.left, target, d + 1)
    if left != -1:
        return left
    return depth(root.right, target, d + 1)
```

---

## 3️⃣ Zigzag (Spiral) Level Order Traversal

```
Level 0 (L→R): 1
Level 1 (R→L): 3 2
Level 2 (L→R): 4 5 6
```

### Java
```java
public List<List<Integer>> zigzagLevelOrder(TreeNode root) {
    List<List<Integer>> result = new ArrayList<>();
    if (root == null) return result;
    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(root);
    boolean leftToRight = true;

    while (!queue.isEmpty()) {
        int size = queue.size();
        LinkedList<Integer> level = new LinkedList<>();
        for (int i = 0; i < size; i++) {
            TreeNode node = queue.poll();
            if (leftToRight)
                level.addLast(node.val);
            else
                level.addFirst(node.val);
            if (node.left  != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
        result.add(level);
        leftToRight = !leftToRight;
    }
    return result;
}
```

### Python
```python
from collections import deque

def zigzag_level_order(root):
    if not root: return []
    result, queue = [], deque([root])
    left_to_right = True

    while queue:
        level = deque()
        for _ in range(len(queue)):
            node = queue.popleft()
            if left_to_right:
                level.append(node.val)
            else:
                level.appendleft(node.val)
            if node.left:  queue.append(node.left)
            if node.right: queue.append(node.right)
        result.append(list(level))
        left_to_right = not left_to_right
    return result
```

---

## 4️⃣ Balance Factor / Check Balanced Tree

> A tree is **balanced** if height difference between left and right subtree is at most 1 for every node.

### Java
```java
public boolean isBalanced(TreeNode root) {
    return checkHeight(root) != -1;
}

private int checkHeight(TreeNode root) {
    if (root == null) return 0;
    int left = checkHeight(root.left);
    if (left == -1) return -1;
    int right = checkHeight(root.right);
    if (right == -1) return -1;
    if (Math.abs(left - right) > 1) return -1;
    return 1 + Math.max(left, right);
}
```

### Python
```python
def is_balanced(root):
    def check(node):
        if not node:
            return 0
        left = check(node.left)
        if left == -1: return -1
        right = check(node.right)
        if right == -1: return -1
        if abs(left - right) > 1: return -1
        return 1 + max(left, right)
    return check(root) != -1
```

---

## 5️⃣ Diameter of a Tree

> Longest path between any two nodes.

### Java
```java
int maxDiameter = 0;

public int diameterOfBinaryTree(TreeNode root) {
    depth(root);
    return maxDiameter;
}

private int depth(TreeNode node) {
    if (node == null) return 0;
    int left  = depth(node.left);
    int right = depth(node.right);
    maxDiameter = Math.max(maxDiameter, left + right);
    return 1 + Math.max(left, right);
}
```

### Python
```python
def diameter(root):
    max_d = [0]
    def depth(node):
        if not node: return 0
        left  = depth(node.left)
        right = depth(node.right)
        max_d[0] = max(max_d[0], left + right)
        return 1 + max(left, right)
    depth(root)
    return max_d[0]
```
