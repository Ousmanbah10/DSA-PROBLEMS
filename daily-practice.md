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


## 2026-12-23 — Longest stable sensor interval

**Pattern:** Sliding window + monotonic deques  
**Difficulty:** Medium

Given integer sensor readings and a nonnegative tolerance, return the length of the longest contiguous interval in which the maximum reading minus the minimum reading is at most the tolerance. Return zero for an empty list.

Example: `readings = [4, 7, 5, 6, 10], tolerance = 2` → `3` (the interval [7, 5, 6]).

### Approach

Maintain two deques of indices: one with decreasing readings for the maximum and one with increasing readings for the minimum. Extend the right boundary and discard dominated indices. While the difference exceeds the tolerance, advance the left boundary and remove expired indices. Every valid window ending at the current right boundary is no longer than the maintained window, so track its maximum length.

```python
from collections import deque


def longest_stable_interval(readings: list[int], tolerance: int) -> int:
    maxima, minima = deque(), deque()
    left = best = 0

    for right, value in enumerate(readings):
        while maxima and readings[maxima[-1]] <= value:
            maxima.pop()
        while minima and readings[minima[-1]] >= value:
            minima.pop()
        maxima.append(right)
        minima.append(right)

        while readings[maxima[0]] - readings[minima[0]] > tolerance:
            if maxima[0] == left:
                maxima.popleft()
            if minima[0] == left:
                minima.popleft()
            left += 1

        best = max(best, right - left + 1)

    return best
```

### Complexity

- Time: **O(n)**, since each index enters and leaves each deque at most once.
- Space: **O(n)** in the worst case.

### Edge cases

```python
assert longest_stable_interval([4, 7, 5, 6, 10], 2) == 3
assert longest_stable_interval([], 0) == 0
assert longest_stable_interval([3, 3, 3], 0) == 3
assert longest_stable_interval([-5, -2, -4], 3) == 3
assert longest_stable_interval([1, 9, 1], 0) == 1
```


## 2026-12-24 — Nearest charging station along a blocked corridor

**Pattern:** Multi-source breadth-first search (BFS)  
**Difficulty:** Medium

A corridor is represented by a list of integers: `0` marks a charging station, `1` marks an ordinary position, and `-1` marks a blocked position. Moving one position left or right costs one step; blocked positions cannot be entered or crossed. Return a list containing the minimum number of steps from each position to any reachable station, or -1 if no station is reachable (including blocked positions).

Example: `[1, 0, 1, 1, -1, 1, 1, 0]` → `[1, 0, 1, 2, -1, 2, 1, 0]`.

### Approach

Treat each accessible position as a vertex connected to its accessible neighbors. Initialize a queue with every station at distance zero. Expand the queue in increasing distance order, assigning each unvisited accessible neighbor its parent's distance plus one. Because all moves cost one and all stations start together, the first visit to a position gives its minimum distance to any station.

```python
from collections import deque


def nearest_station(corridor: list[int]) -> list[int]:
    n = len(corridor)
    distances = [-1] * n
    queue = deque()

    for i, value in enumerate(corridor):
        if value == 0:
            distances[i] = 0
            queue.append(i)

    while queue:
        i = queue.popleft()
        for j in (i - 1, i + 1):
            if 0 <= j < n and corridor[j] != -1 and distances[j] == -1:
                distances[j] = distances[i] + 1
                queue.append(j)

    return distances
```

### Complexity

- Time: **O(n)**, because each position is scanned once and enqueued at most once, with at most two neighbors examined per dequeue.
- Space: **O(n)** for the output and up to O(n) auxiliary space for the queue.

### Edge cases

```python
assert nearest_station([1, 0, 1, 1, -1, 1, 1, 0]) == [1, 0, 1, 2, -1, 2, 1, 0]
assert nearest_station([]) == []
assert nearest_station([1, -1, 1]) == [-1, -1, -1]
assert nearest_station([0, -1, 1]) == [0, -1, -1]
assert nearest_station([0, 1, 1, 1, 0]) == [0, 1, 2, 1, 0]
assert nearest_station([0, 0]) == [0, 0]
```


## 2026-12-25 — Minimum capacity for ordered supply deliveries

**Pattern:** Binary search on the answer  
**Difficulty:** Medium

