# 65. Valid Number
  
<br>**Problem:** https://leetcode.com/problems/valid-number/<br>

**Difficulty:** Hard<br>
**Topics:** String<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-20 18:37 local time

**Runtime:** 2 ms (beats 49.627700000000004%)
**Memory:** 19 MB (beats 97.32809999999999%)


<!-- leetgit:submissionId=2221198096 codeHash=8d27df9f19245cb32630cca9d9725ed38186b4908e9d34ca6a237eddbe90f65b notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
import re

class Solution:
    def isNumber(self, s: str) -> bool:
        return bool(re.fullmatch(
            r'[+-]?((\d+\.?\d*)|(\.\d+))([eE][+-]?\d+)?',
            s
        ))
```
