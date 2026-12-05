# 6.5 What Is Memory Management?

> **In one line:** **Memory management** is how the OS gives RAM to processes, takes it back, and keeps each process in its own part.

## Simple idea

The OS is like a hotel manager. It gives rooms (memory) to guests (processes), keeps a list of free rooms, and stops guests from entering other rooms.

## Main functions

1. **Tracking**: know which parts are free or used, and by whom.
2. **Allocation and deallocation**: give memory to a process, and take it back when it ends.
3. **Relocation**: let a program run anywhere, and even move it later (6.6, 6.7).
4. **Protection**: keep each process inside its own memory (6.8).
5. **Sharing**: let processes share memory on purpose, like one copy of a library.
6. **Logical organisation**: support programs made of modules, as segmentation does (6.23).
7. **Physical organisation**: move data between RAM and disk when RAM is too small (6.9).

It is needed because many processes share a small RAM at the same time (multiprogramming), and they must not harm each other.

## Overview of the techniques

- **Contiguous** (one block per process):
  - **Single contiguous allocation**: the OS plus one user program, as in MS-DOS. No multiprogramming.
  - **Partitioned allocation**: RAM is cut into partitions, one process in each: **fixed** (6.10) or **variable** (6.11).
- **Non-contiguous** (the process is split into pieces):
  - **Paged memory management**: equal pages in equal frames (6.18).
  - **Segmented memory management**: variable segments (6.23), or **segmentation with paging** (6.24).

## Related mechanisms and problems

Swapping (6.9), the fit methods (6.12-6.15) and fragmentation (6.16) are in this chapter. Virtual memory, demand paging, page replacement and thrashing are in [Chapter 7](../07-Virtual-Memory-and-Page-Replacement/README.md). Shared memory is in Chapter 3, and OS-based virtualization is in Chapter 9.

## Remember for exams

- Contiguous: one block per process. Non-contiguous: the process is split into pieces (paging, segmentation).

---

Source: [Memory Management in Operating System](https://www.geeksforgeeks.org/operating-systems/memory-management-in-operating-system/), [Partition Allocation Methods in Memory Management](https://www.geeksforgeeks.org/operating-systems/partition-allocation-methods-in-memory-management/)

Previous: [6.4 Cache Memory, Locality and AMAT](04-cache-memory-and-locality.md) | [Chapter 6 home](README.md) | Next: [6.6 Logical vs Physical Address and the MMU](06-logical-and-physical-addresses.md)
