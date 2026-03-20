# Sorting Algorithms

## Intuition (Assume No Prior Knowledge)
Sorting means putting items in order (like names in a directory or numbers
from smallest to largest). Sorted data makes many problems easier and faster.

## Why Sorting Is Important
- Enables binary search
- Makes duplicates easy to handle
- Converts complex problems into simple scans

## Core Concepts
- Stability: equal items keep their original order
- In-place: uses little extra memory
- Comparison sorts vs non-comparison sorts

## Core Sorting Algorithms

### 1. Quicksort
- Picks a pivot and partitions around it.
- Average O(n log n), worst O(n^2).
- In-place, not stable.

### 2. Mergesort
- Divide, sort halves, merge.
- O(n log n) always.
- Stable but uses O(n) extra space.

### 3. Heapsort
- Build heap, repeatedly extract max/min.
- O(n log n), in-place, not stable.

### 4. Timsort (Python built-in)
- Hybrid of merge + insertion.
- Very fast on partially sorted data.
- Stable and reliable.

## Non-Comparison Sorts (Know The Idea)
- Counting sort: if keys are small integers.
- Bucket sort: distribute into buckets, then sort each.
- Radix sort: sort by digits/characters.

## Typical Interview Prompts
- Sort and merge intervals
- Sort by custom key (pairs, strings)
- Find kth largest/smallest efficiently
- Sort a nearly sorted array

## Complexity Summary
- Comparison lower bound: O(n log n)
- Counting sort: O(n + k) when k is small

## Common Pitfalls
- Sorting when hashing gives O(n)
- Ignoring stability requirements
- Modifying input when not allowed

## Quick Exercises
1. Sort intervals by start and merge overlaps.
2. Sort strings by length, then alphabetically.
3. Find the kth largest without fully sorting.

## Practice Checklist
- Explain quicksort vs mergesort tradeoffs
- Know why Python sort is stable
- Use custom keys and reverse sorting

## Worked Example (Merge Intervals)
Input: [[1,3], [2,6], [8,10], [9,12]]
1. Sort by start: [[1,3], [2,6], [8,10], [9,12]]
2. Merge overlaps:
   - [1,3] and [2,6] -> [1,6]
   - [8,10] and [9,12] -> [8,12]
Output: [[1,6], [8,12]]
