# Find Minimum in Rotated Sorted Array

**Topic:** Arrays, Binary Search  
**Difficulty:** Medium  
**LeetCode:** 153

## Problem

Suppose an array of length `n`, sorted in ascending order, is rotated between `1` and `n` times. Given the rotated array `nums` with unique elements, return the minimum element.

You must write an algorithm that runs in `O(log n)` time.

## Examples

**Example 1**
- Input: `nums = [3, 4, 5, 1, 2]`
- Output: `1`
- Explanation: The original array was `[1, 2, 3, 4, 5]` and was rotated four times.

**Example 2**
- Input: `nums = [4, 5, 6, 7, 0, 1, 2]`
- Output: `0`

**Example 3**
- Input: `nums = [11, 13, 15, 17]`
- Output: `11`

## Approach: Binary Search

The minimum is the point where the sorted order wraps around.

1. Initialize `left = 0` and `right = len(nums) - 1`.
2. While `left < right`, calculate the middle index.
3. If `nums[mid] > nums[right]`, the minimum is to the right of `mid`, so set `left = mid + 1`.
4. Otherwise, the minimum is at `mid` or to its left, so set `right = mid`.
5. When the pointers meet, return `nums[left]`.

## Python 3 Solution

```python
from typing import List

class Solution:
    def findMin(self, nums: List[int]) -> int:
        left, right = 0, len(nums) - 1

        while left < right:
            mid = left + (right - left) // 2

            if nums[mid] > nums[right]:
                left = mid + 1
            else:
                right = mid

        return nums[left]
```

## Complexity Analysis

- **Time Complexity:** `O(log n)` — the search interval is halved in each iteration.
- **Space Complexity:** `O(1)` — only a constant number of variables are used.

## Constraints

- `n == nums.length`
- `1 <= n <= 5000`
- `-5000 <= nums[i] <= 5000`
- All integers in `nums` are unique.
- `nums` is sorted and rotated between `1` and `n` times.

**Practice Tip:** Dry-run the algorithm with `[4, 5, 6, 7, 0, 1, 2]` and track `left`, `mid`, and `right` after each iteration.