A sequence of supply crates has positive integer weights. A truck must deliver all crates in their original order, using at most `days` trips. Each trip carries a contiguous group of crates whose total weight cannot exceed the truck's capacity. Given the weights and a positive integer `days`, find the smallest integer capacity that makes delivery possible. Return zero if there are no crates.

Example: `weights = [3, 1, 4, 2, 5], days = 3` → `6`, using groups [3, 1], [4, 2], [5].

### Approach

The capacity must be at least the heaviest crate and at most the sum of all weights. For a proposed capacity, greedily load as many consecutive crates as possible before starting another trip. This minimizes the number of trips: no other first trip can cover more crates, and the same reasoning applies to the remaining crates. If a capacity is feasible, every larger capacity is also feasible. Binary search for the first feasible capacity.

```python
def minimum_capacity(weights: list[int], days: int) -> int:
    if not weights:
        return 0

    def feasible(capacity: int) -> bool:
        trips, load = 1, 0
        for weight in weights:
            if load + weight > capacity:
                trips += 1
                load = 0
            load += weight
        return trips <= days

    left, right = max(weights), sum(weights)
    while left < right:
        mid = (left + right) // 2
        if feasible(mid):
            right = mid
        else:
            left = mid + 1
    return left
```

### Complexity

- Time: **O(n log(S - M + 2))**, where n is the number of crates, S is their total weight and M is the maximum weight. Each feasibility check scans the list once.
- Space: **O(1)** auxiliary space.

### Edge cases

```python
assert minimum_capacity([3, 1, 4, 2, 5], 3) == 6
assert minimum_capacity([], 2) == 0
assert minimum_capacity([7], 1) == 7
assert minimum_capacity([2, 3, 4], 1) == 9
assert minimum_capacity([2, 3, 4], 5) == 4
assert minimum_capacity([5, 5, 5, 5], 2) == 10
```


## 2026-12-26 — Maximum reward from non-overlapping maintenance jobs

**Pattern:** Dynamic programming + binary search  
**Difficulty:** Medium

Each maintenance job is represented by a tuple `(start, end, reward)`, where start < end and reward is a nonnegative integer. A technician can perform only one job at a time, but a job may begin exactly when another ends. Return the maximum total reward obtainable by selecting compatible jobs. Selecting no jobs is allowed.

Example: `jobs = [(1, 4, 6), (3, 5, 8), (4, 7, 7), (7, 9, 4)]` → `17`, by selecting the first, third and fourth jobs.

### Approach

Sort jobs by ending time. Let dp[i] be the maximum reward obtainable from the first i sorted jobs. For each job, binary search the earlier ending times to find how many jobs end no later than its start. Either skip the current job and keep dp[i-1], or take it and add its reward to the optimal compatible prefix. These two choices cover every feasible selection.

```python
from bisect import bisect_right


def maximum_reward(jobs: list[tuple[int, int, int]]) -> int:
    ordered = sorted(jobs, key=lambda job: job[1])
    ends = [end for _, end, _ in ordered]
    dp = [0] * (len(ordered) + 1)

    for i, (start, end, reward) in enumerate(ordered):
        compatible = bisect_right(ends, start, 0, i)
        dp[i + 1] = max(dp[i], reward + dp[compatible])

    return dp[-1]
```

### Complexity

- Time: **O(n log n)** for sorting and n binary searches.
- Space: **O(n)** auxiliary space for the sorted copy, ending times and DP array.

### Edge cases

```python
assert maximum_reward([(1, 4, 6), (3, 5, 8), (4, 7, 7), (7, 9, 4)]) == 17
assert maximum_reward([]) == 0
assert maximum_reward([(2, 3, 5)]) == 5
assert maximum_reward([(0, 3, 4), (1, 3, 9), (2, 3, 6)]) == 9
assert maximum_reward([(2, 4, 3), (0, 2, 5)]) == 8
assert maximum_reward([(0, 5, 20), (0, 2, 6), (2, 5, 7)]) == 20
assert maximum_reward([(0, 1, 0)]) == 0
```


## 2026-12-27 — When a cable network becomes fully connected

**Pattern:** Union find (disjoint set union)  
**Difficulty:** Medium

A mountain rescue team is wiring together `n` huts, numbered from `0` to `n - 1`. Cables are installed one at a time in the order given by `cables`, where each pair `(a, b)` joins huts `a` and `b` in both directions. A cable is redundant if its two huts could already reach each other, directly or through other huts, before it was installed.

