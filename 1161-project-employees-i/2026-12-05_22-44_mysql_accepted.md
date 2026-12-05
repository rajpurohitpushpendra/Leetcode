# 1161. Project Employees I
  
<br>**Problem:** https://leetcode.com/problems/project-employees-i/<br>

**Difficulty:** Easy<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-05 22:44 local time

**Runtime:** 514 ms (beats 78.3468999999999%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2210227981 codeHash=6b4f04b91db78afc675d5eac2705a80b94cd6a306b40b0a636958ec10bb6ab67 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql
SELECT
    p.project_id,
    ROUND(AVG(e.experience_years), 2) AS average_years
FROM Project p
JOIN Employee e
    ON p.employee_id = e.employee_id
GROUP BY p.project_id;
```
