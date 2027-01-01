
# LeetCode 643 - Maximum Average Subarray I

## Problem
Given an integer array `nums` consisting of `n` elements and an integer `k`, find the contiguous subarray of length `k` that has the maximum average value.

Return the maximum average.

## Approach: Sliding Window

1. Calculate the sum of the first `k` elements.
2. Store it in `window_sum` and `max_sum`.
3. Slide the window one element at a time.
4. Remove the element leaving the window.
5. Add the new element entering the window.
6. Update `max_sum` whenever a larger sum is found.
7. Return `max_sum / k`.

## Complexity Analysis

- **Time Complexity:** O(n)
- **Space Complexity:** O(1)

## Key Concept
Sliding Window Technique

Instead of calculating the sum of every subarray from scratch, we update the existing window sum by removing the previous element and adding the next element.

## Language
Python 3
