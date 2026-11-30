# Best Time to Buy and Sell Stock

**Topic:** Arrays, Greedy  
**Difficulty:** Easy  
**LeetCode:** 121

## Problem

You are given an array `prices` where `prices[i]` is the price of a given stock on the `i`th day.

Choose one day to buy one stock and a different day in the future to sell it. Return the maximum profit you can achieve. If you cannot achieve any profit, return `0`.

## Examples

**Example 1**
- Input: `prices = [7, 1, 5, 3, 6, 4]`
- Output: `5`
- Explanation: Buy on day 2 at price `1` and sell on day 5 at price `6`. Profit = `6 - 1 = 5`.

**Example 2**
- Input: `prices = [7, 6, 4, 3, 1]`
- Output: `0`
- Explanation: No profitable transaction is possible.

## Approach: One Pass (Greedy)

Track the minimum price seen so far and the maximum profit possible at each day.

1. Initialize `min_price` with the first price and `max_profit` with `0`.
2. For each price, calculate the profit if you sell on that day.
3. Update `max_profit` if this profit is larger.
4. Update `min_price` if the current price is lower.

## Python 3 Solution

```python
from typing import List

class Solution:
    def maxProfit(self, prices: List[int]) -> int:
        min_price = prices[0]
        max_profit = 0

        for price in prices[1:]:
            max_profit = max(max_profit, price - min_price)
            min_price = min(min_price, price)

        return max_profit
```

## Complexity Analysis

- **Time Complexity:** `O(n)` — the prices are traversed once.
- **Space Complexity:** `O(1)` — only two variables are used.

## Constraints

- `1 <= prices.length <= 10^5`
- `0 <= prices[i] <= 10^4`

**Practice Tip:** Dry-run the solution with `[7, 1, 5, 3, 6, 4]`. Track `min_price` and `max_profit` after each day.