Return a tuple `(installed, redundant)`, where `installed` is the smallest number of cables after which every hut can reach every other hut, and `redundant` is how many of those installed cables were redundant. Return `(-1, -1)` if the huts are never all connected. A single hut is connected before any cable is installed.

### Examples

- Input: `n = 5, cables = [(0, 1), (2, 3), (1, 0), (1, 2), (0, 3), (3, 4), (4, 0)]`  
  Output: `(6, 2)`. The sixth cable brings in hut 4. The third and fifth cables joined huts that were already connected.
- Input: `n = 4, cables = [(0, 1), (1, 2), (2, 0)]`  
  Output: `(-1, -1)`. Hut 3 is never reached.

### Constraints

- `1 <= n <= 100_000`
- `0 <= len(cables) <= 200_000`
- `0 <= a, b < n`; repeated cables and cables from a hut to itself may appear.

### Approach

Keep each connected group of huts as a tree in a union-find structure, with the root identifying the group. Initially there are `n` groups. For each cable, find the roots of its two huts:

- If the roots differ, merge the groups and reduce the group count by one.
- If the roots match, the huts were already connected, so the cable is redundant.

The network first becomes fully connected at the moment the group count reaches one, so the scan can stop there. Attaching the smaller group beneath the larger one and shortening paths during each lookup keeps the trees shallow.

There is also a useful check on the answer: connecting `n` huts always takes exactly `n - 1` merges, so `redundant = installed - (n - 1)` whenever the network becomes connected.

```python
def connect_huts(n: int, cables: list[tuple[int, int]]) -> tuple[int, int]:
    if n == 1:
        return 0, 0

    parent = list(range(n))
    size = [1] * n

    def find(hut: int) -> int:
        while parent[hut] != hut:
            parent[hut] = parent[parent[hut]]
            hut = parent[hut]
        return hut

    groups = n
    redundant = 0

    for installed, (a, b) in enumerate(cables, start=1):
        root_a, root_b = find(a), find(b)
        if root_a == root_b:
            redundant += 1
            continue

        if size[root_a] < size[root_b]:
            root_a, root_b = root_b, root_a
        parent[root_b] = root_a
        size[root_a] += size[root_b]
        groups -= 1

        if groups == 1:
            return installed, redundant

    return -1, -1
```

### Complexity

- Time: **O(n + m α(n))**, where m is the number of cables and α is the inverse Ackermann function, which is effectively constant in practice.
- Space: **O(n)** for the parent and size arrays.

### Edge cases

- One hut needs no cables, so any cables supplied are ignored.
- With several huts and no cables, the network is never connected.
- A cable from a hut to itself, or a repeat of an earlier cable, is redundant.
- Cables installed after the network is connected do not affect the result.

### Test cases

```python
assert connect_huts(5, [(0, 1), (2, 3), (1, 0), (1, 2), (0, 3), (3, 4), (4, 0)]) == (6, 2)
assert connect_huts(4, [(0, 1), (1, 2), (2, 0)]) == (-1, -1)
assert connect_huts(1, []) == (0, 0)
assert connect_huts(1, [(0, 0)]) == (0, 0)
assert connect_huts(3, []) == (-1, -1)
assert connect_huts(2, [(0, 0), (0, 1), (1, 0)]) == (2, 1)
assert connect_huts(4, [(0, 1), (2, 3), (1, 2)]) == (3, 0)
```


## 2026-12-28 — Shortest distinguishing call sign prefixes

**Pattern:** Trie (prefix tree)  
**Difficulty:** Medium

A radio dispatcher selects a crew by typing the start of its call sign. The console locks onto a crew as soon as the typed text is a prefix of exactly one call sign. If a complete call sign is also the beginning of a longer one, no prefix singles it out, so the dispatcher types it in full and confirms it.

Given a list of distinct call signs, return a list holding the text the dispatcher must type for each one, in the original order. This is the shortest prefix that belongs to no other call sign, or the whole call sign if no such prefix exists.

### Examples

- Input: `call_signs = ["falcon", "fable", "raven", "rave", "otter"]`  
  Output: `["fal", "fab", "raven", "rave", "o"]`. The prefix `"fa"` fits two crews, so a third letter is needed. Every prefix of `"rave"` also begins `"raven"`, so it is typed in full.
