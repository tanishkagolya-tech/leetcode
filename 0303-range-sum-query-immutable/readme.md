# 303. Range Sum Query - Immutable

**Difficulty:** Easy

**Topics:** Array, Prefix Sum

## Approach: Prefix Sum

We create a prefix sum array to store cumulative sums.

Instead of calculating the sum of a range every time, we use the prefix array to answer queries in constant time.

### Algorithm

1. Initialize the prefix array with `[0]`.
2. Traverse the input array.
3. Add each element to the previous prefix sum.
4. To calculate a range sum, use:

   `prefix[right + 1] - prefix[left]`

5. Return the result.

## Example

**Input:**
```python
nums = [-2, 0, 3, -5, 2, -1]
```

**Prefix Array:**
```python
[0, -2, -2, 1, -4, -2, -3]
```

**Query:**
```python
sumRange(2, 5)
```

**Calculation:**
```python
prefix[6] - prefix[2]
= -3 - (-2)
= -1
```

## Complexity Analysis

- **Time Complexity:** O(n) for building the prefix array.
- **Query Time:** O(1) per range query.
- **Overall Time:** O(n + q), where q is the number of queries.
- **Space Complexity:** O(n) for storing the prefix array.

## Key Learning

Learned how prefix sums allow us to answer range-sum queries efficiently without repeatedly traversing the original array.
