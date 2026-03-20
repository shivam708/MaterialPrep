b = np.array([9, 8])
x = np.linalg.solve(A, b)
y = np.sin(x)
f = interp1d(x, y)

# Numerical Methods in NumPy/SciPy

Numerical methods are essential for scientific computing, modeling, and quant finance.

## 1. Solving Linear Systems
Solve $Ax = b$ efficiently with NumPy.
```python
import numpy as np
A = np.array([[3, 1], [1, 2]])
b = np.array([9, 8])
x = np.linalg.solve(A, b)
print(x)
# Edge case: If A is singular, np.linalg.solve will raise an error.
```

## 2. Numerical Integration
Use SciPy for advanced integration.
```python
from scipy.integrate import quad
result, _ = quad(lambda x: x**2, 0, 1)
print(result)  # 0.333...
# Edge case: quad works for 1D integrals; use dblquad for 2D.
```

## 3. Interpolation
Interpolate data points for modeling and analysis.
```python
from scipy.interpolate import interp1d
x = np.linspace(0, 10, 10)
y = np.sin(x)
f = interp1d(x, y)
print(f(5))
# Edge case: Extrapolation outside x range raises an error unless allowed.
```

## Interview Questions & Tips
- How do you solve linear systems in NumPy?
- How do you perform numerical integration?
- How do you interpolate data?
- What happens if the matrix is singular?
- How do you handle extrapolation in interpolation?

---

**Study Order:**
1. Solving linear systems
2. Numerical integration
3. Interpolation
4. Edge cases & pitfalls
