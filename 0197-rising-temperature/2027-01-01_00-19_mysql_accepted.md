# 197. Rising Temperature
  
<br>**Problem:** https://leetcode.com/problems/rising-temperature/<br>

**Difficulty:** Easy<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2027-01-01 00:19 local time

**Runtime:** 443 ms (beats 62.697100000000056%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2229073368 codeHash=a19a6efe03f81605a4b98ab8bfb54a1959356300dfe11792a40ced44cae1efa9 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql
SELECT w1.id
FROM Weather w1
JOIN Weather w2
    ON DATEDIFF(w1.recordDate, w2.recordDate) = 1
WHERE w1.temperature > w2.temperature;
```
