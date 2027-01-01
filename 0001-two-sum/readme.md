# LeetCode 1 — Two Sum

**Difficulty:** Easy  
**Topics:** Array, Hash Map  
**Language:** Python

## 1. Problem Statement

Given an array of integers `nums` and an integer `target`, return the indices of the two numbers whose sum is equal to the target.

**Rules:**
- Each input has exactly one solution.
- You cannot use the same element twice.
- You can return the answer in any order.

## 2. Example

**Input:**
```python
nums = [2, 7, 11, 15]
target = 9
```

**Output:**
```python
[0, 1]
```

**Explanation:**

`nums[0] + nums[1] = 2 + 7 = 9`

Therefore, the answer is `[0, 1]`.

## 3. Approach 1 — Brute Force

Check every possible pair using two nested loops.

```python
class Solution:
    def twoSum(self, nums, target):
        for i in range(len(nums)):
            for j in range(i + 1, len(nums)):
                if nums[i] + nums[j] == target:
                    return [i, j]
```

**Complexity:**
- Time: O(n²)
- Space: O(1)

## 4. Approach 2 — Optimal Hash Map

Use a dictionary to store previously visited numbers and their indices.

For every number, calculate:

`needed = target - current`

If `needed` already exists in the dictionary, return its index and the current index.

Otherwise, store the current number and its index.

### Python Solution

```python
class Solution:
    def twoSum(self, nums, target):
        seen = {}

        for i in range(len(nums)):
            current = nums[i]
            needed = target - current

            if needed in seen:
                return [seen[needed], i]

            seen[current] = i
```

## 5. Dry Run

**Input:**
```python
nums = [2, 7, 11, 15]
target = 9
```

| Index | Current | Needed | Result |
|---|---:|---:|---|
| 0 | 2 | 7 | Store `{2: 0}` |
| 1 | 7 | 2 | Found 2 at index 0 |

**Final Output:**
```python
[0, 1]
```

## 6. Complexity Analysis

| Approach | Time Complexity | Space Complexity |
|---|---|---|
| Brute Force | O(n²) | O(1) |
| Hash Map | O(n) average | O(n) |

The Hash Map approach is faster because dictionary lookups take O(1) average time.

## 7. Important Concepts Learned

- Array traversal
- Nested loops
- Python dictionaries
- Hash Map lookup
- Complement technique
- Time and space complexity

## 8. Key Takeaway

Instead of checking every pair, calculate the number needed to reach the target and check whether it has already been visited.

**Pattern:** `needed = target - current`

This technique is useful in many array and Hash Map problems.

---

**LeetCode Problem:** [Two Sum](https://leetcode.com/problems/two-sum/)

