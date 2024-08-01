### [Data Structures: Graphs](./Programming-Fundamentals/Data-Structures/Graphs)

#### Definition

A graph is a collection of nodes (vertices) connected by edges. Graphs can be used to represent various real-world systems such as networks, social connections, and more.

#### Characteristics

1. **Vertices (Nodes)**: Fundamental units of a graph.
2. **Edges (Links)**: Connections between the vertices.
3. **Directed Graph**: Edges have a direction.
4. **Undirected Graph**: Edges do not have a direction.
5. **Weighted Graph**: Edges have weights representing costs or distances.
6. **Unweighted Graph**: Edges do not have weights.

#### Types of Graphs

1. **Simple Graph**: No loops or multiple edges.
2. **Multigraph**: Multiple edges between the same vertices.
3. **Complete Graph**: Every pair of vertices is connected by an edge.
4. **Connected Graph**: There is a path between every pair of vertices.
5. **Disconnected Graph**: Not all vertices are connected.

#### Graph Representation

1. **Adjacency Matrix**:
   - **Definition**: A 2D array where the element at row `i` and column `j` is 1 if there is an edge from vertex `i` to vertex `j`.
   - **Example**:
     ```java
     int[][] adjMatrix = {
         {0, 1, 0},
         {1, 0, 1},
         {0, 1, 0}
     };
     ```

2. **Adjacency List**:
   - **Definition**: An array of lists where each list contains the vertices adjacent to the vertex at that index.
   - **Example**:
     ```java
     List<List<Integer>> adjList = new ArrayList<>();
     for (int i = 0; i < numVertices; i++) {
         adjList.add(new ArrayList<>());
     }
     adjList.get(0).add(1);
     adjList.get(1).add(0);
     adjList.get(1).add(2);
     adjList.get(2).add(1);
     ```

#### Graph Traversal

1. **Depth-First Search (DFS)**:
   - **Definition**: Traverses as far as possible along each branch before backtracking.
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
     ```

2. **Breadth-First Search (BFS)**:
   - **Definition**: Traverses all neighbors at the present depth level before moving on to nodes at the next depth level.
   - **Example**:
     ```java
     void BFS(int s) {
         boolean[] visited = new boolean[numVertices];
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

1. **Social Networks**: Representing connections between people.
2. **Computer Networks**: Modeling data flow between computers.
3. **Pathfinding Algorithms**: Finding the shortest path, such as in GPS systems.
4. **Scheduling**: Task scheduling and dependency resolution.

---

Graphs are powerful data structures that can model complex relationships and processes. They are essential in computer science for representing and solving problems in various domains such as networking, data organization, and optimization problems.