- Input: `call_signs = ["delta"]`  
  Output: `["d"]`. With only one crew, a single letter is enough.

### Constraints

- `0 <= len(call_signs) <= 50_000`
- Each call sign is a nonempty string of lowercase English letters, and all call signs are distinct.
- The total length of all call signs is at most `200_000`.

### Approach

Insert every call sign into a trie. Each node represents one prefix and stores how many call signs pass through it, which is exactly the number of call signs that begin with that prefix.

To find the answer for a call sign, walk down the trie one letter at a time:

- If the node's count is one, the current prefix belongs to this call sign alone. Counts never increase on the way down, and this is the first node with a count of one, so the prefix is the shortest possible.
- If the walk ends without finding such a node, the call sign is a prefix of another one, so return it in full.

Comparing every pair of call signs would repeat the same letter comparisons many times. The trie shares that work, visiting each letter once while building and at most once while searching.

```python
class TrieNode:
    __slots__ = ("children", "count")

    def __init__(self) -> None:
        self.children: dict[str, "TrieNode"] = {}
        self.count = 0


def distinguishing_prefixes(call_signs: list[str]) -> list[str]:
    root = TrieNode()

    for call_sign in call_signs:
        node = root
        for letter in call_sign:
            if letter not in node.children:
                node.children[letter] = TrieNode()
            node = node.children[letter]
            node.count += 1

    def shortest_prefix(call_sign: str) -> str:
        node = root
        for length, letter in enumerate(call_sign, start=1):
            node = node.children[letter]
            if node.count == 1:
                return call_sign[:length]
        return call_sign

    return [shortest_prefix(call_sign) for call_sign in call_signs]
```

### Complexity

Let S be the total number of letters across all call signs.

- Time: **O(S)** expected, using hash map lookups for child nodes.
- Space: **O(S)** for the trie in the worst case, when few prefixes are shared, and for the returned prefixes.

### Edge cases

- An empty list produces an empty result.
- A single call sign always needs just its first letter.
- A call sign that begins another one is returned in full.
- Call signs that differ only in their last letter also need every letter.

### Test cases

```python
assert distinguishing_prefixes(["falcon", "fable", "raven", "rave", "otter"]) == ["fal", "fab", "raven", "rave", "o"]
assert distinguishing_prefixes([]) == []
assert distinguishing_prefixes(["delta"]) == ["d"]
assert distinguishing_prefixes(["a", "ab", "abc"]) == ["a", "ab", "abc"]
assert distinguishing_prefixes(["north", "south", "east"]) == ["n", "s", "e"]
assert distinguishing_prefixes(["unita", "unitb"]) == ["unita", "unitb"]
assert distinguishing_prefixes(["kite", "kitchen", "king"]) == ["kite", "kitc", "kin"]
```


## 2026-12-29 — Heaviest steady section of a hanging mobile

**Pattern:** Binary tree + postorder traversal  
**Difficulty:** Medium

A sculptor builds a hanging mobile in the shape of a binary tree. Each node is an ornament with a positive integer weight, and up to two smaller sections hang from its left and right sides. A section consists of an ornament together with everything hanging below it, and an empty side weighs zero.

An ornament is level if the total weights hanging from its left and right sides differ by at most `tolerance`. A section is steady if every ornament in it is level. Given the root of the mobile and a nonnegative integer `tolerance`, return the total weight of the heaviest steady section, or zero if the mobile is empty.

### Examples

Both examples use this mobile:

```text
        2
      /   \
     3     1
    / \   /
   4   5 6
```

- Input: the mobile above, `tolerance = 2`  
  Output: `12`. The section headed by 3 is steady because its sides weigh 4 and 5. The ornament with weight 1 has sides weighing 6 and 0, so neither its section nor the whole mobile is steady.
- Input: the mobile above, `tolerance = 6`  
  Output: `21`. The sides of the root weigh 12 and 7, and every other ornament is level too, so the whole mobile is steady.

### Constraints

- The mobile contains between `0` and `100_000` ornaments.
- The height of the mobile is at most `500`.
- `1 <= weight <= 10_000`
- `0 <= tolerance <= 1_000_000_000`

### Approach

Whether a section is steady depends on facts about its two sides, so process both sides before the ornament that holds them. This is a postorder traversal. For each section, return two values:

