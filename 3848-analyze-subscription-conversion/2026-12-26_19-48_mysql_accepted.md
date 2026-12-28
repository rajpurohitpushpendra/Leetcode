# 3848. Analyze Subscription Conversion 
  
<br>**Problem:** https://leetcode.com/problems/analyze-subscription-conversion/<br>

**Difficulty:** Medium<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-26 19:48 local time

**Runtime:** 311 ms (beats 76.45659999999997%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2225231728 codeHash=c78c76dd4d4428d629f81c5cbd4bb46c73398efab76498887b429da260914c91 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql

SELECT
    user_id,
    ROUND(AVG(CASE
        WHEN activity_type = 'free_trial'
        THEN activity_duration
    END), 2) AS trial_avg_duration,

    ROUND(AVG(CASE
        WHEN activity_type = 'paid'
        THEN activity_duration
    END), 2) AS paid_avg_duration

FROM UserActivity
GROUP BY user_id
HAVING
    SUM(activity_type = 'free_trial') > 0
    AND SUM(activity_type = 'paid') > 0
ORDER BY user_id;

```
