### [Data Structures: Linked Lists](./Programming-Fundamentals/Data-Structures/Linked-Lists)

#### Definition

A linked list is a linear data structure where each element (node) contains a data part and a reference (link) to the next node in the sequence. Unlike arrays, linked lists do not have fixed sizes and allow for dynamic memory allocation.

#### Types of Linked Lists

1. **Singly Linked List**: Each node contains a single link to the next node.
2. **Doubly Linked List**: Each node contains two links, one to the next node and one to the previous node.
3. **Circular Linked List**: The last node links back to the first node, forming a circle.

#### Advantages

1. **Dynamic Size**: Can grow or shrink in size as needed.
2. **Efficient Insertions/Deletions**: Easier insertion and deletion of nodes compared to arrays.

#### Disadvantages

1. **Memory Overhead**: Requires extra memory for storing references.
2. **Sequential Access**: Does not allow direct access to elements; requires traversal.

#### Operations

1. **Insertion**:
   - **At the Beginning**:
     ```java
     class Node {
         int data;
         Node next;
         Node(int d) { data = d; next = null; }
     }

     Node head = new Node(1);
     Node newNode = new Node(0);
     newNode.next = head;
     head = newNode;
     ```

   - **At the End**:
     ```java
     Node current = head;
     while (current.next != null) {
         current = current.next;
     }
     current.next = new Node(2);
     ```

2. **Deletion**:
   - **From the Beginning**:
     ```java
     if (head != null) {
         head = head.next;
     }
     ```

   - **From the End**:
     ```java
     Node current = head;
     if (current == null) return;
     if (current.next == null) {
         head = null;
         return;
     }
     while (current.next.next != null) {
         current = current.next;
     }
     current.next = null;
     ```

3. **Traversal**:
   ```java
   Node current = head;
   while (current != null) {
       System.out.println(current.data);
       current = current.next;
   }
   ```

#### Example

**Singly Linked List Example**:
```java
class Node {
    int data;
    Node next;
    Node(int d) { data = d; next = null; }
}

class LinkedList {
    Node head;

    // Insert at end
    public void insert(int data) {
        Node newNode = new Node(data);
        if (head == null) {
            head = newNode;
        } else {
            Node current = head;
            while (current.next != null) {
                current = current.next;
            }
            current.next = newNode;
        }
    }

    // Delete from beginning
    public void delete() {
        if (head != null) {
            head = head.next;
        }
    }

    // Traverse
    public void traverse() {
        Node current = head;
        while (current != null) {
            System.out.println(current.data);
            current = current.next;
        }
    }
}

// Usage
LinkedList list = new LinkedList();
list.insert(1);
list.insert(2);
list.insert(3);
list.traverse(); // Output: 1 2 3
list.delete();
list.traverse(); // Output: 2 3
```

---

Linked lists are versatile data structures that allow dynamic memory allocation and efficient insertions and deletions. They are particularly useful in scenarios where the size of the data set changes frequently and sequential access is sufficient.