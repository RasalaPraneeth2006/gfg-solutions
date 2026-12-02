## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/bipartite-graph/1?_gl=1*14wt02e*_up*MQ..*_gs*MQ..&gclid=Cj0KCQjwlYHBBhD9ARIsALRu09pbgqNAyqVxhcm8IAnjUTMlLJhIC1w5aC7xa3QAQYivF9iTVK4woaUaAsehEALw_wcB&gbraid=0AAAAAC9yBkCuY1XCOe54dwAzS3bpeogBG)

### Problem Description

**Task:** Given an undirected graph represented by an adjacency list adj[][], check whether the graph is bipartite or not.A bipartite graph is a graph whose vertices can be colored using two colors such that no two adjacent vertices have the same color. Equivalently, the vertices can be divided into two disjoint sets such that:Every edge connects a vertex from one set to a vertex in the other set.No edge connects two vertices within the same set.Examples:Input: adj[][] = [[1], [0, 2], [1]]

#### Examples

##### Example 1

- **Output:**
```text
true
```
- **Explanation:** The vertices can be colored using two colors such that every pair of adjacent vertices has different colors.Input: adj[][] = [[3, 2], [2], [0, 1, 3], [0, 2]]Output: false Explanation: The vertices form a triangle, so it is not possible to color them using two colors without two adjacent vertices having the same color.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-02 22:59:19
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    enum Color { Red, Blue };
    bool isBipartite(vector<vector<int>> &adj) {
      // code here
      int V = adj.size();

      // node, color (0, 1)
      queue<pair<int, Color>> q;
      q.push({0, Color::Red});

      vector<pair<bool, Color>> vis(V, {false, Color::Red});

      while (!q.empty()) {
        int size = q.size();
        for (int i = 0; i < size; i++) {
          auto [node, color] = q.front();
          q.pop();

          vis[node] = {true, color};

          for (int edge : adj[node]) {
            auto [visited, next_color] = vis[edge];
            if (visited) {
              if (color == next_color)
                return false;
            } else {
              next_color = (color == Color::Red ? Color::Blue : Color::Red);
              q.push({edge, next_color});
            }
          }
        }
      }

      return true;
    }
};
```

*Generated on: 12/2/2026, 10:59:48 PM*