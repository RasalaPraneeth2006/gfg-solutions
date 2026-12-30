## 01. Bridge and Torch

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/bridge-and-torch-problem/1?_gl=1*1mghzvr*_up*MQ..*_gs*MQ..&gclid=Cj0KCQjwlYHBBhD9ARIsALRu09pbgqNAyqVxhcm8IAnjUTMlLJhIC1w5aC7xa3QAQYivF9iTVK4woaUaAsehEALw_wcB&gbraid=0AAAAAC9yBkCuY1XCOe54dwAzS3bpeogBG)

### Problem Description

**Task:** Given an array times[] of positive distinct integers, where times[i] represents the time taken by the i-th person to cross a bridge. There are n people standing on one side of the bridge. They have only one torch, and the bridge cannot be crossed without it.The bridge can hold at most two people at a time.When two people cross together, they must move at the slower person's pace.Their crossing time is the maximum of their individual crossing times.The torch must be brought back whenever necessary so that the remaining people can cross the bridge. Find the minimum total time required for all people to cross the bridge.Note: A larger crossing time indicates a slower person.Examples:Input: times[] = [1, 2, 5, 8]Output: 15Explanation:First, the persons taking 1 and 2 minutes cross the bridge, taking 2 minutes.
Then, the person taking 1 minute returns with the torch, taking 1 minute.
Next, the persons taking 5 and 8 minutes cross the bridge, taking 8 minutes.
Then, the person taking 2 minutes returns with the torch, taking 2 minutes.
Finally, the persons taking 1 and 2 minutes cross again, taking 2 minutes.
Thus, the minimum total time is 2 + 1 + 8 + 2 + 2 = 15 minutes.Input: times[] = [10, 20, 30]

#### Examples

##### Example 1

- **Output:**
```text
60
```
- **Explanation:** The minimum total time is 20 + 10 + 30 = 60 minutes.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-30 20:39:37
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    int minTime(vector<int>& t) {
        sort(t.begin(),t.end());
        int ans=0;
        int n=t.size();
        while(n>3){
          int t1=2*t[0]+t[n-2]+t[n-1];
          int t2=t[0]+2*t[1]+t[n-1];
          ans+=min(t1,t2);
          n-=2;
        }if(n==3){
            ans+=t[0]+t[1]+t[2];
        }else if(n==2){
            ans+=t[1];
        }else{
            ans+=t[0];
        }
        return ans;
    }
};
```

*Generated on: 12/30/2026, 8:40:03 PM*