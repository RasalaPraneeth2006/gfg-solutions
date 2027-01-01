## 01. Split into Sorted Subsequences

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/split-into-subsequences/1?_gl=1*zxbtix*_up*MQ..*_gs*MQ..&gclid=Cj0KCQjwlYHBBhD9ARIsALRu09pbgqNAyqVxhcm8IAnjUTMlLJhIC1w5aC7xa3QAQYivF9iTVK4woaUaAsehEALw_wcB&gbraid=0AAAAAC9yBkCuY1XCOe54dwAzS3bpeogBG)

### Problem Description

**Task:** Given an arr[] of integers, partition the array into the minimum number of subsequences such that every subsequence is strictly decreasing. Return the minimum number of subsequences required. Note: A subsequence is formed by deleting zero or more elements from the array without changing the relative order of the remaining elements.Examples:Input: arr[] = [3, 5, 1, 2]

#### Examples

##### Example 1

- **Output:**
```text
2
```
- **Explanation:** We can split the array into two subsequences. [3, 1], [5, 2] Both are strictly decreasing subsequence.

##### Example 2

- **Input:**
```text
arr[] = [3, 3, 3]
```
- **Output:**
```text
3
```
- **Explanation:** We need strictly decreasing subsequences so 3 subsequence is required i.e. [3], [3] and [3].

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2027-01-01 20:44:33
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    int minDecreasingSub(vector<int>& a) {
        vector<int> v;
        for(int i: a) {
            int idx = upper_bound(v.begin(), v.end(), i) - v.begin();
            if(idx == v.size())     // not found
                v.push_back(i);
            else
                v[idx] = i;
            
        }
        return v.size();
    }
};
```

*Generated on: 1/1/2027, 8:44:54 PM*