# 180. Consecutive Numbers
  
<br>**Problem:** https://leetcode.com/problems/consecutive-numbers/<br>

**Difficulty:** Medium<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-17 22:28 local time

**Runtime:** 477 ms (beats 85.32590000000005%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2219312989 codeHash=a5f039a3a99fe226fb243a19936705b06c7658ae91f3a4fc1ff251c45ef95505 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql

SELECT DISTINCT l1.num AS ConsecutiveNums
FROM Logs l1
JOIN Logs l2
    ON l1.id = l2.id - 1
JOIN Logs l3
    ON l2.id = l3.id - 1
WHERE l1.num = l2.num
  AND l2.num = l3.num;

```
