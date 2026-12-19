# 2495. Number of Unique Subjects Taught by Each Teacher
  
<br>**Problem:** https://leetcode.com/problems/number-of-unique-subjects-taught-by-each-teacher/<br>

**Difficulty:** Easy<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-19 22:25 local time

**Runtime:** 457 ms (beats 89.64730000000004%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2220677412 codeHash=2cd63fcfab5ca6de8f5a36001a9be82165edd25890372125076e13b093b47e50 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql
SELECT
    teacher_id,
    COUNT(DISTINCT subject_id) AS cnt
FROM Teacher
GROUP BY teacher_id;
```
