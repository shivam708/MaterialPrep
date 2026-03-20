
# NumPy Performance

Optimizing NumPy code is crucial for speed and memory efficiency, especially with large datasets.

## 1. Memory Alignment
NumPy arrays are stored in contiguous memory. Aligned memory improves speed, especially for vectorized operations and interfacing with C/Fortran.
```python
arr = np.zeros(1000, dtype=np.float64)
print(arr.flags)
# Check C_CONTIGUOUS and F_CONTIGUOUS flags
```

## 2. Avoiding Copies
Use views instead of copies to save memory. Slicing creates a view, not a copy.
```python
arr = np.arange(10)
view = arr[:5]
view[0] = 99
print(arr)  # arr[0] is now 99
```
Fancy indexing and boolean indexing create copies:
```python
arr = np.arange(10)
copy = arr[[1, 3, 5]]
copy[0] = 100
print(arr)  # arr unchanged
```

## 3. Views vs Copies
Views reference the same memory; copies allocate new memory.
```python
arr = np.arange(5)
view = arr[1:3]
copy = arr[1:3].copy()
view[0] = 100
print(arr)  # arr changed
print(copy) # copy unchanged
```

## Edge Cases & Pitfalls
- Modifying a view changes the original array.
- Modifying a copy does not affect the original.
- Large arrays may not be contiguous after certain operations.

## Interview Questions & Tips
- How does memory alignment affect performance?
- How do you avoid unnecessary copies in NumPy?
- What is the difference between a view and a copy?
- How do you check if an array is contiguous?

---

**Study Order:**
1. Memory alignment
2. Avoiding copies
3. Views vs copies
4. Edge cases & pitfalls
