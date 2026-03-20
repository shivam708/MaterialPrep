## Object Oriented Programming (OOP) in Python

### 1. Iterators and the __iter__ Method
The iteration protocol is fundamental in Python OOP. Any object implementing `__iter__` can be used in a for loop.

#### Example:
```python
class Countdown:
	def __init__(self, start):
		self.start = start
	def __iter__(self):
		n = self.start
		while n > 0:
			yield n
			n -= 1

for num in Countdown(5):
	print(num)
# Output: 5 4 3 2 1
```

#### Key Points:
- If `__iter__` returns a generator, your object is iterable.
- Enables use in loops, list comprehensions, and functions like `sum()`.
---

## C3 Linearization Algorithm (Python MRO)

C3 linearization is the algorithm Python uses to compute the Method Resolution Order (MRO) for classes with multiple inheritance. It ensures a consistent, predictable order for method lookup, avoiding ambiguity (diamond problem).

### How C3 Works:
- Combines the MROs of parent classes and the list of parents.
- Preserves local precedence order (parents are searched left-to-right).
- Ensures monotonicity (subclass order respects superclass order).
- Removes duplicates.

### Example:
```python
class A: pass
class B(A): pass
class C(A): pass
class D(B, C): pass
print(D.mro())
# Output: [D, B, C, A, object]
```

### Why is C3 Important?
- Solves the diamond problem by providing a deterministic lookup order.
- Ensures that method calls are consistent and predictable.
- Used in Python (since version 2.3) and other languages (e.g., Dylan).

For more details, see: https://python.org/download/releases/2.3/mro/
---

## Use Cases for Major Dunder (Special) Methods

| Method         | Use Case / Trigger                | Example / Purpose                      |
|--------------- |-----------------------------------|----------------------------------------|
| `__init__`     | Object creation                   | Initialize attributes                  |
| `__del__`      | Object destruction                | Cleanup resources                      |
| `__str__`      | `print(obj)`                      | User-friendly string output            |
| `__repr__`     | `repr(obj)` / debugging           | Official string for devs               |
| `__eq__`       | `obj1 == obj2`                    | Custom equality logic                  |
| `__lt__`       | `obj1 < obj2`                     | Custom less-than logic                 |
| `__add__`      | `obj1 + obj2`                     | Operator overloading                   |
| `__len__`      | `len(obj)`                        | Custom length for collections          |
| `__getitem__`  | `obj[key]`                        | Indexing, slicing                      |
| `__setitem__`  | `obj[key] = value`                | Assign to index                        |
| `__call__`     | `obj()`                           | Make object callable                   |
| `__iter__`     | `for x in obj`                    | Custom iteration                       |
| `__next__`     | `next(obj)`                       | Iterator protocol                      |
| `__contains__` | `item in obj`                     | Membership test                        |
| `__enter__`    | `with obj as ...`                 | Context manager setup                  |
| `__exit__`     | End of `with` block               | Context manager cleanup                |

### Example Use Cases:
```python
class CustomList:
	def __init__(self, items):
		self.items = items
	def __len__(self):
		return len(self.items)
	def __getitem__(self, idx):
		return self.items[idx]
	def __setitem__(self, idx, value):
		self.items[idx] = value
	def __contains__(self, item):
		return item in self.items
	def __str__(self):
		return f"CustomList: {self.items}"

cl = CustomList([1, 2, 3])
print(len(cl))         # 3 (__len__)
print(cl[1])          # 2 (__getitem__)
cl[1] = 10            # __setitem__
print(10 in cl)       # True (__contains__)
print(cl)             # CustomList: [1, 10, 3] (__str__)

class Callable:
	def __call__(self, x):
		return x * x

f = Callable()
print(f(5))           # 25 (__call__)

class ContextDemo:
	def __enter__(self):
		print("Entering context")
		return self
	def __exit__(self, exc_type, exc_val, exc_tb):
		print("Exiting context")

with ContextDemo():   # __enter__, __exit__
	print("Inside block")
```

---

## Comprehensive OOP Example: From Basics to Advanced

