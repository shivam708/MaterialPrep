
# Indexing in NumPy

NumPy supports several powerful ways to access and modify array elements. Mastering these is essential for efficient data manipulation.

## 1. Basic Indexing
Access elements by position, similar to lists.
```python
arr = np.array([1, 2, 3])
print(arr[0])  # 1
mat = np.array([[1, 2], [3, 4]])
print(mat[1, 0])  # 3
```

## 2. Slicing
Extract subarrays using slice notation. Slicing creates a view, not a copy.
```python
arr = np.arange(10)
sub = arr[2:5]
print(sub)  # [2 3 4]
sub[0] = 99
print(arr)  # arr[2] is now 99
```

## 3. Fancy Indexing
Use arrays/lists of indices to access multiple elements. Always returns a copy.
```python
arr = np.array([10, 20, 30, 40])
idx = [0, 2]
print(arr[idx])  # [10 30]
```
Can be used for multidimensional arrays:
```python
mat = np.array([[1, 2], [3, 4]])
print(mat[[0, 1], [1, 0]])  # [2 3]
```

## 4. Boolean Indexing
Select elements based on conditions. Returns a copy.
```python
arr = np.array([1, 2, 3, 4])
mask = arr > 2
print(mask)  # [False False True True]
print(arr[mask])  # [3 4]
```

## 5. Edge Cases & Pitfalls
- Slicing gives a view, fancy/boolean indexing gives a copy.
- Modifying a slice changes the original array; modifying a fancy-indexed array does not.

## Interview Questions & Tips
- How do you use slicing to extract subarrays?
- What is fancy indexing and when is it useful?
- How does boolean indexing work?
- What is the difference between a view and a copy?
- How do you index multidimensional arrays?

---

**Study Order:**
1. Basic indexing
2. Slicing
3. Fancy indexing
4. Boolean indexing
5. Edge cases & pitfalls
