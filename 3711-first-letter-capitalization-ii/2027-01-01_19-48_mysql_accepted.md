# 3711. First Letter Capitalization II
  
<br>**Problem:** https://leetcode.com/problems/first-letter-capitalization-ii/<br>

**Difficulty:** Hard<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2027-01-01 19:48 local time

**Runtime:** 378 ms (beats 72.7848000000001%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2229523449 codeHash=eba9de8c40d30a2008b2749f41e585f7946fe98a057a428cea4450d87e74f84a notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql
WITH RECURSIVE C AS (
    SELECT
        content_id,
        content_text,
        1 AS pos,
        1 AS word_start
    FROM user_content
    WHERE CHAR_LENGTH(content_text) > 0

    UNION ALL

    SELECT
        content_id,
        content_text,
        pos + 1,
        CASE
            WHEN SUBSTRING(content_text, pos, 1) = ' '
            THEN pos + 1
            ELSE word_start
        END
    FROM C
    WHERE pos < CHAR_LENGTH(content_text)
),
Formatted AS (
    SELECT
        content_id,
        content_text,
        pos,
        CASE
            WHEN SUBSTRING(content_text, pos, 1) REGEXP '^[A-Za-z]$'
            THEN
                CASE
                    WHEN LEFT(
                        SUBSTRING_INDEX(
                            SUBSTRING(content_text, word_start),
                            ' ', 1
                        ), 1
                    ) NOT REGEXP '^[A-Za-z]$'
                    THEN SUBSTRING(content_text, pos, 1)

                    WHEN SUBSTRING_INDEX(
                        SUBSTRING(content_text, word_start),
                        ' ', 1
                    ) REGEXP '^[A-Za-z]+(-[A-Za-z]+)+$'
                    THEN
                        CASE
                            WHEN pos = word_start
                              OR SUBSTRING(content_text, pos - 1, 1) = '-'
                            THEN UPPER(SUBSTRING(content_text, pos, 1))
                            ELSE LOWER(SUBSTRING(content_text, pos, 1))
                        END

                    ELSE
                        CASE
                            WHEN pos = word_start
                            THEN UPPER(SUBSTRING(content_text, pos, 1))
                            ELSE LOWER(SUBSTRING(content_text, pos, 1))
                        END
                END
            ELSE SUBSTRING(content_text, pos, 1)
        END AS new_char
    FROM C
)
SELECT
    u.content_id,
    u.content_text AS original_text,
    GROUP_CONCAT(
        f.new_char ORDER BY f.pos SEPARATOR ''
    ) AS converted_text
FROM user_content u
JOIN Formatted f
    ON u.content_id = f.content_id
GROUP BY u.content_id, u.content_text
ORDER BY u.content_id;
```
