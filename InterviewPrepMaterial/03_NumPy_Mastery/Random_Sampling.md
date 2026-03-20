
# Random Sampling in NumPy

NumPy's random module is essential for simulations, modeling, and testing.

## 1. Random Number Generators
NumPy provides fast, reproducible random number generation.
```python
import numpy as np
np.random.seed(42)  # Set seed for reproducibility
print(np.random.rand(3))  # Uniform [0, 1)
```

## 2. Sampling from Distributions
NumPy supports many distributions:
```python
# Normal (Gaussian)
print(np.random.normal(loc=0, scale=1, size=5))
# Poisson
print(np.random.poisson(lam=3, size=5))
# Binomial
print(np.random.binomial(n=10, p=0.5, size=5))
```

## 3. Edge Cases & Pitfalls
- Setting the seed ensures reproducibility.
- `np.random.rand` is uniform, `np.random.randn` is normal.
- Large samples may use significant memory.

## Interview Questions & Tips
- How do you generate reproducible random numbers?
- How do you sample from a normal or Poisson distribution?
- What is the difference between np.random.rand and np.random.randn?
- How do you sample from a custom distribution?

---

**Study Order:**
1. Random number generators
2. Sampling from distributions
3. Edge cases & pitfalls
