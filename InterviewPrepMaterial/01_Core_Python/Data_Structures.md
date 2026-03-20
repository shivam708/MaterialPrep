
# Python Data Structures (Deep Dive)

Python provides a rich set of built-in data structures, each optimized for different use cases. Mastery of these is essential for writing efficient, robust, and scalable code.

---

## 1. Lists (Dynamic Arrays)
Lists are dynamic arrays supporting fast append and random access, but slower insert/delete in the middle.

### Diagram:
```
Index: 0 1 2 3
List: [1, 2, 3, 4]
```

### Example:
```python
lst = [1, 2, 3]
lst.append(4)
lst[0] = 10
print(lst)  # [10, 2, 3, 4]
```

### Edge Cases:
- Lists can contain any object type.
- Slicing creates a new list.
- List comprehensions for transformation/filtering.
- Memory resizing: lists over-allocate for amortized O(1) appends.

### Advanced Interview Q&A
- **Q: What is the time complexity of list operations?**
	- A: Append: O(1) amortized, Insert/Delete: O(n), Access: O(1).
- **Q: How does Python optimize list memory allocation?**
	- A: Over-allocates to reduce resizing frequency.

---

## 2. Tuples (Immutable Sequences)
Tuples are immutable, used for fixed collections and as dict keys.

### Example:
```python
t = (1, 2, 3)
```

### Edge Cases:
- Single-element tuple: (1,)
- Tuples can be nested.
- Used for unpacking and multiple return values.

### Advanced Interview Q&A
- **Q: Why are tuples hashable but lists are not?**
	- A: Immutability allows tuples to be used as dict/set keys.
- **Q: How does tuple packing/unpacking work?**
	- A: Multiple values can be grouped or split in a single statement.

---

## 3. Dictionaries (Hash Table Mechanics)
Dicts use hash tables for fast lookup, insert, and delete. Keys must be immutable (hashable).

### Diagram:
```
Key -> Hash -> Index -> Value
```

### Example:
```python
d = {'a': 1, 'b': 2}
d['c'] = 3
print(d['a'])  # 1
```

### Edge Cases:
- Dicts preserve insertion order (Python 3.7+).
- Custom objects as keys must implement __hash__ and __eq__.
- Collisions are handled with open addressing.

### Advanced Interview Q&A
- **Q: How does Python resolve hash collisions?**
	- A: Uses open addressing and probing.
- **Q: How is dict performance affected by load factor?**
	- A: High load factor increases collision rate, slowing operations.

---

## 4. Sets (Unique Collections)
Sets are unordered collections of unique elements, also using hash tables.

### Example:
```python
s = {1, 2, 3}
s.add(4)
print(s)
```

### Edge Cases:
- Sets cannot contain mutable elements (e.g., lists).
- frozenset is an immutable set.

### Advanced Interview Q&A
- **Q: How does set membership work?**
	- A: Uses hash table lookup for O(1) average time.
- **Q: When would you use a set over a list?**
	- A: For fast membership tests and uniqueness enforcement.

---

## 5. collections Module
Specialized data structures: defaultdict, Counter, deque, OrderedDict.

### Example:
```python
from collections import defaultdict, Counter, deque, OrderedDict
dd = defaultdict(int)
cnt = Counter('aabbcc')
dq = deque([1, 2, 3])
od = OrderedDict([('a', 1), ('b', 2)])
```

### Edge Cases:
- defaultdict returns a default value for missing keys.
- Counter is useful for frequency counting.
- deque is optimized for fast appends/pops from both ends.
- OrderedDict preserves insertion order (Python 3.7+ dicts do too).

### Advanced Interview Q&A
- **Q: When would you use a deque over a list?**
	- A: For O(1) appends/pops from both ends.
- **Q: How do you implement an LRU cache with OrderedDict?**
	- A: Move accessed items to the end and pop from the front when full.

---

## 6. heapq (Heap/Priority Queue)
Implements a min-heap for priority queue operations.

### Example:
```python
import heapq
h = [3, 1, 2]
heapq.heapify(h)
heapq.heappush(h, 0)
heapq.heappop(h)
```

### Edge Cases:
- heapq only implements min-heap; use negative values for max-heap.

