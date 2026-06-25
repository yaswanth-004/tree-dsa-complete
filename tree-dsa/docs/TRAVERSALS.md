# 🔄 Tree Traversals — Inorder, Preorder, Postorder

> Complete recursive implementation of all DFS traversals in **Java** and **Python**.

---

## 📊 Example Tree

```
        1
       / \
      2   3
     / \   \
    4   5   6
```

| Traversal | Order | Output |
|-----------|-------|--------|
| **Inorder** | Left → Root → Right | 4 2 5 1 3 6 |
| **Preorder** | Root → Left → Right | 1 2 4 5 3 6 |
| **Postorder** | Left → Right → Root | 4 5 2 6 3 1 |

---

## 1️⃣ Inorder (Left → Root → Right)

> Gives **sorted output** for a BST.

### Java
```java
public void inorder(TreeNode root) {
    if (root == null) return;
    inorder(root.left);
    System.out.print(root.val + " ");
    inorder(root.right);
}

public List<Integer> inorderList(TreeNode root) {
    List<Integer> res = new ArrayList<>();
    dfs(root, res);
    return res;
}
private void dfs(TreeNode node, List<Integer> res) {
    if (node == null) return;
    dfs(node.left, res);
    res.add(node.val);
    dfs(node.right, res);
}
```

### Python
```python
def inorder(root):
    if root is None:
        return []
    return inorder(root.left) + [root.val] + inorder(root.right)
```

---

## 2️⃣ Preorder (Root → Left → Right)

> Used to **clone/copy** a tree or serialize structure.

### Java
```java
public void preorder(TreeNode root) {
    if (root == null) return;
    System.out.print(root.val + " ");
    preorder(root.left);
    preorder(root.right);
}
```

### Python
```python
def preorder(root):
    if root is None:
        return []
    return [root.val] + preorder(root.left) + preorder(root.right)
```

---

## 3️⃣ Postorder (Left → Right → Root)

> Used to **delete** a tree or evaluate expression trees.

### Java
```java
public void postorder(TreeNode root) {
    if (root == null) return;
    postorder(root.left);
    postorder(root.right);
    System.out.print(root.val + " ");
}
```

### Python
```python
def postorder(root):
    if root is None:
        return []
    return postorder(root.left) + postorder(root.right) + [root.val]
```

---

## 4️⃣ Level Order / BFS

### Java
```java
public List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> res = new ArrayList<>();
    if (root == null) return res;
    Queue<TreeNode> q = new LinkedList<>();
    q.offer(root);
    while (!q.isEmpty()) {
        int size = q.size();
        List<Integer> level = new ArrayList<>();
        for (int i = 0; i < size; i++) {
            TreeNode node = q.poll();
            level.add(node.val);
            if (node.left  != null) q.offer(node.left);
            if (node.right != null) q.offer(node.right);
        }
        res.add(level);
    }
    return res;
}
```

### Python
```python
from collections import deque

def level_order(root):
    if not root:
        return []
    result, queue = [], deque([root])
    while queue:
        level = []
        for _ in range(len(queue)):
            node = queue.popleft()
            level.append(node.val)
            if node.left:  queue.append(node.left)
            if node.right: queue.append(node.right)
        result.append(level)
    return result
```

---

## ⏱️ Complexity

| Traversal | Time | Space |
|-----------|------|-------|
| Inorder | O(n) | O(h) |
| Preorder | O(n) | O(h) |
| Postorder | O(n) | O(h) |
| Level Order | O(n) | O(w) |

> h = height of tree, w = max width
