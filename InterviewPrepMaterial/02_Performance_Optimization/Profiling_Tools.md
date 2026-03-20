
# Profiling Tools

## 1. cProfile
Built-in profiler for CPU time.
```python
import cProfile
def foo():
	for _ in range(10000):
		pass
cProfile.run('foo()')
```

## 2. line_profiler
Profiles individual lines of code.
```python
# Install: pip install line_profiler
from line_profiler import LineProfiler
def slow_func():
	...
lp = LineProfiler(slow_func)
lp.run()
lp.print_stats()
```

## 3. memory_profiler
Profiles memory usage line-by-line.
```python
# Install: pip install memory_profiler
from memory_profiler import profile
@profile
def my_func():
	...
```

## Interview Questions & Tips
- How do you use cProfile to find bottlenecks?
- What is the difference between line_profiler and memory_profiler?
- How do you interpret profiler output?

---

**Study Order:**
1. cProfile
2. line_profiler
3. memory_profiler
