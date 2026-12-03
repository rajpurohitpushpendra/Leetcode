# 1480. Movie Rating
  
<br>**Problem:** https://leetcode.com/problems/movie-rating/<br>

**Difficulty:** Medium<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-03 22:27 local time

**Runtime:** 2411 ms (beats 6.511499999999687%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2208790237 codeHash=16c827a4242a3c2c14413163e0ba2fb64ed5bb1eaed6f03272dc71ba5f04aa34 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql
(SELECT name AS results
FROM Users u
JOIN MovieRating mr ON u.user_id = mr.user_id
GROUP BY u.user_id
ORDER BY COUNT(*) DESC, name ASC
LIMIT 1)

UNION ALL

(SELECT title AS results
FROM Movies m
JOIN MovieRating mr ON m.movie_id = mr.movie_id
WHERE created_at >= '2020-02-01'
  AND created_at < '2020-03-01'
GROUP BY m.movie_id
ORDER BY AVG(rating) DESC, title ASC
LIMIT 1);
```
