# 🌳 Tree Data Structures — Complete DSA Reference

> A comprehensive reference repository covering Tree Data Structures with implementations in **Java** and **Python**. Includes theory, all tree types, traversals, algorithms, and advanced self-balancing trees.

---

## 📁 Repository Structure

| File | Contents |
|------|----------|
| [`README.md`](./README.md) | Main overview — Tree fundamentals, types, Java & Python implementation, CRUD |
| [`TRAVERSALS.md`](./docs/TRAVERSALS.md) | Inorder, Preorder, Postorder — recursive & iterative |
| [`ITERATIVE_TRAVERSALS.md`](./docs/ITERATIVE_TRAVERSALS.md) | Stack-based iterative traversals |
| [`TREE_PROBLEMS.md`](./docs/TREE_PROBLEMS.md) | Height, depth, zigzag, balance factor |
| [`VIEW_PROBLEMS.md`](./docs/VIEW_PROBLEMS.md) | Left, right, top, bottom views of tree |
| [`HEAP.md`](./docs/HEAP.md) | Min Heap, Max Heap, Heapify |
| [`ADVANCED_TREES.md`](./docs/ADVANCED_TREES.md) | AVL, Red-Black, Splay, B-Tree, B+ Tree |

---

## 🌲 What is a Tree?

A **Tree** is a non-linear hierarchical data structure consisting of nodes connected by edges.

```
         1          ← Root
        / \
       2   3        ← Internal Nodes
      / \   \
     4   5   6      ← Leaf Nodes
```

### Key Terminology

| Term | Definition |
|------|-----------|
| **Root** | Topmost node with no parent |
| **Node** | Each element in the tree |
| **Edge** | Link between two nodes |
| **Leaf** | Node with no children |
| **Height** | Longest path from root to leaf |
| **Depth** | Distance from root to a node |
| **Degree** | Number of children of a node |
| **Subtree** | A node and all its descendants |

---

## 🗂️ Types of Trees

```
Trees
├── Binary Tree
│   ├── Full Binary Tree
│   ├── Complete Binary Tree
│   ├── Perfect Binary Tree
│   └── Skewed Binary Tree
├── Binary Search Tree (BST)
├── AVL Tree (Self-balancing)
├── Red-Black Tree
├── Heap Tree
│   ├── Min Heap
│   └── Max Heap
├── Trie (Prefix Tree)
├── Segment Tree
├── B-Tree
├── B+ Tree
└── Splay Tree
```

---

## 🔵 Binary Tree

A tree where every node has **at most 2 children** (left and right).

### Full Binary Tree
Every node has **0 or 2 children**.
```
      1
     / \
    2   3
   / \
  4   5
```

### Complete Binary Tree
All levels are filled except possibly the last, filled **left to right**.
```
      1
     / \
    2   3
   / \ /
  4  5 6
```

### Perfect Binary Tree
All internal nodes have 2 children and all leaves are at same level.
```
      1
     / \
    2   3
   / \ / \
  4  5 6  7
```

---

## 🟢 Binary Search Tree (BST)

A Binary Tree where:
- Left subtree contains nodes with **smaller** values
- Right subtree contains nodes with **larger** values

```
        50
       /  \
      30   70
     / \   / \
    20  40 60  80
```

---

## 💻 Implementation

### Java — Binary Tree Node

```java
class TreeNode {
    int val;
    TreeNode left, right;

    TreeNode(int val) {
        this.val = val;
        this.left = null;
        this.right = null;
    }
}

class BinaryTree {
    TreeNode root;

    BinaryTree() {
        root = null;
    }
}
```

### Python — Binary Tree Node

```python
class TreeNode:
    def __init__(self, val=0):
        self.val = val
        self.left = None
        self.right = None

class BinaryTree:
    def __init__(self):
        self.root = None
```

---

## ⚙️ CRUD Operations on BST

### ✅ INSERT

**Java:**
```java
public TreeNode insert(TreeNode root, int val) {
    if (root == null) return new TreeNode(val);
    if (val < root.val)
        root.left = insert(root.left, val);
    else if (val > root.val)
        root.right = insert(root.right, val);
    return root;
}
```

**Python:**
```python
def insert(root, val):
    if root is None:
        return TreeNode(val)
    if val < root.val:
        root.left = insert(root.left, val)
    elif val > root.val:
        root.right = insert(root.right, val)
    return root
```

---

### 🔍 SEARCH

**Java:**
```java
public TreeNode search(TreeNode root, int key) {
    if (root == null || root.val == key)
        return root;
    if (key < root.val)
        return search(root.left, key);
    return search(root.right, key);
}
```

**Python:**
```python
def search(root, key):
    if root is None or root.val == key:
        return root
    if key < root.val:
        return search(root.left, key)
    return search(root.right, key)
```

---

### ❌ DELETE

**Java:**
```java
public TreeNode delete(TreeNode root, int key) {
    if (root == null) return null;

    if (key < root.val)
        root.left = delete(root.left, key);
    else if (key > root.val)
        root.right = delete(root.right, key);
    else {
        // Node with one child or no child
        if (root.left == null) return root.right;
        if (root.right == null) return root.left;

        // Node with two children — get inorder successor
        TreeNode successor = findMin(root.right);
        root.val = successor.val;
        root.right = delete(root.right, successor.val);
    }
    return root;
}

private TreeNode findMin(TreeNode node) {
    while (node.left != null) node = node.left;
    return node;
}
```

**Python:**
```python
def delete(root, key):
    if root is None:
        return None
    if key < root.val:
        root.left = delete(root.left, key)
    elif key > root.val:
        root.right = delete(root.right, key)
    else:
        if root.left is None:
            return root.right
        if root.right is None:
            return root.left
        # Find inorder successor
        successor = root.right
        while successor.left:
            successor = successor.left
        root.val = successor.val
        root.right = delete(root.right, successor.val)
    return root
```

---

### 📋 READ (Inorder Traversal — sorted output for BST)

**Java:**
```java
public void inorder(TreeNode root) {
    if (root == null) return;
    inorder(root.left);
    System.out.print(root.val + " ");
    inorder(root.right);
}
```

**Python:**
```python
def inorder(root):
    if root is None:
        return
    inorder(root.left)
    print(root.val, end=" ")
    inorder(root.right)
```

---

## ⏱️ Time Complexity

| Operation | Average | Worst (Skewed) |
|-----------|---------|----------------|
| Insert | O(log n) | O(n) |
| Search | O(log n) | O(n) |
| Delete | O(log n) | O(n) |
| Traversal | O(n) | O(n) |

## 📦 Space Complexity

| Structure | Space |
|-----------|-------|
| BST | O(n) |
| AVL Tree | O(n) |
| Heap | O(n) |

---

## 🚀 How to Use This Repository

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/tree-dsa-complete.git

cd tree-dsa-complete

# Run Java examples
javac TreeNode.java
java TreeNode

# Run Python examples
python3 tree.py
```

---

## 📌 Topics Covered

- [x] Binary Tree fundamentals
- [x] BST — Insert, Search, Delete, Read
- [x] All Traversals (Recursive + Iterative)
- [x] Tree Problems (Height, Depth, Zigzag, Balance)
- [x] Tree Views (Left, Right, Top, Bottom)
- [x] Heap — Min, Max, Heapify
- [x] AVL Tree with Rotations
- [x] Red-Black Tree
- [x] Splay Tree
- [x] B-Tree and B+ Tree

---

## 👤 Author

**MALLIDI YASWANTH**
- 🔗 GitHub: [@yaswanth-004](https://github.com/yaswanth-004)

---

> ⭐ Star this repository if it helped you prepare for DSA interviews!
