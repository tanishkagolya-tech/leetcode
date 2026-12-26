# 238. Product of Array Except Self

**Difficulty:** Medium  
**Topics:** Array, Prefix Sum, Prefix & Suffix Products

## Problem
Return an array where each element is the product of all elements in the original array except the element at that index.

Division is not allowed.

## Approach: Prefix and Suffix Products

- Initialize the answer array with 1.
- Use a prefix variable to calculate the product of elements to the left.
- Store each prefix product in the answer array.
- Traverse backwards using a suffix variable.
- Multiply each answer element by its corresponding suffix product.
- Return the answer array.

## Complexity
- **Time:** O(n) — two traversals of the array.
- **Auxiliary Space:** O(1) — excluding the output array.

## Example

Input: `nums = [1,2,3,4]`

Output: `[24,12,8,6]`
