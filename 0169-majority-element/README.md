# 169. Majority Element

- Difficulty: Easy
- Language: Python
- Topic: Array, Hash Map
- [LeetCode Problem](https://leetcode.com/problems/majority-element/)

## Problem Summary
Find the element that appears more than n // 2 times
in an array of length n. A majority element is guaranteed.

## Example
Input: nums = [3, 2, 3]  
Output: 3

## Approach
Count each number's frequency using a dictionary.
Return the number whose frequency exceeds n // 2.

## Complexity
- Time: O(n) average
- Space: O(n)


**##optimize solution**
## Approach
Use the Boyer–Moore Voting Algorithm to maintain a
candidate and a vote count. Matching values increase
the count, while different values decrease it. When
the count reaches zero, select a new candidate.

## Complexity
- Time: O(n)
- Space: O(1)


## Solution
[Python Code](./solution.py)
