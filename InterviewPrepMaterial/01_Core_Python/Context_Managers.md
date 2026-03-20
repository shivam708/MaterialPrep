---

## Yield Statement: Deep Dive

The `yield` statement is used in Python functions to create generators. When `yield` is executed, the function pauses and returns a value, but retains its state so it can resume later. This enables memory-efficient iteration and streaming data.

### Example:
```python
def countdown(n):
		while n > 0:
				yield n
				n -= 1

for num in countdown(3):
		print(num)
# Output: 3 2 1
```

### Key Points:
- `yield` allows functions to produce a sequence of values over time.
- Generators are memory-efficient and suitable for large or infinite data streams.
- Unlike `return`, `yield` lets the function resume execution.

### Interview Questions & Answers
- **Q: What is the purpose of `yield` in Python?**
	- A: It turns a function into a generator, allowing it to return values one at a time and pause/resume execution.
- **Q: How does `yield` differ from `return`?**
	- A: `return` exits the function and discards its state; `yield` pauses the function and keeps its state for later resumption.
- **Q: When should you use `yield`?**
	- A: Use `yield` for memory-efficient iteration, streaming data, or when you want to produce values on demand.
- **Q: Can you use `yield` in a context manager?**
	- A: Yes, with the `contextlib.contextmanager` decorator, `yield` is used to separate setup and teardown code.
		```python
		from contextlib import contextmanager
		@contextmanager
		def managed_resource():
				print("Start")
				yield
				print("End")
		```

# Context Managers (Comprehensive)

## 1. Introduction
Context managers automate setup and cleanup for resources (files, locks, DB connections, etc.), ensuring safe and efficient code.

## 2. with Statement
Used for resource management. Ensures proper cleanup even if exceptions occur.

### Example:
```python
with open('file.txt', 'r') as f:
	data = f.read()
```

### Q&A:
- **Q: What does the with statement do?**
  - A: It ensures resources are properly acquired and released, even if errors occur.

## 3. Custom Context Manager
Create your own using `__enter__` and `__exit__` methods.

### Example:
```python
class MyManager:
	def __enter__(self):
		print("Enter")
		return self
	def __exit__(self, exc_type, exc_val, exc_tb):
		print("Exit")
with MyManager():
	print("Inside")
```

### Q&A:
- **Q: How do you write a custom context manager?**
  - A: Implement `__enter__` and `__exit__` methods in your class.

## 4. contextlib Module
Simplifies context manager creation with decorators and utilities.

### Example:
```python
from contextlib import contextmanager
@contextmanager
def managed_resource():
	print("Start")
	yield
	print("End")
with managed_resource():
	print("Using resource")
```

### Q&A:
- **Q: When should you use contextlib?**
  - A: For simple, one-off context managers or when you want to avoid writing a full class.


## 5. File Handling (Dedicated Section)
File handling is one of the most common uses for context managers in Python. Using the `with` statement ensures files are properly opened and closed, even if errors occur.

### Basic Example:
```python
with open('data.txt', 'w') as f:
		f.write('Hello World')
# File is automatically closed after the block
```

### Reading Files:
```python
with open('data.txt', 'r') as f:
		content = f.read()
```

### Edge Cases:
- Opening files in binary mode: `open('file.bin', 'rb')`
- Handling encoding: `open('file.txt', encoding='utf-8')`
- Using try/except inside with block for error handling

### Advanced Example:
```python
try:
		with open('data.txt', 'r') as f:
				for line in f:
						print(line.strip())
except FileNotFoundError:
		print("File not found!")
```

### Interview Q&A:
- **Q: Why use context managers for files?**
	- A: They automatically close files, preventing resource leaks and errors.
- **Q: How do you handle file errors safely?**
	- A: Use try/except blocks inside or around the with statement.
- **Q: Can you open multiple files at once?**
	- A: Yes, use comma-separated with statements: `with open('a.txt') as f1, open('b.txt') as f2:`

## 6. Resource Management
Used for managing network connections, database sessions, locks, etc.

### Example:
```python
from threading import Lock
lock = Lock()
with lock:
	# critical section
	pass
```

### Q&A:
- **Q: What resources benefit from context managers?**
  - A: Anything requiring setup/teardown: files, sockets, DB, locks.

## 7. Exception Handling
Context managers can handle exceptions and suppress them if needed.

### Example:
```python
class SuppressError:
	def __enter__(self):
		pass
	def __exit__(self, exc_type, exc_val, exc_tb):
		return exc_type is not None  # suppress all exceptions
with SuppressError():
	raise ValueError("Suppressed!")
```

### Q&A:
- **Q: How do context managers handle exceptions?**
  - A: The `__exit__` method receives exception info and can suppress or propagate it.

## 8. Nested Context Managers
Multiple resources can be managed together.

### Example:
```python
with open('a.txt') as f1, open('b.txt') as f2:
	data1 = f1.read()
	data2 = f2.read()
```

### Q&A:
- **Q: Can you nest context managers?**
  - A: Yes, use multiple with statements or comma-separated managers.

## 9. Best Practices
- Always use context managers for resources needing cleanup.
- Prefer contextlib for simple cases.
- Handle exceptions in `__exit__` carefully.

## 10. Yield Statement: Deep Dive
...existing code...

---

**Recommended Study Order:**
1. Introduction
2. with statement
3. Custom context manager
4. contextlib module
5. File handling
6. Resource management
7. Exception handling
8. Nested context managers
9. Best practices
10. Yield statement
