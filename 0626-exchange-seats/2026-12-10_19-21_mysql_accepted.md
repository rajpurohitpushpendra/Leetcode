# 626. Exchange Seats
  
<br>**Problem:** https://leetcode.com/problems/exchange-seats/<br>

**Difficulty:** Medium<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-10 19:21 local time

**Runtime:** 479 ms (beats 23.259299999999975%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2214001623 codeHash=2a6b39df8fad504d399636ef8c9df925d44bf3dd8c86c46da7704b97a20ec7b7 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql

SELECT
    CASE
        WHEN id % 2 = 1 AND id != (SELECT MAX(id) FROM Seat)
            THEN id + 1
        WHEN id % 2 = 0
            THEN id - 1
        ELSE id
    END AS id,
    student
FROM Seat
ORDER BY id;

```
