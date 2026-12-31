# 3530. Odd and Even Transactions
  
<br>**Problem:** https://leetcode.com/problems/odd-and-even-transactions/<br>

**Difficulty:** Medium<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2027-01-01 00:24 local time

**Runtime:** 237 ms (beats 86.9445%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2229074749 codeHash=856f149a3984fff81e5431b3593e9a9d2d04a97b3f5eb5256c18aaac9a57b09e notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql
SELECT
    transaction_date,
    SUM(CASE WHEN amount % 2 = 1 THEN amount ELSE 0 END) AS odd_sum,
    SUM(CASE WHEN amount % 2 = 0 THEN amount ELSE 0 END) AS even_sum
FROM transactions
GROUP BY transaction_date
ORDER BY transaction_date;
```
