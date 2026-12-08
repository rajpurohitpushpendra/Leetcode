# 570. Managers with at Least 5 Direct Reports
  
<br>**Problem:** https://leetcode.com/problems/managers-with-at-least-5-direct-reports/<br>

**Difficulty:** Medium<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-08 23:11 local time

**Runtime:** 306 ms (beats 90.73110000000003%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2212577592 codeHash=998eb6953dcc653741f93e1a61ed0c14084cbde537d6ae5339bfcb3e13eedf41 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql

SELECT name
FROM Employee
WHERE id IN (
    SELECT managerId
    FROM Employee
    GROUP BY managerId
    HAVING COUNT(*) >= 5
);

```
