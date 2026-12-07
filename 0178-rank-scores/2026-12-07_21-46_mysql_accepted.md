# 178. Rank Scores
  
<br>**Problem:** https://leetcode.com/problems/rank-scores/<br>

**Difficulty:** Medium<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-07 21:46 local time

**Runtime:** 246 ms (beats 98.50679999999996%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2211656557 codeHash=803d0062d007586bf492da9c691893178146a74ab387d6ff574fd04ceb86e517 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql
SELECT
    score,
    DENSE_RANK() OVER (ORDER BY score DESC) AS `rank`
FROM Scores;
```
