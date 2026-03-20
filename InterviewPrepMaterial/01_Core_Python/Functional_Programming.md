
# Functional Programming

## *args and **kwargs
`*args` and `**kwargs` allow functions to accept variable numbers of positional and keyword arguments.

### Example:
```python
def demo(*args, **kwargs):
	print("Positional:", args)
	print("Keyword:", kwargs)

demo(1, 2, 3, a=10, b=20)
# Output:
# Positional: (1, 2, 3)
# Keyword: {'a': 10, 'b': 20}
```

### Usage:
- `*args` collects extra positional arguments as a tuple.
- `**kwargs` collects extra keyword arguments as a dict.
- Useful for flexible APIs, decorators, and higher-order functions.

---

## 1. Lambda Functions
Anonymous functions for short operations. Used for concise, inline logic.

### Diagram:
```
lambda x, y: x + y
```

#### Example:
```python
add = lambda x, y: x + y
```

### Edge Cases:
- Lambdas can't contain statements (only expressions).
- Useful for sorting, callbacks, quick transformations.

## 2. map, filter, reduce
Apply functions to collections for transformation, selection, and aggregation.

#### Example:
```python
nums = [1, 2, 3]
list(map(lambda x: x*2, nums))
list(filter(lambda x: x%2==0, nums))
from functools import reduce
reduce(lambda x, y: x+y, nums)
```

### Diagram:
```
nums -> map -> [2, 4, 6]
nums -> filter -> [2]
nums -> reduce -> 6
```

### Edge Cases:
- map/filter return iterators in Python 3.
- reduce is in functools, not built-in.

## 3. List Comprehensions
Concise way to create lists with transformation and filtering.

#### Example:
```python
squares = [x*x for x in range(5)]
evens = [x for x in range(10) if x%2==0]
```

### Edge Cases:
- Nested comprehensions for matrix operations.
- Can be used for sets and dicts: `{x*x for x in range(5)}`

## 4. Generator Expressions
Memory-efficient iteration, lazily producing values.

#### Example:
```python
gen = (x*x for x in range(5))
for val in gen:
	print(val)
```

### Edge Cases:
- Generator expressions use less memory than list comprehensions.
- Can be chained for pipelines.

## 5. Iteration Protocol
Defines how Python iterates over objects: `__iter__` and `__next__`.

#### Example:
```python
it = iter([1, 2, 3])
next(it)
```

### Diagram:
```
Object -> __iter__() -> Iterator -> __next__()
```

### Edge Cases:
- Custom objects can implement iteration protocol.
- StopIteration signals end of iteration.

## 6. Iterators & Generators
Custom iteration logic using `yield`.

#### Example:
```python
def my_gen():
	yield 1
	yield 2
```

### Edge Cases:
- Generators can be infinite (e.g., Fibonacci).
- Generators maintain state between yields.

## 7. yield
Pauses function and returns value, resumes later. Enables generator functions.

#### Example:
```python
def countdown(n):
	while n > 0:
		yield n
		n -= 1
```

### Edge Cases:
- yield can be used in loops, recursion, pipelines.
- Generators can be closed with `.close()`.

## 8. Generator Pipelines
Chain generators for efficient data processing.

#### Example:
```python
def gen1():
	for i in range(5):
		yield i
def gen2(g):
	for x in g:
		yield x * 2
list(gen2(gen1()))
```

### Edge Cases:
- Useful for streaming large datasets.
- Can combine with map/filter for complex pipelines.

## 9. Decorators
Modify function behavior by wrapping functions.

#### Example:
```python
def my_decorator(func):
	def wrapper(*args, **kwargs):
		print("Before")
		result = func(*args, **kwargs)
		print("After")
		return result
	return wrapper
@my_decorator
def greet():
	print("Hello!")
```

### Edge Cases:
- Decorators can be stacked.
- Use `functools.wraps` to preserve metadata.

## 10. Decorator with Arguments
Decorators that accept parameters for flexible behavior.

#### Example:
```python
def repeat(n):
	def decorator(func):
		def wrapper(*args, **kwargs):
			for _ in range(n):
				func(*args, **kwargs)
		return wrapper
	return decorator
@repeat(3)
def say_hi():
	print("Hi!")
```

### Edge Cases:
- Can be used for logging, retry logic, access control.

## 11. Class Decorators
Decorate classes for additional behavior, e.g., adding methods or modifying attributes.

#### Example:
```python
def add_repr(cls):
	cls.__repr__ = lambda self: f"{self.__class__.__name__}({self.__dict__})"
	return cls
@add_repr
class Point:
	def __init__(self, x, y):
		self.x = x
		self.y = y
```

### Edge Cases:
- Can be used for singleton pattern, registration, validation.

## Interview Questions & Tips
- Write a generator pipeline for streaming data.
- Explain the difference between iterators and generators.
- How do decorators work? Write a decorator with arguments.
- When should you use generator expressions?
- What are the advantages of functional programming in Python?
- How do you handle state in generators?
- What are common pitfalls with decorators?

---

**Study Order:**
1. Lambda
2. map, filter, reduce
3. List comprehensions
4. Generator expressions
5. Iteration protocol
6. Iterators & generators
7. yield
8. Generator pipelines
9. Decorators
10. Decorator with arguments
11. Class decorators
