# Parallel File Processing in Python

## 1. Introduction
Parallel file processing is essential for efficiently handling large files or multiple files, leveraging multi-core CPUs or distributed systems.

## 2. Multiprocessing for File Tasks
Use the `multiprocessing` module to process files in parallel using separate processes.

### Example: Parallel Line Counting
```python
from multiprocessing import Pool

def count_lines(filename):
    with open(filename) as f:
        return sum(1 for _ in f)

files = ['file1.txt', 'file2.txt', 'file3.txt']
with Pool() as pool:
    results = pool.map(count_lines, files)
print(results)
```

## 3. Threading for I/O-bound File Operations
Use the `threading` module for I/O-bound tasks (e.g., downloading, reading many small files).

### Example: Parallel File Reads
```python
import threading

def read_file(filename):
    with open(filename) as f:
        print(f"{filename}: {len(f.read())} bytes")

threads = []
for fname in files:
    t = threading.Thread(target=read_file, args=(fname,))
    t.start()
    threads.append(t)
for t in threads:
    t.join()
```

## 4. Chunked Processing of Large Files
Split a large file into chunks and process them in parallel.

### Example: Process Chunks with Pool
```python
from multiprocessing import Pool

def process_chunk(args):
    filename, start, size = args
    with open(filename, 'rb') as f:
        f.seek(start)
        data = f.read(size)
        # process data
        return len(data)

# Example chunking logic
filename = 'bigfile.bin'
chunks = [(filename, i*1024*1024, 1024*1024) for i in range(10)]
with Pool() as pool:
    results = pool.map(process_chunk, chunks)
print(results)
```

## 5. Libraries for Parallel File Processing
- `concurrent.futures` (ThreadPoolExecutor, ProcessPoolExecutor)
- `joblib` for parallel loops
- `dask` for distributed and out-of-core computation

## 6. Advanced Interview Questions & Answers
- **Q: How do you avoid race conditions when writing to the same file in parallel?**
  - A: Use file locks, write to separate files and merge, or use atomic append operations if supported.
- **Q: How would you process a 100GB file in parallel on a cluster?**
  - A: Split the file into chunks, distribute to nodes, process in parallel, and aggregate results. Use frameworks like Dask or Spark for orchestration.
- **Q: How do you ensure order is preserved when processing file chunks in parallel?**
  - A: Track chunk indices and reassemble results in order after processing.
- **Q: What are the pitfalls of using threads for CPU-bound file processing?**
  - A: Python's GIL limits true parallelism for CPU-bound tasks; use multiprocessing instead.
- **Q: How do you handle failures or retries in parallel file processing?**
  - A: Use robust error handling, retry logic, and checkpointing to resume failed tasks.
- **Q: How would you process compressed files in parallel?**
  - A: Use libraries that support parallel decompression (e.g., `gzip` with multiprocessing), or decompress to temporary files and process in parallel.
- **Q: How do you monitor and manage resource usage (CPU, memory, disk I/O) in parallel file processing?**
  - A: Use resource monitoring tools, limit pool size, and batch tasks to avoid overloading the system.

---

**Recommended Study Order:**
1. Introduction
2. Multiprocessing for file tasks
3. Threading for I/O-bound operations
4. Chunked processing of large files
5. Libraries for parallel file processing
6. Advanced interview Q&A
