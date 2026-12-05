## 01. Count Strongly Connected Components

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/strongly-connected-components-kosarajus-algo/1?_gl=1*ghdm5y*_up*MQ..*_gs*MQ..&gclid=Cj0KCQjwlYHBBhD9ARIsALRu09pbgqNAyqVxhcm8IAnjUTMlLJhIC1w5aC7xa3QAQYivF9iTVK4woaUaAsehEALw_wcB&gbraid=0AAAAAC9yBkCuY1XCOe54dwAzS3bpeogBG)

### Problem Description

**Task:** Given a directed graph with V vertices labeled from 0 to V - 1, represented by an adjacency list adj[][], find the number of strongly connected components (SCCs) in the graph.A strongly connected component is a maximal set of vertices in which every vertex is reachable from every other vertex in the same set.Examples:Input: adj[][] = [[1], [2], [0, 3], [4], [3, 5], []]Output: 3Explanation: The strongly connected components are: {0, 1, 2}, {3, 4} and {5}. Therefore, the total number of SCCs is 3.

#### Examples

##### Example 1

- **Input:**
```text
adj[][] = [[1], [2], [0]]Output: 1
```
- **Explanation:** All of the nodes are connected to each other. So, there's only one SCC.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V + E)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-05 21:51:56
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    int countSCC(vector<vector<int>>& adj) {
        // code here
        int n = (int)adj.size();
        vector<vector<int>>radj(n);
        
        
        for(int i =0;i<n;i++)
        {
            for(int v:adj[i])
            {
                radj[v].push_back(i);
            }
        }
        
        vector<int>topoSort;
        vector<int>vis(n,0);
        
        auto f = [&](int u,auto&& f)->void{
            
            vis[u] = 1;
            for(int v:adj[u])
            {
                if(!vis[v])
                {
                    vis[v] = 1;
                    f(v,f);
                }
            }
            topoSort.push_back(u);
        };
        
        for(int i =0;i<n;i++)
        {
            if(!vis[i])
            {
                f(i,f);
            }
        }
        reverse(topoSort.begin(),topoSort.end());
        
        
        vis.assign(n,0);
        
        auto f2 = [&](int u,auto&& f2)->void{
            
            vis[u] = 1;
            
            for(int v:radj[u])
            {
                if(!vis[v])
                {
                    vis[v] = 1;
                    f2(v,f2);
                }
            }
        };
        
        int ans = 0;
        for(auto i : topoSort)
        {
            if(!vis[i])
            {
                f2(i,f2);
                ans++;
            }
        }
        return ans;
    }
};
```

*Generated on: 12/5/2026, 9:52:18 PM*