### [Data Structures: Stacks](./Programming-Fundamentals/Data-Structures/Stacks)

#### Definition

A stack is a linear data structure that follows the Last In, First Out (LIFO) principle. The element added last is the one to be removed first.

#### Characteristics

1. **LIFO**: Last In, First Out order of operations.
2. **Operations**: Main operations are `push` (add an element), `pop` (remove an element), and `peek` (view the top element).

#### Advantages

1. **Simplicity**: Easy to implement and use.
2. **Efficient Operations**: Fast `push` and `pop` operations with O(1) time complexity.

#### Disadvantages

1. **Limited Access**: Only the top element can be accessed directly.
2. **Fixed Size (if using arrays)**: Must specify the size in advance when using array-based implementation.

#### Operations

1. **Push**:
   ```java
   class Stack {
       private int maxSize;
       private int top;
       private int[] stackArray;

       public Stack(int size) {
           maxSize = size;
           stackArray = new int[maxSize];
           top = -1;
       }

       public void push(int value) {
           if (top == maxSize - 1) {
               System.out.println("Stack is full");
           } else {
               stackArray[++top] = value;
           }
       }
   }
   ```

2. **Pop**:
   ```java
   public int pop() {
       if (top == -1) {
           System.out.println("Stack is empty");
           return -1;
       } else {
           return stackArray[top--];
       }
   }
   ```

3. **Peek**:
   ```java
   public int peek() {
       if (top == -1) {
           System.out.println("Stack is empty");
           return -1;
       } else {
           return stackArray[top];
       }
   }
   ```

4. **IsEmpty**:
   ```java
   public boolean isEmpty() {
       return (top == -1);
   }
   ```

5. **IsFull**:
   ```java
   public boolean isFull() {
       return (top == maxSize - 1);
   }
   ```

#### Example

```java
class StackExample {
    public static void main(String[] args) {
        Stack stack = new Stack(5);
        
        stack.push(10);
        stack.push(20);
        stack.push(30);
        
        System.out.println("Top element is: " + stack.peek());
        
        while (!stack.isEmpty()) {
            int value = stack.pop();
            System.out.println("Popped element: " + value);
        }
    }
}
```

---

Stacks are fundamental data structures used in various applications such as expression evaluation, backtracking algorithms, and memory management. They provide efficient means of adding and removing elements and are easy to implement.