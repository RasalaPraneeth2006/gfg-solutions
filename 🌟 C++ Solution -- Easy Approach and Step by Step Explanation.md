## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/ancestor-nodes-in-dag/1?_gl=1*4juz9m*_up*MQ..*_gs*MQ..&gclid=Cj0KCQjwlYHBBhD9ARIsALRu09pbgqNAyqVxhcm8IAnjUTMlLJhIC1w5aC7xa3QAQYivF9iTVK4woaUaAsehEALw_wcB&gbraid=0AAAAAC9yBkCuY1XCOe54dwAzS3bpeogBG)

### Problem Description

**Task:** Given a Directed Acyclic Graph (DAG) with V vertices numbered from 0 to V - 1, represented as an adjacency list adj[][], where adj[u] contains all vertices directly reachable from vertex u.Return a 2D array containing all ancestors of each vertex, sorted in ascending order.A vertex u is considered an ancestor of vertex v if there exists a directed path from u to v in the graph.Examples:Input: adj[][] = [[4], [2], [], [], [1, 3]]Output: [[], [0, 4], [0, 1, 4], [0, 4], [0]]

#### Examples

##### Example 1

- **Explanation:** There is no ancestor of 0. Ancestors of 1 are 0, 4. Ancestors of 2 are 0, 1, 4. Ancestors of 3 are 0, 4. Ancestors of 4 is 0.

##### Example 2

- **Input:**
```text
adj[][] = [[1, 2], [2], [3], []]Output: [[], [0], [0, 1], [0, 1, 2]] There is no ancestor of 0. Ancestors of 1 is 0. Ancestors of 2 are 0, 1. Ancestors of 3 are 0, 1, 2.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V * (V + E))
- **Expected Auxiliary Space Complexity:** O(V^2)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-06 22:13:16
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public ArrayList<ArrayList<Integer>> findAncestors(
        ArrayList<ArrayList<Integer>> adj) {
        // Code here
        int v = adj.size();
        ArrayList<ArrayList<Integer>> ans = new ArrayList<>(v);
        for(int i = 0; i < v; i++){
            ans.add(new ArrayList<>());
        }
        for(int src = 0; src < v; src++){
            boolean[] visited = new boolean[v];
            dfs(src, src, adj, visited, ans);
        }
        return ans;
    }
    private void dfs(int src, int curr, ArrayList<ArrayList<Integer>> adj, boolean[] visited, ArrayList<ArrayList<Integer>> ans){
        for(int nxt : adj.get(curr)){
            if(!visited[nxt]){
                visited[nxt] = true;
                ans.get(nxt).add(src);
                dfs(src, nxt, adj, visited, ans);
            }
        }
    }
}
```

*Generated on: 12/6/2026, 10:13:48 PM*