# 586. Customer Placing the Largest Number of Orders
  
<br>**Problem:** https://leetcode.com/problems/customer-placing-the-largest-number-of-orders/<br>

**Difficulty:** Easy<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-15 19:56 local time

**Runtime:** 433 ms (beats 77.85510000000008%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2217721342 codeHash=f08ffb4938c0389c349eaa6c2af4a7f451f688fa6ab468832071cb0255d24d3e notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql

SELECT customer_number
FROM Orders
GROUP BY customer_number
ORDER BY COUNT(*) DESC
LIMIT 1;

```
