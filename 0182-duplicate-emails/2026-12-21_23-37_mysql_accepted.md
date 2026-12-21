# 182. Duplicate Emails
  
<br>**Problem:** https://leetcode.com/problems/duplicate-emails/<br>

**Difficulty:** Easy<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-21 23:37 local time

**Runtime:** 322 ms (beats 82.26180000000004%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2222077616 codeHash=57de608d299ceb6ca749780326c638cfc5cb925be1adc16e64f219d0ccfb0e5e notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql

SELECT email AS Email
FROM Person
GROUP BY email
HAVING COUNT(email) > 1;

```
