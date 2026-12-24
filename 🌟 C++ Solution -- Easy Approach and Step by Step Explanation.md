## 01. 🌟 C++ Solution || Easy Approach and Step by Step Explanation

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/longest-equal-subarray-with-at-most-k-increments/1?_gl=1*18ztobm*_up*MQ..*_gs*MQ..&gclid=Cj0KCQjwlYHBBhD9ARIsALRu09pbgqNAyqVxhcm8IAnjUTMlLJhIC1w5aC7xa3QAQYivF9iTVK4woaUaAsehEALw_wcB&gbraid=0AAAAAC9yBkCuY1XCOe54dwAzS3bpeogBG)

### Problem Description

**Task:** Given an array arr[] of positive integers and an integer k, find the maximum length of a contiguous subarray whose elements can be made equal using at most k increments.In one operation, you can increment any element of the array by 1. An element can be incremented multiple times, but the total number of operations must not exceed k.Note: You can only increase the elements, not decrease them.Examples:Input: arr[] = [2, 4, 8, 5, 9, 6], k = 6Output: 3Explanation: The subarray [8, 5, 9] can be converted into [9, 9, 9] using 5 increments. Hence, the maximum possible length is 3.Input: arr[] = [2, 2, 4], k = 10Output: 3Explanation: The entire array can be converted into [4, 4, 4] using 4 increments.Input: arr[] = [1, 2, 3, 4], k = 2Output: 2Explanation: The subarray [1, 2] can be converted into [2, 2] using 1 increment. No subarray of length 3 can be made equal within 2 increments.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-24 21:53:38
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    int longestEqualK(vector<int>& arr, int k) {
        // code here
        int n = arr.size();
        int l = 0;
        int r = 0;
        deque<int>q = {arr[0]};
        long long maxi = arr[0];
        long long sum = arr[0];
        long long ans = 0;
        
        while(true){
            
            long long size = r-l+1;
            long long need = ((size*maxi)-sum);
            
            if(need<=k){
                ans = max(ans,size);
                r++;
                if(r>=n)break;
                
                sum+=arr[r];
                while(!q.empty() && q.back()<arr[r])q.pop_back();
                q.push_back(arr[r]);
                maxi = q.front();
            }
            else {
                
                sum-=arr[l];
                if(arr[l]==q.front())q.pop_front();
                maxi = q.front();
                l++;
                
            }
        }
        
        return ans;
    }
};
```

*Generated on: 12/24/2026, 9:53:59 PM*