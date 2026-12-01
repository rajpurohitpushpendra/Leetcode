# 619. Biggest Single Number
  
<br>**Problem:** https://leetcode.com/problems/biggest-single-number/<br>

**Difficulty:** Easy<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-01 22:29 local time

**Runtime:** 538 ms (beats 39.099900000000034%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2207349435 codeHash=7d6d83f06ba6328cc9074d6d976bb28f442d02042da8db66f83fe1c7f0c326a5 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql
SELECT
    CASE
        WHEN COUNT(*) = 1 THEN MAX(num)
        ELSE NULL
    END AS num
FROM MyNumbers
GROUP BY num
ORDER BY num DESC
LIMIT 1;
```
