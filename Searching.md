### [Algorithms: Searching](./Programming-Fundamentals/Algorithms/Searching)

Searching algorithms are used to retrieve information stored within some data structure. These algorithms are fundamental for efficient data retrieval.

#### Types of Searching Algorithms

1. **Linear Search**
   - **Definition**: Sequentially checks each element of the list until the target value is found or the list ends.
   - **Time Complexity**: O(n)
   - **Example**:
     ```java
     int linearSearch(int[] arr, int key) {
         for (int i = 0; i < arr.length; i++) {
             if (arr[i] == key) {
                 return i;
             }
         }
         return -1;
     }
     ```

2. **Binary Search**
   - **Definition**: Efficiently searches a sorted list by repeatedly dividing the search interval in half.
   - **Time Complexity**: O(log n)
   - **Example**:
     ```java
     int binarySearch(int[] arr, int key) {
         int left = 0, right = arr.length - 1;
         while (left <= right) {
             int mid = left + (right - left) / 2;
             if (arr[mid] == key) return mid;
             if (arr[mid] < key) left = mid + 1;
             else right = mid - 1;
         }
         return -1;
     }
     ```

3. **Interpolation Search**
   - **Definition**: An improvement over binary search for uniformly distributed data, estimating the position of the target based on its value.
   - **Time Complexity**: O(log log n) for uniformly distributed data
   - **Example**:
     ```java
     int interpolationSearch(int[] arr, int key) {
         int low = 0, high = arr.length - 1;
         while (low <= high && key >= arr[low] && key <= arr[high]) {
             if (low == high) {
                 if (arr[low] == key) return low;
                 return -1;
             }
             int pos = low + (((key - arr[low]) * (high - low)) / (arr[high] - arr[low]));
             if (arr[pos] == key) return pos;
             if (arr[pos] < key) low = pos + 1;
             else high = pos - 1;
         }
         return -1;
     }
     ```

4. **Jump Search**
   - **Definition**: Searches a sorted array by jumping ahead by fixed steps and performing a linear search within the block where the target might be.
   - **Time Complexity**: O(√n)
   - **Example**:
     ```java
     int jumpSearch(int[] arr, int key) {
         int n = arr.length;
         int step = (int) Math.floor(Math.sqrt(n));
         int prev = 0;
         while (arr[Math.min(step, n) - 1] < key) {
             prev = step;
             step += (int) Math.floor(Math.sqrt(n));
             if (prev >= n) return -1;
         }
         for (int i = prev; i < Math.min(step, n); i++) {
             if (arr[i] == key) return i;
         }
         return -1;
     }
     ```

5. **Exponential Search**
   - **Definition**: Efficiently searches for a range where the target lies by repeatedly doubling the index, then performing a binary search within that range.
   - **Time Complexity**: O(log n)
   - **Example**:
     ```java
     int exponentialSearch(int[] arr, int key) {
         if (arr[0] == key) return 0;
         int i = 1;
         while (i < arr.length && arr[i] <= key) i = i * 2;
         return binarySearch(arr, key, i / 2, Math.min(i, arr.length - 1));
     }

     int binarySearch(int[] arr, int key, int left, int right) {
         while (left <= right) {
             int mid = left + (right - left) / 2;
             if (arr[mid] == key) return mid;
             if (arr[mid] < key) left = mid + 1;
             else right = mid - 1;
         }
         return -1;
     }
     ```

---

Searching algorithms are essential for quickly retrieving information from data structures. Each algorithm has its strengths and is suited to different types of data and search requirements. Understanding these algorithms helps in selecting the appropriate one for specific use cases.