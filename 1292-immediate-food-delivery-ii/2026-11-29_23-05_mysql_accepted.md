# 1292. Immediate Food Delivery II
  
<br>**Problem:** https://leetcode.com/problems/immediate-food-delivery-ii/<br>

**Difficulty:** Medium<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-11-29 23:05 local time

**Runtime:** 575 ms (beats 92.27690000000007%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2205967925 codeHash=a2b9a857dde82dbbd32efdf7fa24d3f6633262282807ac7478f972ac24948730 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql
SELECT
    ROUND(
        100.0 * SUM(order_date = customer_pref_delivery_date) / COUNT(*),
        2
    ) AS immediate_percentage
FROM Delivery
WHERE (customer_id, order_date) IN (
    SELECT customer_id, MIN(order_date)
    FROM Delivery
    GROUP BY customer_id
);
```
