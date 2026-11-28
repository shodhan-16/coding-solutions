# Merge Strings Alternately

![Difficulty](https://img.shields.io/badge/Difficulty-Easy-green)

## Problem

You are given two strings `word1` and `word2`. Merge the strings by adding letters in alternating order, starting with `word1`. If a string is longer than the other, append the additional letters onto the end of the merged string.

Return  *the merged string.* 

 

Original
Python
 **Example 1:** 

```
Input: word1 = "abc", word2 = "pqr"
Output: "apbqcr"
Explanation: The merged string will be merged as so:
word1:  a   b   c
word2:    p   q   r
merged: a p b q c r

```

 **Example 2:** 

```
Input: word1 = "ab", word2 = "pqrs"
Output: "apbqrs"
Explanation: Notice that as word2 is longer, "rs" is appended to the end.
word1:  a   b 
word2:    p   q   r   s
merged: a p b q   r   s

```

 **Example 3:** 

```
Input: word1 = "abcd", word2 = "pq"
Output: "apbqcd"
Explanation: Notice that as word1 is longer, "cd" is appended to the end.
word1:  a   b   c   d
word2:    p   q 
merged: a p b q c   d

```

 

 **Constraints:** 

- 1 <= word1.length, word2.length <= 100
- word1 and word2 consist of lowercase English letters.

## Solution

**Language:** Python  
**Runtime:** 15 ms (beats 81.48%)  
**Memory:** 12.2 MB (beats 44.03%)  
**Submitted:** 2026-11-28T07:30:18.808Z  

```py
class Solution(object):
    def mergeAlternately(self, word1, word2):
        i = j = 0
        merged = ""
        len_w1 = len(word1)
        len_w2 = len(word2)
        while i < len_w1 and j < len_w2:
            merged += word1[i] + word2[j]
            i += 1
            j += 1
        if i < len_w1:
            merged += word1[i:] 
        else :
            merged += word2[j:]
        return merged

        
```

---

[View on LeetCode](https://leetcode.com/problems/merge-strings-alternately/)