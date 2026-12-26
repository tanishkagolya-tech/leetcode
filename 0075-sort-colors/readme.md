# 75. Sort Colors

**Difficulty:** Medium

**Topics:** Array, Two Pointers, Sorting

## Approach: Dutch National Flag Algorithm

We use three pointers:

- `low`: Position where the next 0 should go.
- `mid`: Current element being checked.
- `high`: Position where the next 2 should go.

### Algorithm

1. If `nums[mid] == 0`, swap it with `nums[low]`, then increment both pointers.
2. If `nums[mid] == 1`, increment `mid`.
3. If `nums[mid] == 2`, swap it with `nums[high]` and decrement `high`.
4. Continue until `mid > high`.

**Important:** When swapping a 2, we don't increment `mid` because the incoming element hasn't been checked yet.

## Complexity Analysis

- **Time Complexity:** O(n) — Each element is processed a constant number of times.
- **Space Complexity:** O(1) — Sorting is done in-place using three pointers.

## Key Learning

Learned how to use three pointers to sort an array in-place without using built-in sorting functions.
