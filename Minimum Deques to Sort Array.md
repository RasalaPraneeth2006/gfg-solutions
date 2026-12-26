## 01. Minimum Deques to Sort Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-deques-to-sort-an-array/1)

### Problem Description

**Task:** Given an array arr[] of distinct integers, find the minimum number of deques required to arrange the elements in increasing order.Process the elements from left to right. Each element must be inserted at either the front or the back of any existing deque, or into a new empty deque.Once inserted, an element cannot be moved or removed.After processing all elements, each deque must contain its elements in increasing order. The deques can be arranged in some order such that concatenating them gives the sorted array.Examples:Input: arr[] = [3, 6, 0, 9, 5, 4]Output: 2Explanation: After inserting 3, 6, 0, 9, deque holds [0, 3, 6, 9], and 5 cannot be inserted at either end while maintaining the increasing order. Hence, one deque is not enough. The elements can be arranged into two deques: [0, 3] and [4, 5, 6, 9]. Concatenating them forms a sorted array. Hence, the minimum number of deques required is 2.Input: arr[] = [50, 45, 55, 60, 65, 40, 70, 35, 30, 75]Output: 1Explanation: All elements can be inserted into a single deque to obtain [30, 35, 40, 45, 50, 55, 60, 65, 70, 75]. Hence, only one deque is required.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-26 23:26:05
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    int minDeques(vector<int>& arr) {
        int n = arr.size();
        if (n == 0) return 0;

        vector<int> idx(n);
        iota(idx.begin(), idx.end(), 0);

        // Sort indices according to element values
        sort(idx.begin(), idx.end(), [&](int a, int b) {
            return arr[a] < arr[b];
        });

        int ans = 1;

        // Count local maxima
        for (int i = 1; i < n - 1; i++) {
            if (idx[i] > idx[i - 1] &&
                idx[i] > idx[i + 1]) {
                ans++;
            }
        }
        return ans;
    }
};
```

*Generated on: 12/26/2026, 11:26:28 PM*