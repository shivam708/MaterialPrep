
# Time Complexity

## 1. Big O Notation
Describes how runtime or space grows with input size.

#### Common Complexities:
- $O(1)$: Constant
- $O(n)$: Linear
- $O(n^2)$: Quadratic
- $O(n \log n)$: Log-linear

#### Example:
```python
def linear_search(arr, x):
	for item in arr:
		if item == x:
			return True
	return False
# O(n)
```

## 2. Amortized Complexity
Average cost per operation over a sequence.

#### Example:
Python list append is $O(1)$ amortized, but resizing is $O(n)$.
```python
lst = []
for i in range(1000):
	lst.append(i)
```

## 3. Time Complexity of Data Structures
| Operation         | List | Dict | Set | Heap |
|-------------------|------|------|-----|------|
| Access            | O(1) | -    | -   | O(1) |
| Insert            | O(n) | O(1) | O(1)| O(log n) |
| Delete            | O(n) | O(1) | O(1)| O(log n) |
| Search            | O(n) | O(1) | O(1)| O(n) |

## 4. Analyzing Algorithms
Break down loops, recursion, and nested operations.

#### Example:
```python
def bubble_sort(arr):
	n = len(arr)
	for i in range(n):
		for j in range(n-i-1):
			if arr[j] > arr[j+1]:
				arr[j], arr[j+1] = arr[j+1], arr[j]
# O(n^2)
```

## 5. Space Complexity
How much memory an algorithm uses.

#### Example:
```python
def create_list(n):
	return [0] * n
# O(n) space
```

## Interview Questions & Tips
- Calculate time complexity for a given code snippet.
- Explain amortized complexity with examples.
- Compare time complexity of Python data structures.
- Analyze space complexity for recursive algorithms.

---

**Study Order:**
1. Big O notation
2. Amortized complexity
3. Data structure complexities
4. Analyzing algorithms
5. Space complexity
