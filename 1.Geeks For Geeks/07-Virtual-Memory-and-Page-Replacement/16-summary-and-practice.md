# 7.16 Summary and Practice

## Quick summary

- **Virtual memory** gives each process the illusion of a big, private memory. Pages in use are in RAM; the rest wait in swap space.
- The **MMU** turns virtual addresses into physical ones. Most systems use demand paging; demand segmentation is rare.
- **Demand paging** loads a page on its first use (lazy swapper, pager). **Pure demand paging** starts with no pages. **Prepaging** loads pages early.
- A **page fault** is a trap: trap, validate, locate, get a frame, read, update the table, restart. Faults are minor, major or invalid.
- **EAT** grows fast with the fault rate, because one fault costs as much as thousands of RAM accesses.
- With no free frame, a **page-replacement algorithm** picks a victim. The **dirty bit** saves writing clean victims back.
- **FIFO** removes the oldest page, **OPT** the page needed farthest in the future, and **LRU** the least recently used page.
- **Stack algorithms** (OPT, LRU, MRU) never show **Belady's anomaly**. FIFO, Clock, MFU, Random and the usual LFU can.
- **LRU approximations:** reference bit, aging, **second chance (clock)**, enhanced second chance and NRU. Real systems use clock variants.
- **MRU** suits cyclic scans; **LFU** keeps old popular pages too long; **MFU** and **Random** are rarely used.
- **Frame allocation:** equal, proportional or priority. Global replacement gives more throughput; local is more predictable.
- **Thrashing:** more paging than work. Cure it with the working-set model, PFF, local replacement or fewer processes.

## Formulas

```text
EAT = (1 - p) × m + p × s
s = (1 - d) × s_clean + d × s_dirty
EAT with a TLB ≈ (1 - p) × [h × (t + m) + (1 - h) × (t + 2m)] + p × s
Page-fault rate = faults ÷ references        Hit ratio = hits ÷ references = 1 - page-fault rate
different pages ≤ faults ≤ length of the reference string    (frames start empty)
Page number = address ÷ page size
Equal allocation = m ÷ n        Proportional: a(i) = (s(i) ÷ S) × m,   S = s(1) + ... + s(n)
D = WSS(1) + ... + WSS(n)        thrashing if D > m
Prepaging: saved faults = α × k        wasted page loads = (1 - α) × k
```

In EAT: m = memory time, s = fault service time, p = fault rate, d = share of dirty victims.
h = TLB hit ratio, t = TLB time.
In allocation and working sets: m = free frames, n = processes, s(i) = pages of process i. k = pages prepaged, α = share used.

## Practice questions

1. How do demand paging, pure demand paging and prepaging differ?
   **Answer:** Demand paging loads a page on first use. Pure demand paging starts with no pages, so even the first instruction faults. Prepaging loads pages before they are used.
2. m = 80 ns, s = 4 ms and p = 0.0005. Find the EAT.
   **Answer:** 0.9995 × 80 + 0.0005 × 4,000,000 = 2,079.96 ns ≈ **2.08 µs**. That is about 26 times slower than RAM.
3. String `3, 2, 4, 5, 4, 3, 2, 4, 2, 1, 5, 2`, 3 empty frames. Count the faults for FIFO, LRU and OPT. What does FIFO give with 4 frames?
   **Answer:** FIFO **10**, LRU **8**, OPT **6**. FIFO with 4 frames gives 5, which is fewer, so there is no Belady's anomaly here.
4. Clock, 4 frames: pages 4, 9, 1, 7 with R = 0, 1, 1, 1. The hand is at frame 2 (page 1). Page 6 arrives. What is replaced?
   **Answer:** The hand clears 1 and 7, then finds 4 with R = 0: **page 4** is replaced. Now 6(0), 9(1), 1(0), 7(0); the hand is at frame 1.
5. References `1, 3, 1, 2, 1, 3, 4, 4, 5, 4, 6, 5` (t = 1 to 12), Δ = 4. Find WS at t = 6, 10, 12. Three processes have WSS 3, 2, 4, and 8 frames are free. What should the OS do?
   **Answer:** {1, 2, 3}, {4, 5}, {4, 5, 6}. D = 9 > 8, so thrashing is likely: **suspend one process**.
6. 90 frames; three processes of 15, 45 and 90 pages. Find the equal and the proportional allocation.
   **Answer:** Equal: **30 each**. Proportional (S = 150): **9, 27 and 54**.
7. A server has 7% CPU use, a 99% busy paging disk and a very high fault rate. What is happening?
   **Answer:** **Thrashing.** Suspend some processes, or allocate frames with the working-set model or PFF. Never add more processes.
8. RAM is as big as the whole virtual address space. Is virtual memory now useless?
   **Answer:** No: it still gives isolation, sharing and lazy loading. Without it, the **hardware support for address translation** (paging MMU and TLB) is not needed, but programs need contiguous memory.

---

Source: [Operating System Tutorial](https://www.geeksforgeeks.org/operating-systems/operating-systems/), [Virtual Memory | Questions](https://www.geeksforgeeks.org/operating-systems/virtual-memory-questions/), [Page Replacement Algorithms in Operating Systems](https://www.geeksforgeeks.org/operating-systems/page-replacement-algorithms-in-operating-systems/), [Second Chance (or Clock) Page Replacement Policy](https://www.geeksforgeeks.org/operating-systems/second-chance-or-clock-page-replacement-policy/), [Working Set in Paging](https://www.geeksforgeeks.org/operating-systems/working-set-in-paging/)

Previous: [7.15 Working Set Model](15-working-set-model.md) | [Chapter 7 home](README.md) | Next chapter: [Chapter 8: File Systems, Disk and I/O](../08-File-Systems-Disk-and-IO/README.md)
