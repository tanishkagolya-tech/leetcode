# 560. Subarray Sum Equals K

**Difficulty:** Medium  
**Topic:** Array, Hash Map, Prefix Sum  
**Platform:** LeetCode

## Problem Statement

Given an array of integers `nums` and an integer `k`, return the total number of continuous, non-empty subarrays whose sum equals `k`.

## Example

**Input:**
```python
nums = [1, 1, 1]
k = 2
```

**Output:**
```python
2
```

**Explanation:**

There are two subarrays whose sum equals 2:

- `[1, 1]` (first and second elements)
- `[1, 1]` (second and third elements)

## Approach: Prefix Sum + Hash Map

We use a prefix sum and dictionary to efficiently count subarrays.

1. Initialize `prefix_sum = 0` and `count = 0`.
2. Create a dictionary `prefix_count = {0: 1}` to store previously seen prefix sums and their frequencies.
3. Traverse the array and add each number to `prefix_sum`.
4. Calculate `needed = prefix_sum - k`.
5. Check how many times `needed` has appeared in the dictionary.
6. Add that frequency to `count`.
7. Update the frequency of the current prefix sum.
8. Return the final count.

## Python Solution

See [solution.py](solution.py).

## Complexity Analysis

- **Time Complexity:** O(n) – We traverse the array once.
- **Space Complexity:** O(n) – The dictionary stores prefix sum frequencies.

## Key Learning

- Understanding Prefix Sum.
- Using a Hash Map to store frequencies.
- Finding continuous subarrays efficiently.
- Handling negative numbers and repeated prefix sums.

**Status:** Accepted ✅
