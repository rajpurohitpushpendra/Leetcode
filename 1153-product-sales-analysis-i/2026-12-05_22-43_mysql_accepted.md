# 1153. Product Sales Analysis I
  
<br>**Problem:** https://leetcode.com/problems/product-sales-analysis-i/<br>

**Difficulty:** Easy<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-05 22:43 local time

**Runtime:** 1155 ms (beats 88.15970000000007%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2210227633 codeHash=212650faed561c1d479f28ab7c0335a89140c0a35348011a0931e85d911115fe notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql
SELECT
    p.product_name,
    s.year,
    s.price
FROM Sales s
JOIN Product p
    ON s.product_id = p.product_id;
```
