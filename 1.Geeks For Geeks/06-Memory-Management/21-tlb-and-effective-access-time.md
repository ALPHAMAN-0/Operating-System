# 6.21 TLB and Effective Memory Access Time

> **In one line:** The **Translation Lookaside Buffer (TLB)** is a tiny, fast cache in the MMU for recent page-to-frame translations.

## Simple idea

A sticky note on your screen keeps the few phone numbers you called last. Reading the note is much faster than opening the phone book.

## The problem: hardware support for the page table

- **In CPU registers?** **Dedicated registers** work only for tiny page tables. A 32-bit system with 4 KB pages has about a million PTEs.
- **In main memory?** This is what systems do. The **page-table base register (PTBR)** points to the table, so a context switch only reloads the PTBR.
- The **page-table length register (PTLR)** holds the number of pages; a bigger page number traps.
- The cost: every access now needs two memory accesses (the PTE, then the data), so it takes 2m.

## The solution: TLB

- The TLB is an **associative memory**: each entry has a **tag** (page number) and a **value** (frame number). All tags are compared **at the same time**.
- **TLB hit**: the frame comes at once. **TLB miss**: read the PTE from RAM, use it, and copy it into the TLB (if full, replace an entry by LRU, FIFO or random).
- It has a few dozen to a few thousand entries. Thanks to locality, hit ratios are often above 99%.
- On a context switch, the TLB is flushed, or each entry keeps an **address-space identifier (ASID)** that names its process.

```text
EMAT = h × (c + m) + (1 - h) × (c + 2m)        no TLB: EMAT = 2m
k-level page table: a miss costs c + (k + 1) × m
```

EMAT = **effective memory access time**, h = TLB hit ratio, c = TLB time, m = memory time.

## Example

c = 5 ns, m = 80 ns, h = 0.95. A hit costs 5 + 80 = 85 ns, and a miss costs 5 + 2 × 80 = 165 ns.
- EMAT = 0.95 × 85 + 0.05 × 165 = 80.75 + 8.25 = **89 ns** (without a TLB: 160 ns).
- Hit ratio needed for EMAT <= 95 ns: 165 - 80h <= 95, so **h >= 0.875**.
- With a two-level page table a miss needs 3 memory accesses: 0.95 × 85 + 0.05 × 245 = **93 ns**.

## Remember for exams

- A TLB hit costs c + m, and a miss costs c + 2m (one-level table). A higher hit ratio means a lower EMAT.

---

Source: [Translation Lookaside Buffer (TLB) in Paging](https://www.geeksforgeeks.org/operating-systems/translation-lookaside-buffer-tlb-in-paging/), [Paging](https://www.geeksforgeeks.org/operating-systems/paging-in-operating-system/)

Previous: [6.20 Page Table Entry (PTE)](20-page-table-entry.md) | [Chapter 6 home](README.md) | Next: [6.22 Multilevel, Hashed and Inverted Page Tables](22-page-table-structures.md)
