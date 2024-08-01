### [Algorithms: Sorting](./Programming-Fundamentals/Algorithms/Sorting)

Sorting algorithms are methods for arranging elements in a list or array in a specific order (ascending or descending). Efficient sorting is crucial for optimizing the performance of other algorithms that require sorted data.

#### Types of Sorting Algorithms

1. **Bubble Sort**
   - **Definition**: Repeatedly steps through the list, compares adjacent elements, and swaps them if they are in the wrong order.
   - **Time Complexity**: O(n²)
   - **Example**:
     ```java
     void bubbleSort(int[] arr) {
         int n = arr.length;
         for (int i = 0; i < n - 1; i++) {
             for (int j = 0; j < n - i - 1; j++) {
                 if (arr[j] > arr[j + 1]) {
                     int temp = arr[j];
                     arr[j] = arr[j + 1];
                     arr[j + 1] = temp;
                 }
             }
         }
     }
     ```

2. **Selection Sort**
   - **Definition**: Divides the input list into two parts: the sublist of items already sorted and the sublist of items remaining to be sorted. It repeatedly selects the smallest (or largest) element from the unsorted sublist, swaps it with the leftmost unsorted element, and moves the sublist boundaries one element to the right.
   - **Time Complexity**: O(n²)
   - **Example**:
     ```java
     void selectionSort(int[] arr) {
         int n = arr.length;
         for (int i = 0; i < n - 1; i++) {
             int minIdx = i;
             for (int j = i + 1; j < n; j++) {
                 if (arr[j] < arr[minIdx]) {
                     minIdx = j;
                 }
             }
             int temp = arr[minIdx];
             arr[minIdx] = arr[i];
             arr[i] = temp;
         }
     }
     ```

3. **Insertion Sort**
   - **Definition**: Builds the final sorted array one item at a time. It is much less efficient on large lists than more advanced algorithms such as quicksort, heapsort, or merge sort.
   - **Time Complexity**: O(n²)
   - **Example**:
     ```java
     void insertionSort(int[] arr) {
         int n = arr.length;
         for (int i = 1; i < n; ++i) {
             int key = arr[i];
             int j = i - 1;
             while (j >= 0 && arr[j] > key) {
                 arr[j + 1] = arr[j];
                 j = j - 1;
             }
             arr[j + 1] = key;
         }
     }
     ```

4. **Merge Sort**
   - **Definition**: A divide-and-conquer algorithm that divides the unsorted list into n sublists, each containing one element, then repeatedly merges sublists to produce new sorted sublists until there is only one sublist remaining.
   - **Time Complexity**: O(n log n)
   - **Example**:
     ```java
     void mergeSort(int[] arr, int l, int r) {
         if (l < r) {
             int m = (l + r) / 2;
             mergeSort(arr, l, m);
             mergeSort(arr, m + 1, r);
             merge(arr, l, m, r);
         }
     }

     void merge(int[] arr, int l, int m, int r) {
         int n1 = m - l + 1;
         int n2 = r - m;
         int[] L = new int[n1];
         int[] R = new int[n2];
         for (int i = 0; i < n1; ++i) L[i] = arr[l + i];
         for (int j = 0; j < n2; ++j) R[j] = arr[m + 1 + j];
         int i = 0, j = 0, k = l;
         while (i < n1 && j < n2) {
             if (L[i] <= R[j]) arr[k++] = L[i++];
             else arr[k++] = R[j++];
         }
         while (i < n1) arr[k++] = L[i++];
         while (j < n2) arr[k++] = R[j++];
     }
     ```

5. **Quick Sort**
   - **Definition**: A divide-and-conquer algorithm that picks an element as a pivot and partitions the given array around the picked pivot.
   - **Time Complexity**: Average case O(n log n), Worst case O(n²)
   - **Example**:
     ```java
     int partition(int[] arr, int low, int high) {
         int pivot = arr[high];
         int i = (low - 1);
         for (int j = low; j < high; j++) {
             if (arr[j] < pivot) {
                 i++;
                 int temp = arr[i];
                 arr[i] = arr[j];
                 arr[j] = temp;
             }
         }
         int temp = arr[i + 1];
         arr[i + 1] = arr[high];
         arr[high] = temp;
         return i + 1;
     }

     void quickSort(int[] arr, int low, int high) {
         if (low < high) {
             int pi = partition(arr, low, high);
             quickSort(arr, low, pi - 1);
             quickSort(arr, pi + 1, high);
         }
     }
     ```

---

Sorting algorithms are fundamental in computer science, providing the basis for many other algorithms. Each sorting algorithm has its strengths and is suitable for different types of data and requirements. Understanding these algorithms helps in choosing the right one for specific use cases.