### [Data Structures: Arrays](./Programming-Fundamentals/Data-Structures/Arrays)

#### Definition

An array is a collection of elements, each identified by an array index. Arrays are used to store multiple values in a single variable, allowing efficient access and manipulation of elements.

#### Characteristics

1. **Fixed Size**: The size of the array is defined at the time of creation and cannot be changed.
2. **Homogeneous Elements**: All elements in an array are of the same data type.
3. **Index-Based Access**: Elements are accessed using their index, which starts from 0.

#### Advantages

1. **Efficient Access**: Direct access to elements using their index.
2. **Memory Management**: Arrays provide a systematic way to allocate memory.

#### Disadvantages

1. **Fixed Size**: Cannot change the size of the array once it's created.
2. **Inefficient Insertion/Deletion**: Adding or removing elements involves shifting elements, which can be inefficient.

#### Operations

1. **Creation**:
   ```java
   int[] array = new int[5]; // Creating an array of integers with 5 elements
   ```

2. **Insertion**:
   ```java
   array[0] = 10; // Inserting 10 at index 0
   ```

3. **Access**:
   ```java
   int value = array[0]; // Accessing the element at index 0
   ```

4. **Traversal**:
   ```java
   for (int i = 0; i < array.length; i++) {
       System.out.println(array[i]);
   }
   ```

5. **Deletion**:
   ```java
   // Deletion is not straightforward and often involves shifting elements
   for (int i = indexToDelete; i < array.length - 1; i++) {
       array[i] = array[i + 1];
   }
   ```

#### Types of Arrays

1. **One-Dimensional Array**: A linear array where elements are arranged in a single row.
   ```java
   int[] array = new int[5];
   ```

2. **Multi-Dimensional Array**: Arrays of arrays, such as a 2D array (matrix).
   ```java
   int[][] matrix = new int[3][3];
   ```

#### Example

```java
// Creating and initializing a one-dimensional array
int[] numbers = {1, 2, 3, 4, 5};

// Accessing and printing elements of the array
for (int i = 0; i < numbers.length; i++) {
    System.out.println("Element at index " + i + ": " + numbers[i]);
}

// Creating and initializing a two-dimensional array
int[][] matrix = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};

// Accessing and printing elements of the 2D array
for (int i = 0; i < matrix.length; i++) {
    for (int j = 0; j < matrix[i].length; j++) {
        System.out.print(matrix[i][j] + " ");
    }
    System.out.println();
}
```

---

Arrays are fundamental data structures that provide efficient access and storage for elements of the same type. They are widely used in programming for their simplicity and performance in scenarios where the size of the data set is known and fixed.