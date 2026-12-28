# 183. Customers Who Never Order
  
<br>**Problem:** https://leetcode.com/problems/customers-who-never-order/<br>

**Difficulty:** Easy<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-25 23:01 local time

**Runtime:** 598 ms (beats 44.18589999999999%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2224721113 codeHash=61c6120c94a1d66968cc496e8f03578fcf54873f9475ef5ada271698bc3e7293 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql

SELECT
    c.name AS Customers
FROM Customers c
LEFT JOIN Orders o
    ON c.id = o.customerId
WHERE o.customerId IS NULL;

```
