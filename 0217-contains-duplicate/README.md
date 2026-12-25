# 217. Contains Duplicate

- Difficulty: Easy
- Language: Python
- Topic: Array, Hash Set
- [LeetCode Problem](https://leetcode.com/problems/contains-duplicate/)

## Problem Summary
Return true if any element appears at least twice
in the array. Otherwise, return false.

## Example
Input: nums = [1, 2, 3, 1]  
Output: True

## Approach
Use a set to track previously seen numbers.
If a number is already present, return True.
Otherwise, add it to the set.
Return False if no duplicate is found.

## Complexity
- Time Complexity: O(n) average
- Space Complexity: O(n)

## Solution
[Python Code](./solution.py)
