# 2057. Count Salary Categories
  
<br>**Problem:** https://leetcode.com/problems/count-salary-categories/<br>

**Difficulty:** Medium<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-19 22:24 local time

**Runtime:** 1661 ms (beats 47.074499999999944%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2220676681 codeHash=2ff48112aaa410b5a9791370c3329e02afb51e148e2c98423fc25c075c51b5bf notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql

SELECT
    'Low Salary' AS category,
    SUM(CASE WHEN income < 20000 THEN 1 ELSE 0 END) AS accounts_count
FROM Accounts

UNION ALL

SELECT
    'Average Salary',
    SUM(CASE WHEN income BETWEEN 20000 AND 50000
             THEN 1 ELSE 0 END)
FROM Accounts

UNION ALL

SELECT
    'High Salary',
    SUM(CASE WHEN income > 50000 THEN 1 ELSE 0 END)
FROM Accounts;

```
