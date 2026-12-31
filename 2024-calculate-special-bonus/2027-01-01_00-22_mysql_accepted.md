# 2024. Calculate Special Bonus
  
<br>**Problem:** https://leetcode.com/problems/calculate-special-bonus/<br>

**Difficulty:** Easy<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2027-01-01 00:22 local time

**Runtime:** 931 ms (beats 10.106399999999837%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2229074179 codeHash=47c42bdc14fdcba5f202792dcfa6e5ffe98ff4969e1578004ab6243fb3795570 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql
SELECT
    employee_id,
    CASE
        WHEN employee_id % 2 = 1 AND name NOT LIKE 'M%' THEN salary
        ELSE 0
    END AS bonus
FROM Employees
ORDER BY employee_id;
```
