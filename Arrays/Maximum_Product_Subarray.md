# Maximum Product Subarray

**Topic:** Arrays, Dynamic Programming  
**Difficulty:** Medium  
**LeetCode:** 152

## Problem

Given an integer array `nums`, find a contiguous non-empty subarray that has the largest product, and return the product.

## Examples

**Example 1**
- Input: `nums = [2, 3, -2, 4]`
- Output: `6`
- Explanation: The subarray `[2, 3]` has the largest product, which is `6`.

**Example 2**
- Input: `nums = [-2, 0, -1]`
- Output: `0`
- Explanation: The result cannot be `2` because `[-2, -1]` is not contiguous.

## Approach: Track Maximum and Minimum Products

A negative number can turn a small (negative) product into a large positive product. Therefore, track both the maximum and minimum product ending at the current position.

1. Initialize `current_max`, `current_min`, and `answer` with the first element.
2. For each next number, swap `current_max` and `current_min` if the number is negative.
3. Update the maximum and minimum products ending at this position.
4. Update the overall answer.

## Python 3 Solution

```python
from typing import List

class Solution:
    def maxProduct(self, nums: List[int]) -> int:
        current_max = current_min = answer = nums[0]

        for num in nums[1:]:
            if num < 0:
                current_max, current_min = current_min, current_max

            current_max = max(num, current_max * num)
            current_min = min(num, current_min * num)
            answer = max(answer, current_max)

        return answer
```

## Complexity Analysis

- **Time Complexity:** `O(n)` — each element is processed once.
- **Space Complexity:** `O(1)` — only a constant number of variables are used.

## Constraints

- `1 <= nums.length <= 2 * 10^4`
- `-10 <= nums[i] <= 10`
- The product of any subarray of `nums` is guaranteed to fit in a 32-bit integer.

**Practice Tip:** Dry-run the solution with `[2, 3, -2, 4]` and `[-2, 0, -1]`. Pay special attention to how a negative number swaps the maximum and minimum products.
