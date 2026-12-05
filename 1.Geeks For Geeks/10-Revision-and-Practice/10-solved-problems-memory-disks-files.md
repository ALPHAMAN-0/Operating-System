# 10.10 Solved Problems: Memory, Disks and Files

Problems 9-20 (1-8 are in [10.9](09-solved-problems-scheduling-sync-deadlocks.md)). Try each one on paper first. Formulas: [10.4](04-formula-sheet-memory-disks-and-files.md).

## Paging, TLB and Cache Problems

**Problem 9 (address bits and page-table size).** A byte-addressable machine has 34-bit virtual addresses, 8 KB pages and 1 GB of RAM. A PTE holds the frame number plus 5 control bits and is stored in 4 bytes. (a) Find the offset bits, pages, frame bits and minimum PTE width. (b) How big is one process's page table? (c) Virtual page 6 is in frame 21: translate virtual address 50,000.

- Offset d = log2(8 KB) = log2(2^13) = 13 bits. Page bits = 34 - 13 = 21, so there are 2^21 = 2,097,152 pages. Physical bits = log2(2^30) = 30, so frame bits = 30 - 13 = 17 (2^17 = 131,072 frames). Minimum PTE = 17 + 5 = 22 bits.
- Page table = 2^21 × 4 B = 2^23 B = 8 MB. It fills 8 MB / 8 KB = 1,024 pages itself.
- Page = floor(50,000 / 8,192) = 6, offset = 50,000 - 6 × 8,192 = 848. Physical address = 21 × 8,192 + 848 = 172,880.
- **Answer:** **13** offset bits, **2^21** pages, **17** frame bits, **22**-bit minimum PTE; page table **8 MB**; physical address **172,880**.

**Problem 10 (multilevel paging).** 38-bit virtual addresses, 8 KB pages, 4-byte PTEs, and every page table must fit in one page. (a) How many levels? (b) How big is a single-level table? (c) How much page-table memory does a process need if it uses only 16 MB from address 0?

- Offset = 13 bits, so page bits = 38 - 13 = 25. One table page holds 8 KB / 4 B = 2^11 entries, so each level handles 11 bits.
- Levels = ceil(25 / 11) = 3. Bits from left to right: L1 = 3, L2 = 11, L3 = 11, offset = 13 (the outer table uses only 2^3 = 8 entries).
- (b) 2^25 × 4 B = 128 MB per process. (c) 16 MB / 8 KB = 2,048 pages: exactly one inner table, plus one middle table and the outer table = 3 pages = 24 KB.
- On a TLB miss, the hardware reads 3 table entries and then the data: 4 memory accesses.
- **Answer:** (a) **3** levels; (b) **128 MB**; (c) **24 KB**. Multilevel tables save memory for sparse address spaces.

**Problem 11 (TLB effective access time).** TLB lookup 5 ns, memory access 60 ns, TLB hit ratio 95%. (a) EMAT with a single-level table? (b) With the 3-level table of Problem 10? (c) Which hit ratio keeps EMAT at 66 ns or less in (a)?

- (a) EMAT = 0.95 × (5 + 60) + 0.05 × (5 + 60 + 60) = 61.75 + 6.25 = 68 ns. Without a TLB: 2 × 60 = 120 ns.
- (b) A miss costs 5 + 3 × 60 + 60 = 245 ns, so EMAT = 0.95 × 65 + 0.05 × 245 = 61.75 + 12.25 = 74 ns.
- (c) 65 + (1 - h) × 60 <= 66, so 1 - h <= 1/60 and h >= 0.9833.
- **Answer:** (a) **68 ns**; (b) **74 ns**; (c) a hit ratio of at least about **98.3%**.

**Problem 12 (page-fault effective access time).** A memory access takes 80 ns. A fault takes 5 ms with a clean victim and 12 ms with a dirty one, and 40% of victims are dirty. (a) Find the EAT if 1 access in 100,000 faults. (b) Which fault rate keeps the slowdown at 10% or less?

- Average service time s = 0.6 × 5 + 0.4 × 12 = 7.8 ms = 7,800,000 ns.
- (a) EAT = (1 - 0.00001) × 80 + 0.00001 × 7,800,000 = 79.9992 + 78 = about 158 ns. One fault in 100,000 accesses almost doubles the time.
- (b) EAT <= 88 ns: 80 + p × (7,800,000 - 80) <= 88, so p <= 8 / 7,799,920 = about 1.03 × 10^-6.
- **Answer:** (a) about **158 ns**; (b) p below about **1.03 × 10^-6**, roughly one fault per 975,000 accesses.

**Problem 13 (cache hit ratio and AMAT).** 960 of 1,000 memory references are found in the cache. The cache takes 2 ns and main memory 50 ns. Find the hit ratio and the AMAT for hierarchical and for simultaneous access.

