## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/shortest-path-in-weighted-undirected-graph/1?_gl=1*p5tz8u*_up*MQ..*_gs*MQ..&gclid=Cj0KCQjwlYHBBhD9ARIsALRu09pbgqNAyqVxhcm8IAnjUTMlLJhIC1w5aC7xa3QAQYivF9iTVK4woaUaAsehEALw_wcB&gbraid=0AAAAAC9yBkCuY1XCOe54dwAzS3bpeogBG)

### Problem Description

**Task:** Given an undirected weighted graph with V vertices numbered from 1 to V, represented by an adjacency list adj[][][], where adj[u] contains pairs [v, w] representing an undirected edge between vertices u and v with weight w.You are also given two vertices src and dest. Find the shortest path from src to dest.If multiple shortest paths exist with the same total weight, return the one whose sequence of vertices is lexicographically smallest.If no path exists between src and dest, return {-1}.Note: The graph contains only positive-weighted edges, and the adjacency list follows 1-based indexing.Examples:Input: adj[][][] = [[[2, 2], [4, 1]], [[1, 2], [5, 5], [3, 4]], [[2, 4], [4, 3], [5, 1]], [[1, 1], [3, 3]], [[2, 5], [3, 1]]], src = 1, dest = 5Output: [1, 4, 3, 5]

#### Examples

##### Example 1

- **Explanation:** Since there is no path between vertices 1 and 5, so return [-1].

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O((V + E) log V)
- **Expected Auxiliary Space Complexity:** O(V + E)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-18 23:01:46
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    vector<int> shortestPath(vector<vector<vector<int>>> &adj, int src, int dest) {
        int V = adj.size();
        const long long INF = 1e18;
        vector<long long> dist(V + 1, INF);

        // Min-heap storing {distance_to_dest, vertex}
        priority_queue<pair<long long, int>,
                       vector<pair<long long, int>>,
                       greater<pair<long long, int>>> pq;

        dist[dest] = 0;
        pq.push({0, dest});

        // 1. Reverse Dijkstra from dest
        while (!pq.empty()) {
            auto [d, u] = pq.top();
            pq.pop();

            if (d > dist[u]) continue;

            for (const auto &edge : adj[u - 1]) {
                int v = edge[0];
                int w = edge[1];
                if (d + w < dist[v]) {
                    dist[v] = d + w;
                    pq.push({dist[v], v});
                }
            }
        }

        if (dist[src] == INF) return {-1};

        // 2. Greedily walk from src to dest picking the smallest valid neighbor
        vector<int> path;
        int curr = src;
        path.push_back(curr);

        while (curr != dest) {
            int bestNext = INT_MAX;
            for (const auto &edge : adj[curr - 1]) {
                int v = edge[0];
                int w = edge[1];
                if (dist[v] != INF && w + dist[v] == dist[curr]) {
                    bestNext = min(bestNext, v);
                }
            }
            curr = bestNext;
            path.push_back(curr);
        }

        return path;
    }
};
```

*Generated on: 12/18/2026, 11:02:09 PM*