# 3767. Find Students Who Improved
  
<br>**Problem:** https://leetcode.com/problems/find-students-who-improved/<br>

**Difficulty:** Medium<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2027-01-01 19:50 local time

**Runtime:** 303 ms (beats 51.11740000000002%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2229524387 codeHash=c671679b26eec0c6924a9edac47d7b504c4f4198d4f7779a96488e9a1777231b notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql
WITH RankedScores AS (
    SELECT
        student_id,
        subject,
        score,
        ROW_NUMBER() OVER (
            PARTITION BY student_id, subject
            ORDER BY exam_date ASC
        ) AS rn_first,
        ROW_NUMBER() OVER (
            PARTITION BY student_id, subject
            ORDER BY exam_date DESC
        ) AS rn_latest
    FROM Scores
),
FirstLatest AS (
    SELECT
        f.student_id,
        f.subject,
        f.score AS first_score,
        l.score AS latest_score
    FROM RankedScores f
    JOIN RankedScores l
        ON f.student_id = l.student_id
        AND f.subject = l.subject
    WHERE f.rn_first = 1
      AND l.rn_latest = 1
)
SELECT
    student_id,
    subject,
    first_score,
    latest_score
FROM FirstLatest
WHERE latest_score > first_score
ORDER BY student_id, subject;
```
