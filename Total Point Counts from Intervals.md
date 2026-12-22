## 01. Total Point Counts from Intervals

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/total-point-counts-from-intervals/1?_gl=1*11cwe8o*_up*MQ..*_gs*MQ..&gclid=Cj0KCQjwlYHBBhD9ARIsALRu09pbgqNAyqVxhcm8IAnjUTMlLJhIC1w5aC7xa3QAQYivF9iTVK4woaUaAsehEALw_wcB&gbraid=0AAAAAC9yBkCuY1XCOe54dwAzS3bpeogBG)

### Problem Description

**Task:** Given an integer n representing the number of points numbered from 0 to n - 1 and a 2D array intervals[][], where each intervals[i] = [l, r, count] represents an operation that adds count to every point in the range [l, r] (inclusive).Initially, the count at each point is 0. Return an array of size n containing the total count at each point after applying all the given operations.Examples:Input: n = 5, intervals[][] = [[0, 1, 9], [1, 3, 5], [2, 4, 7]]Output: [9, 14, 12, 12, 7]Explanation: Initially, all points have a count of 0.Interval [0, 1, 9] updates the counts to [9, 9, 0, 0, 0].Interval [1, 3, 5] updates the counts to [9, 14, 5, 5, 0].Interval [2, 4, 7] updates the counts to [9, 14, 12, 12, 7].Input: n = 4, intervals[][] = [[0, 2, 2], [1, 3, 3]]Output: [2, 5, 5, 3]Explanation: Initially, all points have a count of 0. Interval [0, 2, 2] updates the counts to [2, 2, 2, 0]. Interval [1, 3, 3] updates the counts to [2, 5, 5, 3].

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(m + n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-22 22:53:24
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    vector<int> pointCounts(int n, vector<vector<int>> &intervals) {
        // code here
        vector<int>ans(n, 0);
        
        for(auto &it:intervals){
            int l=it[0];
            int r=it[1];
            int c=it[2];
            
            ans[l]+=c;
            if(r+1<n) ans[r+1]-=c;
        }
        
        for(int i=1; i<n; i++){
            ans[i]+=ans[i-1];
        }
        
        return ans;
    }
};
```

*Generated on: 12/22/2026, 10:53:46 PM*