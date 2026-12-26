# 26. Remove Duplicates from Sorted Array

- Difficulty: Easy
- Language: Python
- Topic: Array, Two Pointers
- [LeetCode Problem](https://leetcode.com/problems/remove-duplicates-from-sorted-array/)

## Problem Summary
Remove duplicates from a sorted array in place and return
the number of unique elements, `k`. The first `k` positions
must contain the unique values in sorted order.

## Example
Input: nums = [1, 1, 2, 2, 3]  
Output: 3  
First k elements: [1, 2, 3]

## Approach
Use `j` to scan the array and `i` to track the next
position to write. If `nums[j]` differs from the last
saved unique value, `nums[i - 1]`, write it at `nums[i]`
and increment `i`. Return `i`.

## Complexity
- Time: O(n)
- Extra space: O(1)

## Solution
[Python Code](./solution.py)
