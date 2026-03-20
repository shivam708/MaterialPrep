# Searching Algorithms

## Intuition (Assume No Prior Knowledge)
Searching means locating something inside data. Think of finding a name in a
phone book versus scanning every page. Algorithms help you search fast.

## Types Of Searching

### 1. Linear Search
Scan each element until you find the target.
- Works on any data (sorted or not).
- Simple but slow for large inputs.

### 2. Binary Search
Repeatedly cut the search space in half.
- Requires sorted data or a monotonic condition.
- Very fast for large inputs.

### 3. Binary Search On Answer
You are not searching in the array itself, but searching the range of possible
answers. You test a candidate with a "feasible?" function that is monotonic.

## Core Concepts
- Monotonic predicate: once true, always true (or vice versa).
- Invariant: a statement that is always true during the loop.
- Boundaries: inclusive vs exclusive indexes.

## Templates (Pseudocode)

### Linear Search
```
for i in range(n):
    if a[i] == target:
        return i
return -1
```

### Binary Search (Find Target)
```
lo = 0, hi = n - 1
while lo <= hi:
    mid = lo + (hi - lo) // 2
    if a[mid] == target: return mid
    if a[mid] < target: lo = mid + 1
    else: hi = mid - 1
return -1
```

### Lower Bound (First >= target)
```
lo = 0, hi = n   # hi is exclusive
while lo < hi:
    mid = lo + (hi - lo) // 2
    if a[mid] < target: lo = mid + 1
    else: hi = mid
return lo
```

### Upper Bound (First > target)
```
lo = 0, hi = n
while lo < hi:
    mid = lo + (hi - lo) // 2
    if a[mid] <= target: lo = mid + 1
    else: hi = mid
return lo
```

### Binary Search On Answer
```
lo = min_possible, hi = max_possible
while lo < hi:
    mid = (lo + hi) // 2
    if is_possible(mid): hi = mid
    else: lo = mid + 1
return lo
```

## Complexity
- Linear search: O(n) time, O(1) space
- Binary search: O(log n) time, O(1) space

## Common Pitfalls
- Using binary search on unsorted data
- Infinite loops from wrong updates
- Confusing lower/upper bounds
- Returning mid even when not found

## Typical Interview Problems
- First/last occurrence in sorted array
- Minimum in rotated sorted array
- Search in a 2D sorted matrix
- Smallest feasible value (capacity, speed, days)

## Quick Exercises
1. Find the first index where value >= 10 in a sorted array.
2. Find the square root (floor) of a number using binary search.
3. Find the smallest capacity to ship packages in D days.

## Practice Checklist
- Implement binary search without bugs
- Explain invariants and why it terminates
- Use lower/upper bound correctly

## Worked Example (Lower Bound)
Array: [1, 3, 3, 5, 8], target = 4
- We want first index with value >= 4
- Lower bound returns index 3 (value 5)

Reasoning:
- Values before index 3 are < 4
- Index 3 is the first value that is >= 4