### Advanced Interview Q&A
- **Q: How do you implement a max-heap in Python?**
	- A: Use negative values or custom comparator.
- **Q: What is the time complexity of heap operations?**
	- A: O(log n) for push/pop.

---

## 7. Priority Queues
Data structures for retrieving the highest/lowest priority element efficiently.

### Example:
```python
import queue
pq = queue.PriorityQueue()
pq.put((2, 'task'))
pq.put((1, 'urgent'))
print(pq.get())  # (1, 'urgent')
```

### Edge Cases:
- queue.PriorityQueue is thread-safe.
- Use heapq for custom priority queues.

### Advanced Interview Q&A
- **Q: How do you implement a thread-safe priority queue?**
	- A: Use queue.PriorityQueue.
- **Q: When would you use heapq vs queue.PriorityQueue?**
	- A: heapq for custom, queue.PriorityQueue for thread safety.

---

## Interview Questions & Tips
- What is the time complexity of list append, insert, and delete?
- How does Python implement dicts and sets?
- How do you implement an LRU cache?
- How does Python handle hash collisions?
- When would you use a set over a list?
- How do you implement a max-heap?

---

**Study Order:**
1. Lists
2. Tuples
3. Dictionaries
4. Sets
5. collections
6. heapq
7. Priority Queues

#### Example:
```python
s = {1, 2, 3}
```python
```

### Edge Cases:
- Sets cannot contain mutable elements (e.g., lists).
- frozenset is an immutable set.

## 5. collections Module
Provides specialized data structures: defaultdict, Counter, deque, OrderedDict.

#### Example:
```python
from collections import defaultdict, Counter, deque, OrderedDict
dd = defaultdict(int)
s = {1, 2, 3}
s.add(4)
```
```

### Edge Cases:
- defaultdict returns a default value for missing keys.
- Counter is useful for frequency counting.
- deque is optimized for fast appends/pops from both ends.

## 6. Heap (heapq)
Implements a min-heap for priority queue operations.

#### Example:
```python
import heapq
h = [3, 1, 2]
heapq.heapify(h)
heapq.heappush(h, 0)
heapq.heappop(h)
```

### Edge Cases:
- heapq only implements min-heap; use negative values for max-heap.

## 7. Priority Queues
Data structures for retrieving the highest/lowest priority element efficiently.

#### Example:
```python
import queue
pq = queue.PriorityQueue()

## 5. collections Module
```

### Edge Cases:
- queue.PriorityQueue is thread-safe.
- Use heapq for custom priority queues.

## Interview Questions & Tips
- What is the time complexity of list append, insert, and delete?
- How does Python implement dicts and sets?
- When should you use defaultdict or Counter?
- How do you implement a priority queue?
- What is the difference between a list and a deque?
- How does dict handle hash collisions?
- What is the difference between set and frozenset?

---

**Study Order:**
1. Lists internals
2. Tuples
3. Dictionaries (hash table mechanics)
4. Sets
5. collections module
6. Heap (heapq)
7. Priority queues
### What is collections?
Provides specialized data structures: defaultdict, Counter, deque, OrderedDict.

#### Example:
```python
from collections import defaultdict, Counter, deque, OrderedDict
dd = defaultdict(int)
cnt = Counter([1, 2, 2, 3])
dq = deque([1, 2, 3])
od = OrderedDict([('a', 1), ('b', 2)])
```

## 6. Heap (heapq)
### What is heapq?
Implements a min-heap for priority queue operations.

#### Example:
```python
import heapq
h = [3, 1, 2]
heapq.heapify(h)
heapq.heappush(h, 0)
heapq.heappop(h)
```

## 7. Priority Queues
### What are priority queues?
Data structures for retrieving the highest/lowest priority element efficiently.

#### Example:
```python
import queue
pq = queue.PriorityQueue()
pq.put((2, 'task'))
pq.get()
```

## Interview Questions & Tips
- What is the time complexity of list append, insert, and delete?
- How does Python implement dicts and sets?
- When should you use defaultdict or Counter?
- How do you implement a priority queue?
- What is the difference between a list and a deque?

---

**Study Order:**
1. Lists internals
2. Tuples
3. Dictionaries (hash table mechanics)
4. Sets
5. collections module
6. Heap (heapq)
7. Priority queues
