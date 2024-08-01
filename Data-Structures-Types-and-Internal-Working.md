### [List Interface: Detailed Internal Implementation](./Programming-Languages/Java/Collections/List-Interface-Implementation)

#### Overview

The `List` interface in Java is a part of the Java Collections Framework. It represents an ordered collection (also known as a sequence). The interface provides methods to access elements based on their integer index and to search, iterate, and manipulate lists.

#### Implementations

1. **ArrayList**
2. **LinkedList**
3. **Vector**
4. **Stack**

### ArrayList

#### Definition

`ArrayList` is a resizable array implementation of the `List` interface. It maintains the order of insertion and allows random access of elements.

#### Internal Working

1. **Backing Array**: `ArrayList` uses an array to store the elements.
2. **Resizing**: When the array is full, a new array is created with increased capacity (usually 1.5 times the current size), and elements are copied to the new array.
3. **Index-Based Access**: Provides constant-time performance for the basic operations (get and set).

#### Example Code

```java
public class ArrayList<E> extends AbstractList<E> implements List<E>, RandomAccess, Cloneable, java.io.Serializable {
    private static final int DEFAULT_CAPACITY = 10;
    private static final Object[] EMPTY_ELEMENTDATA = {};
    private static final Object[] DEFAULTCAPACITY_EMPTY_ELEMENTDATA = {};

    transient Object[] elementData; // non-private to simplify nested class access
    private int size;

    public ArrayList(int initialCapacity) {
        if (initialCapacity > 0) {
            this.elementData = new Object[initialCapacity];
        } else if (initialCapacity == 0) {
            this.elementData = EMPTY_ELEMENTDATA;
        } else {
            throw new IllegalArgumentException("Illegal Capacity: " + initialCapacity);
        }
    }

    public ArrayList() {
        this.elementData = DEFAULTCAPACITY_EMPTY_ELEMENTDATA;
    }

    public boolean add(E e) {
        ensureCapacityInternal(size + 1);  // Increments modCount!!
        elementData[size++] = e;
        return true;
    }

    private void ensureCapacityInternal(int minCapacity) {
        if (elementData == DEFAULTCAPACITY_EMPTY_ELEMENTDATA) {
            minCapacity = Math.max(DEFAULT_CAPACITY, minCapacity);
        }

        ensureExplicitCapacity(minCapacity);
    }

    private void ensureExplicitCapacity(int minCapacity) {
        if (minCapacity - elementData.length > 0)
            grow(minCapacity);
    }

    private void grow(int minCapacity) {
        int oldCapacity = elementData.length;
        int newCapacity = oldCapacity + (oldCapacity >> 1);
        if (newCapacity - minCapacity < 0)
            newCapacity = minCapacity;
        if (newCapacity - MAX_ARRAY_SIZE > 0)
            newCapacity = hugeCapacity(minCapacity);
        elementData = Arrays.copyOf(elementData, newCapacity);
    }

    private static int hugeCapacity(int minCapacity) {
        if (minCapacity < 0) // overflow
            throw new OutOfMemoryError();
        return (minCapacity > MAX_ARRAY_SIZE) ?
            Integer.MAX_VALUE :
            MAX_ARRAY_SIZE;
    }

    public E get(int index) {
        rangeCheck(index);

        return elementData(index);
    }

    private void rangeCheck(int index) {
        if (index >= size)
            throw new IndexOutOfBoundsException(outOfBoundsMsg(index));
    }

    E elementData(int index) {
        return (E) elementData[index];
    }

    private String outOfBoundsMsg(int index) {
        return "Index: " + index + ", Size: " + size;
    }
}
```

#### Performance

- **Access Time**: O(1) for get and set operations.
- **Insertion Time**: O(1) for adding elements at the end (amortized), O(n) for inserting elements in the middle.
- **Deletion Time**: O(n) for removing elements from the middle, O(1) for removing the last element.

### LinkedList

#### Definition

`LinkedList` is a doubly linked list implementation of the `List` and `Deque` interfaces. It maintains the order of insertion and allows for efficient insertions and deletions.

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

### Vector

#### Definition

`Vector` is a synchronized, resizable array implementation of the `List` interface. It is part of the legacy collections and provides thread-safe operations.

#### Internal Working

1. **Backing Array**: `Vector` uses an array to store elements.
2. **Resizing**: Similar to `ArrayList`, it resizes by doubling the current size of the array when it becomes full.
3. **Synchronization**: All methods are synchronized, providing thread safety.

#### Example Code

