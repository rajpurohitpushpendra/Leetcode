# 1174. Sales Analysis III
  
<br>**Problem:** https://leetcode.com/problems/sales-analysis-iii/<br>

**Difficulty:** Easy<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-28 22:41 local time

**Runtime:** 1050 ms (beats 86.65720000000023%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2226833372 codeHash=87d5cc449d91fe7e7c24222544cc1b3fa17b1457122c4f91d8b909cdafb31c11 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql

SELECT
    p.product_id,
    p.product_name
FROM Product p
JOIN Sales s
    ON p.product_id = s.product_id
GROUP BY p.product_id, p.product_name
HAVING MIN(s.sale_date) >= '2019-01-01'
   AND MAX(s.sale_date) <= '2019-03-31';

```
