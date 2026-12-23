# Daily DSA Practice

A collection of data structures and algorithms practice problems, Python solutions, explanations, and complexity analyses.

## 2026-12-22 — Count contiguous ranges with a target sum

**Pattern:** Prefix sums + hash map  
**Difficulty:** Medium

Given an integer list `nums` (which may contain negative numbers) and an integer `target`, return the number of nonempty contiguous subarrays whose sum equals `target`.

Example: `nums = [2, -1, 2, 0]`, `target = 3` → `2`.

### Approach

Maintain the running prefix sum and a frequency map of earlier prefix sums. At each position, a valid subarray ends here whenever an earlier prefix sum equals `prefix - target`. Add that frequency to the answer, then record the current prefix. Initially record prefix sum zero once so subarrays beginning at index zero are counted.

```python
from collections import defaultdict


def count_target_subarrays(nums: list[int], target: int) -> int:
    seen = defaultdict(int)
    seen[0] = 1
    prefix = answer = 0

    for value in nums:
        prefix += value
        answer += seen[prefix - target]
        seen[prefix] += 1

    return answer
```

### Complexity

- Time: **O(n)** expected, using hash map lookups.
- Space: **O(n)** in the worst case for distinct prefix sums.

### Edge cases

```python
assert count_target_subarrays([2, -1, 2, 0], 3) == 2
assert count_target_subarrays([0, 0, 0], 0) == 6
assert count_target_subarrays([], 4) == 0
assert count_target_subarrays([-1, -1, 1], -1) == 3
```
