# 595. Big Countries
  
<br>**Problem:** https://leetcode.com/problems/big-countries/<br>

**Difficulty:** Easy<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-06 22:16 local time

**Runtime:** 268 ms (beats 88.49689999999995%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2210918636 codeHash=271f0b9af074d54d043def8edf054d940821555ea7a52072bebe90218e605448 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql

SELECT
    name,
    population,
    area
FROM World
WHERE area >= 3000000
   OR population >= 25000000;

```
