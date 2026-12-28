# 3792. Find Invalid IP Addresses
  
<br>**Problem:** https://leetcode.com/problems/find-invalid-ip-addresses/<br>

**Difficulty:** Hard<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-28 22:34 local time

**Runtime:** 412 ms (beats 14.457200000000341%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2226828132 codeHash=c83a51d543f165ea9851fe49d60f72fa93cd9b4e08ffa38f0ed5cae582d689a5 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql

SELECT
    ip,
    COUNT(*) AS invalid_count
FROM logs
WHERE ip NOT REGEXP '^((25[0-5]|2[0-4][0-9]|1[0-9]{2}|[1-9]?[0-9])\\.){3}(25[0-5]|2[0-4][0-9]|1[0-9]{2}|[1-9]?[0-9])$'
GROUP BY ip
ORDER BY invalid_count DESC, ip DESC;

```
