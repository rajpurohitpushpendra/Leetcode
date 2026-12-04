# 577. Employee Bonus
  
<br>**Problem:** https://leetcode.com/problems/employee-bonus/<br>

**Difficulty:** Easy<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-04 22:42 local time

**Runtime:** 969 ms (beats 77.33360000000008%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2209499608 codeHash=712966be68fd8913cac966f07ee777859d256d2662c5681f3fc88ea26fac6245 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql
SELECT
    e.name,
    b.bonus
FROM Employee e
LEFT JOIN Bonus b
    ON e.empId = b.empId
WHERE b.bonus < 1000
   OR b.bonus IS NULL;
```
