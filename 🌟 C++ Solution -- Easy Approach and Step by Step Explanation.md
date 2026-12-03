## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/m-coloring-problem-1587115620/1?_gl=1*1o4rjl9*_up*MQ..*_gs*MQ..&gclid=Cj0KCQjwlYHBBhD9ARIsALRu09pbgqNAyqVxhcm8IAnjUTMlLJhIC1w5aC7xa3QAQYivF9iTVK4woaUaAsehEALw_wcB&gbraid=0AAAAAC9yBkCuY1XCOe54dwAzS3bpeogBG)

### Problem Description

**Task:** Given an undirected graph consisting of V vertices numbered from 0 to V - 1, represented by an adjacency list adj[][], and an integer m, check whether the graph can be colored using at most m different colors such that no two adjacent vertices have the same color.Note: The graph may be connected or disconnected.Examples:Input: adj[][] = [[1, 3, 2], [0, 3], [3, 0], [1, 2, 0]], m = 3

#### Examples

##### Example 1

- **Output:**
```text
true
```
- **Explanation:** It is possible to color the given graph using 3 colors, for example, one of the possible ways vertices can be colored as follows:Vertex 0: Color 1 Vertex 1: Color 2 Vertex 2: Color 2 Vertex 3: Color 3

##### Example 2

- **Input:**
```text
adj[][] = [[1, 2], [0, 2], [0, 1]], m = 2
```
- **Output:**
```text
falseExplanation: It is not possible to color the given graph using only 2 colors because vertices 0, 1, and 2 form a triangle.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O( V  * m ^ V))
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-03 23:43:07
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    bool isSafe(int node, vector<vector<int>> &adj, vector<int> &color, int c) {
        for (int neigh : adj[node]) {
            if (color[neigh] == c) return false;
        }
        return true;
    }

    bool solve(int node, vector<vector<int>> &adj, int m, vector<int> &color) {
        if (node == (int)adj.size()) return true;
        for (int c = 1; c <= m; c++) {
            if (isSafe(node, adj, color, c)) {
                color[node] = c;
                if (solve(node + 1, adj, m, color)) return true;
                color[node] = 0;
            }
        }
        return false;
    }

    bool graphColoring(vector<vector<int>> &adj, int m) {
        int V = adj.size();
        vector<int> color(V, 0);
        return solve(0, adj, m, color);
    }
};
```

*Generated on: 12/3/2026, 11:43:29 PM*