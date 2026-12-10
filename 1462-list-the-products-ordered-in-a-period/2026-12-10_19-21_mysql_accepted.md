# 1462. List the Products Ordered in a Period
  
<br>**Problem:** https://leetcode.com/problems/list-the-products-ordered-in-a-period/<br>

**Difficulty:** Easy<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-10 19:21 local time

**Runtime:** 1001 ms (beats 32.365899999999904%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2214001985 codeHash=2869ce735a52831409aad149dfb766e8a873acfc4f41edadc86585ab8ed18755 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql

SELECT
    p.product_name,
    SUM(o.unit) AS unit
FROM Products p
JOIN Orders o
    ON p.product_id = o.product_id
WHERE o.order_date >= '2020-02-01'
  AND o.order_date < '2020-03-01'
GROUP BY p.product_id, p.product_name
HAVING SUM(o.unit) >= 100;

```
