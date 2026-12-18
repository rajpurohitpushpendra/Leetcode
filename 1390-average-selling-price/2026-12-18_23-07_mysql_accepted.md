# 1390. Average Selling Price
  
<br>**Problem:** https://leetcode.com/problems/average-selling-price/<br>

**Difficulty:** Easy<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-18 23:07 local time

**Runtime:** 690 ms (beats 89.09109999999986%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2220004733 codeHash=051bf8edc942662f30b003fac942a06a931e844cfdd31c9e189b9b8fd17118ca notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql

SELECT
    p.product_id,
    ROUND(
        COALESCE(
            SUM(p.price * u.units) / SUM(u.units),
            0
        ), 2
    ) AS average_price
FROM Prices p
LEFT JOIN UnitsSold u
    ON p.product_id = u.product_id
    AND u.purchase_date BETWEEN p.start_date AND p.end_date
GROUP BY p.product_id;

```
