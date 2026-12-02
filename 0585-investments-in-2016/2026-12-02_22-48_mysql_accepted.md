# 585. Investments in 2016
  
<br>**Problem:** https://leetcode.com/problems/investments-in-2016/<br>

**Difficulty:** Medium<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-02 22:48 local time

**Runtime:** 1094 ms (beats 7.5528000000000315%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2208095119 codeHash=f57f7bbf06e98c75da3bf1cc136e0fb0346be8ae0acf32970687ab05cdf3b540 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql
SELECT ROUND(SUM(tiv_2016), 2) AS tiv_2016
FROM Insurance
WHERE tiv_2015 IN (
    SELECT tiv_2015
    FROM Insurance
    GROUP BY tiv_2015
    HAVING COUNT(*) > 1
)
AND (lat, lon) IN (
    SELECT lat, lon
    FROM Insurance
    GROUP BY lat, lon
    HAVING COUNT(*) = 1
);
```
