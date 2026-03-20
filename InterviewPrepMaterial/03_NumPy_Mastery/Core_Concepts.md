
# NumPy Core Concepts

## 1. ndarray Structure
NumPy's `ndarray` is a multi-dimensional, homogeneous array. Unlike Python lists, all elements are of the same type and stored in contiguous memory, enabling fast computation.

### Anatomy of an ndarray
- **Shape:** Tuple of dimensions (e.g., (3, 4))
- **dtype:** Data type of elements (e.g., float64)
- **strides:** Steps in bytes to move to the next element in each dimension
- **data:** Actual memory buffer

#### Example:
```python
import numpy as np
arr = np.array([[1, 2], [3, 4]])
print("Shape:", arr.shape)      # (2, 2)
print("Dtype:", arr.dtype)      # int64 (default)
print("Strides:", arr.strides)  # (16, 8) on 64-bit
```

### Diagram:
```
arr = np.array([[1, 2], [3, 4]])
Shape: (2, 2)
Memory: [1][2][3][4] (contiguous)
```

## 2. dtype
Specifies the type and size of each element. Common types: int32, float64, bool.

#### Why is dtype important?
- Controls memory usage and precision
- Affects performance (smaller dtype = faster)

#### Example:
```python
arr = np.array([1, 2, 3], dtype=np.float32)
print(arr.dtype)  # float32
```

## 3. Strides
Strides are the number of bytes to step in each dimension when traversing the array.

#### Example:
```python
arr = np.array([[1, 2], [3, 4]], dtype=np.int32)
print(arr.strides)  # (8, 4) on 32-bit
```
If you slice an array, strides may change:
```python
sub = arr[:, 1]
print(sub.strides)
```

## 4. Memory Layout
NumPy arrays are stored in contiguous blocks of memory. Layout can be row-major (C order) or column-major (Fortran order).

#### Example:
```python
arr_c = np.array([[1, 2], [3, 4]], order='C')  # row-major
arr_f = np.array([[1, 2], [3, 4]], order='F')  # column-major
print(arr_c.flags)
print(arr_f.flags)
```

### Why does layout matter?
- Affects speed of operations (cache efficiency)
- Impacts interoperability with C/Fortran code

## Interview Questions & Tips
- What is an ndarray and how is it different from a list?
- How does dtype affect performance and memory?
- What are strides and why are they important?
- How does memory layout impact speed?
- How do you check if an array is contiguous?

---

**Study Order:**
1. ndarray structure
2. dtype
3. strides
4. memory layout
