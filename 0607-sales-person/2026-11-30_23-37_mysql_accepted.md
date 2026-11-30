# 607. Sales Person
  
<br>**Problem:** https://leetcode.com/problems/sales-person/<br>

**Difficulty:** Easy<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-11-30 23:37 local time

**Runtime:** 1330 ms (beats 86.23439999999974%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2206670310 codeHash=ed86604ed87d09e42b00a8551773b92a9cfb4cca566086061ef4e906b45b66be notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql
SELECT name
FROM SalesPerson
WHERE sales_id NOT IN (
    SELECT sales_id
    FROM Orders
    WHERE com_id = (
        SELECT com_id
        FROM Company
        WHERE name = 'RED'
    )
);
```
