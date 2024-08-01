### [Data Structures: Trees](./Programming-Fundamentals/Data-Structures/Trees)

#### Definition

A tree is a hierarchical data structure consisting of nodes, with a single node designated as the root. Each node has zero or more child nodes, and nodes with no children are called leaves.

#### Characteristics

1. **Hierarchy**: Represents a hierarchical relationship among elements.
2. **Root Node**: The topmost node in the tree.
3. **Parent and Child**: Each node (except the root) has one parent, and each node can have multiple children.
4. **Subtrees**: Each child node forms the root of a subtree.

#### Types of Trees

1. **Binary Tree**:
   - **Definition**: Each node has at most two children, referred to as the left child and the right child.
   - **Example**:
     ```java
     class Node {
         int data;
         Node left, right;
         Node(int item) {
             data = item;
             left = right = null;
         }
     }
     ```

2. **Binary Search Tree (BST)**:
   - **Definition**: A binary tree where the left child contains only nodes with values less than the parent node, and the right child contains only nodes with values greater than the parent node.
   - **Example**:
     ```java
     class BinarySearchTree {
         Node root;

         void insert(int key) {
             root = insertRec(root, key);
         }

         Node insertRec(Node root, int key) {
             if (root == null) {
                 root = new Node(key);
                 return root;
             }
             if (key < root.data) root.left = insertRec(root.left, key);
             else if (key > root.data) root.right = insertRec(root.right, key);
             return root;
         }
     }
     ```

3. **AVL Tree**:
   - **Definition**: A self-balancing binary search tree where the difference between heights of left and right subtrees cannot be more than one for all nodes.
   - **Example**:
     ```java
     class AVLTree {
         Node root;
         int height(Node N) { /* height calculation */ }
         int max(int a, int b) { /* max calculation */ }
         Node rightRotate(Node y) { /* right rotation */ }
         Node leftRotate(Node x) { /* left rotation */ }
         int getBalance(Node N) { /* balance factor */ }
         Node insert(Node node, int key) { /* insertion with balancing */ }
     }
     ```

4. **B-Tree**:
   - **Definition**: A self-balancing search tree where nodes can have multiple children, often used in databases and file systems.

#### Operations

1. **Insertion**:
   ```java
   void insert(int key) {
       root = insertRec(root, key);
   }

   Node insertRec(Node root, int key) {
       if (root == null) {
           root = new Node(key);
           return root;
       }
       if (key < root.data) root.left = insertRec(root.left, key);
       else if (key > root.data) root.right = insertRec(root.right, key);
       return root;
   }
   ```

2. **Deletion**:
   ```java
   void deleteKey(int key) {
       root = deleteRec(root, key);
   }

   Node deleteRec(Node root, int key) {
       if (root == null) return root;
       if (key < root.data) root.left = deleteRec(root.left, key);
       else if (key > root.data) root.right = deleteRec(root.right, key);
       else {
           if (root.left == null) return root.right;
           else if (root.right == null) return root.left;
           root.data = minValue(root.right);
           root.right = deleteRec(root.right, root.data);
       }
       return root;
   }

   int minValue(Node root) {
       int minv = root.data;
       while (root.left != null) {
           minv = root.left.data;
           root = root.left;
       }
       return minv;
   }
   ```

3. **Traversal**:
   - **In-order**:
     ```java
     void inOrder(Node node) {
         if (node != null) {
             inOrder(node.left);
             System.out.print(node.data + " ");
             inOrder(node.right);
         }
     }
     ```
   - **Pre-order**:
     ```java
     void preOrder(Node node) {
         if (node != null) {
             System.out.print(node.data + " ");
             preOrder(node.left);
             preOrder(node.right);
         }
     }
     ```
   - **Post-order**:
     ```java
     void postOrder(Node node) {
         if (node != null) {
             postOrder(node.left);
             postOrder(node.right);
             System.out.print(node.data + " ");
         }
     }
     ```

---

Trees are versatile data structures used in various applications, including databases, file systems, and network routing algorithms. They provide efficient ways to manage hierarchical data and perform quick search, insert, and delete operations.