# 1182. Game Play Analysis IV
  
<br>**Problem:** https://leetcode.com/problems/game-play-analysis-iv/<br>

**Difficulty:** Medium<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-24 23:01 local time

**Runtime:** 530 ms (beats 76.26480000000004%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2224152185 codeHash=9b684c48d748212fa564c985c9fd9b9e86fc0de07131f4d393598946aa26fd20 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql

SELECT
    ROUND(
        COUNT(DISTINCT a.player_id) * 1.0 /
        (SELECT COUNT(DISTINCT player_id)
         FROM Activity),
        2
    ) AS fraction
FROM Activity a
JOIN (
    SELECT
        player_id,
        MIN(event_date) AS first_login
    FROM Activity
    GROUP BY player_id
) f
ON a.player_id = f.player_id
AND a.event_date = DATE_ADD(f.first_login, INTERVAL 1 DAY);

```
