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

## Solution
[Python Code](./solution.py)
