### [Set Interface: Detailed Internal Implementation](./Programming-Languages/Java/Collections/Set-Interface-Implementation)

#### Overview

The `Set` interface in Java is a part of the Java Collections Framework. It represents a collection that does not allow duplicate elements. The interface models the mathematical set abstraction and includes methods for basic operations like adding, removing, and checking for elements.

#### Implementations

1. **HashSet**
2. **LinkedHashSet**
3. **TreeSet**

### HashSet

#### Definition

`HashSet` is a hash table-based implementation of the `Set` interface. It does not guarantee the order of elements.

#### Internal Working

1. **Hash Table**: Uses a hash table to store elements.
2. **Hashing**: Each element's hash code determines the bucket in which it is stored.
3. **Collision Handling**: Collisions are handled by chaining (linked list or tree) within the bucket.

#### Example Code

```java
public class HashSet<E> extends AbstractSet<E> implements Set<E>, Cloneable, java.io.Serializable {
    private transient HashMap<E, Object> map;
    private static final Object PRESENT = new Object();

    public HashSet() {
        map = new HashMap<>();
    }

    public boolean add(E e) {
        return map.put(e, PRESENT) == null;
    }

    public boolean remove(Object o) {
        return map.remove(o) == PRESENT;
    }

    public boolean contains(Object o) {
        return map.containsKey(o);
    }

    public void clear() {
        map.clear();
    }

    public int size() {
        return map.size();
    }

    public Iterator<E> iterator() {
        return map.keySet().iterator();
    }
}
```

#### Performance

- **Insertion Time**: O(1) average case.
- **Deletion Time**: O(1) average case.
- **Access Time**: O(1) average case.

#### Thread Safety

- **Not Thread-Safe**: `HashSet` is not synchronized.
- **Synchronization**: To make it thread-safe, it should be wrapped using `Collections.synchronizedSet`.

**Example**:
```java
Set<String> synchronizedSet = Collections.synchronizedSet(new HashSet<String>());
```

#### Usage

- **Use Case**: Best for storing unique elements without needing order.
- **When to Use**: When you need fast lookups and do not require thread safety or ordered elements.

### LinkedHashSet

#### Definition

`LinkedHashSet` is an ordered version of `HashSet` that maintains a doubly linked list across all elements. It maintains the insertion order.

#### Internal Working

1. **Linked List**: Maintains a doubly linked list of elements.
2. **Hash Table**: Uses a hash table to store elements.

#### Example Code

```java
public class LinkedHashSet<E> extends HashSet<E> implements Set<E>, Cloneable, java.io.Serializable {
    private transient LinkedHashMap<E, Object> map;

    public LinkedHashSet() {
        map = new LinkedHashMap<>();
    }

    public boolean add(E e) {
        return map.put(e, PRESENT) == null;
    }
}
```

#### Performance

- **Insertion Time**: O(1) average case.
- **Deletion Time**: O(1) average case.
- **Access Time**: O(1) average case.
- **Order Preservation**: Maintains insertion order.

#### Thread Safety

- **Not Thread-Safe**: `LinkedHashSet` is not synchronized.
- **Synchronization**: To make it thread-safe, it should be wrapped using `Collections.synchronizedSet`.

**Example**:
```java
Set<String> synchronizedSet = Collections.synchronizedSet(new LinkedHashSet<String>());
```

#### Usage

- **Use Case**: Best for storing unique elements with insertion order maintained.
- **When to Use**: When you need order-preserving and do not require thread safety.

### TreeSet

#### Definition

`TreeSet` is a NavigableSet implementation based on a Red-Black tree. It maintains elements in sorted order.

#### Internal Working

1. **Red-Black Tree**: Uses a self-balancing binary search tree (Red-Black tree) to store elements.
2. **Sorting**: Elements are stored in a sorted order.

#### Example Code

```java
public class TreeSet<E> extends AbstractSet<E> implements NavigableSet<E>, Cloneable, java.io.Serializable {
    private transient NavigableMap<E, Object> m;
    private static final Object PRESENT = new Object();

    public TreeSet() {
        this(new TreeMap<>());
    }

    TreeSet(NavigableMap<E, Object> m) {
        this.m = m;
    }

    public boolean add(E e) {
        return m.put(e, PRESENT) == null;
    }

    public boolean remove(Object o) {
        return m.remove(o) == PRESENT;
    }

    public boolean contains(Object o) {
        return m.containsKey(o);
    }

    public void clear() {
        m.clear();
    }

    public int size() {
        return m.size();
    }

    public Iterator<E> iterator() {
        return m.keySet().iterator();
    }
}
```

#### Performance

- **Insertion Time**: O(log n)
- **Deletion Time**: O(log n)
- **Access Time**: O(log n)
- **Order Preservation**: Maintains sorted order.

#### Thread Safety

- **Not Thread-Safe**: `TreeSet` is not synchronized.
- **Synchronization**: To make it thread-safe, it should be wrapped using `Collections.synchronizedSortedSet`.

**Example**:
```java
SortedSet<String> synchronizedSet = Collections.synchronizedSortedSet(new TreeSet<String>());
```

#### Usage

- **Use Case**: Best for storing unique elements in a sorted order.
- **When to Use**: When you need elements to be automatically sorted and do not require thread safety.

### Conclusion

The `Set` interface in Java provides versatile implementations that cater to different needs for element storage, order preservation, and retrieval efficiency. Understanding the internal workings of `HashSet`, `LinkedHashSet`, and `TreeSet`, as well as their thread safety considerations, helps in choosing the right implementation for specific use cases, optimizing performance, and ensuring proper element handling.