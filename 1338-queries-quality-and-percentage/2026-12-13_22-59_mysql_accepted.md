# 1338. Queries Quality and Percentage
  
<br>**Problem:** https://leetcode.com/problems/queries-quality-and-percentage/<br>

**Difficulty:** Easy<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-13 22:59 local time

**Runtime:** 378 ms (beats 74.31910000000005%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2216333949 codeHash=586fa8037f480e4091cb2a6ff4870adabfab6afb54ed0c0444352395b5e753b5 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql
SELECT
    query_name,
    ROUND(AVG(rating / position), 2) AS quality,
    ROUND(
        AVG(CASE WHEN rating < 3 THEN 1 ELSE 0 END) * 100,
        2
    ) AS poor_query_percentage
FROM Queries
GROUP BY query_name;
```
