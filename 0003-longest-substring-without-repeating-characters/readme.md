# LeetCode 3 – Longest Substring Without Repeating Characters

**Difficulty:** Medium

**Topics:** String, Hash Set, Sliding Window, Two Pointers

## Problem Statement

Given a string `s`, find the length of the longest substring without repeating characters.

## Examples

**Example 1**
```python
Input: s = "abcabcbb"
Output: 3
Explanation: "abc" is the longest substring.
```

**Example 2**
```python
Input: s = "bbbbb"
Output: 1
Explanation: "b" is the longest substring.
```

**Example 3**
```python
Input: s = "pwwkew"
Output: 3
Explanation: "wke" is the longest substring.
```

## Approach: Sliding Window + Hash Set

We maintain a window containing only unique characters.

### Variables

- `left`: Starting index of the window.
- `right`: Ending index of the window.
- `seen`: Set containing characters in the current window.
- `max_length`: Maximum valid window length.

### Algorithm

1. Iterate through the string using the `right` pointer.
2. If the current character already exists in the set, remove characters from the left until it becomes unique.
3. Add the current character to the set.
4. Calculate the window length using `right - left + 1`.
5. Update the maximum length.

## Python Solution

```python
class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        seen = set()
        left = 0
        max_length = 0

        for right in range(len(s)):
            while s[right] in seen:
                seen.remove(s[left])
                left += 1

            seen.add(s[right])

            max_length = max(
                max_length,
                right - left + 1
            )

        return max_length
```

## Complexity Analysis

| Complexity | Value |
|---|---|
| Time | O(n) |
| Space | O(min(n, k)) |

Each character is added and removed from the set at most once.

## Dry Run

Input: `abcabcbb`

| Character | Valid Window | Max Length |
|---|---|---|
| a | a | 1 |
| b | ab | 2 |
| c | abc | 3 |
| a | bca | 3 |
| b | cab | 3 |
| c | abc | 3 |
| b | cb | 3 |
| b | b | 3 |

**Final Output: 3**

## Key Learning

- Sliding Window
- Two Pointers
- Hash Set
- Avoiding duplicate characters
- Optimizing brute force from O(n²) to O(n)

## LeetCode

