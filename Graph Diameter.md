## 01. Graph Diameter

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/diameter-of-a-graph/1?_gl=1*bqanxh*_up*MQ..*_gs*MQ..&gclid=Cj0KCQjwlYHBBhD9ARIsALRu09pbgqNAyqVxhcm8IAnjUTMlLJhIC1w5aC7xa3QAQYivF9iTVK4woaUaAsehEALw_wcB&gbraid=0AAAAAC9yBkCuY1XCOe54dwAzS3bpeogBG)

### Problem Description

**Task:** Given an undirected connected graph with V vertices numbered from 0 to V - 1, represented as an adjacency list adj[][], where adj[u] contains all vertices directly connected to vertex u.Find the diameter of the graph. Diameter of a graph is the number of edges in the longest path between any two vertices in the graph.Note: The graph does not contain any cycles.Examples:Input: adj[][] = [[1, 4], [0, 3, 2], [1, 5], [1], [0], [2]] Output: 4

#### Examples

##### Example 1

- **Explanation:** The longest path in the graph is from vertices 4 to vertices 5 (4 - > 0 - > 1 - > 2 - > 5).Input: adj[][] = [[2, 4, 3], [3, 6], [0], [0, 1, 5], [0], [3], [1]] Output: 4Explanation: The longest path in the graph is from vertices 2 to vertices 6 (2 - > 0 - > 3 - > 1 - > 6).

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-11 23:20:14
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  private:
    pair<int, int> bfs(int node, vector<vector<int>> &adj) {
      int n = adj.size();
      int lastEndNode = 0;
      int distance = 0;
      vector<bool> visited(n, false);
      queue<pair<int, int>> q;
      q.push({node, 0});
      visited[node] = true;

      while (!q.empty()) {
        auto it = q.front();
        q.pop();
        int v = it.first, steps = it.second;
        lastEndNode = v;
        distance = steps;
        for (int &adjNode : adj[v]) {
          if (!visited[adjNode]) {
            visited[adjNode] = true;
            q.push({adjNode, steps + 1});
          }
        }
      }
      return {lastEndNode, distance};
    }

  public:
    int diameter(vector<vector<int>> &adj) {
      // Code here
      int lastEndNode = bfs(0, adj).first;
      return bfs(lastEndNode, adj).second;
    }
};
```

*Generated on: 12/11/2026, 11:20:32 PM*