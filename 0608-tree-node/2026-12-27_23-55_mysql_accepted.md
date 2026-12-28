# 608. Tree Node
  
<br>**Problem:** https://leetcode.com/problems/tree-node/<br>

**Difficulty:** Medium<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-27 23:55 local time

**Runtime:** 379 ms (beats 95.20190000000005%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2226147323 codeHash=8ebe5bba47fa2bbf7674021382c7249752342e28a933f0b7d4ae35a3cb2fc2b2 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql

SELECT
    id,
    CASE
        WHEN p_id IS NULL THEN 'Root'
        WHEN id IN (
            SELECT p_id
            FROM Tree
        ) THEN 'Inner'
        ELSE 'Leaf'
    END AS type
FROM Tree;

```