```java
public class Vector<E> extends AbstractList<E> implements List<E>, RandomAccess, Cloneable, java.io.Serializable {
    protected Object[] elementData;
    protected int elementCount;
    protected int capacityIncrement;

    public synchronized boolean add(E e) {
        ensureCapacityHelper(elementCount + 1);
        elementData[elementCount++] = e;
        return true;
    }

    private void ensureCapacityHelper(int minCapacity) {
        if (minCapacity - elementData.length > 0)
            grow(minCapacity);
    }

    private void grow(int minCapacity) {
        int oldCapacity = elementData.length;
        int newCapacity = oldCapacity + ((capacityIncrement > 0) ? capacityIncrement : oldCapacity);
        if (newCapacity - minCapacity < 0)
            newCapacity = minCapacity;
        if (newCapacity - MAX_ARRAY_SIZE > 0)
            newCapacity = hugeCapacity(minCapacity);
        elementData = Arrays.copyOf(elementData, newCapacity);
    }

    private static int hugeCapacity(int minCapacity) {
        if (minCapacity < 0) // overflow
            throw new OutOfMemoryError();
        return (minCapacity > MAX_ARRAY_SIZE) ? Integer.MAX_VALUE : MAX_ARRAY_SIZE;
    }

    public synchronized E get(int index) {
        if (index >= elementCount)
            throw new ArrayIndexOutOfBoundsException(index);

        return elementData(index);
    }

    E elementData(int index) {
        return (E) elementData[index];
    }
}
```

#### Performance

- **Access Time**: O(1) for get and set operations.
- **Insertion Time**: O(1) for adding elements at the end (amortized), O(n) for inserting elements in the middle.
- **Deletion Time**: O(n) for removing elements from the middle, O(1) for removing the last element.
- **Thread Safety**: Synchronized methods provide thread safety, but at the cost of performance.

### Stack

#### Definition

`Stack` is a subclass of `Vector` that represents a Last-In-First-Out (LIFO) stack of objects.

#### Internal Working

1. **Inheritance**: Extends `Vector`, inheriting its properties and methods.
2. **Push and Pop**: Provides methods for pushing and popping elements.

#### Example Code

```java

public class Stack<E> extends Vector### [List Interface: Detailed Internal Implementation](./Programming-Languages/Java/Collections/List-Interface-Implementation)

#### Overview

The `List` interface in Java is a part of the Java Collections Framework. It represents an ordered collection (also known as a sequence). The interface provides methods to access elements based on their integer index and to search, iterate, and manipulate lists.

#### Implementations

1. **ArrayList**
2. **LinkedList**
3. **Vector**
4. **Stack**

### ArrayList

#### Definition

`ArrayList` is a resizable array implementation of the `List` interface. It maintains the order of insertion and allows random access of elements.

#### Internal Working

1. **Backing Array**: `ArrayList` uses an array to store the elements.
2. **Resizing**: When the array is full, a new array is created with increased capacity (usually 1.5 times the current size), and elements are copied to the new array.
3. **Index-Based Access**: Provides constant-time performance for the basic operations (get and set).

#### Example Code

```java
public class ArrayList<E> extends AbstractList<E> implements List<E>, RandomAccess, Cloneable, java.io.Serializable {
    private static final int DEFAULT_CAPACITY = 10;
    private static final Object[] EMPTY_ELEMENTDATA = {};
    private static final Object[] DEFAULTCAPACITY_EMPTY_ELEMENTDATA = {};

    transient Object[] elementData; // non-private to simplify nested class access
    private int size;

    public ArrayList(int initialCapacity) {
        if (initialCapacity > 0) {
            this.elementData = new Object[initialCapacity];
        } else if (initialCapacity == 0) {
            this.elementData = EMPTY_ELEMENTDATA;
        } else {
            throw new IllegalArgumentException("Illegal Capacity: " + initialCapacity);
        }
    }

    public ArrayList() {
        this.elementData = DEFAULTCAPACITY_EMPTY_ELEMENTDATA;
    }

    public boolean add(E e) {
        ensureCapacityInternal(size + 1);  // Increments modCount!!
        elementData[size++] = e;
        return true;
    }

    private void ensureCapacityInternal(int minCapacity) {
        if (elementData == DEFAULTCAPACITY_EMPTY_ELEMENTDATA) {
            minCapacity = Math.max(DEFAULT_CAPACITY, minCapacity);
        }

        ensureExplicitCapacity(minCapacity);
    }

    private void ensureExplicitCapacity(int minCapacity) {
        if (minCapacity - elementData.length > 0)
            grow(minCapacity);
    }

    private void grow(int minCapacity) {
        int oldCapacity = elementData.length;
        int newCapacity = oldCapacity + (oldCapacity >> 1);
        if (newCapacity - minCapacity < 0)
            newCapacity = minCapacity;
        if (newCapacity - MAX_ARRAY_SIZE > 0)
            newCapacity = hugeCapacity(minCapacity);
        elementData = Arrays.copyOf(elementData, newCapacity);
    }

    private static int hugeCapacity(int minCapacity) {
        if (minCapacity < 0) // overflow
            throw new OutOfMemoryError();
        return (minCapacity > MAX_ARRAY_SIZE) ?
            Integer.MAX_VALUE :
            MAX_ARRAY_SIZE;
    }

    public E get(int index) {
        rangeCheck(index);

        return elementData(index);
    }

    private void rangeCheck(int index) {
        if (index >= size)
            throw new IndexOutOfBoundsException(outOfBoundsMsg(index));
    }

    E elementData(int index) {
        return (E) elementData[index];
    }

    private String outOfBoundsMsg(int index) {
        return "Index: " + index + ", Size: " + size;
    }
}


```

Performance
- Access Time: O(1) for get and set operations.
- Insertion Time: O(1) for adding elements at the end (amortized), O(n) for inserting elements in the middle.
- Deletion Time: O(n) for removing elements from the middle, O(1) for removing the last element.