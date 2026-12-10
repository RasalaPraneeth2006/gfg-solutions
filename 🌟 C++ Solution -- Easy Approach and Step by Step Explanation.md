## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/shortest-cycle/1?_gl=1*1kaxvf4*_up*MQ..*_gs*MQ..&gclid=Cj0KCQjwlYHBBhD9ARIsALRu09pbgqNAyqVxhcm8IAnjUTMlLJhIC1w5aC7xa3QAQYivF9iTVK4woaUaAsehEALw_wcB&gbraid=0AAAAAC9yBkCuY1XCOe54dwAzS3bpeogBG)

### Problem Description

**Task:** Given an undirected graph with V vertices numbered from 0 to V-1, represented by a 2D adjacency list adj[][], where adj[i] contains all vertices adjacent to vertex i.Find the length of the shortest cycle in the graph. If the graph does not contain any cycle, return -1. Note: A cycle is a path that starts and ends at the same vertex without repeating any edge or vertex (except the start/end vertex). The shortest cycle is the one with the minimum number of edges.Examples:Input: adj[][] = [[5, 6], [5, 6, 4], [6, 3], [2, 4], [3, 1], [0, 1], [0, 1, 2]]Output: 4

#### Examples

##### Example 1

- **Explanation:** Possible cycles include:1 - > 2 - > 6 - > 1 (length = 3)1 - > 2 - > 3 - > 4 - > 1 (length = 4)0 - > 5 - > 1 - > 6 - > 0 (length = 4)The smallest one is 1 - > 2 - > 6 - > 1, with length 3.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V  * (V + E))
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-10 22:14:15
- **Status:** Correct
- **Marks:** 8

```cpp
class Solution {
  public:
    int shortCycle(vector<vector<int>>& adj) {
        int n = adj.size(), ans = INT_MAX;
        for (int s = 0; s < n; s++) {
            vector<int> dist(n, -1), par(n, -1);
            queue<int> q;
            dist[s] = 0;
            q.push(s);
            while (!q.empty()) {
                int u = q.front();
                q.pop();
                for (int v : adj[u]) {
                    if (dist[v] == -1) {
                        dist[v] = dist[u] + 1;
                        par[v] = u;
                        q.push(v);
                    } else if (par[u] != v) {
                        ans = min(ans, dist[u] + dist[v] + 1);
                    }
                }
            }
        }
        return ans == INT_MAX ? -1 : ans;
    }
};
```

*Generated on: 12/10/2026, 10:14:48 PM*