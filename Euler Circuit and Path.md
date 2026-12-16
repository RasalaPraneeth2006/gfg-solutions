## 01. Euler Circuit and Path

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/euler-circuit-and-path/1)

### Problem Description

**Task:** An Eulerian Path is a path in a graph that visits every edge exactly once. An Eulerian Circuit is an Eulerian Path that starts and ends at the same vertex.Given an undirected graph represented by an adjacency list adj[][], where adj[i] contains all vertices connected to vertex i by an edge, determine whether the graph contains an Eulerian Path or an Eulerian Circuit.Return 2 if the graph contains an Eulerian Circuit.Return 1 if the graph contains an Eulerian Path but not an Eulerian Circuit.Return 0 if the graph contains neither.ExamplesInput: adj[][] = [[1, 2], [0, 2], [0, 1]]

#### Examples

##### Example 1

- **Output:**
```text
2
```
- **Explanation:** Following is an eulerian path in the mentioned graph: 1 - > 0 - > 2

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-16 22:54:09
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    void dfs(int src, vector<vector<int>>& adj, unordered_set<string>& allEdges){
        for(auto nbr: adj[src]){
            string edge = to_string(min(nbr, src)) + "_" + to_string(max(nbr, src));
            if(allEdges.find(edge) != allEdges.end()){
                allEdges.erase(edge);
                dfs(nbr, adj, allEdges);
            }
        }
    }
    int isEulerCircuit(vector<vector<int>>& adj) {
        // code here
        unordered_set<string> allEdges;
        vector<int> degree(adj.size(), 0);
        
        
        int maxDegreeEle = -1;
        for(int i = 0; i < adj.size(); i++){
            for(auto nbr: adj[i]){
                string edge = to_string(min(i, nbr)) + "_" + to_string(max(i, nbr));
                if(allEdges.find(edge) == allEdges.end()){
                    allEdges.insert(edge);
                    degree[i]++;
                    degree[nbr]++;
                }
            }
        }
        
        int result = 2;
        int countOfOddVertex = 0;
        for(int i = 0; i < adj.size(); i++){
            if(degree[i]%2 != 0){
                result = 1;
                countOfOddVertex++;
            }
            if(maxDegreeEle == -1){
                maxDegreeEle = i;
            }else{
                maxDegreeEle = degree[i] > degree[maxDegreeEle] ? i : maxDegreeEle;
            }
        }
        
        if(countOfOddVertex != 0 && countOfOddVertex != 2){
            return 0;
        }
        
        if(degree[maxDegreeEle] > 0){
            dfs(maxDegreeEle, adj, allEdges);
        }
        
        if(!allEdges.empty()){
            result = 0;
        }
        
        return result;
    }
};
```

*Generated on: 12/16/2026, 10:54:32 PM*