- its total weight, which is the ornament's weight plus the weights of both sides;
- whether it is steady, which requires both sides to be steady and their weights to differ by at most `tolerance`.

Whenever a section is steady, compare its total weight with the best found so far. An empty side has weight zero and counts as steady, which handles missing children without special cases.

The total weight must be returned even for an unsteady section, because the ornaments above it still need that weight. Recomputing the weights separately at every ornament could take quadratic time in a tall, narrow mobile, while returning both values together visits each ornament only once.

```python
from __future__ import annotations

from dataclasses import dataclass


@dataclass
class Ornament:
    weight: int
    left: Ornament | None = None
    right: Ornament | None = None


def heaviest_steady_section(root: Ornament | None, tolerance: int) -> int:
    heaviest = 0

    def inspect(ornament: Ornament | None) -> tuple[int, bool]:
        nonlocal heaviest
        if ornament is None:
            return 0, True

        left_weight, left_steady = inspect(ornament.left)
        right_weight, right_steady = inspect(ornament.right)

        total = ornament.weight + left_weight + right_weight
        is_level = abs(left_weight - right_weight) <= tolerance
        steady = left_steady and right_steady and is_level

        if steady:
            heaviest = max(heaviest, total)
        return total, steady

    inspect(root)
    return heaviest
```

### Complexity

- Time: **O(n)**, where n is the number of ornaments, since each one is visited once with constant work.
- Space: **O(h)** for the recursion stack, where h is the height of the mobile.

### Edge cases

- An empty mobile has no sections, so the answer is zero.
- A single ornament is always steady because both of its sides weigh zero.
- With a tolerance of zero, the two sides of every ornament in a steady section must weigh exactly the same.
- An ornament can be level while its section is not steady, because the problem may lie further down.
- The heaviest steady section may be a single ornament at the bottom of the mobile.

### Test cases

```python
mobile = Ornament(
    2,
    Ornament(3, Ornament(4), Ornament(5)),
    Ornament(1, Ornament(6)),
)
assert heaviest_steady_section(mobile, 2) == 12
assert heaviest_steady_section(mobile, 6) == 21
assert heaviest_steady_section(mobile, 0) == 6

assert heaviest_steady_section(None, 3) == 0
assert heaviest_steady_section(Ornament(8), 0) == 8
assert heaviest_steady_section(Ornament(1, Ornament(7), Ornament(7)), 0) == 15

chain = Ornament(1, Ornament(2, Ornament(3)))
assert heaviest_steady_section(chain, 0) == 3
assert heaviest_steady_section(chain, 3) == 5
assert heaviest_steady_section(chain, 5) == 6

level_root = Ornament(1, Ornament(2, Ornament(4)), Ornament(6))
assert heaviest_steady_section(level_root, 0) == 6
```


## 2026-12-30 — Start times for an elevator repair crew

**Pattern:** Two heaps + event simulation  
**Difficulty:** Medium

A building company has `technicians` interchangeable technicians who repair elevators. Each request is a tuple `(arrival, urgency, duration)`: the minute it is reported, how urgent it is, and how many minutes the repair takes. Any technician can handle any request, one at a time, and a repair is never interrupted once it begins.

Whenever a technician is free and requests are waiting, a repair begins immediately. The waiting request with the highest urgency goes first. Ties go to the earlier arrival, and then to the smaller index in `requests`. At any given minute, new arrivals join the waiting list and finished technicians become free before any repair is assigned.

Return a list in which position `i` holds the minute when the repair for `requests[i]` begins. The requests may be given in any order.

### Examples

Both examples use `requests = [(0, 2, 5), (1, 1, 3), (2, 4, 2), (5, 3, 1)]`.

- Input: the requests above, `technicians = 1`  
  Output: `[0, 8, 5, 7]`. The first repair keeps the only technician busy until minute 5. By then the other three requests are waiting, and they are handled in order of urgency: 4, 3, 1.
- Input: the requests above, `technicians = 2`  
  Output: `[0, 1, 4, 5]`. The second technician takes request 1 at minute 1 and request 2 at minute 4. Request 3 arrives at minute 5, just as the first technician becomes free.

### Constraints

- `0 <= len(requests) <= 100_000`
- `1 <= technicians <= 100_000`
- `0 <= arrival <= 1_000_000_000`
- `1 <= urgency <= 1_000_000_000`
- `1 <= duration <= 1_000_000_000`

