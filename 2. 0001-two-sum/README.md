# 0001. Two Sum

- Difficulty: Easy
- Language: Python
- Topics: Array, Hash Map
- [LeetCode Problem](https://leetcode.com/problems/two-sum/)

## Problem Summary
Find two distinct indices whose values add up to the target.

## Example
Input: nums = [2, 7, 11, 15], target = 9  
Output: [0, 1]

## Approach
Store visited numbers and their indices in a dictionary.
For each number, check whether target - num is already
stored. If so, return both indices.

## Complexity
- Time: O(n) average
- Space: O(n)
