# 53. Maximum Subarray

**Difficulty:** Medium  
**Topics:** Array, Dynamic Programming, Kadane's Algorithm

## Problem
Given an integer array, find the contiguous subarray with the largest sum and return that sum.

## Approach: Kadane's Algorithm

- Initialize `current_sum` and `max_sum` with the first element.
- Traverse the array from index 1.
- At each element, choose between:
  - Starting a new subarray from the current element.
  - Extending the previous subarray.
- Update `max_sum` whenever a larger sum is found.
- Return `max_sum`.

## Complexity
- **Time:** O(n) — traverse the array once.
- **Space:** O(1) — use only two variables.

## Example

Input: `nums = [-2,1,-3,4,-1,2,1,-5,4]`

Output: `6`

Explanation: The subarray `[4,-1,2,1]` has the maximum sum of 6.
