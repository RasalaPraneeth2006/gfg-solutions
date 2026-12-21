## 01. Original Array from Prefix Sums

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/original-array-from-prefix-sums/1?_gl=1*v1v1fa*_up*MQ..*_gs*MQ..&gclid=Cj0KCQjwlYHBBhD9ARIsALRu09pbgqNAyqVxhcm8IAnjUTMlLJhIC1w5aC7xa3QAQYivF9iTVK4woaUaAsehEALw_wcB&gbraid=0AAAAAC9yBkCuY1XCOe54dwAzS3bpeogBG)

### Problem Description

**Task:** Given an array presum[] representing the prefix sums of an original array, reconstruct and return the original array.The prefix sum at index i represents the sum of all elements from index 0 to i in the original array.Examples:Input: presum[] = [5, 7, 10, 11, 18]Output: [5, 2, 3, 1, 7]Explanation: The given presum array [5, 7, 10, 11, 18] is sum of prefixes of [5, 2, 3, 1, 7] Prefix sum array for the output array can be validated as {5, 5+2, 5+2+3, 5+2+3+1, 5+2+3+1+7} = {5, 7, 10, 11, 18}Input: presum[] = [45, 57, 63, 78, 89, 97]Output: [45, 12, 6, 15, 11, 8]Explanation: The given presum array [45, 57, 63, 78, 89, 97] is sum of prefixes of [45, 12, 6, 15, 11, 8]. Prefix sum array for the output array can be validated as {45, 45+12, 45+12+6, 45+12+6+15, 45+12+6+15+11, 45+12+6+15+11+8} = [45, 57, 63, 78, 89, 97]

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-21 21:55:38
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    vector<int> decodeArray(vector<int> &presum) {
        // code here
        int n = presum.size();
        for(int i = n-1; i>=1; i--){
            presum[i] -= presum[i-1];
        }
        return presum;
    }
};
```

*Generated on: 12/21/2026, 9:56:06 PM*