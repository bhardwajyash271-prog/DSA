# Max Consecutive Ones

**Topic:** Arrays  
**Difficulty:** Easy  
**LeetCode:** 485

## Problem

Given a binary array `nums`, return the maximum number of consecutive `1`s in the array.

## Examples

**Example 1**

- Input: `nums = [1, 1, 0, 1, 1, 1]`
- Output: `3`
- Explanation: The last three elements are consecutive 1s.

**Example 2**

- Input: `nums = [1, 0, 1, 1, 0, 1]`
- Output: `2`

## Approach: Single Traversal

Traverse the array once:

1. If the current element is `1`, increase the current streak.
2. Otherwise, reset the current streak to `0`.
3. Update the maximum streak after each element.

## Python 3 Solution

```python
from typing import List

class Solution:
    def findMaxConsecutiveOnes(self, nums: List[int]) -> int:
        max_count = 0
        current_count = 0

        for num in nums:
            if num == 1:
                current_count += 1
                max_count = max(max_count, current_count)
            else:
                current_count = 0

        return max_count
```

## Complexity Analysis

- **Time Complexity:** `O(n)` — the array is traversed once.
- **Space Complexity:** `O(1)` — only two variables are used.

## Constraints

- `1 <= nums.length <= 10^5`
- `nums[i]` is either `0` or `1`.

**Practice Tip:** Dry-run the solution with `[1, 1, 0, 1, 1, 1]` and track `current_count` and `max_count`.
