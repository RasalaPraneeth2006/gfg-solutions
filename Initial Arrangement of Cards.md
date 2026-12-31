## 01. Initial Arrangement of Cards

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/card-rotation5834/1?_gl=1*16quvxb*_up*MQ..*_gs*MQ..&gclid=Cj0KCQjwlYHBBhD9ARIsALRu09pbgqNAyqVxhcm8IAnjUTMlLJhIC1w5aC7xa3QAQYivF9iTVK4woaUaAsehEALw_wcB&gbraid=0AAAAAC9yBkCuY1XCOe54dwAzS3bpeogBG)

### Problem Description

**Task:** Given n cards numbered from 1 to n, find an initial arrangement of these cards such that the following process removes the cards in the order 1, 2, 3, …, n.Do the following for every number k from 1 to n:Move the first k cards one at a time. Each time, take the card from the front and place it at the back of the deck.After performing these k moves, remove the card at the front of the deck.The removed card must be equal to k. If it is, continue to the next value of k. Otherwise, the arrangement is invalid.Return the initial arrangement of the cards.Note: Exactly one valid arrangement exists for every n.Examples:Input: n = 4

#### Examples

##### Example 1

- **Output:**
```text
[2, 1, 4, 3] We initially have [2, 1, 4, 3] Step1, we move the first card to the end. Deck now is: [1, 4, 3, 2] Step2, we get 1. Hence we remove it. Deck now is: [4, 3, 2] Step3, we move the 2 front cards one by one to the end ([4, 3, 2] - > [3, 2, 4] - > [2, 4, 3]). Deck now is: [2, 4, 3] Step4, we get 2. Hence we remove it. Deck now is: [4, 3] Step5, we move the first 3 cards, [4, 3] - > [3, 4] - > [4, 3] - > [3, 4]. Deck now is: [3, 4] Step6, we get 3. Hence we remove it. Deck now is: [4]. Finally, we're left with a single card and thus, we stop. Input: n = 3Output: [3, 1, 2]Explanation:We initially have [3, 1, 2]Step1, we move the first card to the end. Deck now is: [1, 2, 3]Step2, we get 1. Hence we remove it. Deck now is: [2, 3]Step3, we move the 2 front cards one by one to the end ([2, 3] - > [3, 2] - > [2, 3]). Deck now is: [2, 3]Step4, we get 2. Hence we remove it. Deck now is: [3]. Finally, we're left with single card and thus, we stop.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-31 20:32:01
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    vector<int> rotation(int n) {
        vector<int> bit(n + 1, 0), ans(n);
        auto update = [&](int i, int v) {
            for (; i <= n; i += i & -i) bit[i] += v;
        };
        auto kth = [&](int rank) {
            int pos = 0, rem = rank + 1;
            for (int b = 20; b >= 0; --b) {
                int np = pos + (1 << b);
                if (np <= n && bit[np] < rem) {
                    pos = np;
                    rem -= bit[np];
                }
            }
            return pos + 1;
        };
        for (int i = 1; i <= n; ++i) update(i, 1);
        int s = n, cur = 0;
        for (int k = 1; k <= n; ++k) {
            int r = (cur + k) % s;
            int p = kth(r);
            ans[p - 1] = k;
            update(p, -1);
            --s;
            if (s > 0) cur = r % s;
        }
        return ans;
    }
};
```

*Generated on: 12/31/2026, 9:25:10 PM*