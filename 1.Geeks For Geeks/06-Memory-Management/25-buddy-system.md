# 6.25 Kernel Memory: The Buddy System

> **In one line:** The **buddy system** halves a block again and again until it just fits; two free halves (**buddies**) join back.

## Simple idea

Cut a chocolate bar in half, again and again, until the piece is just big enough. When both halves come back, stick them together again.

## Why the kernel is special

**Kernel memory allocation** must be fast and waste little. The kernel asks for many small structures, its memory is often never paged out, and some devices need **physically contiguous** pages. So the kernel uses its own free pool, with the buddy system or slab allocation (6.26).

## Steps

1. Round the request S up to a power of two: if 2^(k-1) < S <= 2^k, use 2^k.
2. If a free block of size 2^k exists, give it.
3. Else split the smallest bigger free block into two buddies, again and again (keep the lower half), until a 2^k block exists.
4. On release, if the block's buddy is also free, merge them (**coalescing**), and check again one level up.

The buddy of a 2^k block at address A is at **A XOR 2^k**. So the 32 KB block at 64 has its buddy at 64 XOR 32 = 96. **Small example:** 1 MB and a 100 KB request: 1024 -> 512 -> 256 -> 128 KB, so 28 KB is wasted.

## Example

512 KB of memory; sizes in KB; f = free block.

| Step | Event | Memory map, low to high address |
|---|---|---|
| 1 | A = 45 gets 64 | A64 f64 f128 f256 |
| 2 | B = 100 gets 128 | A64 f64 B128 f256 |
| 3 | C = 20 gets 32 | A64 C32 f32 B128 f256 |
| 4 | D = 60 gets 64 | A64 C32 f32 B128 D64 f64 f128 |
| 5 | free C: joins its free buddy | A64 f64 B128 D64 f64 f128 |
| 6 | free A: joins into 128 | f128 B128 D64 f64 f128 |
| 7 | E = 120 gets the lower 128 | E128 B128 D64 f64 f128 |
| 8 | free B: its buddy E is used | E128 f128 D64 f64 f128 |
| 9 | free D: joins twice | E128 f128 f256 |
| 10 | free E: joins up to 512 | f512 |

After step 4, internal fragmentation = 19 + 28 + 12 + 4 = **63 KB**. After step 9, 384 KB is free in one stretch, but the 128 and the 256 are **not buddies**, so they cannot join.

## Types

- **Binary buddy system**: power-of-two sizes; each split gives two equal halves.
- **Fibonacci buddy system**: sizes 1, 2, 3, 5, 8, 13, 21, 34 and so on. A block splits into two unequal buddies, so 20 units get 21, not 32.
- **Weighted buddy system**: sizes such as 3 × 2^k are allowed, and each block has a weight.
- **Tertiary buddy system**: adds a third memory structure, so more block sizes are possible.

## Remember for exams

- Good: fast split and merge, little external fragmentation. Bad: internal fragmentation (a 33 KB request gets 64 KB).

---

Source: [Buddy System - Memory Allocation Technique](https://www.geeksforgeeks.org/operating-systems/buddy-system-memory-allocation-technique/), [Allocating kernel memory (buddy system and slab system)](https://www.geeksforgeeks.org/operating-systems/operating-system-allocating-kernel-memory-buddy-system-slab-system/)

Previous: [6.24 Segmentation with Paging](24-segmentation-with-paging.md) | [Chapter 6 home](README.md) | Next: [6.26 Kernel Memory: Slab Allocation](26-slab-allocation.md)