### Approach

Two questions come up repeatedly: which waiting request is the most urgent, and which busy technician finishes next? A heap answers each one efficiently.

- `waiting` holds requests that have arrived but not started, keyed by `(-urgency, arrival, index)`. Python's `heapq` is a min-heap, so negating the urgency brings the most urgent request to the top, and the remaining fields apply the tie-breaking rules.
- `busy` holds the finishing times of repairs in progress. Its size is the number of occupied technicians.

Sort the request indices by arrival, then move a clock from one event to the next. At each stop, add every request that has arrived, release every technician who has finished, and assign waiting requests while someone is free.

After the assignments, nothing can change until the next arrival or the next finishing time. If requests are still waiting, every technician is occupied, so the clock moves to whichever of those two events comes first. If nothing is waiting, a technician becoming free has no effect, so the clock can move straight to the next arrival. Jumping between events keeps the running time independent of how large the time values are.

```python
from heapq import heappop, heappush


def repair_start_times(
    requests: list[tuple[int, int, int]], technicians: int
) -> list[int]:
    by_arrival = sorted(range(len(requests)), key=lambda i: requests[i][0])
    starts = [0] * len(requests)
    waiting: list[tuple[int, int, int]] = []
    busy: list[int] = []
    upcoming = 0
    now = 0

    while upcoming < len(by_arrival) or waiting:
        if not waiting:
            now = max(now, requests[by_arrival[upcoming]][0])
        elif upcoming < len(by_arrival):
            now = min(busy[0], requests[by_arrival[upcoming]][0])
        else:
            now = busy[0]

        while upcoming < len(by_arrival):
            index = by_arrival[upcoming]
            arrival, urgency, _ = requests[index]
            if arrival > now:
                break
            heappush(waiting, (-urgency, arrival, index))
            upcoming += 1

        while busy and busy[0] <= now:
            heappop(busy)

        while waiting and len(busy) < technicians:
            _, _, index = heappop(waiting)
            starts[index] = now
            heappush(busy, now + requests[index][2])

    return starts
```

### Complexity

- Time: **O(n log n)**, where n is the number of requests. Sorting costs O(n log n), and each request enters and leaves each heap at most once.
- Space: **O(n)** for the sorted indices, the heaps, and the returned list.

### Edge cases

- With no requests, the result is an empty list.
- When there are at least as many technicians as requests, every repair begins on arrival.
- A long quiet period between arrivals is skipped in one step.
- A less urgent request that has already started keeps its technician, even if a more urgent one arrives a minute later.
- A request arriving at the exact minute a technician becomes free competes with the requests already waiting.

### Test cases

```python
requests = [(0, 2, 5), (1, 1, 3), (2, 4, 2), (5, 3, 1)]
assert repair_start_times(requests, 1) == [0, 8, 5, 7]
assert repair_start_times(requests, 2) == [0, 1, 4, 5]
assert repair_start_times(requests, 4) == [0, 1, 2, 5]

assert repair_start_times([], 3) == []
assert repair_start_times([(9, 1, 4)], 1) == [9]

# Equal urgency: earlier arrival first, then smaller index.
assert repair_start_times([(2, 5, 1), (1, 5, 1), (0, 1, 4)], 1) == [5, 4, 0]
assert repair_start_times([(3, 7, 2), (3, 7, 2), (3, 7, 2)], 1) == [3, 5, 7]

# A quiet period, and requests listed out of order.
assert repair_start_times([(1_000_000_000, 1, 1), (0, 1, 2)], 1) == [1_000_000_000, 0]

# A request arriving as the technician becomes free can go first.
assert repair_start_times([(0, 1, 4), (1, 2, 3), (4, 9, 2)], 1) == [0, 6, 4]
```


## 2026-12-31 — Reversing the heavy stretches of a freight train

**Pattern:** Linked list + in-place reversal  
**Difficulty:** Medium

A freight train is stored as a singly linked list of cars, starting from the car behind the engine. Each car has a label and a weight in tonnes. A car is heavy if its weight is strictly greater than `limit`. A heavy stretch is a group of consecutive heavy cars that cannot be extended in either direction.

