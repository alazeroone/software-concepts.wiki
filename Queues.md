### [Data Structures: Queues](./Programming-Fundamentals/Data-Structures/Queues)

#### Definition

A queue is a linear data structure that follows the First In, First Out (FIFO) principle. The element added first is the one to be removed first.

#### Characteristics

1. **FIFO**: First In, First Out order of operations.
2. **Operations**: Main operations are `enqueue` (add an element), `dequeue` (remove an element), `peek` (view the front element).

#### Advantages

1. **Order Preservation**: Maintains the order of elements.
2. **Efficient Operations**: Fast `enqueue` and `dequeue` operations with O(1) time complexity.

#### Disadvantages

1. **Limited Access**: Only the front element can be accessed directly.
2. **Fixed Size (if using arrays)**: Must specify the size in advance when using array-based implementation.

#### Operations

1. **Enqueue**:
   ```java
   class Queue {
       private int maxSize;
       private int front;
       private int rear;
       private int[] queueArray;
       private int nItems;

       public Queue(int size) {
           maxSize = size;
           queueArray = new int[maxSize];
           front = 0;
           rear = -1;
           nItems = 0;
       }

       public void enqueue(int value) {
           if (isFull()) {
               System.out.println("Queue is full");
           } else {
               rear = (rear + 1) % maxSize;
               queueArray[rear] = value;
               nItems++;
           }
       }
   }
   ```

2. **Dequeue**:
   ```java
   public int dequeue() {
       if (isEmpty()) {
           System.out.println("Queue is empty");
           return -1;
       } else {
           int temp = queueArray[front];
           front = (front + 1) % maxSize;
           nItems--;
           return temp;
       }
   }
   ```

3. **Peek**:
   ```java
   public int peek() {
       if (isEmpty()) {
           System.out.println("Queue is empty");
           return -1;
       } else {
           return queueArray[front];
       }
   }
   ```

4. **IsEmpty**:
   ```java
   public boolean isEmpty() {
       return (nItems == 0);
   }
   ```

5. **IsFull**:
   ```java
   public boolean isFull() {
       return (nItems == maxSize);
   }
   ```

#### Example

```java
class QueueExample {
    public static void main(String[] args) {
        Queue queue = new Queue(5);
        
        queue.enqueue(10);
        queue.enqueue(20);
        queue.enqueue(30);
        
        System.out.println("Front element is: " + queue.peek());
        
        while (!queue.isEmpty()) {
            int value = queue.dequeue();
            System.out.println("Dequeued element: " + value);
        }
    }
}
```

---

Queues are essential data structures used in various applications such as scheduling algorithms, breadth-first search (BFS) in graphs, and buffering in communication systems. They provide an efficient way to manage and process elements in the order they were added.