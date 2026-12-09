# 184. Department Highest Salary
  
<br>**Problem:** https://leetcode.com/problems/department-highest-salary/<br>

**Difficulty:** Medium<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-09 22:39 local time

**Runtime:** 777 ms (beats 64.43239999999994%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2213356049 codeHash=08761db0bf546049aa64702c0e55d3a3d863507312602a27738fc1eb8479b779 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql
SELECT
    d.name AS Department,
    e.name AS Employee,
    e.salary AS Salary
FROM Employee e
JOIN Department d
    ON e.departmentId = d.id
WHERE (e.departmentId, e.salary) IN (
    SELECT departmentId, MAX(salary)
    FROM Employee
    GROUP BY departmentId
);
```
