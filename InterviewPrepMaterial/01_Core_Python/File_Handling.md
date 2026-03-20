
# File Handling in Python

## 1. Introduction
File handling is a fundamental skill in Python, used for reading, writing, and managing files safely and efficiently.

## 2. Opening and Closing Files
Use the built-in `open()` function to access files. Always close files to avoid resource leaks.

### Example:
```python
f = open('data.txt', 'w')
f.write('Hello World')
f.close()
```

## 3. Using Context Managers
The `with` statement ensures files are properly closed, even if errors occur.

### Example:
```python
with open('data.txt', 'r') as f:
    content = f.read()
```

## 4. Reading Files
- `read()`: Reads entire file
- `readline()`: Reads one line
- `readlines()`: Reads all lines into a list

### Example:
```python
with open('data.txt', 'r') as f:
    for line in f:
        print(line.strip())
```

## 5. Writing Files
- `write()`: Writes a string
- `writelines()`: Writes a list of strings

### Example:
```python
with open('output.txt', 'w') as f:
    f.write('First line\n')
    f.writelines(['Second line\n', 'Third line\n'])
```

## 6. File Modes
- `'r'`: Read
- `'w'`: Write (overwrite)
- `'a'`: Append
- `'b'`: Binary
- `'x'`: Create

### Example:
```python
with open('data.bin', 'wb') as f:
    f.write(b'\x00\x01')
```

## 7. Handling Encodings
Specify encoding for text files.

### Example:
```python
with open('data.txt', 'r', encoding='utf-8') as f:
    content = f.read()
```

## 8. Error Handling
Use try/except to handle file errors.

### Example:
```python
try:
    with open('missing.txt', 'r') as f:
        content = f.read()
except FileNotFoundError:
    print('File not found!')
```

## 9. Working with Paths
Use the `os` and `pathlib` modules for robust file path handling.

### Example:
```python
from pathlib import Path
p = Path('data.txt')
if p.exists():
    print(p.read_text())
```
## 11. File Positioning with seek()
The `seek()` method moves the file pointer to a specific byte position, enabling random access within files.


### Example 1: Skip Header
```python
with open('data.txt', 'r') as f:
  header = f.readline()  # Read header line
  print('Header:', header.strip())
  f.seek(0)  # Reset pointer to start
  print('Full file:')
  print(f.read())
```

### Example 2: Random Access in Binary File
```python
with open('data.bin', 'rb') as f:
  f.seek(10)  # Move to byte 10
  chunk = f.read(5)  # Read 5 bytes from position 10
  print(chunk)
```
- **Q: How do you efficiently count the number of lines in a multi-gigabyte file?**
  - A: Iterate over the file object line by line (`sum(1 for _ in open('file.txt'))`), which avoids loading the file into memory.

- **Q: How do you extract specific columns from a huge CSV file without loading it all at once?**
  - A: Use the `csv` module to iterate row by row, extracting only the needed columns, or use `pandas.read_csv()` with `usecols` and `chunksize`.

- **Q: How do you split a massive file into smaller chunks for parallel processing?**
  - A: Read and write fixed-size blocks or lines in a loop, or use tools like `split` (Unix) or Python scripts with file pointers and chunk logic. For example:
  ```python
  def split_file(filename, chunk_size):
    with open(filename, 'rb') as f:
        i = 0
        while True:
            start_pos = f.tell()  # Current pointer position
            chunk = f.read(chunk_size)
            if not chunk:
                break
            end_pos = f.tell()  # Pointer after reading chunk
            with open(f'chunk_{i}.bin', 'wb') as out:
                out.write(chunk)
            print(f"Chunk {i}: bytes {start_pos} to {end_pos - 1}")  # Shows pointer range for each chunk
            i += 1

  # Split a 10GB file into 100MB chunks
  split_file('bigfile.bin', 100 * 1024 * 1024)
  ```
  This approach creates chunk files that can be processed in parallel.

- **Q: How do you process a compressed large file (e.g., .gz) efficiently in Python?**
  - A: Use the `gzip` or `bz2` module to open and stream the file line by line, avoiding full decompression in memory.

- **Q: How do you resume processing a large file from a specific position after a crash?**
  - A: Store the last processed byte offset or line number, then use `seek()` or line iteration to resume from that point.

### Use Cases:
- Skipping headers or metadata
- Re-reading parts of a file
- Implementing file-based queues or logs

## 12. CSV Module for Structured Data
The `csv` module provides tools for reading and writing CSV (Comma-Separated Values) files efficiently.

