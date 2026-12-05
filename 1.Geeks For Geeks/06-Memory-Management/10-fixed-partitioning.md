# 6.10 Contiguous Allocation and Fixed Partitioning

> **In one line:** **Fixed (static) partitioning** cuts RAM **in advance** into a **fixed number** of partitions, one process in each.

## Simple idea

A parking lot has painted spaces of fixed sizes. A small car in a big space still uses the whole space. When every space is taken, the next car waits.

## Key points

- **Contiguous memory allocation** keeps the **whole** process together in one unbroken block. The OS sits in low memory, and processes sit above it.
- Free blocks are called **holes**. When a process ends, its block joins any neighbour hole (**coalescing**).
- Fixed partitions can be the **same size** or **different sizes**, but their number and borders never change.
- A process must fit in one partition. It may not **span** (spread over) two partitions.
- It was used in IBM OS/360 (MFT), and it is still used in embedded systems with known process sizes.
- Good: simple, low overhead and predictable; processes cannot disturb each other.
- Bad: **internal fragmentation**, **limited process size** and a **limited degree of multiprogramming** (processes in memory <= partitions).

## Example

User memory = 30 MB, cut into partitions of 4, 8, 12 and 6 MB. P1 = 3, P2 = 5, P3 = 10 and P4 = 4 MB arrive (first fit).

| Partition | 4 MB | 8 MB | 12 MB | 6 MB |
|---|---|---|---|---|
| Process | P1 = 3 | P2 = 5 | P3 = 10 | P4 = 4 |
| Wasted inside | 1 MB | 3 MB | 2 MB | 2 MB |

- **Total** internal fragmentation = 1 + 3 + 2 + 2 = **8 MB**.
- P5 = 6 MB must wait: 8 MB is unused, but it lies in pieces inside other partitions.
- A 14 MB process can never run (the largest partition is 12 MB), and at most 4 processes fit.

**Clarification about external fragmentation:** some books call those unused pieces "external fragmentation". For exams: fixed = **internal**, variable = **external**.

## Remember for exams

- Fixed partitioning wastes space **inside** the partitions.

---

Source: [Fixed (or static) Partitioning in Operating System](https://www.geeksforgeeks.org/operating-systems/fixed-or-static-partitioning-in-operating-system/), [Implementation of Contiguous Memory Management Techniques](https://www.geeksforgeeks.org/operating-systems/implementation-of-contiguous-memory-management-techniques/), [Memory Management in Operating System](https://www.geeksforgeeks.org/operating-systems/memory-management-in-operating-system/)

Previous: [6.9 Swapping and Swap Space](09-swapping-and-swap-space.md) | [Chapter 6 home](README.md) | Next: [6.11 Variable (Dynamic) Partitioning](11-variable-partitioning.md)
