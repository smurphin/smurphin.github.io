---
layout: post
title: Advent of Code tips and tricks
date: 2026-12-30T00:00:00.000Z
categories: Coding
short_title: AoC tips and tricks
tags:
  - Advent of Code
  - AoC
  - Python
  - Coding
---
These are compact memory jogs for [Advent of Code](https://adventofcode.com/){:target="_blank"}: when a new puzzle has a familiar shape, reach for the small Python pattern below before over-engineering a solution. They are triggers and snippets, not write-ups of old puzzles. My solutions live in [smurphin/Advent_of_Code](https://github.com/smurphin/Advent_of_Code){:target="_blank"}.

<!-- toc -->

- [Input parsing](#input-parsing)
- [Frequency counting](#frequency-counting)
- [Slicing and benchmarking](#slicing-and-benchmarking)
- [Modulo, cycles and 2D grids](#modulo-cycles-and-2d-grids)
- [Interval merging](#interval-merging)
- [Repeating string patterns](#repeating-string-patterns)
- [Constrained greedy search](#constrained-greedy-search)
- [Core stdlib triggers](#core-stdlib-triggers)

<!-- tocstop -->

## Input parsing

**Trigger:** Reading a puzzle input file cleanly in one pass.

- **Space-separated data** (`10 20 30`) → `.split()` (cuts on whitespace)
- **Dense grid/digits** (`98765`) → `.strip()` + iterate characters (strings are iterable)
- **One int per line** → `int(line)` ignores `\n` and spaces automatically
- **Blank-line separated blocks** → `f.read().strip().split("\n\n")`

Read the file once. A file handle is exhausted after the first pass, so pick the shape that matches the input:

```python
with open("input.txt") as f:
    nums = [int(line) for line in f if line.strip()]
```

```python
with open("input.txt") as f:
    rows = [[int(x) for x in line.split()] for line in f if line.strip()]
```

```python
with open("input.txt") as f:
    grid = [list(line.strip()) for line in f if line.strip()]
```

**Watch out for:** Don't name a variable `input` (shadows built-in `input()`). Always use `with open(...)`.

## Frequency counting

**Trigger:** Counting occurrences, finding most/least common items, or multiplying/summing a group of values.

- **Avoid:** `list.count(x)` inside a `for` loop — hidden O(N^2) scan.
- **Use:** `collections.Counter` — single O(N) pass.
- **DRY rule:** Build `Counter(data)` and `.most_common()` **once**, store them in variables, and reuse.
- `math.prod()` multiplies the values themselves. `most_common()` returns `(value, count)` pairs, so pull the values out first.

```python
from collections import Counter
import math

counts = Counter(data)
sorted_counts = counts.most_common()
top_3 = [value for value, _ in sorted_counts[:3]]       # First 3
bottom_3 = [value for value, _ in sorted_counts[-3:]]   # Last 3 (no negative step needed)
product = math.prod(top_3)                              # Like sum(), for multiplication
```

## Slicing and benchmarking

**Trigger:** Pulling items from the start/end of a list, or timing how fast your code runs.

- `items[:3]` → first 3 items
- `items[-3:]` → last 3 items (preserves order)
- `items[::-1]` → reversed copy
- Use `time.perf_counter()` instead of `time.time()` for accurate sub-millisecond timing.

```python
import time

t1 = time.perf_counter()
# ... code ...
t2 = time.perf_counter()
print(f"{(t2 - t1) * 1000:.3f} ms")
```

## Modulo, cycles and 2D grids

**Trigger:** Wrapping around a circle, indexing a repeating pattern, measuring distance on a cycle, testing "every Nth" step, or mapping a flat index onto a grid.

### The core idea

When you divide `a` by `b`:

- **`a // b` (floor division):** how many **full cycles** fit.
- **`a % b` (modulo):** the **remainder**, which is where you land inside the current cycle. In Python, with `b > 0`, the result is always between `0` and `b - 1`.

```text
Cycle length = 6  (indices: 0, 1, 2, 3, 4, 5)

0 % 6 = 0    6 % 6 = 0
1 % 6 = 1    7 % 6 = 1
2 % 6 = 2    8 % 6 = 2
3 % 6 = 3    9 % 6 = 3
4 % 6 = 4   10 % 6 = 4
5 % 6 = 5   11 % 6 = 5
```

### 1. Indexing a repeating pattern

If a pattern like `"RLL"` repeats forever and you need a far-off step, do not build a giant string. Wrap the index with `% len(pattern)`.

Python lists are 0-indexed, so the formula depends on how the puzzle numbers the steps:

```python
pattern = "RLL"  # len == 3

# 0-indexed step: first step is 0
step = 5
char = pattern[step % len(pattern)]          # pattern[5 % 3] -> pattern[2] -> 'L'

# 1-indexed step: first step is 1
step = 5
char = pattern[(step - 1) % len(pattern)]    # pattern[4 % 3] -> pattern[1] -> 'L'
```

**Watch out for:** `pattern[step % len(pattern)]` is wrong for 1-indexed steps. Step 1 would look up `pattern[1]` instead of `pattern[0]`.

### 2. Moving forward and backward on a circle

Python handles negative modulo cleanly by wrapping back into `0 .. size - 1`:

```python
size = 10
pos = 2

pos = (pos + 9) % size  # (2 + 9) % 10 = 11 % 10 = 1
pos = (pos - 5) % size  # (1 - 5) % 10 = -4 % 10 = 6
```

### 3. Forward distance between two points on a cycle

Use `(end - start) % N` to count steps moving forward on a cycle of length `N`.

- No wrap: `start = 1`, `end = 4` → `(4 - 1) % 6 = 3` (`1 → 2 → 3 → 4`)
- Wraps around: `start = 4`, `end = 1` → `(1 - 4) % 6 = -3 % 6 = 3` (`4 → 5 → 0 → 1`)
- Same spot: `start = 2`, `end = 2` → `(2 - 2) % 6 = 0`

This also works for 1-indexed positions (`1..6`), because the `+1` offsets cancel out in `end - start`.

**The gotcha:** if you must move at least 1 step, `start == end` means `N`, not `0`. Use Python's `or` fallback:

```python
# start == end counts as a full cycle, not 0 steps
steps = (end - start) % N or N
```

`or` returns the first truthy value. `0` is falsy, and any non-zero integer is truthy.

| Case (`N = 6`) | `(end - start) % 6` | Truthy/Falsy | Final result (`... or 6`) |
| --- | --- | --- | --- |
| `1 → 4` | `3` | Truthy | `3` |
| `4 → 1` | `3` | Truthy | `3` |
| `2 → 2` | `0` | Falsy | `6` |

Alternative without `or`: `(end - start - 1) % N + 1`

**Shortest distance, forward or backward:**

```python
forward = (end - start) % N
backward = (start - end) % N
shortest = min(forward, backward)
```

### 4. Every Nth step

A remainder of `0` means the value divides evenly:

```python
if step % 5 == 0:
    # Triggers on step 0, 5, 10, 15, ...
    handle_every_fifth_step()
```

If the puzzle starts counting at step 1, decide whether step 0 should count before using this check.

### 5. 1D index to 2D grid coordinates

When a grid of width `W` is stored as a flat 1D string or list:

```python
row = i // width   # How many full rows fit before index i
col = i % width    # Remainder = position across the current row
```

If the grid is already a list of rows (`grid[r][c]`), skip this and use `enumerate()` instead.

**Border/padding trick:** wrap the grid in `#` sentinel cells to eliminate boundary `if` checks.

```python
for r, row in enumerate(grid):
    for c, cell in enumerate(row):
        if cell in "#.x":
            continue
```

## Interval merging

**Trigger:** Huge overlapping numeric ranges where storing every number in a `set()` or `list()` blows up RAM.

**Pattern:** Sort endpoints, keep state outside the loop, merge overlaps, then do `end - start + 1`. Use `curr_end + 1` when adjacent integer ranges should join.

```python
ranges.sort()
merged = []
curr_start, curr_end = ranges[0]
for next_start, next_end in ranges[1:]:
    if next_start <= curr_end + 1:
        curr_end = max(curr_end, next_end)
    else:
        merged.append((curr_start, curr_end))
        curr_start, curr_end = next_start, next_end
merged.append((curr_start, curr_end))
total = sum(end - start + 1 for start, end in merged)
```

## Repeating string patterns

**Trigger:** Checking if a non-empty string is made purely of a repeating substring, without loops or regex.

```python
pattern_len = (s + s).find(s, 1)
repeats = pattern_len < len(s)
```

`pattern_len` is the shortest repeating unit. If the puzzle wants the pattern repeated **exactly twice**, also check `pattern_len * 2 == len(s)`.

## Constrained greedy search

**Trigger:** Picking the largest possible subsequence of fixed length `k` without rearranging order.

**Pattern:** Build left-to-right. For each slot, only search the window that leaves enough items behind for the remaining slots. Pick the **leftmost** `max()` in that window, then advance your start index to `chosen_index + 1`. Taking a later copy of the same maximum can leave too little behind.

```python
start = 0
picked = []
for remaining in range(k, 0, -1):
    window = digits[start:len(digits) - remaining + 1]
    best = max(window)
    start += window.index(best) + 1  # leftmost max
    picked.append(best)
```

## Core stdlib triggers

- **`collections`:** `Counter` (frequencies), `defaultdict` (grouping), `deque` (fast BFS queues).
- **`itertools`:** `combinations`, `permutations`, `pairwise` (adjacent pairs without indexing).
- **`math`:** `prod` (multiply iterable), `gcd` / `lcm` (cycle sync).
- **`re`:** `re.findall(r"-?\d+", line)` (pull all ints from messy text).
- **Offline lookup:** `python3 -c "from collections import Counter; help(Counter.most_common)"`
