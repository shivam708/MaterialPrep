# Graph Algorithms

## Intuition (Assume No Prior Knowledge)
A graph is a set of nodes connected by edges. Think of cities and roads,
friends and friendships, or tasks and dependencies.

## Representations
- Adjacency list: list of neighbors for each node (best for sparse graphs)
- Adjacency matrix: grid showing edges (best for dense graphs)

## Traversal Algorithms

### BFS (Breadth-First Search)
- Uses a queue
- Finds shortest path in unweighted graphs
- Explores level by level

### DFS (Depth-First Search)
- Uses recursion or stack
- Explores deep paths
- Good for components and cycle detection

## Shortest Path
- Unweighted: BFS
- Weighted (non-negative): Dijkstra (min-heap)
- Weighted with negatives: Bellman-Ford (rare in interviews)

## Topological Sort
- For DAGs (Directed Acyclic Graphs)
- Kahn's algorithm (BFS indegree) or DFS order

## Common Patterns
- Connected components
- Cycle detection (directed vs undirected)
- Bipartite check
- Grid problems as graphs (islands, shortest path in maze)

## Complexity
- BFS/DFS: O(V + E)
- Dijkstra: O(E log V)

## Common Pitfalls
- Mixing directed vs undirected edges
- Not marking visited correctly
- Using BFS for weighted graphs

## Typical Interview Problems
- Number of islands (grid)
- Course schedule (topological sort)
- Shortest path in maze
- Clone graph

## Quick Exercises
1. Count connected components in an undirected graph.
2. Detect cycle in a directed graph.
3. Shortest path in a grid with obstacles.

## Practice Checklist
- Implement BFS and DFS from scratch
- Explain when to use Dijkstra
- Solve at least one topological sort problem

## Worked Example (BFS Shortest Path)
Grid:
0 0 1
0 0 0
1 0 0
0 = open, 1 = blocked
Start at (0,0), target (2,2).
BFS explores in layers, guaranteeing the first time you reach (2,2) is the
shortest path length.
