# 6.20 Page Table Entry (PTE)

> **In one line:** A **page table entry (PTE)** is one row of the page table: a frame number plus a few status bits.

## Simple idea

A library catalogue card says which shelf holds a book. Small stickers on it say "reference only" or "recently borrowed".

## Fields

1. **Frame number**: where the page is in RAM. Bits needed = log2(RAM size / frame size).
2. **Present/absent bit** (valid/invalid bit): 1 = the page is in RAM. 0 = it is on disk (a **page fault**, Chapter 7), or it is not part of the process (a trap).
3. **Protection bits**: may the page be read (R), written (W) or executed (X)? A wrong access causes a fault. Many systems also mark kernel-only pages.
4. **Referenced (accessed) bit**: set by hardware on every use. Page replacement uses it (Chapter 7).
5. **Caching enabled/disabled bit**: caching is off for device registers (memory-mapped I/O), so the CPU reads fresh values.
6. **Modified (dirty) bit**: set on a write. A dirty page must be written to disk before it leaves RAM; a clean page is just dropped.

## Example

RAM = 1 GB and frames = 4 KB: 2^30 / 2^12 = 2^18 frames, so the frame number needs **18 bits**. Add 7 status bits (valid 1, protection 3, referenced 1, dirty 1, cache 1): **25 bits**, rounded up to **4 bytes**.

Page tables give efficient memory use, protection on every access, separate address spaces, and translation the programmer never sees. On 64-bit systems a flat table is far too big, so multilevel tables are used (6.22).

## Remember for exams

- PTE size = frame-number bits + control bits, rounded up to whole bytes.

---

Source: [Page Table Entries in Page Table](https://www.geeksforgeeks.org/operating-systems/page-table-entries-in-page-table/)

Previous: [6.19 Paging: Address Translation and Page Table Size](19-paging-address-translation.md) | [Chapter 6 home](README.md) | Next: [6.21 TLB and Effective Memory Access Time](21-tlb-and-effective-access-time.md)
