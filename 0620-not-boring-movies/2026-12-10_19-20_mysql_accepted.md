# 620. Not Boring Movies
  
<br>**Problem:** https://leetcode.com/problems/not-boring-movies/<br>

**Difficulty:** Easy<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-10 19:20 local time

**Runtime:** 840 ms (beats 5.019499999999973%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2214001206 codeHash=d042d13a9d046262868241d4f3b162c062bc5cb5eae372d9e8e9b1fa6fa91b95 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql

SELECT *
FROM Cinema
WHERE id % 2 = 1
AND description != 'boring'
ORDER BY rating DESC;

```
