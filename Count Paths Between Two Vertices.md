## 01. Count Paths Between Two Vertices

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/possible-paths-between-2-vertices-1587115620/1?_gl=1*e5n7pz*_up*MQ..*_gs*MQ..&gclid=Cj0KCQjwlYHBBhD9ARIsALRu09pbgqNAyqVxhcm8IAnjUTMlLJhIC1w5aC7xa3QAQYivF9iTVK4woaUaAsehEALw_wcB&gbraid=0AAAAAC9yBkCuY1XCOe54dwAzS3bpeogBG)

### Problem Description

**Task:** Given a Directed Acyclic Graph (DAG) with V vertices numbered from 0 to V - 1, represented by an adjacency list adj[][], where adj[i] contains all vertices reachable from vertex i through a directed edge. You are also given two vertices u and v, count the total number of distinct paths from vertex u to vertex v. If no path exists between vertex u and vertex v, return 0.Note: Since the number of distinct paths can be very large, return modulo 10⁹ + 7.Examples:Input: adj[][] = [[1, 2, 4], [3, 4], [4], [2], []], u = 0, v = 4Output: 4

#### Examples

##### Example 1

- **Explanation:** There are 4 paths from 0 to 4. 0 - > 4 0 - > 1 - > 4 0 - > 2 - > 4 0 - > 1 - > 3 - > 2 - > 4.

##### Example 2

- **Input:**
```text
adj[][] = [[1, 3], [2, 3], [3], []], u = 0, v = 3Output: 3 There are 3 paths from 0 to 3. 0 - > 3 0 - > 1 - > 3 0 - > 1 - > 2 - > 3.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V + E)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-11-30 21:40:02
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    int countPaths(vector<vector<int>> &adj, int u, int v) {
        // code here
        
        int n = adj.size();
        int ans = 0;
        vector<int> indegree(n, 0);
        
        for (int i = 0; i < n; i++) {
            for (int child : adj[i]) {
                indegree[child]++;
            }
        }
        
        queue<int> q;
        
        for (int i = 0; i < n; ++i) {
            if (indegree[i] == 0) {
                q.push(i);
            }
        }
        
        vector<int> dp(n, 0);
        // dp[i] = how many path has to reach any index to i
        dp[u] = 1;
        int MOD = 1e9 + 7;
        
        
        while (!q.empty()) {
            
            int node = q.front();
            q.pop();
            
            
            for (int& child : adj[node]) {
                
                dp[child] = (dp[child] + dp[node]) %  MOD;
                
                indegree[child]--;
                
                if (indegree[child] == 0) {
                    q.push(child);
                }
                
            }
        }
        
        return dp[v];
    }
};
```

*Generated on: 11/30/2026, 9:40:29 PM*