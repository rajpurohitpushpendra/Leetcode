# 601. Human Traffic of Stadium
  
<br>**Problem:** https://leetcode.com/problems/human-traffic-of-stadium/<br>

**Difficulty:** Hard<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-12 18:41 local time

**Runtime:** 295 ms (beats 97.9944%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2215426960 codeHash=b98e22698ebfa3c17d13f8eda8de989f650c33a27cae9773c944da14502a21b2 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql

WITH CTE AS (
    SELECT *,
           id - ROW_NUMBER() OVER (ORDER BY id) AS grp
    FROM Stadium
    WHERE people >= 100
),
ValidGroups AS (
    SELECT grp
    FROM CTE
    GROUP BY grp
    HAVING COUNT(*) >= 3
)
SELECT id, visit_date, people
FROM CTE
WHERE grp IN (
    SELECT grp FROM ValidGroups
)
ORDER BY visit_date;

```
