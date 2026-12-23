# 2087. Confirmation Rate
  
<br>**Problem:** https://leetcode.com/problems/confirmation-rate/<br>

**Difficulty:** Medium<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-23 17:46 local time

**Runtime:** 568 ms (beats 82.74590000000002%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2223282807 codeHash=e593e28e9f37d763dbfd8943cb876c1d977b8637d0ab880f65a07ba6820c9195 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql

SELECT
    s.user_id,
    ROUND(
        AVG(
            CASE
                WHEN c.action = 'confirmed' THEN 1.00
                ELSE 0.00
            END
        ), 2
    ) AS confirmation_rate
FROM Signups s
LEFT JOIN Confirmations c
    ON s.user_id = c.user_id
GROUP BY s.user_id;

```
