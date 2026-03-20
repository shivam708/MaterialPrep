

# Python Internals

## 1. Python Memory Model
Python uses automatic memory management. All objects are stored in the heap, and memory is managed via reference counting and garbage collection.

### Diagram:
```
Stack (variables, function calls)
## Python Memory Model
Python uses a private heap for all objects. The interpreter manages memory allocation and deallocation, ensuring objects are stored efficiently and safely.
Heap (objects, lists, dicts, etc.)
```

### Key Points:
- Reference counting: Each object tracks how many references point to it.
- Garbage collection: Handles cyclic references that reference counting can't clean up.
- Objects are stored in the heap, not the stack.

#### Example:
- All variables are references to objects in the heap.
- The stack holds function frames and local variable references.
- Objects are created on the heap and managed by Python's memory manager.
del a
# b still references the list, so it's not deleted
```

### Edge Cases:
- Circular references (e.g., a list containing itself) are only cleaned up by garbage collection.

def foo():
		x = [1, 2, 3]  # x is a reference to a list object in the heap
		y = x           # y points to the same object
		x.append(4)
		print(y)        # [1, 2, 3, 4]
foo()
## 2. Mutable vs Immutable Objects
Mutable objects can be changed after creation (lists, dicts, sets). Immutable objects cannot (tuples, strings, ints).

- **Q: Where are Python objects stored?**
	- A: In the private heap managed by the interpreter.
- **Q: What is the difference between stack and heap in Python?**
	- A: Stack holds function frames and references; heap stores actual objects.
- **Q: How does Python manage memory?**
	- A: Through reference counting and garbage collection.

---

```python
my_list = [1, 2, 3]
my_list[0] = 10  # Valid
my_tuple = (1, 2, 3)
# my_tuple[0] = 10  # Error
```

### Edge Cases:
- Strings are immutable, but can be concatenated (creates new objects).
- Custom objects can be made immutable with __slots__ and property decorators.

## 3. Reference Counting
Each object has a reference count. When it reaches zero, the object is deleted.

#### Example:
```python
import sys
x = [1, 2, 3]
print(sys.getrefcount(x))
```

### Edge Cases:
- Reference count includes temporary references (e.g., function calls).

## 4. Garbage Collection
Handles objects with cyclic references. Uses generational collection for efficiency.

#### Example:
```python
import gc
gc.collect()  # Manually trigger garbage collection
```

### Edge Cases:
- Objects with __del__ methods may not be collected if cycles exist.

## 5. Python Object Model
Everything in Python is an object: functions, classes, modules, etc. Objects have attributes and methods.

#### Example:
```python
class MyClass:
	pass
obj = MyClass()
print(type(obj))
print(dir(obj))
```

### Diagram:
```
Object
|
Attributes
|
Methods
```

### Edge Cases:
- Customizing __getattr__, __setattr__, __slots__ changes object behavior.

## 6. __slots__
Restricts the attributes of a class, saving memory and speeding up attribute access.

#### Example:
```python
class Point:
	__slots__ = ['x', 'y']
	def __init__(self, x, y):
		self.x = x
		self.y = y
```

### Edge Cases:
- __slots__ disables __dict__ and __weakref__ unless explicitly included.
- Inheritance with __slots__ can be tricky.

## 7. Python Bytecode
Python source code is compiled to bytecode (.pyc files), which is executed by the Python interpreter (CPython).

#### Example:
```python
import dis
def foo():
	return 42
dis.dis(foo)
```

### Edge Cases:
- Bytecode is specific to Python version and implementation.

## 8. GIL (Global Interpreter Lock)
The GIL prevents multiple native threads from executing Python bytecode at once. This limits concurrency in CPython.

### Why does it matter?
- GIL affects multi-threaded performance (CPU-bound tasks).
- Multiprocessing can bypass GIL for parallelism.

#### Example:
```python
import threading
def worker():
	print("Working...")
threads = [threading.Thread(target=worker) for _ in range(5)]
for t in threads:
	t.start()
for t in threads:
	t.join()
```

### Edge Cases:
- GIL does not affect I/O-bound threads as much.
- Other Python implementations (PyPy, Jython) may not have a GIL.

## Interview Questions & Tips
- Explain the difference between reference counting and garbage collection.
- Why are dict keys required to be immutable?
- How does __slots__ improve memory usage?
- What is the GIL and how does it affect concurrency?
- How does Python's object model differ from other languages?
- What happens with circular references?
- How do you inspect bytecode?

---

**Study Order:**
1. Python memory model
2. Mutable vs immutable objects
3. Reference counting
4. Garbage collection
5. Python object model
6. __slots__
7. Python bytecode
8. GIL
