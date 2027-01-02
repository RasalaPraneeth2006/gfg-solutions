## 01. Subarrays with Max in Range

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/number-of-subarrays-with-maximum-values-in-given-range5949/1?_gl=1*o44sg6*_up*MQ..*_gs*MQ..&gclid=Cj0KCQjwlYHBBhD9ARIsALRu09pbgqNAyqVxhcm8IAnjUTMlLJhIC1w5aC7xa3QAQYivF9iTVK4woaUaAsehEALw_wcB&gbraid=0AAAAAC9yBkCuY1XCOe54dwAzS3bpeogBG)

### Problem Description

**Task:** Given an integer array arr[] and two integers l and r, find the number of subarrays whose maximum element lies in the range [l, r] (inclusive).Examples:Input: arr[] = [1, 2, 3, 4, 5], l = 2, r = 5

#### Examples

##### Example 1

- **Output:**
```text
0
```
- **Explanation:** There is no subarray where the maximum is at least 5 and at most 7.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2027-01-02 22:19:00
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    int countSubarrays(vector<int>& arr, int l, int r) {
            auto count = [&](int x) -> long long {
                long long res = 0;
                int n = arr.size();
                int i = 0;
                while (i < n) {
                    if (arr[i] > x) {
                        i++;
                        continue;
                    }
                    int j = i;
                    while (j < n && arr[j] <= x) j++;
                    long long m = j - i;
                    res += m * (m + 1) / 2;
                    i = j;
                }
                return res;
            };
            return count(r) - count(l - 1);
        
    }
};
```

*Generated on: 1/2/2027, 10:19:24 PM*