# 177. Nth Highest Salary
  
<br>**Problem:** https://leetcode.com/problems/nth-highest-salary/<br>

**Difficulty:** Medium<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-11-29 23:05 local time

**Runtime:** 392 ms (beats 90.92720000000001%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2205967503 codeHash=3c919f2efa71680ef657548eeb3872d3c4223cc7515900d81a2bdbd9b0d96b37 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql
CREATE FUNCTION getNthHighestSalary(N INT) RETURNS INT
BEGIN
    SET N = N - 1;
    RETURN (
        SELECT DISTINCT salary
        FROM Employee
        ORDER BY salary DESC
        LIMIT N, 1
    );
END
```
