# 7.14 Thrashing

> **In one line:** **Thrashing** is when the computer spends more time moving pages between RAM and disk than running programs.

## Simple idea

A student with a tiny desk studies six subjects at once.
She spends all her time carrying books to and from the shelf, and no time reading.

## How it works

**The cycle of thrashing:**
1. Too many processes are in memory, so each gets fewer frames than it needs.
2. They fault again and again. With global replacement they steal frames from each other.
3. Processes wait for the paging disk, and CPU use falls.
4. The long-term scheduler sees low CPU use and lets in *more* processes. Things get even worse.

```text
 CPU use
  100% |         ****
       |     ****    ***     <- thrashing starts
       |  ***           **
       | *                ********
       +-------------------------------->
              degree of multiprogramming
```

## Key points

- **The role of locality:** a locality is a set of pages used together, like one function's code and data. Thrashing happens when the localities of all active processes do not fit in RAM.
- **Detecting thrashing:** low CPU use *together with* a high page-fault rate and a very busy paging disk.

## Techniques to handle thrashing

1. **Working-set model** (7.15): give each process its working set; suspend a process if they do not all fit.
2. **Page-fault frequency (PFF):** set an upper and a lower limit for each process's fault rate. Above the upper limit, give it more frames. Below the lower one, take frames away. Too high with no free frame: suspend a process.
3. **Local or priority replacement:** a thrashing process cannot steal other processes' frames.
4. **Lower the degree of multiprogramming:** the medium-term scheduler swaps whole processes out.
5. **Add RAM**, or write programs with better locality.

## Example

`int A[256][256]` is stored row by row. One row (1 KB) fills one page, and the array gets only 1 frame.
- Loop row by row: one fault per row, so **256 faults**.
- Loop column by column: every access is in a new row, so **256 × 256 = 65,536 faults**.

## Remember for exams

- Low CPU use + high fault rate + busy disk = thrashing. Fix it with fewer processes, not more.

---

Source: [Thrashing](https://www.geeksforgeeks.org/operating-systems/techniques-to-handle-thrashing/), [Page Fault Handling](https://www.geeksforgeeks.org/operating-systems/page-fault-handling-in-operating-system/), [Virtual Memory | Questions](https://www.geeksforgeeks.org/operating-systems/virtual-memory-questions/)

Previous: [7.13 Frame Allocation](13-frame-allocation.md) | [Chapter 7 home](README.md) | Next: [7.15 Working Set Model](15-working-set-model.md)
