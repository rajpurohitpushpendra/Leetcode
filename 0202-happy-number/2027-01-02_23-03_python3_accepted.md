# 202. Happy Number
  
<br>**Problem:** https://leetcode.com/problems/happy-number/<br>

**Difficulty:** Easy<br>
**Topics:** Hash Table, Math, Two Pointers, Floyd's Cycle Finding Algorithm<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2027-01-02 23:03 local time

**Runtime:** 1 ms (beats 68.3201%)
**Memory:** 19.4 MB (beats 9.193099999999994%)


<!-- leetgit:submissionId=2230560170 codeHash=2336812d3a5b4c989d0c55a6d70fa564921a0bcff56463208e96bd0e1b74bd91 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def isHappy(self, n: int) -> bool:
        seen = set()

        while n != 1 and n not in seen:
            seen.add(n)
            n = sum(int(digit) ** 2 for digit in str(n))

        return n == 1
```
