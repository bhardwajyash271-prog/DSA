# Merge Sorted Array

**Topic:** Arrays, Two Pointers  
**Difficulty:** Easy  
**LeetCode:** 88

## Problem

You are given two integer arrays `nums1` and `nums2`, sorted in non-decreasing order, and two integers `m` and `n`, representing the number of valid elements in each array.

Merge `nums2` into `nums1` as one sorted array. Store the result inside `nums1` without returning it.

## Examples

**Example 1**
- Input: `nums1 = [1, 2, 3, 0, 0, 0]`, `m = 3`, `nums2 = [2, 5, 6]`, `n = 3`
- Output: `[1, 2, 2, 3, 5, 6]`

**Example 2**
- Input: `nums1 = [1]`, `m = 1`, `nums2 = []`, `n = 0`
- Output: `[1]`

**Example 3**
- Input: `nums1 = [0]`, `m = 0`, `nums2 = [1]`, `n = 1`
- Output: `[1]`

## Approach: Three Pointers

Merge from the end so that valid elements in `nums1` are not overwritten.

1. Set `i = m - 1` and `j = n - 1` to the last valid elements.
2. Set `k = m + n - 1` to the last position in `nums1`.
3. Place the larger of `nums1[i]` and `nums2[j]` at `nums1[k]`.
4. Move the corresponding pointer backwards.
5. Continue until all elements of `nums2` have been placed.

## Python 3 Solution

```python
from typing import List

class Solution:
    def merge(self, nums1: List[int], m: int, nums2: List[int], n: int) -> None:
        i, j, k = m - 1, n - 1, m + n - 1

        while j >= 0:
            if i >= 0 and nums1[i] > nums2[j]:
                nums1[k] = nums1[i]
                i -= 1
            else:
                nums1[k] = nums2[j]
                j -= 1
            k -= 1
```

## Complexity Analysis

- **Time Complexity:** `O(m + n)` — each element is processed at most once.
- **Space Complexity:** `O(1)` — the merge is performed in-place.

## Constraints

- `nums1.length == m + n`
- `nums2.length == n`
- `0 <= m, n <= 200`
- `1 <= m + n <= 200`
- `-10^9 <= nums1[i], nums2[j] <= 10^9`

**Practice Tip:** Dry-run with `nums1 = [1, 2, 3, 0, 0, 0]` and `nums2 = [2, 5, 6]`. Track all three pointers after each comparison.