```python
# 1. Class and Object Creation
class Vehicle:
	"""Base class for all vehicles."""
	def __init__(self, brand):
		self.brand = brand  # Encapsulation
	def drive(self):
		print(f"{self.brand} vehicle is driving.")

# 2. Inheritance and Method Overriding
class Car(Vehicle):
	def __init__(self, brand, model):
		super().__init__(brand)
		self.model = model
	def drive(self):
		super().drive()  # Calls Vehicle's drive
		print(f"Car model {self.model} is on the road.")

# 3. Multiple Inheritance and MRO
class Electric:
	def charge(self):
		print("Charging electric vehicle...")

class ElectricCar(Car, Electric):
	def drive(self):
		print(f"{self.brand} {self.model} (Electric) is driving silently.")

# 4. Polymorphism
def test_drive(vehicle):
	vehicle.drive()

# 5. Abstract Base Class
from abc import ABC, abstractmethod
class Shape(ABC):
	@abstractmethod
	def area(self):
		pass
class Rectangle(Shape):
	def __init__(self, w, h):
		self.w = w
		self.h = h
	def area(self):
		return self.w * self.h

# 6. Dataclass
from dataclasses import dataclass
@dataclass
class Point:
	x: int
	y: int

# 7. Special Methods (Dunder)
class Counter:
	def __init__(self, value=0):
		self.value = value
	def __add__(self, other):
		return Counter(self.value + other.value)
	def __repr__(self):
		return f"Counter({self.value})"

# --- Usage Demo ---
v = Vehicle("Toyota")
# Object Oriented Programming


## 1. Inheritance

Allows code reuse and extension. Child classes inherit methods and attributes from parent classes.

ec.charge()  # Electric feature

### Diagram:

```
print("Rectangle area:", r.area())  # Abstract base class

Animal
print(p)  # Dataclass

  |
Dog
print(c1 + c2)  # Special methods
```
```

#### Example:

### Example:
```python
class A:
	def foo(self):
		print("A")
class B(A):
	def foo(self):
		print("B")
class C(A):
	def foo(self):
		print("C")
class D(B, C):
	pass

```python
class Animal:
    print(D.mro())  # [D, B, C, A, object]
```

### Diagram:
```
   A
  / \
 B   C
  \ /
   D
```

	def speak(self):
		print("Generic sound")
class Dog(Animal):
	def speak(self):
		print("Woof!")
```

### Edge Cases:
- Overriding methods in child classes.
- Use `super()` to call parent methods.

## 2. Multiple Inheritance
Class can inherit from multiple parents. Useful for mixins and combining behaviors.

#### Example:
```python
class A: pass
class B: pass
class C(A, B): pass
```

# Object Oriented Programming (OOP) in Python

## 1. Classes and Objects
Classes are blueprints for creating objects. Objects are instances of classes.

### Example:
```python
class Dog:
	def __init__(self, name):
		self.name = name
	def speak(self):
		print(f"{self.name} says Woof!")

d = Dog("Buddy")
d.speak()  # Buddy says Woof!
```

### Diagram:
```
Class: Dog
  |__ Object: d (name='Buddy')
```

## 2. Encapsulation
Encapsulation hides internal state and requires interaction through methods.

### Example:
```python
class BankAccount:
	def __init__(self, balance):
		self._balance = balance  # convention: _ means 'protected'
	def deposit(self, amount):
		self._balance += amount
	def get_balance(self):
		return self._balance
```

## 3. Inheritance
Inheritance allows code reuse and extension. Child classes inherit methods and attributes from parent classes.

### Example:
```python
class Animal:
	def speak(self):
		print("Generic sound")
class Dog(Animal):
	def speak(self):
		print("Woof!")
```

### super() Function Example:
```python
class Animal:
	def speak(self):
		print("Generic sound")

class Dog(Animal):
	def speak(self):
		super().speak()  # Calls Animal's speak
		print("Woof!")

d = Dog()
d.speak()
# Output:
# Generic sound
# Woof!
```

### Diagram:
```
Animal
  |
Dog
```

## 4. Multiple Inheritance
Class can inherit from multiple parents. Useful for mixins and combining behaviors.

### Example:
```python
class A: pass
class B: pass
class C(A, B): pass
```

### Diagram:
```
   A   B
	\ /
	 C
```

### Edge Cases:
- Diamond problem: ambiguity in method resolution.
- Python uses C3 linearization for MRO.

## 3. Method Resolution Order (MRO)
Determines order of method lookup in inheritance hierarchy.

#### Example:
```python
print(C.mro())
```

### Edge Cases:
- MRO affects which parent method is called.
- Use `super()` for cooperative inheritance.

