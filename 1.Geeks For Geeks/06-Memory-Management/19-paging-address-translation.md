# 6.19 Paging: Address Translation and Page Table Size

> **In one line:** **Address translation** in paging swaps the **page number p** for a **frame number f** and keeps the **page offset d**.

## Simple idea

"Page 2, line 552" of a book becomes "slot 14, line 552" on the shelf. The line number inside the page never changes.

## Formulas

```text
offset bits d      = log2(page size)
page-number bits   = logical address bits - d
frame-number bits  = physical address bits - d
number of pages    = logical address space / page size
number of frames   = physical memory / frame size
physical address   = f × page size + d
page table size    = number of pages × PTE size
```

For word-addressable memory, count words instead of bytes.

## Example 1: address translation

16-bit addresses and 1 KB pages, so d = 10 bits and p = 6 bits. Page table: 0 -> 9, 1 -> 3, 2 -> 14, 3 -> 6, 4 -> 21.

| Logical address | p = addr / 1024 | d = addr mod 1024 | Frame | Physical address |
|---|---|---|---|---|
| 2600 | 2 | 552 | 14 | 14 × 1024 + 552 = **14888** |
| 4100 | 4 | 4 | 21 | 21 × 1024 + 4 = **21508** |
| 6000 | 5 | 880 | none | page 5 does not exist: **trap** |

In binary, only the page bits change. The offset bits are copied unchanged.

## Example 2: page table size

256 MB logical space, 64 MB of RAM, 4 KB pages and 4-byte PTEs.
- Logical address = 28 bits, physical address = 26 bits, offset = 12 bits.
- Page number = 28 - 12 = 16 bits (65,536 pages). Frame number = 26 - 12 = 14 bits (16,384 frames).
- Page table = 65,536 × 4 B = **256 KB** for each process.
- It grows fast: 32-bit addresses, 8 KB pages and 4-byte PTEs need 2^19 × 4 B = **2 MB** per process. With 48-bit addresses, 4 KB pages and 8-byte PTEs it would be 2^36 × 8 B = 512 GB. That is why 6.22 exists.

## Remember for exams

- Translation keeps the offset; it only swaps the page number for a frame number.

---

Source: [Paging](https://www.geeksforgeeks.org/operating-systems/paging-in-operating-system/), [Page Table Entries in Page Table](https://www.geeksforgeeks.org/operating-systems/page-table-entries-in-page-table/)

Previous: [6.18 Non-Contiguous Allocation and Paging](18-paging.md) | [Chapter 6 home](README.md) | Next: [6.20 Page Table Entry (PTE)](20-page-table-entry.md)