- h = 960 / 1,000 = 0.96, so the miss ratio = 0.04.
- Hierarchical (memory only after a miss): 0.96 × 2 + 0.04 × (2 + 50) = 1.92 + 2.08 = 4.00 ns. This equals 2 + 0.04 × 50.
- Simultaneous (both searched at once): 0.96 × 2 + 0.04 × 50 = 1.92 + 2.00 = 3.92 ns. Without a cache, every access takes 50 ns: a speedup of 50 / 4 = 12.5.
- **Answer:** h = **0.96**; AMAT = **4.00 ns** (hierarchical) or **3.92 ns** (simultaneous).

## Page Replacement Problems

**Problem 14 (FIFO, LRU and OPT).** Reference string 1, 5, 2, 1, 2, 3, 1, 5, 3, 4, 1, 3 with 3 empty frames. Count the page faults (F = fault, . = hit).

```text
Ref    1  5  2  1  2  3  1  5  3  4  1  3
FIFO   F  F  F  .  .  F  F  F  .  F  .  F    8 faults   victims: 1, 5, 2, 3, 1
LRU    F  F  F  .  .  F  .  F  .  F  F  .    7 faults   victims: 5, 2, 1, 5
OPT    F  F  F  .  .  F  .  .  .  F  .  .    5 faults   victims: 2, 5
```

- First replacement (reference 3): FIFO evicts 1 (loaded first), LRU evicts 5 (unused the longest), OPT evicts 2 (never used again). At reference 4, OPT evicts 5, which is not needed again.
- **Answer:** FIFO **8**, LRU **7**, OPT **5** faults (OPT hit ratio 7/12).

