# 6.28 Memory-Mapped Files

> **In one line:** A **memory-mapped file** is a file linked into a process's virtual memory and used like ordinary memory.

## Simple idea

Reading with `read()` is like photocopying book pages each time you need them. Mapping is like a window through which the pages lie right on your desk.

## How it works

1. The process calls `mmap()`. The OS reserves a range of virtual addresses, but loads no data yet.
2. The page tables link this range to parts of the file. Processes that map the same file can share frames.
3. The first touch of a page causes a page fault, and the OS reads that part of the file (demand paging, Chapter 7).
4. With `MAP_SHARED`, writes are seen by others and saved to the file (on `msync()`, `munmap()` or a flush). With `MAP_PRIVATE`, writes stay private through **copy-on-write**: a page is copied at its first write.

## Types of memory-mapped files

- **Persisted**: linked to a file on disk, and changes are saved to it. Good for very large files.
- **Non-persisted**: not linked to a file, so the data disappears when the last process ends. It is used as shared memory for IPC (Chapter 3).

## read() and write() vs mmap()

| Point | `read()` / `write()` | `mmap()` |
|---|---|---|
| Access | one system call per transfer | normal memory access with pointers |
| Copying | between kernel and user buffers | none; pages are mapped |
| Loading | what you ask for | on demand, page by page |
| Sharing | each process has its own buffers | processes can share frames |

Related: **memory-mapped I/O** puts device registers (not files) at memory addresses, and their PTEs have caching disabled (6.20).

## Remember for exams

- Good: fewer system calls and copies, lazy loading, sharing, files bigger than RAM. Bad: last-page waste, 32-bit limits, fault overhead, and file errors show up as memory faults.

---

Source: [Memory Mapped Files in OS](https://www.geeksforgeeks.org/operating-systems/memory-mapped-files-in-os/)

Previous: [6.27 Overlays](27-overlays.md) | [Chapter 6 home](README.md) | Next: [6.29 Summary and Practice](29-summary-and-practice.md)