The rail yard must reverse the order of the cars within every heavy stretch, while all other cars keep their positions. Given the first car and the integer `limit`, rearrange the train and return its new first car. Relink the existing cars rather than copying labels or weights between them, and use only constant extra space.

### Examples

Both examples use this train, written as label and weight:

```text
A:10 -> B:55 -> C:60 -> D:20 -> E:70 -> F:52 -> G:58
```

- Input: the train above, `limit = 50`  
  Output: `A -> C -> B -> D -> G -> F -> E`. The heavy stretches are B, C and E, F, G, and each one is reversed in place.
- Input: the train above, `limit = 55`  
  Output: `A -> B -> C -> D -> E -> F -> G`. Only C, E and G are heavy. None of them are neighbors, so nothing moves. Car B weighs exactly 55 and is not heavy.

### Constraints

- The train contains between `0` and `100_000` cars.
- `1 <= weight <= 1_000`
- `0 <= limit <= 1_000`

### Approach

Walk along the train with a pointer named `before`, which marks the last car whose position is final. If the next car is not heavy, it stays where it is, so move `before` onto it.

If the next car is heavy, it begins a stretch. After the reversal it will be the last car of that stretch, so call it `stretch_tail`. While the car after `stretch_tail` is also heavy, move that car to the front of the stretch:

1. Detach it by linking `stretch_tail` to the car that follows it.
2. Link it to the current front of the stretch, which is `before.next`.
3. Link `before` to it, making it the new front.

For a stretch B, C, D, the order changes from B, C, D to C, B, D and then to D, C, B. Every move keeps the train fully connected, so no separate step is needed to rejoin the reversed stretch. When the stretch ends, `stretch_tail` is in its final position and becomes the new `before`.

The first car may itself belong to a heavy stretch, in which case the train gets a new first car. A placeholder car in front of the train gives `before` a valid starting point and avoids handling that situation separately.

```python
from __future__ import annotations

from dataclasses import dataclass


@dataclass
class Car:
    label: str
    weight: int
    next: Car | None = None


def reverse_heavy_stretches(first: Car | None, limit: int) -> Car | None:
    placeholder = Car("", 0, first)
    before = placeholder

    while before.next:
        if before.next.weight <= limit:
            before = before.next
            continue

        stretch_tail = before.next
        while stretch_tail.next and stretch_tail.next.weight > limit:
            moved = stretch_tail.next
            stretch_tail.next = moved.next
            moved.next = before.next
            before.next = moved

        before = stretch_tail

    return placeholder.next
```

### Complexity

- Time: **O(n)**, where n is the number of cars. Each car is either passed over or moved once, with constant work.
- Space: **O(1)** auxiliary space, since only a few pointers and one placeholder car are used.

### Edge cases

- An empty train has no first car, so the result is `None`.
- A heavy stretch of one car is unchanged by the reversal.
- If every car is heavy, the whole train is reversed.
- A stretch at the front changes the first car, and a stretch at the back changes the last car.
- A car whose weight equals `limit` is not heavy, so it separates the stretches on either side of it.

### Test cases

```python
def build_train(cars: list[tuple[str, int]]) -> Car | None:
    first = None
    for label, weight in reversed(cars):
        first = Car(label, weight, first)
    return first


def labels(first: Car | None) -> str:
    result = []
    while first:
        result.append(first.label)
        first = first.next
    return "".join(result)


train = [("A", 10), ("B", 55), ("C", 60), ("D", 20), ("E", 70), ("F", 52), ("G", 58)]
assert labels(reverse_heavy_stretches(build_train(train), 50)) == "ACBDGFE"
assert labels(reverse_heavy_stretches(build_train(train), 55)) == "ABCDEFG"
assert labels(reverse_heavy_stretches(build_train(train), 0)) == "GFEDCBA"
assert labels(reverse_heavy_stretches(build_train(train), 1_000)) == "ABCDEFG"

assert reverse_heavy_stretches(None, 5) is None
assert labels(reverse_heavy_stretches(build_train([("A", 9)]), 5)) == "A"

# Stretches at both ends, separated by a car that weighs exactly the limit.
ends = [("A", 8), ("B", 9), ("C", 5), ("D", 7), ("E", 6)]
assert labels(reverse_heavy_stretches(build_train(ends), 5)) == "BACED"

# The original cars are relinked, not replaced.
front = build_train([("A", 8), ("B", 9)])
back = front.next
assert reverse_heavy_stretches(front, 5) is back
assert back.next is front and front.next is None
```


