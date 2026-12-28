# 3891. Find Category Recommendation Pairs
  
<br>**Problem:** https://leetcode.com/problems/find-category-recommendation-pairs/<br>

**Difficulty:** Hard<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-26 19:30 local time

**Runtime:** 517 ms (beats 95.43449999999987%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2225220074 codeHash=8d51b57e4f1dce53314749862ae0a7797252aae39c47b41f02ef842c32d6c3ae notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql
SELECT
    p1.category AS category1,
    p2.category AS category2,
    COUNT(DISTINCT pp1.user_id) AS customer_count
FROM ProductPurchases pp1
JOIN ProductInfo p1
    ON pp1.product_id = p1.product_id
JOIN ProductPurchases pp2
    ON pp1.user_id = pp2.user_id
JOIN ProductInfo p2
    ON pp2.product_id = p2.product_id
WHERE p1.category < p2.category
GROUP BY p1.category, p2.category
HAVING COUNT(DISTINCT pp1.user_id) >= 3
ORDER BY
    customer_count DESC,
    category1 ASC,
    category2 ASC;
```
