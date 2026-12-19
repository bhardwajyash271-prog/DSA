# Subarray Sum Equals K

**LeetCode:** 560  
**Difficulty:** Medium  
**Topic:** Array, Prefix Sum, Hash Map

## Problem

Given an array of integers `nums` and an integer `k`, return the total number of continuous subarrays whose sum equals `k`.

### Example

```text
Input: nums = [1, 1, 1], k = 2
Output: 2
```

**Explanation:** The two subarrays are `[1, 1]` starting at index 0 and `[1, 1]` starting at index 1.

## Approach: Prefix Sum + Hash Map

1. Maintain a running prefix sum while traversing the array.
2. If `prefix_sum - k` has appeared before, those occurrences represent subarrays ending at the current index with sum `k`.
3. Store the frequency of each prefix sum in a hash map.
4. Initialize the map with `{0: 1}` to count subarrays that start at index 0.

This approach also works when the array contains negative numbers.

## Python 3 Solution

```python
def subarraySum(nums, k):
    prefix_sum = 0
    count = 0
    prefix_frequency = {0: 1}

    for num in nums:
        prefix_sum += num

        count += prefix_frequency.get(prefix_sum - k, 0)

        prefix_frequency[prefix_sum] = (
            prefix_frequency.get(prefix_sum, 0) + 1
        )

    return count


# Example
nums = [1, 1, 1]
k = 2
print(subarraySum(nums, k))  # Output: 2
```

## Complexity Analysis

- **Time Complexity:** O(n) — each element is processed once, with average O(1) hash map operations.
- **Space Complexity:** O(n) — the hash map can store up to n + 1 prefix sums.
