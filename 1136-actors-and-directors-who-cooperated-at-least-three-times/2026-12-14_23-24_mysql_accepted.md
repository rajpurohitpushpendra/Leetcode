# 1136. Actors and Directors Who Cooperated At Least Three Times
  
<br>**Problem:** https://leetcode.com/problems/actors-and-directors-who-cooperated-at-least-three-times/<br>

**Difficulty:** Easy<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-14 23:24 local time

**Runtime:** 892 ms (beats 5.028399999999977%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2217108606 codeHash=0733a0bca6f65de8e5368c29850b59e8182007bdee1e0d326578df16ecd22a57 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql

SELECT
    actor_id,
    director_id
FROM ActorDirector
GROUP BY actor_id, director_id
HAVING COUNT(*) >= 3;

```
