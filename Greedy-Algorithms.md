### [Algorithms: Greedy Algorithms](./Programming-Fundamentals/Algorithms/Greedy-Algorithms)

Greedy algorithms build up a solution piece by piece, always choosing the next piece that offers the most immediate benefit. These algorithms do not always produce the optimal solution but are often used because of their simplicity and efficiency.

#### Key Concepts

1. **Greedy Choice Property**: A global optimum can be reached by selecting the local optimum at each step.
2. **Optimal Substructure**: An optimal solution to the problem contains optimal solutions to the subproblems.

#### Common Greedy Algorithms

1. **Activity Selection Problem**:
   - **Problem**: Given a set of activities with start and end times, select the maximum number of activities that can be performed without overlapping.
   - **Solution**: Sort activities by finish time, then select the earliest finishing activity that is compatible with the previously selected activities.
   - **Example**:
     ```java
     void printMaxActivities(int[] start, int[] finish, int n) {
         int i = 0;
         System.out.print("Selected activities: " + i + " ");
         for (int j = 1; j < n; j++) {
             if (start[j] >= finish[i]) {
                 System.out.print(j + " ");
                 i = j;
             }
         }
     }
     ```

2. **Fractional Knapsack Problem**:
   - **Problem**: Given weights and values of items, determine the maximum value that can be put in a knapsack of capacity W.
   - **Solution**: Compute the value-to-weight ratio for each item, sort items by this ratio, and add as much of each item as possible to the knapsack.
   - **Example**:
     ```java
     class Item {
         int value, weight;
         Item(int value, int weight) { this.value = value; this.weight = weight; }
     }

     double fractionalKnapsack(int W, Item[] items, int n) {
         Arrays.sort(items, (a, b) -> (b.value / b.weight) - (a.value / a.weight));
         double totalValue = 0.0;
         for (Item item : items) {
             if (item.weight <= W) {
                 W -= item.weight;
                 totalValue += item.value;
             } else {
                 totalValue += item.value * ((double) W / item.weight);
                 break;
             }
         }
         return totalValue;
     }
     ```

3. **Huffman Coding**:
   - **Problem**: Given a set of characters and their frequencies, find an optimal way to encode the characters to minimize the total encoded message length.
   - **Solution**: Build a priority queue of characters, extract the two smallest frequencies, and combine them into a new node with a frequency equal to the sum of the two. Repeat until only one node remains.
   - **Example**:
     ```java
     class HuffmanNode {
         int frequency;
         char character;
         HuffmanNode left, right;
     }

     HuffmanNode buildHuffmanTree(char[] charArray, int[] charFreq, int n) {
         PriorityQueue<HuffmanNode> queue = new PriorityQueue<>(n, (a, b) -> a.frequency - b.frequency);
         for (int i = 0; i < n; i++) {
             HuffmanNode node = new HuffmanNode();
             node.character = charArray[i];
             node.frequency = charFreq[i];
             node.left = node.right = null;
             queue.add(node);
         }
         while (queue.size() > 1) {
             HuffmanNode x = queue.poll();
             HuffmanNode y = queue.poll();
             HuffmanNode f = new HuffmanNode();
             f.frequency = x.frequency + y.frequency;
             f.left = x;
             f.right = y;
             queue.add(f);
         }
         return queue.poll();
     }
     ```

#### Applications

1. **Shortest Path Problems**: Dijkstra's algorithm for finding the shortest path in a weighted graph.
2. **Minimum Spanning Trees**: Kruskal's and Prim's algorithms for finding the minimum spanning tree in a graph.
3. **Job Scheduling**: Scheduling jobs on a single machine to minimize total completion time.

---

Greedy algorithms are widely used for their simplicity and efficiency in solving optimization problems. Although they do not always produce the optimal solution, they are useful for problems where a locally optimal choice leads to a globally optimal solution.