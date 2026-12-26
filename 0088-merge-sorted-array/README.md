# 88. Merge Sorted Array

**Difficulty:** Easy  
**Topics:** Array, Two Pointers

## Problem
Merge two sorted arrays, `nums1` and `nums2`, into `nums1` in non-decreasing order.

Modify `nums1` in-place.

## Approach: Three Pointers

- `i = m - 1`: Points to the last actual element of `nums1`.
- `j = n - 1`: Points to the last element of `nums2`.
- `k = m + n - 1`: Points to the last position of `nums1`.
- Compare elements from the end and place the larger element at `nums1[k]`.
- Move the corresponding pointer backwards.
- Copy any remaining elements from `nums2`.

## Complexity
- **Time:** O(m + n)
- **Space:** O(1)

## Example
Input:
`nums1 = [1,2,3,0,0,0]`, `m = 3`
`nums2 = [2,5,6]`, `n = 3`

Output:
`[1,2,2,3,5,6]`
