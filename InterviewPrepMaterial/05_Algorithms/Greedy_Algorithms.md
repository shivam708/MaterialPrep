# Greedy Algorithms

## Intuition (Assume No Prior Knowledge)
Greedy algorithms make the best immediate choice at each step. This is fast,
but only correct if you can prove it leads to the global optimum.

## How To Recognize Greedy Problems
- A problem asks for min/max or optimal schedule
- There is a natural ordering (sort by end time, cost, etc.)
- You can justify that a local choice is always safe

## Common Greedy Patterns
- Interval scheduling: sort by end time
- Activity selection
- Huffman coding
- Fractional knapsack (greedy works)
- Minimum coins for canonical systems (not always)

## Proof Techniques
- Exchange argument: swap greedy choice into optimal solution without harm
- Staying ahead: greedy solution is never worse at each step

## Complexity
- Often dominated by sorting: O(n log n)

## Common Pitfalls
- Using greedy when DP is needed
- Forgetting to justify correctness
- Misusing greedy for 0/1 knapsack

## Typical Interview Problems
- Minimum number of meeting rooms
- Interval scheduling
- Jump game (some variants)
- Buy/sell stock with cooldown or fee (some variants)

## Quick Exercises
1. Select max number of non-overlapping intervals.
2. Given tasks with deadlines, maximize count.
3. Explain why greedy fails for 0/1 knapsack.

## Practice Checklist
- Explain why greedy choice is safe
- Provide counterexamples for wrong greedy ideas

## Worked Example (Interval Scheduling)
Intervals: [1,3], [2,5], [4,7], [6,9]
1. Sort by end time: [1,3], [2,5], [4,7], [6,9]
2. Pick [1,3], then [4,7]
Answer: 2 intervals
