# 1317. Monthly Transactions I
  
<br>**Problem:** https://leetcode.com/problems/monthly-transactions-i/<br>

**Difficulty:** Medium<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-01 22:30 local time

**Runtime:** 649 ms (beats 56.467399999999884%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2207350151 codeHash=a5c29429441facc547f078610a5ac08fdcb0bd6105edf7106a6f316a91b7c324 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql
SELECT
    DATE_FORMAT(trans_date, '%Y-%m') AS month,
    country,
    COUNT(*) AS trans_count,
    SUM(state = 'approved') AS approved_count,
    SUM(amount) AS trans_total_amount,
    SUM(CASE WHEN state = 'approved' THEN amount ELSE 0 END) AS approved_total_amount
FROM Transactions
GROUP BY month, country;
```
