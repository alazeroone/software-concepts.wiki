### [Deque Interface: Detailed Internal Implementation](./Programming-Languages/Java/Collections/Deque-Interface-Implementation)

#### Overview

The `Deque` interface in Java is a part of the Java Collections Framework. It stands for "Double-Ended Queue" and allows elements to be added or removed from both ends, providing both FIFO (First-In-First-Out) and LIFO (Last-In-First-Out) operations.

#### Implementations

1. **ArrayDeque**
2. **LinkedList**

### ArrayDeque

#### Definition

`ArrayDeque` is a resizable array implementation of the `Deque` interface. It provides an efficient, double-ended queue with no capacity restrictions.

#### Internal Working

1. **Resizable Array**: Uses a resizable array to store elements.
2. **Double-Ended**: Allows elements to be added or removed from both ends.

#### Example Code

```java
public class ArrayDeque<E> extends AbstractCollection<E> implements Deque<E>, Cloneable, java.io.Serializable {
    transient Object[] elements;
    transient int head;
    transient int tail;

    public ArrayDeque() {
        elements = new Object[16];
    }

    public boolean add(E e) {
        addLast(e);
        return true;
    }

    public void addLast(E e) {
        if (e == null)
            throw new NullPointerException();
        elements[tail] = e;
        if ((tail = (tail + 1) & (elements.length - 1)) == head)
            doubleCapacity();
    }

    private void doubleCapacity() {
        assert head == tail;
        int p = head;
        int n = elements.length;
        int r = n - p;
        int newCapacity = n << 1;
        if (newCapacity < 0)
            throw new IllegalStateException("Sorry, deque too big");
        Object[] a = new Object[newCapacity];
        System.arraycopy(elements, p, a, 0, r);
        System.arraycopy(elements, 0, a, r, p);
        elements = a;
        head = 0;
        tail = n;
    }

    public E removeFirst() {
        E x = (E) elements[head];
        if (x == null)
            throw new NoSuchElementException();
        elements[head] = null;
        head = (head + 1) & (elements.length - 1);
        return x;
    }
}
```

#### Performance

- **Insertion Time**: O(1) average case.
- **Deletion Time**: O(1) average case.
- **Access Time**: O(1) average case.

#### Thread Safety

- **Not Thread-Safe**: `ArrayDeque` is not synchronized.
- **Synchronization**: To make it thread-safe, it should be wrapped using `Collections.synchronizedDeque`.

**Example**:
```java
Deque<String> synchronizedDeque = Collections.synchronizedDeque(new ArrayDeque<String>());
```

#### Usage

- **Use Case**: Best for double-ended queue operations with no capacity restrictions.
- **When to Use**: When you need a double-ended queue without thread safety.

### LinkedList

#### Definition

`LinkedList` implements both the `List` and `Deque` interfaces, providing a doubly linked list data structure.

#### Internal Working

1. **Nodes**: Consists of nodes where each node contains a data element and references to the next and previous nodes.
2. **Head and Tail**: Maintains references to the first (head) and last (tail) nodes.

#### Example Code

```java
public class LinkedList<E> extends AbstractSequentialList<E> implements List<E>, Deque<E>, Cloneable, java.io.Serializable {
    transient int size = 0;
    transient Node<E> first;
    transient Node<E> last;

    private static class Node<E> {
        E item;
        Node<E> next;
        Node<E> prev;

        Node(Node<E> prev, E element, Node<E> next) {
            this.item = element;
            this.next = next;
            this.prev = prev;
        }
    }

    public LinkedList() {
    }

    public boolean add(E e) {
        linkLast(e);
        return true;
    }

    void linkLast(E e) {
        final Node<E> l = last;
        final Node<E> newNode = new Node<>(l, e, null);
        last = newNode;
        if (l == null)
            first = newNode;
        else
            l.next = newNode;
        size++;
        modCount++;
    }

    public E get(int index) {
        checkElementIndex(index);
        return node(index).item;
    }

    Node<E> node(int index) {
        if (index < (size >> 1)) {
            Node<E> x = first;
            for (int i = 0; i < index; i++)
                x = x.next;
            return x;
        } else {
            Node<E> x = last;
            for (int i = size - 1; i > index; i--)
                x = x.prev;
            return x;
        }
    }

    private void checkElementIndex(int index) {
        if (!isElementIndex(index))
            throw new IndexOutOfBoundsException(outOfBoundsMsg(index));
    }

    private boolean isElementIndex(int index) {
        return index >= 0 && index < size;
    }

    private String outOfBoundsMsg(int index) {
        return "Index: " + index + ", Size: " + size;
    }
}
```

#### Performance

- **Access Time**: O(n) for get operations.
- **Insertion Time**: O(1) for adding elements at the ends, O(n) for inserting elements in the middle.
- **Deletion Time**: O(1) for removing elements at the ends, O(n) for removing elements from the middle.

#### Thread Safety

- **Not Thread-Safe**: `LinkedList` is not synchronized.
- **Synchronization**: To make it thread-safe, it should be wrapped using `Collections.synchronizedList`.

**Example**:
```java
Deque<String> synchronizedDeque = Collections.synchronizedDeque(new LinkedList<String>());
```

#### Usage

- **Use Case**: Best for queue operations requiring frequent insertions and deletions.
- **When to Use**: When you need a doubly linked list or a queue/deque implementation without thread safety.

### Conclusion

The `Deque` interface in Java provides versatile implementations that cater to different needs for double-ended queue operations. Understanding the internal workings of `ArrayDeque` and `LinkedList`, as well as their thread safety considerations, helps in choosing the right implementation for specific use cases, optimizing performance, and ensuring proper element handling.