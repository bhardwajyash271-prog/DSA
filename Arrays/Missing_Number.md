# Missing Number

**Topic:** Arrays, Bit Manipulation  
**Difficulty:** Easy  
**LeetCode:** 268

## Problem

Given an array `nums containing `n distinct numbers in the range `[0, n]`, return the only number in that range that is missing from the array.

## Examples

**Example 1**

- Input: `nums = [3, 0, 1]`
- Output: `2`
- Explanation: The numbers from 0 to 3 are `[0, 1, 2, 3]`; only 2 is missing.

**Example 2**

- Input: `nums = [0, 1]`
- Output: `2`

**Example 3**

- Input: `nums = [9,6,4,2,3,5,7,0,1]`
- Output: `8`

## Approach: XOR

XOR has two useful properties:

- `x ^ x = 0`
- `x ^ 0 = x`

XOR all the numbers from `0` to `n`, then XOR all array elements. Every number that appears in both cancels out, leaving the missing number.

## Python 3 Solution

```python
from typing import List

class Solution:
    def missingNumber(self, nums: List[int]) -> int:
        missing = len(nums)

        for i, num in enumerate(nums):
            missing ^= i ^ num

        return missing
```

## Complexity Analysis

- **Time Complexity:** `O(n)` — one traversal of the array.
- **Space Complexity:** `O(1)` — only one extra variable is used.

## Constraints

- `n == nums.length`
- `1 <= n <= 10^4`
- `0 <= nums[i] <= n`
- All the numbers of `nums` are unique.

**Practice Tip:** Dry-run the XOR operations for `[3, 0, 1]` and observe how matching values cancel out.
