# 584. Find Customer Referee
  
<br>**Problem:** https://leetcode.com/problems/find-customer-referee/<br>

**Difficulty:** Easy<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-11-28 23:27 local time

**Runtime:** 428 ms (beats 93.62559999999995%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2205310169 codeHash=6f42e8e80cf03b2dc681903c77dcfc29e37fd17b42b7ab8a9ed3f53c0d6c9939 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql

SELECT name
FROM Customer
WHERE referee_id != 2 OR referee_id IS NULL;

```
