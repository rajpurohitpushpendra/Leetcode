# 1625. Group Sold Products By The Date
  
<br>**Problem:** https://leetcode.com/problems/group-sold-products-by-the-date/<br>

**Difficulty:** Easy<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-24 23:30 local time

**Runtime:** 474 ms (beats 54.119700000000016%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2224171015 codeHash=5c9d28c852e4824c81ffb30ef23621093ed21b8b99dad880a4e66a72f3304c74 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql

SELECT
    sell_date,
    COUNT(DISTINCT product) AS num_sold,
    GROUP_CONCAT(
        DISTINCT product
        ORDER BY product
        SEPARATOR ','
    ) AS products
FROM Activities
GROUP BY sell_date
ORDER BY sell_date;

```
