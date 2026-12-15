# 185. Department Top Three Salaries
  
<br>**Problem:** https://leetcode.com/problems/department-top-three-salaries/<br>

**Difficulty:** Hard<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-15 19:56 local time

**Runtime:** 1212 ms (beats 45.6896%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2217721774 codeHash=b42507ee24d5cf08c77d03b857c7d92279534dbced84d1fd871e222e125814de notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql

SELECT
    d.name AS Department,
    e.name AS Employee,
    e.salary AS Salary
FROM (
    SELECT
        name,
        salary,
        departmentId,
        DENSE_RANK() OVER (
            PARTITION BY departmentId
            ORDER BY salary DESC
        ) AS rnk
    FROM Employee
) e
JOIN Department d
    ON e.departmentId = d.id
WHERE e.rnk <= 3;

```
