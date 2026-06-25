# ⚙️ Iterative Tree Traversals (Using Stack)

> All traversals implemented **without recursion** using an explicit stack.

---

## 1️⃣ Iterative Inorder

### Java
```java
public List<Integer> inorderIterative(TreeNode root) {
    List<Integer> result = new ArrayList<>();
    Stack<TreeNode> stack = new Stack<>();
    TreeNode curr = root;

    while (curr != null || !stack.isEmpty()) {
        while (curr != null) {
            stack.push(curr);
            curr = curr.left;         // go left
        }
        curr = stack.pop();
        result.add(curr.val);         // visit
        curr = curr.right;            // go right
    }
    return result;
}
```

### Python
```python
def inorder_iterative(root):
    result, stack = [], []
    curr = root
    while curr or stack:
        while curr:
            stack.append(curr)
            curr = curr.left
        curr = stack.pop()
        result.append(curr.val)
        curr = curr.right
    return result
```

---

## 2️⃣ Iterative Preorder

### Java
```java
public List<Integer> preorderIterative(TreeNode root) {
    List<Integer> result = new ArrayList<>();
    if (root == null) return result;
    Stack<TreeNode> stack = new Stack<>();
    stack.push(root);

    while (!stack.isEmpty()) {
        TreeNode node = stack.pop();
        result.add(node.val);                   // visit root
        if (node.right != null) stack.push(node.right); // right first
        if (node.left  != null) stack.push(node.left);  // left second
    }
    return result;
}
```

### Python
```python
def preorder_iterative(root):
    if not root:
        return []
    result, stack = [], [root]
    while stack:
        node = stack.pop()
        result.append(node.val)
        if node.right: stack.append(node.right)
        if node.left:  stack.append(node.left)
    return result
```

---

## 3️⃣ Iterative Postorder

### Java
```java
public List<Integer> postorderIterative(TreeNode root) {
    LinkedList<Integer> result = new LinkedList<>();
    if (root == null) return result;
    Stack<TreeNode> stack = new Stack<>();
    stack.push(root);

    while (!stack.isEmpty()) {
        TreeNode node = stack.pop();
        result.addFirst(node.val);              // add to FRONT
        if (node.left  != null) stack.push(node.left);
        if (node.right != null) stack.push(node.right);
    }
    return result;
}
```

### Python
```python
from collections import deque

def postorder_iterative(root):
    if not root:
        return []
    result, stack = deque(), [root]
    while stack:
        node = stack.pop()
        result.appendleft(node.val)
        if node.left:  stack.append(node.left)
        if node.right: stack.append(node.right)
    return list(result)
```

---

## 4️⃣ Iterative Level Order (BFS)

### Java
```java
public List<List<Integer>> levelOrderIterative(TreeNode root) {
    List<List<Integer>> result = new ArrayList<>();
    if (root == null) return result;
    Queue<TreeNode> queue = new LinkedList<>();
    queue.offer(root);

    while (!queue.isEmpty()) {
        int size = queue.size();
        List<Integer> level = new ArrayList<>();
        for (int i = 0; i < size; i++) {
            TreeNode node = queue.poll();
            level.add(node.val);
            if (node.left  != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
        result.add(level);
    }
    return result;
}
```

### Python
```python
from collections import deque

def level_order_iterative(root):
    if not root: return []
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
| All iterative | O(n) | O(n) worst case |

> Iterative uses explicit stack/queue instead of call stack.
