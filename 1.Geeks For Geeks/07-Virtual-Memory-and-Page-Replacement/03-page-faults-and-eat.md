# 7.3 Page Faults and Effective Access Time

> **In one line:** A **page fault** happens when a program uses a page that is not in RAM. Even rare faults slow memory a lot.

## Simple idea

A chef reaches for an ingredient that is not on the counter.
She stops, sends someone to the storeroom, waits, and then repeats the same step of the recipe.

## Steps in handling a page fault

1. **Trap to the kernel:** switch to kernel mode, and save the program counter and registers.
2. **Validate the access:** an illegal address gives a "segmentation fault", and the process is stopped.
3. **Locate the page on disk:** in the swap area or in the program's file.
4. **Get a frame:** a free one, or a **victim** chosen by page replacement. A dirty victim is written out first.
5. **Disk I/O:** read the page in. This takes milliseconds (the slowest step), so the CPU runs another process.
6. **Update the page table:** write the frame number and set the bit to `v`.
7. **Restart the instruction:** this time it works.

## Types of page faults

| Type | When it happens | Disk I/O? |
|---|---|---|
| **Minor (soft)** | The page is already in RAM (e.g. a shared library); only the mapping is missing | No |
| **Major (hard)** | The page must be read from the disk | Yes (milliseconds) |
| **Invalid** | Illegal address, e.g. a NULL pointer: the process is stopped | No |

**Impact of page faults on performance:** longer delays, lower CPU use, and thrashing if faults come too often (7.14).

## Effective access time with page faults

```text
EAT = (1 - p) × m + p × s
s   = (1 - d) × s_clean + d × s_dirty      when some victims are dirty
EAT = (1 - p) × EAT0 + p × s               with a TLB (EAT0 = the time without faults)
```

m = memory access time, s = page-fault service time, p = page-fault rate (0 ≤ p ≤ 1), d = share of dirty victims.

## Example

m = 150 ns, s = 6 ms, and 1 access in 5,000 faults, so p = 0.0002.
1. Use one unit: s = 6 ms = 6,000,000 ns.
2. EAT = 0.9998 × 150 + 0.0002 × 6,000,000 = 149.97 + 1,200 = 1,349.97 ns.

**Answer: EAT ≈ 1,350 ns.** Memory is about **9 times slower**, from only 1 fault in 5,000 accesses.
For less than 10% slowdown, EAT ≤ 165 ns gives p ≤ 2.5 × 10^-6: at most **one fault per 400,000 accesses**.

## Remember for exams

- Change all times to one unit first (1 ms = 1,000,000 ns). Most wrong EAT answers are unit mistakes.

---

Source: [Page Fault Handling](https://www.geeksforgeeks.org/operating-systems/page-fault-handling-in-operating-system/), [Virtual Memory in Operating System](https://www.geeksforgeeks.org/operating-systems/virtual-memory-in-operating-system/)

Previous: [7.2 Demand Paging](02-demand-paging.md) | [Chapter 7 home](README.md) | Next: [7.4 Page Replacement Basics](04-page-replacement-basics.md)