### Reading CSV:
```python
import csv
with open('data.csv', newline='') as f:
  reader = csv.reader(f)
  for row in reader:
    print(row)
```

### Writing CSV:
```python
import csv
with open('output.csv', 'w', newline='') as f:
  writer = csv.writer(f)
  writer.writerow(['name', 'age'])
  writer.writerows([['Alice', 30], ['Bob', 25]])
```

### Advanced:
- Use `csv.DictReader` and `csv.DictWriter` for dict-based access.
- Handle custom delimiters, quoting, and encoding.

## 13. Advanced & Intermediate Interview Questions & Answers

- **Q: How would you efficiently process a 10GB log file line by line, filter specific entries, and write results to another file without running out of memory?**
  - A: Use a generator or iterate directly with `with open('log.txt') as f:`. For example:
  ```python
  def filter_lines(filename, keyword):
    with open(filename) as f:
      for line in f:
        if keyword in line:
          yield line

  with open('filtered.txt', 'w') as out:
    for line in filter_lines('log.txt', 'ERROR'):
      out.write(line)
  ```
  This approach streams the file line by line, filtering and writing results without loading the entire file into memory.

- **Q: How does the seek() method work and when would you use it?**
  - A: `seek(offset, whence)` moves the file pointer. Use it for random access, skipping headers, or resuming reads/writes at specific positions.

- **Q: How do you parse a CSV file with quoted fields and custom delimiters?**
  - A: Use the `csv` module with appropriate `delimiter` and `quotechar` arguments. Example: `csv.reader(f, delimiter=';', quotechar='"')`.

- **Q: How do you handle very large CSV files for data analysis?**
  - A: Use `csv.reader` for streaming, or `pandas.read_csv()` with `chunksize` for batch processing. Avoid loading the entire file into memory.

- **Q: How do you append to an existing file without overwriting its contents?**
  - A: Open the file in append mode (`'a'` or `'ab'`). Example: `with open('file.txt', 'a') as f:`

- **Q: How do you ensure data integrity when writing to files?**
  - A: Write to a temporary file and atomically rename it, use checksums for verification, and handle exceptions to avoid partial writes.

- **Q: How do you read a file backwards (from end to start) in Python?**
  - A: Use `seek()` and read blocks from the end, or use third-party libraries like `file_read_backwards` for efficient reverse reading.

- **Q: How do you handle concurrent writes to the same file?**
  - A: Use file locks (e.g., `fcntl`, `msvcrt`, or `portalocker`) and synchronize access in multi-threaded or multi-process environments.

- **Q: How do you handle atomic file writes to prevent data corruption in concurrent environments?**
  - A: Write to a temporary file, then use `os.replace()` or `os.rename()` to atomically move it to the target location. For cross-platform atomicity, use libraries like `tempfile` and `shutil`.

- **Q: How would you implement file locking in Python to prevent race conditions?**
  - A: Use `fcntl` (Unix) or `msvcrt` (Windows) for low-level locks, or third-party libraries like `portalocker`. Always release locks in a finally block or context manager.

- **Q: How do you handle reading files with unknown or mixed encodings robustly?**
  - A: Use the `chardet` or `charset-normalizer` library to detect encoding, then open the file with the detected encoding. Handle UnicodeDecodeError gracefully.

- **Q: How would you monitor a file for real-time changes (like tail -f) in Python?**
  - A: Use polling with `seek()` and `readline()`, or use libraries like `watchdog` for event-driven monitoring.

- **Q: How do you safely read and write files in a multi-threaded or multi-process application?**
  - A: Use file locks, synchronize access with threading/multiprocessing primitives, and ensure atomic operations. Prefer context managers for lock handling.

- **Q: How would you parse and process a CSV file with millions of rows efficiently?**
  - A: Use the built-in `csv` module with streaming (iterate row by row), or use `pandas.read_csv()` with `chunksize` for batch processing.

- **Q: How do you handle temporary files and directories securely in Python?**
  - A: Use the `tempfile` module, which creates secure, auto-cleaned temporary files and directories. Always clean up manually if needed.

- **Q: How would you implement a file backup and restore system in Python, handling versioning and integrity checks?**
  - A: Use `shutil.copy2()` for backups, store version metadata, and use checksums (e.g., `hashlib.md5`) for integrity. Automate restore logic with file selection and validation.

---

**Recommended Study Order:**
1. Introduction
2. Opening and closing files
3. Using context managers
4. Reading files
5. Writing files
6. File modes
7. Handling encodings
8. Error handling
9. Working with paths
10. Interview Q&A
