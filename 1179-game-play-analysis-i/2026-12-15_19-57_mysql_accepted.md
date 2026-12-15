# 1179. Game Play Analysis I
  
<br>**Problem:** https://leetcode.com/problems/game-play-analysis-i/<br>

**Difficulty:** Easy<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-15 19:57 local time

**Runtime:** 515 ms (beats 68.24210000000012%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2217722352 codeHash=db8fedc4070379549d4008a7c3df11975c2d83fe008ffae6564777680feb892d notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql

SELECT
    player_id,
    MIN(event_date) AS first_login
FROM Activity
GROUP BY player_id;

```
