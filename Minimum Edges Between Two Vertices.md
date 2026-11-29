## 01. Minimum Edges Between Two Vertices

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-number-of-edges-between-two-vertices/1?_gl=1*hj9xtg*_up*MQ..*_gs*MQ..&gclid=Cj0KCQjwlYHBBhD9ARIsALRu09pbgqNAyqVxhcm8IAnjUTMlLJhIC1w5aC7xa3QAQYivF9iTVK4woaUaAsehEALw_wcB&gbraid=0AAAAAC9yBkCuY1XCOe54dwAzS3bpeogBG)

### Problem Description

**Task:** Given an undirected graph represented by an adjacency list adj[][] and two vertices u and v, find the minimum number of edges in a path from vertex u to vertex v. If no path exists between the two vertices, return -1.Examples:Input: adj[][] = [[1], [0, 2], [1, 3], [2, 4, 5], [3, 5], [4, 3]], u = 2, v = 5Output: 2Explanation: The path between vertex 2 and vertex 5: 2 - > 3 - > 5, has 2 edges.Input: adj[][] = [[2, 3], [2], [1, 0], [0], [5], [4]], u = 1, v = 5Output: -1

#### Examples

##### Example 1

- **Explanation:** There is no path between the two vertices.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-11-29 23:02:52
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    int minEdges(vector<vector<int>> &adj, int u, int v) {
        // If the source and destination are the same
        if (u == v) return 0;

        int n = adj.size();
        vector<bool> visited(n, false);
        queue<pair<int, int>> q; // Stores {current_vertex, edge_count}

        q.push({u, 0});
        visited[u] = true;

        while (!q.empty()) {
            auto [curr, edges] = q.front();
            q.pop();

            // If we reached the destination vertex
            if (curr == v) {
                return edges;
            }

            // Traverse all adjacent vertices
            for (int neighbor : adj[curr]) {
                if (!visited[neighbor]) {
                    visited[neighbor] = true;
                    q.push({neighbor, edges + 1});
                }
            }
        }

        // If no path exists between u and v
        return -1;
    }
};
```

*Generated on: 11/29/2026, 11:03:20 PM*