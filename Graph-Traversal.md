### [Algorithms: Graph Traversal](./Programming-Fundamentals/Algorithms/Graph-Traversal)

Graph traversal algorithms are used to visit all the nodes in a graph, making sure that each node is visited once. These algorithms are essential for various graph-related problems.

#### Types of Graph Traversal Algorithms

1. **Depth-First Search (DFS)**
   - **Definition**: Explores as far as possible along each branch before backtracking.
   - **Time Complexity**: O(V + E) where V is the number of vertices and E is the number of edges.
   - **Example**:
     ```java
     void DFS(int v, boolean[] visited) {
         visited[v] = true;
         System.out.print(v + " ");
         for (int n : adjList.get(v)) {
             if (!visited[n]) {
                 DFS(n, visited);
             }
         }
     }

     void DFSUtil(int v) {
         boolean[] visited = new boolean[adjList.size()];
         DFS(v, visited);
     }
     ```

2. **Breadth-First Search (BFS)**
   - **Definition**: Explores all the nodes at the present depth level before moving on to nodes at the next depth level.
   - **Time Complexity**: O(V + E)
   - **Example**:
     ```java
     void BFS(int s) {
         boolean[] visited = new boolean[adjList.size()];
         LinkedList<Integer> queue = new LinkedList<>();
         visited[s] = true;
         queue.add(s);
         while (queue.size() != 0) {
             s = queue.poll();
             System.out.print(s + " ");
             for (int n : adjList.get(s)) {
                 if (!visited[n]) {
                     visited[n] = true;
                     queue.add(n);
                 }
             }
         }
     }
     ```

#### Applications

1. **DFS Applications**:
   - **Cycle Detection**: Detect cycles in a graph.
   - **Path Finding**: Find paths from a source to a destination.
   - **Topological Sorting**: Order tasks based on dependencies.

2. **BFS Applications**:
   - **Shortest Path**: Find the shortest path in an unweighted graph.
   - **Level Order Traversal**: Traverse trees or graphs level by level.
   - **Connectivity**: Check if a graph is connected.

---

Graph traversal algorithms are fundamental for exploring and analyzing graph structures. DFS and BFS each have their unique advantages and are chosen based on the specific requirements of the problem at hand.