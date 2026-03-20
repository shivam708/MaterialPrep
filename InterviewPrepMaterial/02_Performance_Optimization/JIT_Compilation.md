
# Just-In-Time Compilation

## 1. Using Numba
Numba compiles Python code to machine code for speed.
```python
from numba import jit
@jit
def fast_func(x):
	return x * x
```

## 2. Compiling Numerical Loops
Numba is best for numerical loops and array operations.
```python
import numpy as np
from numba import njit
@njit
def sum_array(arr):
	total = 0
	for x in arr:
		total += x
	return total
```

## Interview Questions & Tips
- When should you use Numba?
- How does JIT compilation improve performance?
- What are the limitations of Numba?

---

**Study Order:**
1. Using Numba
2. Compiling numerical loops