## 2027-01-01 — Tallest boat for every canal trip length

**Pattern:** Monotonic stack  
**Difficulty:** Medium

A canal passes under a row of low bridges. The list `clearances` gives the height of the gap beneath each bridge in centimeters, in the order the bridges appear along the canal. A boat fits under a bridge if its height is at most the clearance.

A trip of length `k` passes under `k` consecutive bridges and may begin at any point along the canal. For every `k` from 1 to the number of bridges, find the height of the tallest boat that can complete at least one trip of that length.

Return a list in which position `k - 1` holds the answer for trips of length `k`.

### Examples

- Input: `clearances = [4, 2, 5, 6, 3, 5]`  
  Output: `[6, 5, 3, 3, 2, 2]`. For trips of length 2, the best choice is the pair with clearances 5 and 6, which admits a boat of height 5. A trip of length 4 can use the last four bridges, where the lowest clearance is 3.
- Input: `clearances = [7, 7, 7]`  
  Output: `[7, 7, 7]`. The same boat can make a trip of any length.

### Constraints

- `0 <= len(clearances) <= 100_000`
- `1 <= clearances[i] <= 1_000_000_000`

### Approach

The tallest boat for a particular trip is set by the lowest bridge on it. Rather than checking every trip, consider each bridge and ask how long a trip can be while that bridge is still the lowest. The trip can extend in both directions until it meets a strictly lower bridge or the end of the canal.

A stack finds both limits in one pass. It holds bridge indices whose clearances increase strictly from bottom to top. When a bridge arrives with a clearance no greater than the one on top, the top bridge is popped and its span is settled:

- the arriving bridge marks the limit on the right;
- the bridge now on top of the stack marks the limit on the left, or the start of the canal if the stack is empty.

After the last bridge, one extra step with a clearance of zero empties the stack.

When several bridges share the same clearance, an earlier one may be popped by a later one and recorded with a span that is too short. This does no harm, because the last of those equal bridges stays on the stack longer and receives the full span.

Store the highest clearance recorded for each exact span length. A boat that can complete a trip of length `k + 1` can also complete one of length `k`, so a final pass from the longest length to the shortest carries the larger values down. That pass also fills in lengths that were never recorded as a span.

```python
def tallest_boats(clearances: list[int]) -> list[int]:
    count = len(clearances)
    tallest = [0] * count
    stack: list[int] = []

    for position in range(count + 1):
        current = clearances[position] if position < count else 0

        while stack and clearances[stack[-1]] >= current:
            lowest = clearances[stack.pop()]
            left_limit = stack[-1] if stack else -1
            span = position - left_limit - 1
            tallest[span - 1] = max(tallest[span - 1], lowest)

        stack.append(position)

    for index in range(count - 2, -1, -1):
        tallest[index] = max(tallest[index], tallest[index + 1])

    return tallest
```

### Complexity

- Time: **O(n)**, where n is the number of bridges. Each bridge is pushed once and popped once, and the final pass is linear.
- Space: **O(n)** for the stack and the returned list.

### Edge cases

- With no bridges there are no trip lengths, so the result is an empty list.
- With one bridge, the only answer is its clearance.
- The first answer is always the highest clearance, and the last is always the lowest.
- When clearances only rise or only fall, the answers are the clearances in descending order.
- Equal clearances do not block each other, so a trip may continue past a bridge of the same height.

### Test cases

```python
assert tallest_boats([4, 2, 5, 6, 3, 5]) == [6, 5, 3, 3, 2, 2]
assert tallest_boats([7, 7, 7]) == [7, 7, 7]

assert tallest_boats([]) == []
assert tallest_boats([9]) == [9]

# Steadily rising and steadily falling clearances.
assert tallest_boats([1, 2, 3, 4]) == [4, 3, 2, 1]
assert tallest_boats([4, 3, 2, 1]) == [4, 3, 2, 1]

# One low bridge in the middle limits every longer trip.
assert tallest_boats([8, 8, 1, 8, 8]) == [8, 8, 1, 1, 1]

# Equal low bridges on both sides of a higher one.
assert tallest_boats([3, 6, 3]) == [6, 3, 3]

assert tallest_boats([5] * 100_000) == [5] * 100_000
```
