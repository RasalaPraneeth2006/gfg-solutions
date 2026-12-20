## 01. Longest Common Substring

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/longest-common-substring1452/1?_gl=1*1887v28*_up*MQ..*_gs*MQ..&gclid=Cj0KCQjwlYHBBhD9ARIsALRu09pbgqNAyqVxhcm8IAnjUTMlLJhIC1w5aC7xa3QAQYivF9iTVK4woaUaAsehEALw_wcB&gbraid=0AAAAAC9yBkCuY1XCOe54dwAzS3bpeogBG)

### Problem Description

**Task:** Given two strings s1 and s2, find the length of the longest substring that appears in both strings.Note: The comparison is case-sensitive, meaning uppercase and lowercase characters are considered different (e.g., 'A' ≠ 'a').Examples:Input: s1 = "acbc", s2 = "abc"Output: 2Explanation: The longest common substring is "bc", which has a length of 2.Input: s1 = "YZ", s2 = "yz"

#### Examples

##### Example 1

- **Output:**
```text
0Explanation: Comparison is case-sensitive, so 'Y' ≠ 'y' and 'Z' ≠ 'z'. Hence, no common substring exists.Input: s1 = "abc", s2 = ""Output: 0Explanation: Since the second string is empty, no common substring exists.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(m * n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-20 22:29:36
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    int longCommSubstr(string& s1, string& s2) {
        int m = s1.size(), n = s2.size();
        if (m == 0 || n == 0) return 0;
        vector<int> prev(n + 1, 0), curr(n + 1, 0);
        int ans = 0;
        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {
                if (s1[i - 1] == s2[j - 1]) {
                    curr[j] = prev[j - 1] + 1;
                    ans = max(ans, curr[j]);
                } else {
                    curr[j] = 0;
                }
            }
            prev = curr;
            fill(curr.begin(), curr.end(), 0);
        }
        return ans;
    }
};
```

*Generated on: 12/20/2026, 10:30:00 PM*