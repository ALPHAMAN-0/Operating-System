# 7.13 Frame Allocation

> **In one line:** **Frame allocation** decides how many free frames each process gets: equal shares, shares by size, or shares by priority.

## Simple idea

Sharing a pizza with friends: everyone can get the same number of slices.
Or the hungrier friends can get more slices.

## Key points

- **Limits:** the **minimum** is set by the CPU: a frame for every page one instruction can touch. An instruction and its two operands may lie on 3 different pages. Then the process needs at least 3 frames, or the instruction can never finish.
- The **maximum** is all the frames. Between the two, fewer frames mean more faults.
- **Allocation algorithms:** **equal allocation** (the same share for all), **proportional allocation** (by size) and **priority allocation**.
- With priority allocation, a high-priority process may take frames from lower ones.
- A new process makes everyone give up a few frames. A finished one frees its frames for the others.

```text
Equal:          m ÷ n frames each (leftovers go to a free-frame pool)
Proportional:   a(i) = (s(i) ÷ S) × m,   where S = s(1) + s(2) + ... + s(n)
```

m = free frames, n = number of processes, s(i) = size of process i in pages. Round a(i), never below the minimum.

## Example

m = 64 free frames. P1, P2 and P3 have 20, 60 and 80 pages, so S = 160.
- Equal: 64 ÷ 3 = **21 frames each**, and 1 frame stays in the pool.
- Proportional: (20 ÷ 160) × 64 = **8**, (60 ÷ 160) × 64 = **24**, (80 ÷ 160) × 64 = **32**.

## Global vs local replacement

| Point | Global replacement | Local replacement |
|---|---|---|
| Victim chosen from | All frames, even other processes' frames | Only the faulting process's own frames |
| Frames per process | Change over time | Stay fixed |
| Fault rate depends on | Other processes too (less predictable) | Only the process itself (predictable) |
| Throughput | Usually higher; the common choice | Frames may sit unused in one process |
| Thrashing | A thrashing process steals frames and spreads it | It stays inside one process |

## Remember for exams

- Proportional share = (process size ÷ total size) × free frames.

---

Source: [Thrashing](https://www.geeksforgeeks.org/operating-systems/techniques-to-handle-thrashing/), [Working Set in Paging](https://www.geeksforgeeks.org/operating-systems/working-set-in-paging/)

Previous: [7.12 Comparing Page Replacement Algorithms](12-comparing-page-replacement-algorithms.md) | [Chapter 7 home](README.md) | Next: [7.14 Thrashing](14-thrashing.md)
