
# C Extensions

## 1. Cython Basics
Cython lets you write Python code that compiles to C for speed.
```python
# cython: language_level=3
def add(int a, int b):
	return a + b
```

## 2. Integrating C Libraries
You can call C functions from Python using ctypes or cffi.
```python
import ctypes
lib = ctypes.CDLL('libc.so.6')
lib.printf(b"Hello from C!\n")
```

## Interview Questions & Tips
- When should you use Cython?
- How do you integrate C libraries with Python?
- What are the advantages and limitations of C extensions?

---

**Study Order:**
1. Cython basics
2. Integrating C libraries
