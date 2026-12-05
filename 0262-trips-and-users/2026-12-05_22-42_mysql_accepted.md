# 262. Trips and Users
  
<br>**Problem:** https://leetcode.com/problems/trips-and-users/<br>

**Difficulty:** Hard<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-05 22:42 local time

**Runtime:** 448 ms (beats 96.07609999999995%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2210227185 codeHash=7cbd07e2b51803cecf9c1b2e92fb9adf16f37ff72bc021119e6c2ff549da17e3 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql
SELECT
    request_at AS Day,
    ROUND(
        SUM(CASE WHEN status != 'completed' THEN 1 ELSE 0 END)
        / COUNT(*), 2
    ) AS `Cancellation Rate`
FROM Trips t
JOIN Users c ON t.client_id = c.users_id
JOIN Users d ON t.driver_id = d.users_id
WHERE c.banned = 'No'
  AND d.banned = 'No'
  AND request_at BETWEEN '2013-10-01' AND '2013-10-03'
GROUP BY request_at;
```
