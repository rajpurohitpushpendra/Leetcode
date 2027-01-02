# 36. Valid Sudoku
  
<br>**Problem:** https://leetcode.com/problems/valid-sudoku/<br>

**Difficulty:** Medium<br>
**Topics:** Array, Hash Table, Matrix<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2027-01-02 23:02 local time

**Runtime:** 0 ms (beats 100%)
**Memory:** 19.5 MB (beats 11.199799999999982%)


<!-- leetgit:submissionId=2230559407 codeHash=c845963f72e8ccad0643370a87a8a24379696a431f8d7f575cdd86850e73df39 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3
class Solution:
    def isValidSudoku(self, board: List[List[str]]) -> bool:
        rows = [set() for _ in range(9)]
        cols = [set() for _ in range(9)]
        boxes = [set() for _ in range(9)]

        for r in range(9):
            for c in range(9):
                num = board[r][c]

                if num == ".":
                    continue

                box = (r // 3) * 3 + (c // 3)

                if num in rows[r] or num in cols[c] or num in boxes[box]:
                    return False

                rows[r].add(num)
                cols[c].add(num)
                boxes[box].add(num)

        return True
```
