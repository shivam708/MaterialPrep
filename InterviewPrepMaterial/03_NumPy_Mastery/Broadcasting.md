
# Broadcasting in NumPy

## What is Broadcasting?
Broadcasting is a powerful NumPy feature that allows arithmetic operations on arrays of different shapes. Instead of requiring arrays to have the same shape, NumPy automatically expands ("broadcasts") smaller arrays so they match the shape of larger ones, without copying data.

### Why is it useful?
- Enables vectorized operations without explicit loops.
- Makes code concise and efficient.
- Used in almost all real-world NumPy code.

## Broadcasting Rules
NumPy compares array shapes element-wise, starting from the trailing (rightmost) dimensions. Two dimensions are compatible if:
- They are equal, or
- One of them is 1

If the shapes are compatible, NumPy "stretches" dimensions of size 1 to match the other array.

### Example 1: Scalar Broadcasting
```python
import numpy as np
arr = np.array([1, 2, 3])
print(arr + 10)  # [11, 12, 13]
```
Here, 10 is treated as [10, 10, 10].

### Example 2: 1D and 2D Array
```python
mat = np.ones((3, 3))
vec = np.array([1, 2, 3])
print(mat + vec)
# Output:
# [[2. 3. 4.]
#  [2. 3. 4.]
#  [2. 3. 4.]]
```
vec is broadcast to each row of mat.

### Example 3: Higher Dimensions
```python
a = np.ones((2, 1, 3))
b = np.ones((1, 4, 3))
c = a + b
print(c.shape)  # (2, 4, 3)
```

## Broadcasting Pitfalls
- If shapes are not compatible, NumPy raises an error.
- Broadcasting can lead to unexpected memory usage if large arrays are created.

### Example: Incompatible Shapes
```python
arr1 = np.ones((3, 2))
arr2 = np.ones((2, 3))
# arr1 + arr2  # ValueError: shapes not compatible
```

## Performance Advantages
Broadcasting avoids explicit Python loops, making operations much faster and more memory efficient.

## Interview Questions & Tips
- What is broadcasting and why is it important?
- Explain the rules for broadcasting shapes.
- Give examples of broadcasting in real code.
- What are common pitfalls?
- How does broadcasting improve performance?

---

**Study Order:**
1. What is broadcasting?
2. Broadcasting rules
3. Examples
4. Pitfalls
5. Performance advantages
