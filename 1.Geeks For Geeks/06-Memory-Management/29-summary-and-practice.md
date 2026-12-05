# 6.29 Summary and Practice

## Quick summary

- The memory hierarchy (registers, cache, RAM, disk, tape) works because of locality of reference: temporal and spatial.
- RAM is volatile: SRAM (no refresh, used for cache) and DRAM (needs refresh, main memory). ROM is non-volatile: MROM, PROM, EPROM, EEPROM, flash.
- Cache keeps recently used blocks in levels L1, L2 and L3. The hit ratio measures how well it works.
- Memory management tracks, allocates, relocates, protects and shares memory.
- The CPU makes logical addresses, and the MMU turns them into physical ones. Binding happens at compile, load or execution time.
- Relocation and limit registers protect memory; an address outside the limit traps.
- Swapping moves whole processes to the backing store; swap space is that disk area.
- Fixed partitions cause internal fragmentation; variable partitions cause external fragmentation.
- First, next, best and worst fit choose a hole. None of them is best in every case.
- Compaction joins the holes, but it needs execution-time binding.
- Paging uses equal pages and frames, page tables, PTEs and a TLB. Big tables become multilevel, hashed or inverted.
- Segmentation uses variable segments with (base, limit). Segmented paging cuts each segment into pages.
- The kernel uses the buddy system and slab allocation. Overlays and memory-mapped files are other ways to use memory.

## Formulas

```text
locations = 2^(address bits)                 ROM size = 2^k × n bits
hit ratio h = hits / accesses                miss ratio = 1 - h
AMAT simultaneous = h × Tc + (1 - h) × Tm    AMAT hierarchical = Tc + (1 - h) × Tm
AMAT two levels = T1 + m1 × (T2 + m2 × Tm)
physical = relocation + logical  (only if logical < limit)
swap time = 2 × process size / transfer rate
internal fragmentation = block size - requested size
pages = logical space / page size            frames = RAM size / frame size
d = log2(page size)     page bits = logical bits - d     frame bits = physical bits - d
physical = f × page size + d                 page table size = pages × PTE size
EMAT = h × (c + m) + (1 - h) × (c + 2m)      no TLB: 2m;  k levels: miss = c + (k + 1) × m
PTEs per page = page size / PTE size         segment: physical = base + d (only if d < limit)
buddy block = smallest 2^k >= request        buddy address = A XOR 2^k
objects per slab = floor(slab size / object size)
overlays: minimum memory = largest root-to-leaf path
```

Tc, Tm = cache and memory time; c, m = TLB and memory time; h = hit ratio; d = offset; f = frame number; A = block address.

## Practice questions

1. Which fragmentation does each scheme have: fixed partitions, variable partitions, paging, segmentation, buddy system?
   **Answer:** fixed: internal. Variable: external. Paging: internal (last page). Segmentation: external. Buddy: mostly internal.
2. Holes 250, 600, 180, 400 KB; requests 350, 170, 420, 200 KB. Does first fit or best fit place all four?
   **Answer:** best fit (350 -> 400, 170 -> 180, 420 -> 600, 200 -> 250). First fit fails on 420.
3. 32-bit logical addresses, 512 MB RAM, 2 KB pages, and a PTE = frame number + 5 bits. Find the page table size.
   **Answer:** d = 11, p = 21 bits, 2^18 frames (18 bits). PTE = 23 bits = 3 bytes. Table = 2^21 × 3 B = **6 MB**.
4. Pages are 2 KB, and page 2 is in frame 1. Translate logical address 5000.
   **Answer:** p = 2, d = 904, so physical = 1 × 2048 + 904 = **2952**.
5. TLB 10 ns, memory 50 ns, hit ratio 80%. Find EMAT. Which hit ratio gives 65 ns?
   **Answer:** 0.8 × 60 + 0.2 × 110 = **70 ns**. 110 - 50h <= 65 gives **h >= 0.9**.
6. Binary buddy system, 1 MB free. X = 130 KB and Y = 60 KB arrive. Find the waste, and the buddy of the 128 KB block at 384 KB.
   **Answer:** X gets 256 (126 wasted) and Y gets 64 (4 wasted): **130 KB**. Buddy at 384 XOR 128 = **256 KB**.
7. Cache 3 ns, memory 90 ns, hit ratio 0.92. Find AMAT for hierarchical and simultaneous access.
   **Answer:** 3 + 0.08 × 90 = **10.2 ns**, and 0.92 × 3 + 0.08 × 90 = **9.96 ns**.
8. Why does compaction need execution-time binding?
   **Answer:** compaction moves running processes. Only then does the OS just update the relocation register.

---

Source: [Operating System Tutorial](https://www.geeksforgeeks.org/operating-systems/operating-systems/), [Memory Management in Operating System](https://www.geeksforgeeks.org/operating-systems/memory-management-in-operating-system/)

Previous: [6.28 Memory-Mapped Files](28-memory-mapped-files.md) | [Chapter 6 home](README.md) | Next chapter: [Chapter 7: Virtual Memory and Page Replacement](../07-Virtual-Memory-and-Page-Replacement/README.md)
