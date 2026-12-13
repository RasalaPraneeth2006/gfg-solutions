## 01. Longest Cycle in Special Graph

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/length-of-longest-cycle-in-a-graph/1?_gl=1*1lkh3ud*_up*MQ..*_gs*MQ..&gclid=Cj0KCQjwlYHBBhD9ARIsALRu09pbgqNAyqVxhcm8IAnjUTMlLJhIC1w5aC7xa3QAQYivF9iTVK4woaUaAsehEALw_wcB&gbraid=0AAAAAC9yBkCuY1XCOe54dwAzS3bpeogBG)

### Problem Description

**Task:** Given a directed special graph where each vertex has at most one outgoing edge, find the length of the longest cycle in the graph. The graph is given as adjacency list adj[][].Return -1 if the graph contains no cycle.Examples:Input: adj[][] = [[5], [0], [4], [1], [6], [6], [3]]Output: 5

#### Examples

##### Example 1

- **Explanation:** The longest cycle in the graph is: 0 - > 5 - > 6 - > 3 - > 1 - > 0.The cycle contains 5 distinct vertices, so its length is 5.Input: adj[][] = [[1], [2], [3], [0], [1], [4], [2], [6]]Output: 4Explanation: The longest cycle in the graph is: 0 - > 1 - > 2 - > 3 - > 0. Therefore, the longest cycle has length 4.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (2)

#### Solution 1 (C++)

- **Submitted:** 2026-12-13 23:36:33
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    int longestCycle(vector<vector<int>>& adj) {
        int n = adj.size();
        int ans = -1;
        vector<int> vis(n, 0);
        for (int i = 0; i < n; i++) {
            if (vis[i] == 0) {
                int curr = i;
                vector<int> path;
                while (curr != -1 && vis[curr] == 0) {
                    vis[curr] = 1;
                    path.push_back(curr);
                    if (adj[curr].empty()) curr = -1;
                    else curr = adj[curr][0];
                }
                if (curr != -1 && vis[curr] == 1) {
                    int len = 0;
                    bool found = false;
                    for (int node : path) {
                        if (node == curr) found = true;
                        if (found) len++;
                    }
                    ans = max(ans, len);
                }
                for (int node : path) vis[node] = 2;
            }
        }
        return ans;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2026-03-23 18:38:59
- **Status:** Correct
- **Marks:** 8

```cpp
class Solution {
  public:
    int longestCycle(int V, vector<vector<int>>& edges) {
        // code here
        vector<pair<int,int>>vis(V,{-1,-1});
        unordered_map<int,int>mp;
        int ans=-1;
        
        for(auto it:edges){
            mp[it[0]]=it[1];
            if(it[0]==it[1]) ans=1;
        } 
        
        for(int i=0;i<V;i++){
            if(vis[i].first!=-1) continue;
            
            int t=i;
            int cnt=0;
            while(vis[t].first==-1){
                
                vis[t].first=cnt;
                vis[t].second=i;
                if(mp.find(t)!=mp.end())
                    t=mp[t];
                else break;
                cnt++;
            }
           if(vis[t].second==i) ans=max(ans,cnt-vis[t].first);
           
        }
        return (ans)?ans:-1;
    }
};
```

*Generated on: 12/13/2026, 11:36:48 PM*