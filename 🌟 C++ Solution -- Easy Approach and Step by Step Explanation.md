## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-weight-cycle/1)

### Problem Description

**Task:** Given an undirected and weighted graph represented by an adjacency list adj[][][], where adj[u] contains pairs [v, w] representing an edge between vertices u and v with weight w.Find the minimum weight cycle in the graph and return its total weight.Note: The graph is guaranteed to contain at least one cycle.Examples:Input: adj[][][] = [[[1, 2], [4, 3]], [[0, 2], [2, 2], [3, 1], [4, 1]], [[1, 2], [3, 4]], [[1, 1], [2, 4]], [[1, 1], [0, 3]]]Output: 6

#### Examples

##### Example 1

- **Output:**
```text
5
```
- **Explanation:** Minimum-weighted cycle is 1 - > 3 - > 4 - > 1 with a total weight of 5(1 + 2 + 2).

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(E * (V + E) log V)
- **Expected Auxiliary Space Complexity:** O(V + E)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-09 20:40:11
- **Status:** Correct
- **Marks:** 8

```cpp
class Solution {
  public:
    int findMinCycle(vector<vector<vector<int>>>& adj) {
        int n = adj.size();
        const long long INF = LLONG_MAX / 4;
        long long ans = INF;

        for (int u = 0; u < n; u++) {
            for (int i = 0; i < (int)adj[u].size(); i++) {
                int v = adj[u][i][0];
                int w = adj[u][i][1];

                if (v < u) continue;          // each undirected edge handled once
                if (v == u) {                 // self-loop is itself a cycle
                    ans = min(ans, (long long)w);
                    continue;
                }

                // Dijkstra from u to v, ignoring this particular edge (index i at u)
                vector<long long> dist(n, INF);
                priority_queue<pair<long long,int>,
                               vector<pair<long long,int>>,
                               greater<pair<long long,int>>> pq;
                dist[u] = 0;
                pq.push({0, u});

                while (!pq.empty()) {
                    auto [d, x] = pq.top();
                    pq.pop();
                    if (d > dist[x]) continue;
                    if (d + w >= ans) break;  // can't improve the answer
                    if (x == v) {
                        ans = min(ans, d + w);
                        break;
                    }
                    for (int j = 0; j < (int)adj[x].size(); j++) {
                        if (x == u && j == i) continue;   // skip the removed edge
                        int y = adj[x][j][0];
                        int wt = adj[x][j][1];
                        if (dist[y] > d + wt) {
                            dist[y] = d + wt;
                            pq.push({dist[y], y});
                        }
                    }
                }
            }
        }
        return (int)ans;
    }
};
```

*Generated on: 12/9/2026, 8:40:37 PM*