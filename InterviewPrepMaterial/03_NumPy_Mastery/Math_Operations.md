

# Mathematical Operations in NumPy

NumPy provides powerful tools for linear algebra and matrix operations, essential for scientific and financial computing.

## 1. Linear Algebra
NumPy's `linalg` module supports matrix inversion, solving systems, and more.
```python
import numpy as np
mat = np.array([[1, 2], [3, 4]])
inv = np.linalg.inv(mat)
print(inv)
# Solve Ax = b
A = np.array([[2, 1], [1, 3]])
b = np.array([8, 13])
x = np.linalg.solve(A, b)
print(x)
```

## 2. Dot Products
Dot product is a fundamental operation for vectors and matrices.
```python
a = np.array([1, 2])
b = np.array([3, 4])
print(np.dot(a, b))  # 11
# For matrices:
mat1 = np.array([[1, 2], [3, 4]])
mat2 = np.array([[2, 0], [1, 2]])
print(np.dot(mat1, mat2))
```

## 3. Matrix Multiplication
Use `@` operator or `np.matmul` for matrix multiplication.
```python
A = np.array([[1, 2], [3, 4]])
B = np.array([[2, 0], [1, 2]])
print(A @ B)
print(np.matmul(A, B))
```
`np.dot` and `np.matmul` differ for higher dimensions.

## 4. Eigenvalues
Find eigenvalues and eigenvectors for square matrices.
```python
mat = np.array([[1, 2], [2, 1]])
vals, vecs = np.linalg.eig(mat)
print("Eigenvalues:", vals)
print("Eigenvectors:", vecs)
```

## Edge Cases & Pitfalls
- Matrix inversion fails if matrix is singular.
- Dot product vs matmul: dot is for 1D, matmul for 2D+.

## Interview Questions & Tips
- How do you solve linear systems in NumPy?
- What is the difference between dot and matmul?
- How do you compute eigenvalues?
- What happens if a matrix is singular?

---

**Study Order:**
1. Linear algebra
2. Dot products
3. Matrix multiplication
4. Eigenvalues
5. Edge cases & pitfalls
