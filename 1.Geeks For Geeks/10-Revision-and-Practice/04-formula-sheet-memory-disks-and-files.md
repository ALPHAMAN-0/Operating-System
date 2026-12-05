# 10.4 Formula Sheet: Memory, Disks and Files

Same rule as in [10.3](03-formula-sheet-scheduling-and-deadlocks.md): same units first, then write the formula, then the numbers.

## Memory, Paging and Segmentation ([Chapter 6](../06-Memory-Management/README.md))

```text
Address bits = log2(address space size)
d = log2(page size)                          (page size = frame size)
p = logical address bits - d;   number of pages  = 2^p = LAS / page size
f = physical address bits - d;  number of frames = 2^f = PAS / frame size
Physical address = frame number × page size + d
PTE size >= f + control bits
Page table size = number of pages × PTE size
Entries per table page = page size / PTE size
Levels = ceil(p / log2(entries per table page))
Inverted page table size = number of frames × entry size
Wasted space in last page = page size - (process size mod page size)
Segmentation: physical address = base + offset    (legal only if offset < limit)
```

- d = offset bits; p = page-number bits; f = frame-number bits. The address space size is counted in addressable units (bytes or words).
- LAS = logical address space size; PAS = physical memory size. The frame number comes from the page table.
- PTE = page-table entry; control bits = valid, dirty, reference, protection and similar bits. The page table size is for one process with a single-level table.
- Levels = how many levels are needed so that every page table fits in one page. An inverted page table has one entry per physical frame, for the whole system.
- Wasted space = internal fragmentation: zero if the size divides exactly, about half a page on average. Segmentation: base and limit come from the segment table.

## TLB, Cache and Page-Fault Timing (Chapters [6](../06-Memory-Management/README.md) and [7](../07-Virtual-Memory-and-Page-Replacement/README.md))

```text
EMAT = h × (c + m) + (1 - h) × (c + 2m)               (single-level page table)
EMAT = h × (c + m) + (1 - h) × (c + (k + 1) × m)      (k-level page table)
Access time without TLB = (k + 1) × m
EAT = (1 - p) × ma + p × s
s = (1 - d) × s(clean) + d × s(dirty)
distinct pages <= page faults <= length of reference string
h = hits / (hits + misses);     miss ratio = 1 - h
AMAT (hierarchical)  = h × Tc + (1 - h) × (Tc + Tm) = Tc + (1 - h) × Tm
AMAT (simultaneous)  = h × Tc + (1 - h) × Tm
```

- EMAT = effective memory access time. h = TLB hit ratio; c = TLB lookup time; m = time of one memory access.
- k = page-table levels walked after a TLB miss: k table reads plus the data read.
- EAT = effective access time; p = page-fault rate; ma = memory access time (or EMAT); s = page-fault service time. d = the fraction of victim pages that are dirty (they must be written back first).
- The fault bounds hold for any algorithm that starts with empty frames. The lower bound is reached when frames >= distinct pages.
- Tc = cache time; Tm = main-memory time; hits and misses are counted over all accesses. Hierarchical: memory is used only after a miss. Simultaneous: cache and memory are searched at the same time.

## Disks ([Chapter 8](../08-File-Systems-Disk-and-IO/README.md))

```text
Capacity = surfaces × tracks per surface × sectors per track × bytes per sector
Cylinders = tracks per surface
Rotation time T = 60 / RPM seconds
Average rotational latency = T / 2
Transfer rate = bytes per track / T
Transfer time = bytes to read / transfer rate       (one sector: T / sectors per track)
Access time = seek time + rotational latency + transfer time (+ controller overhead)
Seek time = cylinders crossed × time per cylinder
Total head movement = sum of abs(next - current)
Average seek distance = total head movement / number of requests
Sector address bits = ceil(log2(total sectors))
```

- Surfaces = 2 × platters when both sides are used. A cylinder = the tracks at the same arm position on all surfaces.
- RPM = rotations per minute; on average the head waits half a rotation. Exam tip: first divide 60 seconds by the RPM, then halve.
- Transfer rate = the bytes that pass under the head per second. The seek-time formula is a simple straight-line model used in many questions.
- Head movement: add the distances in the order the requests are served.

## File Systems ([Chapter 8](../08-File-Systems-Disk-and-IO/README.md))

```text
P = B / a
Max file size = (D + P + P^2 + P^3) × B
N = disk size / B
Bitmap size = N bits = N / 8 bytes
FAT size = N × entry size
Max disk size = 2^k × B
Data per block (linked allocation) = B - a
Address of block i (contiguous) = b + i
```

- P = pointers per index block; B = block size; a = size of one block address (pointer).
- D = direct pointers in the inode. The inode also has one single, one double and one triple indirect pointer.
- N = number of blocks on the disk. A bitmap has one bit per block (usually 1 = free, 0 = allocated).
- A FAT entry must hold a block number, so it needs at least log2(N) bits. k = bits in a block address.
- b = the first block of the file; i counts from 0.

---

Source: [Last Minute Notes – Operating Systems](https://www.geeksforgeeks.org/operating-systems/last-minute-notes-operating-systems/), [Paging](https://www.geeksforgeeks.org/operating-systems/paging-in-operating-system/), [Page Table Entries in Page Table](https://www.geeksforgeeks.org/operating-systems/page-table-entries-in-page-table/), [Translation Lookaside Buffer (TLB) in Paging](https://www.geeksforgeeks.org/operating-systems/translation-lookaside-buffer-tlb-in-paging/), [Virtual Memory in Operating System](https://www.geeksforgeeks.org/operating-systems/virtual-memory-in-operating-system/), [Locality of Reference](https://www.geeksforgeeks.org/computer-organization-architecture/locality-of-reference-and-cache-operation-in-cache-memory/), [Rotational Latency](https://www.geeksforgeeks.org/operating-systems/rotational-latency/), [Seek Time in OS](https://www.geeksforgeeks.org/operating-systems/seek-time-in-os/), [File Allocation Methods](https://www.geeksforgeeks.org/operating-systems/file-allocation-methods/), [Free Space Management in Operating System](https://www.geeksforgeeks.org/operating-systems/free-space-management-in-operating-system/)

Previous: [10.3 Formula Sheet: Scheduling, Synchronization and Deadlocks](03-formula-sheet-scheduling-and-deadlocks.md) | [Chapter 10 home](README.md) | Next: [10.5 Interview Questions: OS Basics, Processes, Scheduling and Threads](05-interview-questions-basics-processes-threads.md)
