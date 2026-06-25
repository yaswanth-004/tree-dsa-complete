# 🌲 Advanced Trees — AVL, Red-Black, Splay, B-Tree, B+ Tree

---

## 1️⃣ Binary Tree vs Complete Binary Tree

### Binary Tree
Any tree where each node has **at most 2 children**.

### Complete Binary Tree
- All levels **fully filled** except possibly the last
- Last level filled from **left to right**

```
Complete:          Not Complete:
      1                  1
     / \                / \
    2   3              2   3
   / \ /              /     \
  4  5 6             4       6
```

---

## 2️⃣ AVL Tree (Adelson-Velsky and Landis)

> A **self-balancing BST** where the height difference (Balance Factor) between left and right subtrees is at most **1** for every node.

```
Balance Factor = Height(Left) - Height(Right)
Valid values: -1, 0, +1
```

### Why AVL?
- BST worst case is O(n) — skewed tree
- AVL guarantees O(log n) always

---

### AVL Rotations

#### LL Rotation (Right Rotation)
```
Unbalanced:         After Right Rotate:
    z                    y
   /                    / \
  y           →        x   z
 /
x
```

**Java:**
```java
TreeNode rightRotate(TreeNode z) {
    TreeNode y = z.left;
    TreeNode T3 = y.right;
    y.right = z;
    z.left = T3;
    z.height = 1 + Math.max(height(z.left), height(z.right));
    y.height = 1 + Math.max(height(y.left), height(y.right));
    return y;
}
```

#### RR Rotation (Left Rotation)
```
Unbalanced:         After Left Rotate:
z                       y
 \                     / \
  y           →        z   x
   \
    x
```

**Java:**
```java
TreeNode leftRotate(TreeNode z) {
    TreeNode y = z.right;
    TreeNode T2 = y.left;
    y.left = z;
    z.right = T2;
    z.height = 1 + Math.max(height(z.left), height(z.right));
    y.height = 1 + Math.max(height(y.left), height(y.right));
    return y;
}
```

#### LR Rotation (Left-Right)
```
Step 1: Left rotate on y
Step 2: Right rotate on z
```
```java
// LR Case
if (balance > 1 && val > root.left.val) {
    root.left = leftRotate(root.left);
    return rightRotate(root);
}
```

#### RL Rotation (Right-Left)
```
Step 1: Right rotate on y
Step 2: Left rotate on z
```
```java
// RL Case
if (balance < -1 && val < root.right.val) {
    root.right = rightRotate(root.right);
    return leftRotate(root);
}
```

### Complete AVL Insert (Java)
```java
class AVLTree {
    class Node {
        int val, height;
        Node left, right;
        Node(int val) { this.val = val; height = 1; }
    }

    Node root;

    int height(Node n) { return n == null ? 0 : n.height; }

    int getBalance(Node n) {
        return n == null ? 0 : height(n.left) - height(n.right);
    }

    Node insert(Node node, int val) {
        if (node == null) return new Node(val);
        if (val < node.val)      node.left  = insert(node.left, val);
        else if (val > node.val) node.right = insert(node.right, val);
        else return node;

        node.height = 1 + Math.max(height(node.left), height(node.right));
        int balance = getBalance(node);

        // LL
        if (balance > 1 && val < node.left.val)   return rightRotate(node);
        // RR
        if (balance < -1 && val > node.right.val) return leftRotate(node);
        // LR
        if (balance > 1 && val > node.left.val) {
            node.left = leftRotate(node.left);
            return rightRotate(node);
        }
        // RL
        if (balance < -1 && val < node.right.val) {
            node.right = rightRotate(node.right);
            return leftRotate(node);
        }
        return node;
    }
}
```

---

## 3️⃣ Red-Black Tree

> A **self-balancing BST** with an extra color attribute (RED or BLACK) per node.

### Properties
1. Every node is **RED** or **BLACK**
2. **Root** is always **BLACK**
3. Every **leaf (NIL)** is **BLACK**
4. If a node is **RED**, both children are **BLACK** (no two consecutive reds)
5. All paths from any node to its leaf descendants have the **same number of BLACK nodes** (Black Height)

```
         13 (B)
        /      \
      8 (R)    17 (R)
     / \       / \
   1(B) 11(B) 15(B) 25(B)
         \         \
         11(R)     27(R)
```

### Why Red-Black?
- AVL is more strictly balanced → faster lookups
- RB is less strictly balanced → faster insertions/deletions
- Used in: Java `TreeMap`, C++ `std::map`, Linux kernel scheduler

### Insertion Rules
1. Insert as RED node
2. If uncle is RED → **Recolor** parent, uncle to BLACK; grandparent to RED
3. If uncle is BLACK → **Rotate** (similar to AVL)

