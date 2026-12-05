# 7.1 Virtual Memory

> **In one line:** **Virtual memory** gives every program the illusion of one big, private memory, even when the real RAM is small.

## Simple idea

A theatre stage is small, so only the actors in the current scene stand on it; the rest wait backstage.
RAM is the stage, the disk is backstage, and the actors are the **pages** (pieces) of a program.

## How it works

- Only the pages in use are in RAM. The rest wait on the disk in **swap space** (the swap file or page file).
- So a program can be **bigger than physical memory**. More programs fit at once: the **degree of multiprogramming** goes up.
- The CPU makes **virtual (logical) addresses**. The **MMU** (Memory Management Unit, hardware in the CPU) turns each one into a **physical address**, using the **page table**.
- If the page is not in RAM, the MMU raises a **page fault**, and the OS loads the page from disk.
- **Two ways to build virtual memory:** **demand paging** (fixed-size pages, used by almost every OS) and **demand segmentation** (variable-size segments).
- Segmentation is rare (e.g. OS/2 on the Intel 80286). Segments are seen by the programmer and need big holes in RAM (external fragmentation).

## Good and bad

| Benefits and applications | Limits |
|---|---|
| Programs larger than RAM run, and more programs run at once | Slow when paging is heavy: disk needs milliseconds, RAM nanoseconds |
| **Isolation**: each process has its own address space | More complex: the OS tracks RAM, swap and page tables; needs an MMU |
| Simpler programming: one huge memory, no overlays | More overhead: extra tables and page-fault interrupts |

Also good: faster start-up, no external fragmentation, **sharing** of libraries, lower cost (disk is cheap).
Also bad: memory can be over-committed, and a crash while pages move can lose data.

## Virtual memory vs physical memory

| Feature | Virtual memory | Physical memory (RAM) |
|---|---|---|
| What it is | The address space a process sees (RAM plus disk) | The real memory chips |
| Speed | RAM speed, but milliseconds for a page on disk | Fast (nanoseconds) |
| Size and cost | Large; cheap per GB | Only the installed RAM; costly per GB |
| Access | Indirect: the MMU translates every address | Direct |

**Managing virtual memory in practice:** let the OS size the page file; a small one causes "out of memory" errors.
Put it on an SSD, and watch memory with Task Manager, `free` or `vmstat`. **Keep virtual memory enabled**, even with lots of RAM.

## Remember for exams

- Virtual memory is an **illusion of a large main memory**. It is not extra RAM.

---

Source: [Virtual Memory in Operating System](https://www.geeksforgeeks.org/operating-systems/virtual-memory-in-operating-system/), [Virtual Memory | Questions](https://www.geeksforgeeks.org/operating-systems/virtual-memory-questions/)

[Chapter 7 home](README.md) | Next: [7.2 Demand Paging](02-demand-paging.md)
