# 121. Best Time to Buy and Sell Stock

**Difficulty:** Easy  
**Topics:** Array, Greedy

## Problem
Given an array of stock prices, find the maximum profit possible by buying once and selling once. The buying day must come before the selling day.

## Approach: Track Minimum Price

- Initialize `min_price` with the first day's price.
- Initialize `max_profit` as 0.
- Traverse the prices.
- Update `min_price` whenever a lower price is found.
- Calculate the profit for each day.
- Update `max_profit` whenever a higher profit is found.
- Return `max_profit`.

## Complexity
- **Time:** O(n) — traverse the array once.
- **Space:** O(1) — use only constant extra variables.

## Example

Input: `prices = [7,1,5,3,6,4]`

Output: `5`

Explanation: Buy at 1 and sell at 6. Maximum profit = 6 - 1 = 5.
