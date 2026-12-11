# 1135. Customers Who Bought All Products
  
<br>**Problem:** https://leetcode.com/problems/customers-who-bought-all-products/<br>

**Difficulty:** Medium<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-12 00:34 local time

**Runtime:** 700 ms (beats 37.64060000000008%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2214980871 codeHash=ffee1f24a60793db5a6f10d36daaaf1b95948679d175a7bbc66c26aaca15fb56 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql

SELECT customer_id
FROM Customer
GROUP BY customer_id
HAVING COUNT(DISTINCT product_key) = (
    SELECT COUNT(*)
    FROM Product
);

```
