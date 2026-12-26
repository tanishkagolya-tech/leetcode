# 27. Remove Element

**Difficulty:** Easy  
**Topic:** Array, Two Pointers

## Problem
Remove all occurrences of `val` from `nums` in-place and return the number of remaining elements (`k`).

## Approach: Two Pointers

- `j` traverses the entire array.
- `i` tracks the next position for a valid element.
- If `nums[j] != val`, copy it to `nums[i]` and increment `i`.
- Return `i`.

## Complexity
- **Time:** O(n)
- **Space:** O(1)

## Example
Input: `nums = [3,2,2,3]`, `val = 3`

Output: `2`

First two elements: `[2,2]`
