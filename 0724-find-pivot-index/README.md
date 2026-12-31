# 724. Find Pivot Index

**Difficulty:** Easy

**Topics:** Array, Prefix Sum

## Approach: Prefix Sum

We calculate the total sum of the array first.

Then we traverse the array while maintaining `leftSum`.

For every index, calculate the right sum using:

`rightSum = totalSum - leftSum - nums[i]`

If the left sum equals the right sum, return the current index.

Otherwise, add the current element to `leftSum` and continue.

If no pivot index is found, return `-1`.

## Example

**Input:**
```python
nums = [1, 7, 3, 6, 5, 6]
```

**Output:**
```python
3
```

At index 3:

- Left sum = 1 + 7 + 3 = 11
- Right sum = 5 + 6 = 11

Both sums are equal, so index 3 is the pivot index.

## Complexity Analysis

- **Time Complexity:** O(n) — One traversal to calculate the total sum and another to find the pivot.
- **Space Complexity:** O(1) — Only a few variables are used.

## Key Learning

Learned how to use total sum and running left sum to efficiently calculate the right sum and find the pivot index.
