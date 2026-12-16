# 1278. Product Price at a Given Date
  
<br>**Problem:** https://leetcode.com/problems/product-price-at-a-given-date/<br>

**Difficulty:** Medium<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-16 19:05 local time

**Runtime:** 454 ms (beats 84.18609999999998%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2218442174 codeHash=ca3ccfd5da98084d8be0d715432628d878d930ba67b27984b3f4ec7395d85537 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql

WITH LatestPrice AS (
    SELECT
        product_id,
        MAX(change_date) AS latest_date
    FROM Products
    WHERE change_date <= '2019-08-16'
    GROUP BY product_id
)
SELECT
    p.product_id,
    COALESCE(pr.new_price, 10) AS price
FROM (
    SELECT DISTINCT product_id
    FROM Products
) p
LEFT JOIN LatestPrice lp
    ON p.product_id = lp.product_id
LEFT JOIN Products pr
    ON lp.product_id = pr.product_id
    AND lp.latest_date = pr.change_date;

```
