# Search in Rotated Sorted Array

**Topic:** Arrays, Binary Search  
**Difficulty:** Medium  
**LeetCode:** 33

## Problem

There is an integer array `nums` sorted in ascending order with distinct values. Before being passed to your function, it may be rotated at an unknown pivot. Given the rotated array and an integer `target`, return the index of `target` if it is present; otherwise, return `-1`.

You must write an algorithm with `O(log n)` runtime complexity.

## Examples

**Example 1**
- Input: `nums = [4, 5, 6, 7, 0, 1, 2]`, `target = 0`
- Output: `4`

**Example 2**
- Input: `nums = [4, 5, 6, 7, 0, 1, 2]`, `target = 3`
- Output: `-1`

**Example 3**
- Input: `nums = [1]`, `target = 0`
- Output: `-1`

## Approach: Modified Binary Search

At every iteration, at least one half of the current search interval is sorted.

1. Calculate the middle index.
2. If `nums[mid]` equals the target, return `mid`.
3. If the left half is sorted, check whether the target lies within that half. If so, move `right`; otherwise, move `left`.
4. If the right half is sorted, check whether the target lies within that half. If so, move `left`; otherwise, move `right`.
5. If the search interval becomes empty, return `-1`.

## Python 3 Solution

```python
from typing import List

class Solution:
    def search(self, nums: List[int], target: int) -> int:
        left, right = 0, len(nums) - 1

        while left <= right:
            mid = left + (right - left) // 2

            if nums[mid] == target:
                return mid

            # Left half is sorted
            if nums[left] <= nums[mid]:
                if nums[left] <= target < nums[mid]:
                    right = mid - 1
                else:
                    left = mid + 1
            # Right half is sorted
            else:
                if nums[mid] < target <= nums[right]:
                    left = mid + 1
                else:
                    right = mid - 1

        return -1
```

## Complexity Analysis

- **Time Complexity:** `O(log n)` — the search interval is halved in each iteration.
- **Space Complexity:** `O(1)` — only a constant number of variables are used.

## Constraints

- `1 <= nums.length <= 5000`
- `-10^4 <= nums[i] <= 10^4`
- All values of `nums` are unique.
- `nums` is guaranteed to be rotated at some pivot.
- `-10^4 <= target <= 10^4`

**Practice Tip:** Dry-run the code with `[4, 5, 6, 7, 0, 1, 2]` for targets `0` and `3`. Track `left`, `mid`, and `right` at every step.
