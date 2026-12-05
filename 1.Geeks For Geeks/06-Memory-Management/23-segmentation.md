# 6.23 Segmentation

> **In one line:** **Segmentation** splits a process into logical parts of different sizes, called **segments**, such as code, data and stack.

## Simple idea

A book is split into chapters of different lengths. You find a sentence by "chapter 3, line 25": a segment number plus an offset.

## Key points

- Segments follow the programmer's view: main code, functions, arrays, stack, heap and the symbol table. An address is a pair (segment number s, offset d).
- Each segment can have its own rights (read, write, execute) and can be shared, like one copy of a library.
- No internal fragmentation (each segment gets exactly its size), but external fragmentation (holes between segments).
- **Simple segmentation**: all segments are loaded, each in its own block. **Segmentation with virtual memory**: segments are loaded only when needed.

## Segment table and address translation

- Each **segment table** entry has a **base** (where the segment starts in RAM) and a **limit** (its length), often with protection bits.
- The **segment-table base register (STBR)** points to the table. The **segment-table length register (STLR)** holds the number of segments.
- If s < STLR and d < limit, the physical address = base + d. Otherwise the hardware traps (a segmentation fault).

## Example

Segment table: 0 = (base 2000, limit 1200), 1 = (5000, 700), 2 = (8200, 500), 3 = (3500, 900). So STLR = 4.

| (s, d) | Check | Result |
|---|---|---|
| (0, 450) | 450 < 1200 | 2000 + 450 = **2450** |
| (1, 700) | 700 is not < 700 | **trap** (past the end) |
| (2, 499) | 499 < 500 | 8200 + 499 = **8699** |
| (3, 850) | 850 < 900 | 3500 + 850 = **4350** |
| (4, 10) | 4 is not < STLR | **trap** (no such segment) |

## Remember for exams

- Physical address = base + d, valid only if d < limit. Good: user's view, small table, sharing. Bad: external fragmentation, first or best fit, and two memory accesses without a cache.

---

Source: [Segmentation in Operating System](https://www.geeksforgeeks.org/operating-systems/segmentation-in-operating-system/)

Previous: [6.22 Multilevel, Hashed and Inverted Page Tables](22-page-table-structures.md) | [Chapter 6 home](README.md) | Next: [6.24 Segmentation with Paging](24-segmentation-with-paging.md)
