# 45. Jump Game II
  
<br>**Problem:** https://leetcode.com/problems/jump-game-ii/<br>

**Difficulty:** Medium<br>
**Topics:** Array, Dynamic Programming, Greedy<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-22 23:39 local time

**Runtime:** 6 ms (beats 45.9785%)
**Memory:** 20.1 MB (beats 50.555499999999995%)


<!-- leetgit:submissionId=2222820572 codeHash=d7e35999ceaf235eb7457709e8a79d312e858903ab6746aa8256a6d87bdd6d5f notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3

class Solution:
    def jump(self, nums: List[int]) -> int:
        jumps = 0
        current_end = 0
        farthest = 0

        for i in range(len(nums) - 1):
            farthest = max(farthest, i + nums[i])

            if i == current_end:
                jumps += 1
                current_end = farthest

        return jumps

```
