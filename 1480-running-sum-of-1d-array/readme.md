# 1480. Running Sum of 1d Array

**Difficulty:** Easy

**Topics:** Array, Prefix Sum

## Approach: Running Sum

We maintain a variable `total` to store the cumulative sum of elements.

For every element:
1. Add the current number to `total`.
2. Append the updated total to the result array.
3. Return the result array after processing all elements.

## Example

**Input:**
```python
nums = [1, 2, 3, 4]
```

**Output:**
```python
[1, 3, 6, 10]
```

## Dry Run

| Number | Total | Result |
|---|---:|---|
| 1 | 1 | [1] |
| 2 | 3 | [1, 3] |
| 3 | 6 | [1, 3, 6] |
| 4 | 10 | [1, 3, 6, 10] |

## Complexity Analysis

- **Time Complexity:** O(n) — We traverse the array once.
- **Space Complexity:** O(n) — The result array stores n elements.

## Key Learning

Learned how to calculate cumulative sums using a running total and apply the Prefix Sum technique.
