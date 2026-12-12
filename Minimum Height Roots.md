## 01. Minimum Height Roots

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-height-roots/1?_gl=1*1juyob3*_up*MQ..*_gs*MQ..&gclid=Cj0KCQjwlYHBBhD9ARIsALRu09pbgqNAyqVxhcm8IAnjUTMlLJhIC1w5aC7xa3QAQYivF9iTVK4woaUaAsehEALw_wcB&gbraid=0AAAAAC9yBkCuY1XCOe54dwAzS3bpeogBG)

### Problem Description

**Task:** Given an undirected graph with tree characteristics, consisting of V vertices numbered from 0 to V-1, represented by an adjacency list adj[][], where adj[u] contains all vertices connected to vertex u.Any vertex can be chosen as the root of the tree. Find all the vertices that, when chosen as the root, result in the minimum possible height of the tree.Note: The height of a rooted tree is defined as the maximum number of edges on the path from the root to any leaf node. Return the resulting vertices in any order.Examples: Input: adj[][] = [[2], [2], [0, 1, 3], [2, 4], [3]] Output: [2, 3]

#### Examples

##### Example 1

- **Explanation:** Only vertex 0 as root gives the minimum possible height, which is 1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (2)

#### Solution 1 (C++)

- **Submitted:** 2026-12-12 23:00:17
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    vector<int> minHeightRoot(vector<vector<int>>& adj) {
        // Code here
        int n = adj.size();
        int count = n;
        vector<int>edg(n);
        vector<int>ans;
        queue<int>q;
        if(n==1)return {0};
        
        for(int i=0;i<n;i++){
            if(adj[i].size()==1)q.push(i);
            edg[i] = adj[i].size();
        }
        
        while(count>2){
            
            int size = q.size();
            while(size--){
            
                int node = q.front();
                q.pop();
                count--;
            
                for(int i=0;i<adj[node].size();i++){
                    int v = adj[node][i];
                    edg[v]--;
                    if(edg[v]==1) q.push(v);
                }
            }
        }
        
        while(!q.empty()){
            ans.push_back(q.front());
            q.pop();
        }
        
        return ans;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2026-03-25 00:23:55
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    vector<int> minHeightRoot(int V, vector<vector<int>>& edges) {
        // Code here
        if(V==1){
            return {0};
        }
        
        vector<vector<int>> adj(V);
        vector<int> degree(V, 0);
        
        
        for (auto &it : edges) {
            int u=it[0];
            int v=it[1];
            
            adj[u].push_back(v);
            adj[v].push_back(u);
            degree[u]++;
            degree[v]++;
        }
        
        queue<int> q;
        
        for(int i=0; i<V;i++){
            if(degree[i]==1){
                q.push(i);
            }
        }
        
        int rem=V;
        
    
        while(rem > 2){
            int size=q.size();
            rem-=size;
            
            while(size--){
                int node=q.front();
                q.pop();
                
                for(auto &it : adj[node]){
                    degree[it]--;
                    
                    if(degree[it]==1){
                        q.push(it);
                    }
                }
            }
        }
        
        
        vector<int> ans;
        
        while(!q.empty()){
            ans.push_back(q.front());
            q.pop();
        }
        
        return ans;
    }
};
```

*Generated on: 12/12/2026, 11:00:34 PM*