# Python Standard Libraries

# Python Standard Libraries (Deep Dive)

The Python standard library is a rich set of modules and packages that provide powerful tools for everything from file I/O to advanced mathematics, data structures, and concurrency. Mastery of these libraries is essential for writing efficient, robust, and Pythonic code.

---

## 1. itertools
Tools for efficient looping, combinatorics, and creating iterators for complex data pipelines.

### Key Functions:
- `count`, `cycle`, `repeat`, `permutations`, `combinations`, `product`, `groupby`, `islice`, `chain`

### Example: Generating All Permutations
```python
import itertools
for x in itertools.permutations([1, 2, 3]):
		print(x)  # (1, 2, 3), (1, 3, 2), ...
```

### Diagram:
```
Input List -> permutations -> Iterator of tuples
```

### Edge Cases:
- Infinite iterators (e.g., `count`) can cause infinite loops if not handled carefully.
- `groupby` only groups consecutive keys; sort first if needed.

### Advanced Interview Q&A
- **Q: How would you use itertools to efficiently generate all unique pairs from a list?**
	- A: Use `itertools.combinations(lst, 2)` to generate all unique pairs without repetition.
- **Q: How do you chain multiple iterators together?**
	- A: Use `itertools.chain(iter1, iter2, ...)`.

---

## 2. functools
Higher-order functions, decorators, and tools for functional programming.

### Key Functions:
- `lru_cache`, `reduce`, `partial`, `wraps`, `cmp_to_key`

### Example: Memoization with lru_cache
```python
from functools import lru_cache
@lru_cache(maxsize=128)
def fib(n):
		if n < 2:
				return n
		return fib(n-1) + fib(n-2)
# fib(10) returns 55
```

### Diagram:
```
Function Call -> lru_cache -> Memoized Results
```

### Edge Cases:
- `lru_cache` caches based on function arguments; mutable arguments can cause issues.
- `reduce` is in functools, not a built-in in Python 3.

### Advanced Interview Q&A
- **Q: When would you use functools.partial?**
	- A: To fix certain arguments of a function and generate a new function with fewer arguments.
- **Q: How does lru_cache help in recursive algorithms?**
	- A: It caches results of expensive recursive calls, dramatically improving performance for overlapping subproblems.

---

## 3. bisect
Efficient binary search and insertion for sorted lists.

### Key Functions:
- `bisect_left`, `bisect_right`, `insort_left`, `insort_right`

### Example: Inserting into a Sorted List
```python
import bisect
lst = [1, 3, 5]
bisect.insort(lst, 4)
# lst is now [1, 3, 4, 5]
```

### Diagram:
```
Sorted List -> bisect -> Index for insertion/search
```

### Edge Cases:
- Works only on sorted lists; incorrect results if list is unsorted.
- For large lists, bisect is much faster than linear search.

### Advanced Interview Q&A
- **Q: How would you use bisect to implement a leaderboard?**
	- A: Maintain a sorted list of scores; use `insort` to insert new scores efficiently.
- **Q: What is the time complexity of bisect operations?**
	- A: O(log n) for search/insertion.

---

## 4. collections
Specialized data structures: `defaultdict`, `Counter`, `deque`, `OrderedDict`, `namedtuple`.

### Example: Counting Elements
```python
from collections import Counter
cnt = Counter('aabbcc')
print(cnt.most_common())  # [('a', 2), ('b', 2), ('c', 2)]
```

### Diagram:
```
Data -> Counter -> Frequency Dict
```

### Edge Cases:
- `defaultdict` returns a default value for missing keys.
- `deque` is optimized for fast appends/pops from both ends.
- `OrderedDict` preserves insertion order (Python 3.7+ dicts do too).

### Advanced Interview Q&A
- **Q: When would you use a deque over a list?**
	- A: For fast O(1) appends/pops from both ends (queue/stack use cases).
- **Q: How do you implement an LRU cache with OrderedDict?**
	- A: Move accessed items to the end and pop from the front when full.

---

## 5. math
Mathematical functions: arithmetic, trigonometry, logarithms, combinatorics.

### Example: Factorial and Square Root
```python
import math
print(math.sqrt(16))
print(math.factorial(5))
```

### Edge Cases:
- math functions raise exceptions on invalid input (e.g., sqrt(-1)).
- Use `math.isclose` for floating-point comparisons.

### Advanced Interview Q&A
- **Q: How do you compute combinations and permutations?**
	- A: Use `math.comb(n, k)` and `math.perm(n, k)` (Python 3.8+).
- **Q: How do you handle floating-point precision issues?**
	- A: Use `math.isclose(a, b)` for safe comparisons.

---

## 6. statistics
Statistical functions: mean, median, stdev, variance.

### Example: Mean and Standard Deviation
```python
import statistics
data = [1, 2, 3]
print(statistics.mean(data))
print(statistics.stdev(data))
```

### Edge Cases:
- Raises StatisticsError for empty data.
- Sensitive to outliers; use median for robust statistics.

### Advanced Interview Q&A
- **Q: How do you compute a running mean efficiently?**
	- A: Use a cumulative sum and count, or use `statistics.fmean` for floating-point data.
- **Q: When would you use median vs mean?**
	- A: Use median for skewed data or when outliers are present.

---

## Interview Questions & Tips
- How do you use itertools for combinatorics?
- What is lru_cache and how does it help?
- How does bisect improve search efficiency?
- When should you use Counter or defaultdict?
- What are the most useful functions in math and statistics?

---

**Study Order:**
1. itertools
2. functools
3. bisect
4. collections
5. math
6. statistics

## Interview Questions & Tips
- How do you use itertools for combinatorics?
- What is lru_cache and how does it help?
- How does bisect improve search efficiency?
- When should you use Counter or defaultdict?
- What are the most useful functions in math and statistics?

---

**Study Order:**
1. itertools
2. functools
3. bisect
4. collections
5. math
6. statistics
