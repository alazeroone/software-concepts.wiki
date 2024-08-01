### [Algorithms: Dynamic Programming](./Programming-Fundamentals/Algorithms/Dynamic-Programming)

Dynamic programming is an optimization technique used to solve complex problems by breaking them down into simpler subproblems. It stores the results of subproblems to avoid redundant computations, making algorithms more efficient.

#### Key Concepts

1. **Overlapping Subproblems**: Problems can be broken down into smaller, overlapping subproblems.
2. **Optimal Substructure**: An optimal solution can be constructed from optimal solutions of its subproblems.

#### Types of Dynamic Programming

1. **Top-Down Approach (Memoization)**:
   - **Definition**: Solves the problem by breaking it down into smaller subproblems and storing their results to avoid redundant computations.
   - **Example**:
     ```java
     int fib(int n, int[] memo) {
         if (n <= 1) return n;
         if (memo[n] == 0) {
             memo[n] = fib(n - 1, memo) + fib(n - 2, memo);
         }
         return memo[n];
     }
     ```

2. **Bottom-Up Approach (Tabulation)**:
   - **Definition**: Solves the problem by solving all related subproblems first, typically using an iterative approach, and storing their results.
   - **Example**:
     ```java
     int fib(int n) {
         if (n <= 1) return n;
         int[] dp = new int[n + 1];
         dp[0] = 0;
         dp[1] = 1;
         for (int i = 2; i <= n; i++) {
             dp[i] = dp[i - 1] + dp[i - 2];
         }
         return dp[n];
     }
     ```

#### Common Dynamic Programming Problems

1. **Fibonacci Sequence**:
   - **Problem**: Compute the nth Fibonacci number.
   - **Solution**: Use memoization or tabulation to store previously computed values.

2. **Knapsack Problem**:
   - **Problem**: Given weights and values of items, determine the maximum value that can be obtained with a given weight capacity.
   - **Solution**: Use a 2D array to store the maximum value for each subproblem.

   ```java
   int knapsack(int W, int[] wt, int[] val, int n) {
       int[][] dp = new int[n + 1][W + 1];
       for (int i = 0; i <= n; i++) {
           for (int w = 0; w <= W; w++) {
               if (i == 0 || w == 0)
                   dp[i][w] = 0;
               else if (wt[i - 1] <= w)
                   dp[i][w] = Math.max(val[i - 1] + dp[i - 1][w - wt[i - 1]], dp[i - 1][w]);
               else
                   dp[i][w] = dp[i - 1][w];
           }
       }
       return dp[n][W];
   }
   ```

3. **Longest Common Subsequence**:
   - **Problem**: Find the length of the longest subsequence present in both sequences.
   - **Solution**: Use a 2D array to store the length of the longest common subsequence for each pair of prefixes.

   ```java
   int lcs(char[] X, char[] Y, int m, int n) {
       int[][] dp = new int[m + 1][n + 1];
       for (int i = 0; i <= m; i++) {
           for (int j = 0; j <= n; j++) {
               if (i == 0 || j == 0)
                   dp[i][j] = 0;
               else if (X[i - 1] == Y[j - 1])
                   dp[i][j] = dp[i - 1][j - 1] + 1;
               else
                   dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1]);
           }
       }
       return dp[m][n];
   }
   ```

---

Dynamic programming is a powerful technique used to solve complex problems efficiently by breaking them down into simpler subproblems and storing the results to avoid redundant computations. It is widely used in various optimization problems across different domains.