# Dynamic Programming

## Intuition (Assume No Prior Knowledge)
DP is smart recursion plus memory. If a problem can be split into smaller
overlapping subproblems, store results and reuse them.

## When To Use DP
- You see repeated subproblems
- Optimal solution can be built from smaller ones

## Key Ideas
- State: what you need to know to solve a subproblem
- Transition: how to move from one state to another
- Base case: smallest subproblem with known answer

## Two Styles
### 1. Memoization (Top-Down)
Use recursion + cache results.

### 2. Tabulation (Bottom-Up)
Fill a table iteratively.

## Common DP Patterns
- 1D DP: Fibonacci, climbing stairs, house robber
- 2D DP: grid paths, edit distance, knapsack
- Subsequence: LIS, LCS
- Partitioning: palindrome partition, matrix chain

## DP Framework (Step-by-Step)
1. Define the state clearly.
2. Write the recurrence (transition).
3. Identify base cases.
4. Decide the order of computation.
5. Optimize space if possible.

## Complexity
- Often O(n), O(n^2), or O(n * capacity)
- Space can often be reduced

## Common Pitfalls
- Wrong or incomplete state definition
- Missing base cases
- Mixing indices and states

## Typical Interview Problems
- Climbing stairs
- 0/1 knapsack
- Coin change
- Longest increasing subsequence

## Quick Exercises
1. Climbing stairs: number of ways to reach step n.
2. House robber: max sum without adjacent picks.
3. Coin change: min coins to make amount.

## Practice Checklist
- Write memoized and tabulated solutions
- Explain recurrence in plain words
- Identify state and transition quickly

## Worked Example (Climbing Stairs)
You can climb 1 or 2 steps. How many ways to reach step n?
Let dp[i] = ways to reach step i.
- dp[0] = 1, dp[1] = 1
- dp[2] = dp[1] + dp[0] = 2
- dp[3] = dp[2] + dp[1] = 3
Answer for n = 3 is 3.
