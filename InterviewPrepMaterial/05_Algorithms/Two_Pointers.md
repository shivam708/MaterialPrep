# Two Pointers

## Intuition (Assume No Prior Knowledge)
Two pointers use two indices to scan data from different positions. It avoids
re-checking elements and usually gives O(n) time.

## When To Use
- Array or string problems
- Sorted data for pair sums
- Partitioning or merging

## Common Patterns

### 1. Opposite Ends
Left starts at beginning, right at end.
Good for pair sums, reversing, max area.

### 2. Fast/Slow
One moves faster to detect cycles or compress arrays.

### 3. Partitioning
Move items into groups (e.g., zeros to end).

## Templates (Pseudocode)

### Opposite Ends
```
left = 0, right = n - 1
while left < right:
    if condition holds:
        update answer
        left += 1
        right -= 1
    elif need larger:
        left += 1
    else:
        right -= 1
```

### Fast/Slow
```
slow = 0
for fast in range(n):
    if a[fast] meets condition:
        a[slow] = a[fast]
        slow += 1
```

## Complexity
- O(n) time, O(1) space

## Common Pitfalls
- Using two pointers on unsorted data when order matters
- Moving pointers incorrectly and skipping valid pairs
- Failing to handle duplicates

## Typical Interview Problems
- Two Sum in sorted array
- Remove duplicates in-place
- Merge two sorted arrays
- Container With Most Water
- Remove element in-place

## Quick Exercises
1. Reverse a string in-place.
2. Remove duplicates from a sorted array.
3. Find pair sum in sorted array.

## Practice Checklist
- Explain pointer movement logic
- Handle duplicates safely
- Know when sorting is required first

## Worked Example (Pair Sum In Sorted Array)
Array: [1, 2, 4, 6, 10], target = 8
- left=1, right=10 -> sum 11 (too big) -> move right
- left=1, right=6 -> sum 7 (too small) -> move left
- left=2, right=6 -> sum 8 (found)
