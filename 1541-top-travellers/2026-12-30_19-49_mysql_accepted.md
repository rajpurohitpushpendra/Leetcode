# 1541. Top Travellers
  
<br>**Problem:** https://leetcode.com/problems/top-travellers/<br>

**Difficulty:** Easy<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-30 19:49 local time

**Runtime:** 856 ms (beats 50.39419999999983%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2228216920 codeHash=9a364e232448a577bece49d81f3baaddfe9fc069df8e90e36810c22645f170eb notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql
SELECT
    u.name,
    COALESCE(SUM(r.distance), 0) AS travelled_distance
FROM Users u
LEFT JOIN Rides r
    ON u.id = r.user_id
GROUP BY u.id, u.name
ORDER BY travelled_distance DESC, u.name ASC;
```
