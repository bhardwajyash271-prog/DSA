# Find First and Last Position of Element in Sorted Array

**Topic:** Arrays, Binary Search  
**Difficulty:** Medium  
**LeetCode:** 34

## Problem

Given an array of integers `nums` sorted in non-decreasing order, find the starting and ending position of a given `target` value.

If the target is not found in the array, return `[-1, -1]`.

You must write an algorithm with `O(log n)` runtime complexity.

## Examples

**Example 1**
- Input: `nums = [5, 7, 7, 8, 8, 10]`, `target = 8`
- Output: `[3, 4]`

**Example 2**
- Input: `nums = [5, 7, 7, 8, 8, 10]`, `target = 6`
- Output: `[-1, -1]`

**Example 3**
- Input: `nums = []`, `target = 0`
- Output: `[-1, -1]`

## Approach: Two Binary Searches

Run binary search twice: once to find the first occurrence and once to find the last occurrence.

1. For the first occurrence, when `nums[mid] == target`, save `mid` and continue searching to the left.
2. For the last occurrence, when `nums[mid] == target`, save `mid` and continue searching to the right.
3. If no occurrence is found, return `-1` for that boundary.

## Python 3 Solution

```python
from typing import List

class Solution:
    def searchRange(self, nums: List[int], target: int) -> List[int]:
        def find_bound(is_first: bool) -> int:
            left, right = 0, len(nums) - 1
            answer = -1

            while left <= right:
                mid = left + (right - left) // 2

                if nums[mid] == target:
                    answer = mid
                    if is_first:
                        right = mid - 1
                    else:
                        left = mid + 1
                elif nums[mid] < target:
                    left = mid + 1
                else:
                    right = mid - 1

            return answer

        return [find_bound(True), find_bound(False)]
```

## Complexity Analysis

- **Time Complexity:** `O(log n)` — two binary searches, each taking logarithmic time.
- **Space Complexity:** `O(1)` auxiliary space — the search uses only a constant number of variables.

## Constraints

- `0 <= nums.length <= 10^5`
- `-10^9 <= nums[i] <= 10^9`
- `nums` is sorted in non-decreasing order.
- `-10^9 <= target <= 10^9`

**Practice Tip:** Dry-run with `[5, 7, 7, 8, 8, 10]` and target `8`. Observe how the first search keeps moving left and the second keeps moving right after finding the target.
