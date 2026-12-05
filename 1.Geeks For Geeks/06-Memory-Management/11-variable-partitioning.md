# 6.11 Variable (Dynamic) Partitioning

> **In one line:** In **variable (dynamic) partitioning** each partition is made at **run time**, exactly the size of its process.

## Simple idea

A tailor cuts cloth from a roll, exactly as long as each customer needs. When pieces come back, the roll has gaps of odd sizes.

## How it works

1. At the start, all user memory is one big hole.
2. A new process gets exactly its size, cut from a hole that is big enough (first, next, best or worst fit, 6.12-6.15).
3. When a process ends, its partition becomes a hole and merges with neighbour holes.
4. If no hole is big enough, the process waits (a smaller waiting process may go first).

## Example

User memory = 40 MB.

```text
Step 1: | P1 10 | P2 8 | P3 12 | P4 6 | free 4 |
Step 2: P2 and P4 end:  | P1 10 | hole 8 | P3 12 | hole 10 |
Step 3: P5 = 15 MB arrives. Free = 8 + 10 = 18 MB, but the biggest hole is 10 MB.
```

**Answer: P5 cannot be loaded.** This is external fragmentation. Compaction (6.17) would make one 18 MB hole. (RAM is often given in small units such as 1 KB, which brings back a tiny internal fragmentation.)

## Fixed vs variable partitioning

| Point | Fixed (static) | Variable (dynamic) |
|---|---|---|
| Partitions made | at boot | at run time, one per process |
| Fragmentation | internal | external |
| Largest process | the largest partition | the largest free hole |
| Processes in memory | at most the number of partitions | flexible, so better memory use |
| Implementation | simple | harder: hole list, fitting, compaction |
| Old IBM example | OS/360 MFT | OS/360 MVT |

## Remember for exams

- Variable partitioning: no internal fragmentation, but external fragmentation and slower allocation.

---

Source: [Variable (or Dynamic) Partitioning in Operating System](https://www.geeksforgeeks.org/operating-systems/variable-or-dynamic-partitioning-in-operating-system/), [Implementation of Contiguous Memory Management Techniques](https://www.geeksforgeeks.org/operating-systems/implementation-of-contiguous-memory-management-techniques/)

Previous: [6.10 Contiguous Allocation and Fixed Partitioning](10-fixed-partitioning.md) | [Chapter 6 home](README.md) | Next: [6.12 First Fit](12-first-fit.md)