### Python Skeleton
```python
RED   = True
BLACK = False

class RBNode:
    def __init__(self, val):
        self.val   = val
        self.color = RED
        self.left  = None
        self.right = None
        self.parent = None

class RedBlackTree:
    def __init__(self):
        self.NIL  = RBNode(0)
        self.NIL.color = BLACK
        self.root = self.NIL

    def insert(self, val):
        node = RBNode(val)
        node.left  = self.NIL
        node.right = self.NIL
        self._bst_insert(node)
        self._fix_insert(node)

    def _fix_insert(self, node):
        while node.parent.color == RED:
            if node.parent == node.parent.parent.left:
                uncle = node.parent.parent.right
                if uncle.color == RED:         # Case 1: Recolor
                    node.parent.color         = BLACK
                    uncle.color               = BLACK
                    node.parent.parent.color  = RED
                    node = node.parent.parent
                else:
                    if node == node.parent.right:  # Case 2: LR
                        node = node.parent
                        self._left_rotate(node)
                    node.parent.color        = BLACK  # Case 3: LL
                    node.parent.parent.color = RED
                    self._right_rotate(node.parent.parent)
            else:
                # Mirror cases for right parent
                uncle = node.parent.parent.left
                if uncle.color == RED:
                    node.parent.color        = BLACK
                    uncle.color              = BLACK
                    node.parent.parent.color = RED
                    node = node.parent.parent
                else:
                    if node == node.parent.left:
                        node = node.parent
                        self._right_rotate(node)
                    node.parent.color        = BLACK
                    node.parent.parent.color = RED
                    self._left_rotate(node.parent.parent)
        self.root.color = BLACK
```

---

## 4️⃣ Splay Tree

> A **self-adjusting BST** where the most recently accessed element is moved to the root using **splaying operations**.

### Key Idea
After every access (insert/search/delete), **splay** the node to root via rotations.

### Splaying Cases

| Case | Action |
|------|--------|
| Zig (node is child of root) | Single rotation |
| Zig-Zig (node and parent on same side) | Two same-direction rotations |
| Zig-Zag (node and parent on opposite sides) | Two different-direction rotations |

### Python
```python
class SplayNode:
    def __init__(self, val):
        self.val   = val
        self.left  = None
        self.right = None

class SplayTree:
    def __init__(self):
        self.root = None

    def _right_rotate(self, x):
        y = x.left
        x.left = y.right
        y.right = x
        return y

    def _left_rotate(self, x):
        y = x.right
        x.right = y.left
        y.left = x
        return y

    def _splay(self, root, key):
        if root is None or root.val == key:
            return root
        if key < root.val:
            if root.left is None: return root
            if key < root.left.val:            # Zig-Zig left
                root.left.left = self._splay(root.left.left, key)
                root = self._right_rotate(root)
            elif key > root.left.val:          # Zig-Zag
                root.left.right = self._splay(root.left.right, key)
                if root.left.right:
                    root.left = self._left_rotate(root.left)
            return self._right_rotate(root) if root.left else root
        else:
            if root.right is None: return root
            if key > root.right.val:           # Zig-Zig right
                root.right.right = self._splay(root.right.right, key)
                root = self._left_rotate(root)
            elif key < root.right.val:         # Zig-Zag
                root.right.left = self._splay(root.right.left, key)
                if root.right.left:
                    root.right = self._right_rotate(root.right)
            return self._left_rotate(root) if root.right else root

    def search(self, key):
        self.root = self._splay(self.root, key)
        return self.root and self.root.val == key
```

### Use Cases
- Cache implementations (recently used → root)
- Network routers
- Amortized O(log n) operations

---

## 5️⃣ B-Tree

> A **self-balancing multi-way search tree** where every node can have multiple keys and children. Optimized for **disk storage**.

### Properties (Order m B-Tree)
- Every node has at most **m children**
- Every non-root node has at least **⌈m/2⌉** children
- All leaves are at the **same level**
- A node with k children has **k-1 keys**

```
B-Tree of order 3 (2-3 tree):

         [20, 40]
        /    |    \
   [10,15] [25,35] [45,50]
```

### Python Skeleton
```python
class BTreeNode:
    def __init__(self, leaf=True):
        self.keys     = []
        self.children = []
        self.leaf     = leaf

class BTree:
    def __init__(self, t):  # t = minimum degree
        self.root = BTreeNode()
        self.t    = t        # min keys = t-1, max keys = 2t-1

    def search(self, node, key):
        i = 0
        while i < len(node.keys) and key > node.keys[i]:
            i += 1
        if i < len(node.keys) and key == node.keys[i]:
            return (node, i)
        if node.leaf:
            return None
        return self.search(node.children[i], key)
```

### ⏱️ B-Tree Complexity

| Operation | Complexity |
|-----------|-----------|
| Search | O(log n) |
| Insert | O(log n) |
| Delete | O(log n) |

---

## 6️⃣ B+ Tree

> A variant of B-Tree where:
- **All data is stored in leaf nodes**
- **Internal nodes store only keys** (index)
- **Leaf nodes are linked** as a doubly linked list

```
B+ Tree:

Internal:    [20, 40]
            /   |   \
Leaves:  [10,15,20]->[20,25,35,40]->[40,45,50]
           ↑ linked list
```

### B-Tree vs B+ Tree

| Feature | B-Tree | B+ Tree |
|---------|--------|---------|
| Data in | All nodes | Leaf nodes only |
| Leaf linking | No | Yes (linked list) |
| Search | O(log n) | O(log n) |
| Range queries | Slow | Fast (traverse leaves) |
| Used in | Filesystems | Databases (MySQL InnoDB) |

---

## Summary Table

| Tree | Balanced | Height | Use Case |
|------|----------|--------|---------|
| BST | No | O(n) worst | Simple ordered data |
| AVL | Yes (strict) | O(log n) | Frequent lookups |
| Red-Black | Yes (relaxed) | O(log n) | Frequent inserts/deletes |
| Splay | Amortized | O(log n) | Cache / frequent access |
| B-Tree | Yes | O(log n) | Disk-based storage |
| B+ Tree | Yes | O(log n) | Database indexing |
