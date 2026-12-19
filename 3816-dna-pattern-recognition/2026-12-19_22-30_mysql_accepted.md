# 3816. DNA Pattern Recognition 
  
<br>**Problem:** https://leetcode.com/problems/dna-pattern-recognition/<br>

**Difficulty:** Medium<br>
**Topics:** Database<br>
**Language:** mysql<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-19 22:30 local time

**Runtime:** 220 ms (beats 99.28359999999998%)
**Memory:** 0 MB (beats 100%)


<!-- leetgit:submissionId=2220680813 codeHash=d4754335f8ae1b2152726a62d71d9aebf3419f63e8251397942ec926c6ae22d1 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```mysql
SELECT
    sample_id,
    dna_sequence,
    species,
    CASE WHEN dna_sequence LIKE 'ATG%' THEN 1 ELSE 0 END AS has_start,
    CASE WHEN dna_sequence LIKE '%TAA'
           OR dna_sequence LIKE '%TAG'
           OR dna_sequence LIKE '%TGA'
         THEN 1 ELSE 0 END AS has_stop,
    CASE WHEN dna_sequence LIKE '%ATAT%' THEN 1 ELSE 0 END AS has_atat,
    CASE WHEN dna_sequence LIKE '%GGG%' THEN 1 ELSE 0 END AS has_ggg
FROM Samples
ORDER BY sample_id;
```
