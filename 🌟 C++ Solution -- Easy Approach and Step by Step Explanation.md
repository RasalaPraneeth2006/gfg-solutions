## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/is-it-a-tree/1?_gl=1*1qb4y5f*_up*MQ..*_gs*MQ..&gclid=Cj0KCQjwlYHBBhD9ARIsALRu09pbgqNAyqVxhcm8IAnjUTMlLJhIC1w5aC7xa3QAQYivF9iTVK4woaUaAsehEALw_wcB&gbraid=0AAAAAC9yBkCuY1XCOe54dwAzS3bpeogBG)

### Problem Description

**Task:** Given an undirected graph with V vertices numbered from 0 to V - 1 and an edge list edges[][], where each edge is represented as [u, v], indicating an edge between vertices u and v, check whether the graph is a tree.Return true if the graph is a tree; otherwise, return false.Note: The input graph can have self-loops and multiple edges.Examples:Input: V = 4, edges = [[0, 1], [0, 2], [1, 2], [2, 3]] Output: false

#### Examples

##### Example 1

- **Explanation:** The graph contains a cycle, therefore it is not a tree.

##### Example 2

- **Input:**
```text
V = 4, edges = [[0, 1], [1, 2], [2, 3]] Output: true
```
- **Explanation:** Every node is connected and the graph has no cycles, so it is a tree.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-17 21:36:04
- **Status:** Correct
- **Marks:** 4

```java
import java.util.*;

class Solution {
    public boolean isTree(int V, int[][] edges) {
        // A tree with V vertices must have exactly V - 1 edges
        if (edges.length != V - 1) {
            return false;
        }

        List<List<Integer>> adj = new ArrayList<>();
        for (int i = 0; i < V; i++) {
            adj.add(new ArrayList<>());
        }

        for (int[] edge : edges) {
            int u = edge[0];
            int v = edge[1];
            if (u == v) {
                return false; // Self-loop
            }
            adj.get(u).add(v);
            adj.get(v).add(u);
        }

        boolean[] visited = new boolean[V];
        if (hasCycle(0, -1, adj, visited)) {
            return false;
        }

        // Ensure all V vertices are connected in one component
        for (boolean seen : visited) {
            if (!seen) {
                return false;
            }
        }

        return true;
    }

    private boolean hasCycle(int node, int parent, List<List<Integer>> adj, boolean[] visited) {
        visited[node] = true;

        for (int neighbor : adj.get(node)) {
            if (!visited[neighbor]) {
                if (hasCycle(neighbor, node, adj, visited)) {
                    return true;
                }
            } else if (neighbor != parent) {
                return true;
            }
        }

        return false;
    }
}
```

*Generated on: 12/17/2026, 9:36:28 PM*