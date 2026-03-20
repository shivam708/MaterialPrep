# Sliding Window

## Intuition (Assume No Prior Knowledge)
Sliding window keeps a moving range of elements. Instead of recomputing from
scratch, you add one new element and remove one old element.

## When To Use
- Subarray or substring problems
- "Longest/shortest" with a condition
- Continuous ranges

## Two Main Types

### 1. Fixed Size Window
Window size is constant (k). Move it one step at a time.

### 2. Variable Size Window
Window expands until condition fails, then shrinks.

## Templates (Pseudocode)

### Fixed Window
```
window_sum = sum(a[0:k])
best = window_sum
for i in range(k, n):
    window_sum += a[i] - a[i - k]
    best = max(best, window_sum)
```

### Variable Window
```
left = 0
for right in range(n):
    add a[right]
    while condition violated:
        remove a[left]
        left += 1
    update answer
```

## Complexity
- O(n) time, O(1) extra space (plus data structures)

## Common Pitfalls
- Not shrinking enough
- Updating answer at the wrong time
- Using it for non-contiguous selections

## Typical Interview Problems
- Longest substring without repeating characters
- Minimum window substring
- Max sum of subarray of size k
- Subarray sum at least K (advanced)

## Quick Exercises
1. Max sum subarray of size k.
2. Longest substring with at most 2 distinct chars.
3. Minimum window containing all characters of a pattern.

## Practice Checklist
- Identify fixed vs variable window quickly
- Maintain counts or sums correctly

## Worked Example (Fixed Window)
Array: [1, 4, 2, 10, 23, 3, 1], k = 3
- Window 1: 1+4+2 = 7
- Slide: 4+2+10 = 16
- Slide: 2+10+23 = 35 (max)
Answer: 35