## 4. Abstract Base Classes
Define interfaces and enforce implementation. Use `abc` module.

#### Example:
```python
from abc import ABC, abstractmethod
class Shape(ABC):
	@abstractmethod
	def area(self):
		pass
```

### Edge Cases:
- Abstract methods must be implemented in child classes.
- Cannot instantiate abstract classes directly.

## 5. Dataclasses
Simplify class creation for data storage. Automatically generate `__init__`, `__repr__`, `__eq__`.

#### Example:
```python
from dataclasses import dataclass
@dataclass
class Point:
	x: int
	y: int
```

### Edge Cases:
- Can add default values, type hints, frozen (immutable) dataclasses.
- Useful for configuration, records, DTOs.

## Interview Questions & Tips
- What is inheritance and how is it used?
- How does multiple inheritance work in Python?
- Explain MRO and its importance.
- What are abstract base classes?
- How do dataclasses improve code clarity?
- What is the diamond problem and how does Python solve it?
- When should you use dataclasses vs regular classes?
- How do you implement custom `__eq__` or `__hash__`?

## Interview Questions: Sample Answers

**1. What is OOP and why is it useful?**
OOP (Object Oriented Programming) organizes code into objects that bundle data and behavior. It improves modularity, code reuse, maintainability, and models real-world entities naturally.

**2. How does inheritance work in Python?**
Inheritance allows a class (child) to acquire attributes and methods from another class (parent). The child can override or extend parent behavior. Example: `class Dog(Animal): ...`

**3. What is the diamond problem and how does Python solve it?**
The diamond problem occurs in multiple inheritance when two parent classes inherit from the same base class. Python solves it using Method Resolution Order (MRO) with C3 linearization, ensuring a consistent lookup path.

**4. Explain encapsulation and its benefits.**
Encapsulation restricts direct access to object data, requiring interaction through methods. It protects internal state, enforces invariants, and makes code easier to maintain and refactor.

**5. What is polymorphism? Give examples.**
Polymorphism allows different classes to be used interchangeably if they implement the same interface. Example: both `Dog` and `Cat` classes have a `speak()` method, so `animal.speak()` works for any animal.

**6. How do dataclasses improve code clarity?**
Dataclasses automatically generate boilerplate code for classes that store data (like `__init__`, `__repr__`, `__eq__`). This makes code shorter, clearer, and less error-prone.

**7. How do you implement custom `__eq__` or `__hash__`?**
Override the `__eq__` method to define equality logic, and `__hash__` for hashable objects. Example:
```python
class Point:
	def __init__(self, x, y):
		self.x = x
		self.y = y
	def __eq__(self, other):
		return self.x == other.x and self.y == other.y
	def __hash__(self):
		return hash((self.x, self.y))
```

**8. What are dunder methods and why are they important?**
Dunder (double underscore) methods like `__init__`, `__add__`, `__repr__` customize how objects behave with built-in operations (construction, addition, printing, etc.). They enable operator overloading and integration with Python’s data model.

---

## Special (Auto) Methods in Python Classes

Special methods (also called dunder or magic methods) let you define how objects behave with built-in operations. They start and end with double underscores.

### Common Special Methods:

- `__init__(self, ...)`: Constructor, called when an object is created.
- `__del__(self)`: Destructor, called when an object is about to be destroyed.
- `__str__(self)`: Defines the string representation for print().
- `__repr__(self)`: Defines the official string representation (for debugging).
- `__eq__(self, other)`: Equality operator (==).
- `__lt__(self, other)`: Less-than operator (<).
- `__add__(self, other)`: Addition operator (+).
- `__len__(self)`: Returns length (for len()).
- `__getitem__(self, key)`: Indexing (obj[key]).
- `__setitem__(self, key, value)`: Assignment to index (obj[key] = value).
- `__call__(self, ...)`: Makes an object callable like a function.

### Example:
```python
class Person:
	def __init__(self, name):
		self.name = name
	def __str__(self):
		return f"Person: {self.name}"
	def __eq__(self, other):
		return self.name == other.name

p1 = Person("Alice")
p2 = Person("Alice")
print(p1)           # Person: Alice
print(p1 == p2)     # True
```

These methods are called automatically by Python in specific situations, enabling custom behavior for your objects.
---

**Study Order:**
1. Inheritance
2. Multiple inheritance
3. MRO
4. Abstract base classes
5. Dataclasses
