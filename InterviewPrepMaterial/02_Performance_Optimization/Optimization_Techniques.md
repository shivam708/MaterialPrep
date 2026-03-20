
# Optimization Techniques

## 1. Avoiding Loops
Use built-in functions and comprehensions instead of manual loops.
```python
# Slow
result = []
for x in data:
	result.append(x * 2)
# Fast
result = [x * 2 for x in data]
```

## 2. Vectorization
Use NumPy or pandas for fast, vectorized operations.
```python
import numpy as np
arr = np.array([1, 2, 3])
arr * 2
```

## 3. Caching (lru_cache)
Memoize expensive function calls.
```python
from functools import lru_cache
@lru_cache(maxsize=128)
def fib(n):
	if n < 2:
		return n
	return fib(n-1) + fib(n-2)
```

## 4. Pre-allocation
Allocate memory before loops for large arrays.
```python
arr = [0] * 1000000
```

## 5. Using Efficient Libraries
Leverage libraries like NumPy, pandas, and Cython for performance.

## Interview Questions & Tips
- How do you optimize Python code for speed?
- When should you use vectorization?
- How does lru_cache improve performance?
- Why is pre-allocation important?

---

**Study Order:**
1. Avoiding loops
2. Vectorization
3. Caching (lru_cache)
4. Pre-allocation
5. Using efficient libraries
