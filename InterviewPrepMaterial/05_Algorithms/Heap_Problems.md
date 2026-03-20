# Heap Problems

## Intuition (Assume No Prior Knowledge)
A heap is like a priority line: the smallest (or largest) element is always at
the front. This makes it ideal for "top-k" and "always pick the best next" tasks.

## Core Concepts
- Min-heap: smallest at top
- Max-heap: largest at top
- Insert/remove: O(log n)
- Build heap: O(n)

## When To Use
- Top-k or kth largest/smallest
- Running median in a stream
- Merge k sorted lists
- Task scheduling by priority

## Common Patterns

### 1. Top-k With Size-k Heap
Keep a min-heap of size k. Pop when size exceeds k.

### 2. Running Median
Two heaps: max-heap for left half, min-heap for right half.
Keep sizes balanced and tops give median.

## Complexity
- Insert/remove: O(log n)
- Peek: O(1)

## Common Pitfalls
- Forgetting to balance heaps
- Using heap when sorting once would do
- Confusing min-heap vs max-heap behavior

## Typical Interview Problems
- Kth largest element
- Merge k sorted lists
- Find top-k frequent elements
- Running median

## Quick Exercises
1. Find the kth largest element.
2. Merge k sorted lists.
3. Maintain median for a stream of numbers.

## Practice Checklist
- Implement top-k with a heap
- Explain why two heaps give median

## Worked Example (Top-K)
Array: [3, 2, 1, 5, 6, 4], k = 2
- Keep min-heap of size 2
- End heap contains [5, 6]
Answer: 5 is the 2nd largest
