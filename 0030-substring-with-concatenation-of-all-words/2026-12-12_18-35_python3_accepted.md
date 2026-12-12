# 30. Substring with Concatenation of All Words
  
<br>**Problem:** https://leetcode.com/problems/substring-with-concatenation-of-all-words/<br>

**Difficulty:** Hard<br>
**Topics:** Hash Table, String, Sliding Window<br>
**Language:** python3<br>
**Status:** Accepted<br>
**Submitted:** 2026-12-12 18:35 local time

**Runtime:** 25 ms (beats 57.68740000000004%)
**Memory:** 19.9 MB (beats 38.839299999999994%)


<!-- leetgit:submissionId=2215423572 codeHash=f89c8b91daf9d97230d6ca2babc95dc6f0e3a3cdccf9b6e9b491e0c129270616 notesHash=e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 -->

## Solution

```python3

from collections import Counter

class Solution:
    def findSubstring(self, s: str, words: List[str]) -> List[int]:

        if not s or not words:
            return []

        word_len = len(words[0])
        word_count = len(words)
        total_len = word_len * word_count

        word_freq = Counter(words)
        result = []

        for i in range(word_len):
            left = i
            seen = Counter()
            count = 0

            for right in range(i, len(s) - word_len + 1, word_len):

                word = s[right:right + word_len]

                if word in word_freq:
                    seen[word] += 1
                    count += 1

                    while seen[word] > word_freq[word]:
                        left_word = s[left:left + word_len]
                        seen[left_word] -= 1
                        left += word_len
                        count -= 1

                    if count == word_count:
                        result.append(left)

                else:
                    seen.clear()
                    count = 0
                    left = right + word_len

        return result

```
