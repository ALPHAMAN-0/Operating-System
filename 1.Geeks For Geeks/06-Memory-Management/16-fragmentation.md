# 6.16 Internal and External Fragmentation

> **In one line:** **Fragmentation** is wasted memory: **internal** is waste **inside** a block, and **external** is free holes **between** blocks.

## Simple idea

Internal: a shirt two sizes too big; the extra cloth is yours but useless. External: a shelf with many small gaps; together they would fit a big book set, but no single gap does.

## Internal fragmentation

- A process gets a block bigger than it asked for, and nobody else can use the extra space.
- Causes: **fixed block allocation**, blocks of one size for all, rounding up, and space used for bookkeeping.
- Examples: blocks of 16 KB and a 50 KB request: it gets 64 KB and wastes **14 KB**. Pages of 4096 B and a 10,300 B process: 3 pages = 12,288 B, so **1,988 B** are wasted.
- It is found in fixed partitioning, paging (the last page), the buddy system and segmented paging.
- Reduce it with blocks that match the request, **memory pools** of several sizes (like slab, 6.26) and good page sizes.

## External fragmentation

- The total free memory is enough, but it is split into holes, and no single hole is big enough.
- Causes: **variable process sizes**, blocks freed in scattered places, processes ending at random times, the fit method and high process turnover.
- **50-percent rule**: with first fit, N used blocks lose about 0.5 N blocks to holes. So up to one third of memory may be unusable.
- Solutions: **compaction** (6.17), **paging** (any frame fits any page, 6.18) and better placement.

## Internal vs external fragmentation

| Point | Internal | External |
|---|---|---|
| Where | inside a given block | between blocks |
| Cause | a block bigger than the request | variable sizes, freeing over time |
| Is the waste free memory? | no, the process owns it | yes, but in pieces |
| Typical in | fixed partitions, paging, buddy system | variable partitions, segmentation |
| Remedy | better-matched sizes, memory pools | compaction, paging, merging holes |

Fragmentation also happens to files on disk (Chapter 8) and to network packets. **Defragmentation** joins the pieces again; for RAM this is compaction. **Regular defragmentation** keeps hard disks fast. Fragmentation costs slower access, more bookkeeping, wasted space and more disk wear.

## Remember for exams

- Fixed sizes cause internal fragmentation; variable sizes cause external fragmentation.

---

Source: [Fragmentation in Operating System](https://www.geeksforgeeks.org/operating-systems/what-is-fragmentation-in-operating-system/), [Internal Fragmentation in OS](https://www.geeksforgeeks.org/operating-systems/internal-fragmentation-in-os/), [External Fragmentation in OS](https://www.geeksforgeeks.org/operating-systems/external-fragmentation-in-os/)

Previous: [6.15 Worst Fit and the Four Methods Compared](15-worst-fit.md) | [Chapter 6 home](README.md) | Next: [6.17 Compaction](17-compaction.md)
