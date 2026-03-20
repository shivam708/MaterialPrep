
# Memory Optimization

## 1. Generators vs Lists
Generators are memory-efficient, producing values one at a time. Lists store all values in memory.
```python
def gen():
	for i in range(1000000):
		yield i
g = gen()
lst = [i for i in range(1000000)]
```

## 2. Memory Profiling
Use tools to measure memory usage.
```python
import sys
sys.getsizeof([1, 2, 3])
```
Use `memory_profiler` for line-by-line analysis.

## 3. Pre-allocation
Allocate memory in advance for large arrays.
```python
import numpy as np
arr = np.zeros(1000000)
```

## 4. Avoiding Unnecessary Copies
Use views instead of copies in NumPy and pandas.
```python
arr = np.arange(10)
view = arr[:5]
# No new memory allocated
```

## Interview Questions & Tips
- When should you use a generator instead of a list?
- How do you profile memory usage in Python?
- Why is pre-allocation important?
- How do you avoid unnecessary copies in NumPy?

---

**Study Order:**
1. Generators vs lists
2. Memory profiling
3. Pre-allocation
4. Avoiding unnecessary copies
