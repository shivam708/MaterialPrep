
# Vectorization in NumPy

Vectorization means replacing slow Python loops with fast, array-based operations. This is the core of NumPy's speed.

## 1. Replacing Loops
Instead of looping over elements, use array operations:
```python
arr = np.arange(5)
# Slow
result = []
for x in arr:
	result.append(x * 2)
# Fast
result = arr * 2
```

## 2. Universal Functions (ufuncs)
Ufuncs are built-in NumPy functions that operate elementwise and are highly optimized.
```python
arr = np.array([1, 2, 3])
print(np.sqrt(arr))  # [1. 1.4142 1.732]
print(np.add(arr, 10))  # [11 12 13]
```

## 3. Performance Notes
- Vectorized code is much faster and uses less memory.
- Ufuncs are implemented in C, bypassing Python's interpreter.
- Avoid explicit loops whenever possible.

## Interview Questions & Tips
- How do you vectorize a loop in NumPy?
- What are ufuncs and how do they work?
- Why is vectorization important for performance?
- Give an example where vectorization improves speed.

---

**Study Order:**
1. Replacing loops
2. Universal functions (ufuncs)
3. Performance notes
