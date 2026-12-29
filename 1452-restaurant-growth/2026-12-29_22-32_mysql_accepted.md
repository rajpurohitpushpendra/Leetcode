# 1452. Restaurant Growth
  
<br>**Problem:** https://leetcode.com/problems/restaurant-growth/<br>

**Difficulty:** Medium<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-29 22:32 local time

**Runtime:** 319 ms (beats 70.08689999999997%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2227588717 codeHash=0b5241c44649cabfd76463fe2af2f8f46b6d3aeec895df7a0ed3b3be5447c245 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql

WITH daily AS (
    SELECT
        visited_on,
        SUM(amount) AS amount
    FROM Customer
    GROUP BY visited_on
),
rolling AS (
    SELECT
        visited_on,
        SUM(amount) OVER (
            ORDER BY visited_on
            ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
        ) AS amount,
        ROW_NUMBER() OVER (
            ORDER BY visited_on
        ) AS rn
    FROM daily
)
SELECT
    visited_on,
    amount,
    ROUND(amount / 7, 2) AS average_amount
FROM rolling
WHERE rn >= 7
ORDER BY visited_on;

```
