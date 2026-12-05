# 6.18 Non-Contiguous Allocation and Paging

> **In one line:** **Paging** cuts a process into equal **pages** and puts them in any free, equal-sized **frames** of RAM.

## Simple idea

A big family enters a full cinema. They sit in free seats all over the hall, and the usher keeps a list of who sits where. That list is the page table.

## Key points

- **Non-contiguous allocation** lets the parts of a process sit anywhere in RAM. Three ways: **paging** (equal pages), **segmentation** (variable logical parts, 6.23) and **segmented paging** (segments cut into pages, 6.24).
- Example: a 6 KB process and three separate 2 KB holes. Contiguous allocation fails. Non-contiguous allocation puts one 2 KB part in each hole.
- The process is cut **in advance** into pages, and RAM into frames. **Page size = frame size**, a power of 2 such as 4 KB.
- **Page table**: one per process, kept in RAM. Entry i holds the frame of page i plus control bits (a PTE, 6.20).
- **Frame table**: one for the whole system. It shows which frames are free and who owns the others.
- Why paging: free RAM is rarely one big block, and **process sizes change** (a growing process just gets more frames).
- With demand paging only the needed pages are loaded. A missing page causes a **page fault** ([Chapter 7](../07-Virtual-Memory-and-Page-Replacement/README.md)).
- **Page size and internal fragmentation**: the last page is half empty on average. Small pages waste less but need bigger tables.

## Contiguous vs non-contiguous allocation

| Point | Contiguous | Non-contiguous (paging) |
|---|---|---|
| Placement | the whole process in one block | pages in any free frames |
| Translation | base + offset, fast | through a page table, slower |
| Fragmentation | internal or external | no external; a little internal |
| Memory use | lower | higher |
| Needs | little hardware | an MMU and tables |

## Remember for exams

- Paging has no external fragmentation; only the last page wastes some space. It allows easy allocation and shared pages, but tables use memory.

---

Source: [Non-Contiguous Allocation in Operating System](https://www.geeksforgeeks.org/operating-systems/non-contiguous-allocation-in-operating-system/), [Paging](https://www.geeksforgeeks.org/operating-systems/paging-in-operating-system/), [Fixed (or static) Partitioning in Operating System](https://www.geeksforgeeks.org/operating-systems/fixed-or-static-partitioning-in-operating-system/)

Previous: [6.17 Compaction](17-compaction.md) | [Chapter 6 home](README.md) | Next: [6.19 Paging: Address Translation and Page Table Size](19-paging-address-translation.md)