**Problem 15 (checking Belady's anomaly).** Use FIFO with 3 frames and with 4 frames. Reference string: 6, 1, 3, 2, 6, 1, 5, 6, 4, 1, 3, 5, 4.

```text
Ref        6  1  3  2  6  1  5  6  4  1  3  5  4
3 frames   F  F  F  F  F  F  F  .  F  .  F  .  .     9 faults   victims: 6, 1, 3, 2, 6, 1
4 frames   F  F  F  F  .  .  F  F  F  F  F  F  .    10 faults   victims: 6, 1, 3, 2, 5, 6
```

- With 4 frames, the hits on 6 and 1 do not make those pages "younger" in FIFO. So they are thrown out just before they are needed again, and a chain of faults follows.
- **Answer:** **9** faults with 3 frames but **10** with 4 frames: **Belady's anomaly**.

## Disk and File-System Problems

**Problem 16 (disk scheduling head movement).** Cylinders 0-199. The head is at 70 and was last moving toward higher cylinders. Requests in arrival order: 85, 22, 145, 47, 191, 110, 63, 9. Find the total head movement for each algorithm.

| Algorithm | Service order | Total head movement |
|---|---|---|
| FCFS | 70, 85, 22, 145, 47, 191, 110, 63, 9 | 15 + 63 + 123 + 98 + 144 + 81 + 47 + 54 = 625 |
| SSTF | 70, 63, 47, 22, 9, 85, 110, 145, 191 | 7 + 16 + 25 + 13 + 76 + 25 + 35 + 46 = 243 |
| SCAN | 70, 85, 110, 145, 191, (199), 63, 47, 22, 9 | (199 - 70) + (199 - 9) = 129 + 190 = 319 |
| C-SCAN | 70, 85, 110, 145, 191, (199), jump to (0), 9, 22, 47, 63 | 129 + 199 + 63 = 391 (192 if the jump is not counted) |
| LOOK | 70, 85, 110, 145, 191, 63, 47, 22, 9 | (191 - 70) + (191 - 9) = 121 + 182 = 303 |
| C-LOOK | 70, 85, 110, 145, 191, jump to 9, 22, 47, 63 | 121 + 182 + 54 = 357 (175 if the jump is not counted) |

- **Answer:** FCFS **625**, SSTF **243**, SCAN **319**, C-SCAN **391** (192), LOOK **303**, C-LOOK **357** (175) cylinders. SSTF wins here but may starve far requests; LOOK is the best sweep. Always check if the question counts the return jump.

**Problem 17 (disk access time).** 7,500 RPM, 400 sectors of 1 KB per track, average seek time 5 ms, controller overhead 0.2 ms. (a) Average time to read one random sector? (b) Time to read a 1,600-sector file whose sectors are scattered randomly (ignore controller overhead)? (c) Time if the file is contiguous and read in one pass (one seek, one rotational delay, ignore track switching)?

- One rotation = 60 / 7,500 s = 8 ms, so the average rotational latency = 4 ms. Transfer per sector = 8 ms / 400 = 0.02 ms (rate = 50,000 KB/s).
- (a) 5 + 4 + 0.02 + 0.2 = 9.22 ms. (b) Every sector needs its own seek and rotation: 1,600 × (5 + 4 + 0.02) = 14,432 ms. (c) 5 + 4 + 1,600 × 0.02 = 9 + 32 = 41 ms.
- **Answer:** (a) **9.22 ms**; (b) about **14.4 s**; (c) **41 ms**. Contiguous files are about 350 times faster here, so file systems keep a file's blocks close together.

**Problem 18 (disk capacity and sector addressing).** 4 platters (both sides used), 20,000 tracks per surface, 1,000 sectors per track, 512-byte sectors. Find the capacity and the bits needed to address every sector.

- Surfaces = 4 × 2 = 8. Capacity = 8 × 20,000 × 1,000 × 512 B = 81,920,000,000 B (about 81.9 GB, or 76.3 GiB). Sectors = 8 × 20,000 × 1,000 = 160,000,000. 2^27 = 134,217,728 is too small, and 2^28 = 268,435,456 is enough: 28 bits.
- Check with (cylinder, surface, sector): 15 bits (20,000 <= 32,768) + 3 bits (8 surfaces) + 10 bits (1,000 <= 1,024) = 28. One cylinder holds 8 × 1,000 × 512 B = 4,096,000 B.
- **Answer:** about **81.9 GB**; **28**-bit sector addresses.

**Problem 19 (inode maximum file size).** 2 KB blocks and 8-byte block addresses. The inode has 10 direct pointers and one single-, one double- and one triple-indirect pointer. (a) Find the maximum file size. (b) Which pointer reaches byte 1,000,000?

- Pointers per block P = 2,048 / 8 = 256. Blocks = 10 + 256 + 256^2 + 256^3 = 10 + 256 + 65,536 + 16,777,216 = 16,843,018.
- Size = 16,843,018 × 2 KB = 34,494,500,864 B, about 32.1 GiB. The triple part alone is 256^3 × 2 KB = 2^35 B = 32 GiB.
- Byte 1,000,000 is in block floor(1,000,000 / 2,048) = 488. Direct = blocks 0-9, single = 10-265, double = 266-65,801. So block 488 is reached through the double-indirect pointer (entry 488 - 266 = 222 of its first second-level block). With the inode in memory, that is 3 disk reads.
- **Answer:** (a) about **32.1 GiB**; (b) the **double-indirect** pointer.

**Problem 20 (bitmap and FAT size).** A 256 GB (2^38 bytes) disk uses 4 KB blocks. Find the size of a free-space bitmap and of a FAT. When is a list of free block numbers (32 bits each) smaller than the bitmap?

- Blocks N = 2^38 / 2^12 = 2^26 = 67,108,864. Bitmap = N bits = 2^26 / 8 B = 2^23 B = 8 MB (2,048 blocks).
- A FAT entry must hold a block number of at least 26 bits, so use 4 bytes. FAT = 2^26 × 4 B = 2^28 B = 256 MB.
- A list of F free numbers takes 32 × F bits. It is smaller only if 32 × F < 2^26, so F < 2^21 = 2,097,152 (the disk is more than about 96.9% full).
- **Answer:** bitmap **8 MB**; FAT **256 MB**; the free-number list wins only on an almost full disk. (A linked free list kept inside the free blocks needs no extra space at all.)

---

Source: [Last Minute Notes – Operating Systems](https://www.geeksforgeeks.org/operating-systems/last-minute-notes-operating-systems/), [Operating Systems - GATE CSE Previous Year Questions](https://www.geeksforgeeks.org/operating-systems/operating-systems-gate-questions/), [Translation Lookaside Buffer (TLB) in Paging](https://www.geeksforgeeks.org/operating-systems/translation-lookaside-buffer-tlb-in-paging/), [Page Replacement Algorithms in Operating Systems](https://www.geeksforgeeks.org/operating-systems/page-replacement-algorithms-in-operating-systems/), [Belady's Anomaly in Page Replacement Algorithms](https://www.geeksforgeeks.org/operating-systems/beladys-anomaly-in-page-replacement-algorithms/), [Disk Scheduling Algorithms](https://www.geeksforgeeks.org/operating-systems/disk-scheduling-algorithms/), [Seek Time in OS](https://www.geeksforgeeks.org/operating-systems/seek-time-in-os/), [File Allocation Methods](https://www.geeksforgeeks.org/operating-systems/file-allocation-methods/), [Free Space Management in Operating System](https://www.geeksforgeeks.org/operating-systems/free-space-management-in-operating-system/)

Previous: [10.9 Solved Problems: Scheduling, Synchronization and Deadlocks](09-solved-problems-scheduling-sync-deadlocks.md) | [Chapter 10 home](README.md) | Next: [10.11 Quizzes and Practice Links](11-quizzes-and-practice-links.md)
