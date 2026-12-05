# 6.9 Swapping and Swap Space

> **In one line:** **Swapping** moves a whole process from RAM to disk and back later; the disk area used for this is the **swap space**.

## Simple idea

In a busy restaurant, a group that is only waiting moves to the lobby. Their table goes to new guests. Later the first group gets a table again.

## How swapping works

1. **Swap out**: a waiting or low-priority process is copied to the **backing store** (a disk area).
2. Its RAM is given to another process.
3. **Swap in**: later it is copied back, and it continues where it stopped.

- The **medium-term scheduler** (the swapper) picks who goes out and who comes in.
- **Roll out, roll in**: swapping by priority, so that a high-priority process can run.
- With execution-time binding, the process can come back to any place; otherwise only to the same place.
- Never swap out a process that waits for I/O into its own memory (or do such I/O only into OS buffers).
- Modern systems (Windows, Linux, macOS) move **pages**, not whole processes. Whole-process swapping is a last resort.

**Example (swap time):** a 300 MB process goes out and another 300 MB process comes in, at 150 MB/s. Out = 300 / 150 = 2 s, in = 2 s, total = **4 s**. So time slices must be much longer than the swap time.

## Swap space

- It is also called a **swap partition** or **swap file**. Windows calls it the **page file**.
- When RAM is full, the OS writes inactive pages there (often by an LRU-like rule) and reads them back when needed.
- Moving single pages is **paging**; moving a whole process is **swapping**.
- Size: an old rule says 1.5 × RAM. Big-RAM machines keep a small swap, but hibernation may need swap as big as RAM.
- **Configuring swap** on Linux: `fallocate`, `chmod 600`, `mkswap`, `swapon`, and a line in `/etc/fstab`. Windows: System Properties, Advanced, Performance, Virtual memory.
- Turn swap off only with huge RAM (128 GB or more). Without swap, Linux's out-of-memory killer ends processes when RAM is full.
- Swap space is real disk space. **Virtual memory** is the big "memory" made of RAM plus swap ([Chapter 7](../07-Virtual-Memory-and-Page-Replacement/README.md)).
- Good: more processes share RAM, big programs run, and the system does not crash when RAM fills.
- Bad: disk is far slower than RAM, too much swapping causes **thrashing**, it uses disk space, and data is lost in a crash.

## Remember for exams

- Swapping moves whole processes; paging moves pages. The medium-term scheduler does the swapping.

---

Source: [Swapping in Operating System](https://www.geeksforgeeks.org/operating-systems/swapping-in-operating-system/), [Swap Space in Operating System](https://www.geeksforgeeks.org/operating-systems/swap-space-in-operating-system/)

Previous: [6.8 Memory Protection](08-memory-protection.md) | [Chapter 6 home](README.md) | Next: [6.10 Contiguous Allocation and Fixed Partitioning](10-fixed-partitioning.md)
