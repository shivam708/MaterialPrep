
# Parallelism

## 1. multiprocessing
Runs code in separate processes, bypassing the GIL.
```python
from multiprocessing import Process
def worker():
	print("Working...")
p = Process(target=worker)
p.start()
p.join()
```

## 2. threading
Runs code in separate threads, limited by the GIL.
```python
import threading
def worker():
	print("Thread working...")
t = threading.Thread(target=worker)
t.start()
t.join()
```

## 3. async programming
Efficient for I/O-bound tasks.
```python
import asyncio
async def main():
	await asyncio.sleep(1)
asyncio.run(main())
```

## 4. concurrent futures
Unified interface for threads and processes.
```python
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor
def task(x):
	return x * x
with ThreadPoolExecutor() as executor:
	results = list(executor.map(task, range(5)))
```

## Interview Questions & Tips
- What is the difference between threading and multiprocessing?
- When should you use async programming?
- How do concurrent futures simplify parallelism?

---

**Study Order:**
1. multiprocessing
2. threading
3. async programming
4. concurrent futures
