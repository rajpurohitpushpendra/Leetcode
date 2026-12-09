# 627. Swap Sex of Employees
  
<br>**Problem:** https://leetcode.com/problems/swap-sex-of-employees/<br>

**Difficulty:** Easy<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-09 22:37 local time

**Runtime:** 245 ms (beats 72.47649999999999%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2213354974 codeHash=961534df1596e94b443e6f2044b36a1ada02325ccad296087a7e9535a4dc5b85 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql
UPDATE Salary
SET sex = CASE
    WHEN sex = 'm' THEN 'f'
    ELSE 'm'
END;
```
