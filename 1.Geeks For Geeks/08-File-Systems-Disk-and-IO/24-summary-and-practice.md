# 8.24 Summary and Practice

## Quick summary

- A **file** is named data on a disk. The **file system** stores, names, protects and finds files (FAT32, NTFS, ext4, APFS).
- **Unix:** boot block, super block, inode list, data blocks. An inode holds all metadata except the name.
- **Paths:** absolute paths start at `/`; relative paths start at the working directory. `.` is here, `..` is the parent.
- **Directories:** single-level, two-level (MFD + UFDs), tree, acyclic graph (links), general graph (cycles, garbage collection).
- **Allocation:** contiguous (fast, external fragmentation), linked (no direct access), FAT (links in one table), indexed (inode).
- **Access methods:** sequential, direct (fixed-length records), indexed-sequential, relative record, content-addressable.
- **Free space:** bitmap, linked list, grouping, counting, free list, boundary tags.
- **Secondary memory** is non-volatile, big, cheap and slow. Its devices are fixed or removable.
- **HDD:** platters, surfaces, tracks, sectors, cylinders, and heads on one arm. Access time = seek + latency + transfer.
- **Disk scheduling** on our queue: FCFS 845, SSTF 230, SCAN 323, C-SCAN 378, LOOK 295, C-LOOK 330.
- N-step SCAN and F-SCAN freeze batches, so there is no arm stickiness. RSS is random; LIFO serves the newest first.
- **Spooling** queues whole jobs on disk; **buffering** smooths one transfer in memory. **DMA** moves data without the CPU.

## Formulas

```text
Contiguous allocation  : disk block of file block k = start block + k
Inode max file size    : (D + P + P^2 + P^3) x block size      P = block size / pointer size, D = direct pointers
Direct access          : byte offset of record n = n x record length
Bitmap size (bits)     : disk size / block size  (= number of blocks)
First free block       : bits per word x full words skipped + position of the first 0
Disk capacity          : surfaces x tracks per surface x sectors per track x bytes per sector
One rotation           : 60 / RPM seconds;   average rotational latency = one rotation / 2
Latency for an angle   : (angle / 360) x one rotation
Transfer time          : bytes / transfer rate;   transfer rate = bytes per track x rotations per second
Access time            : seek + rotational latency + transfer (+ controller time)
Total seek time        : total head movement x time per cylinder
SCAN, LOOK (moving up) : (M - H) + (M - L)   and   (U - H) + (U - L)
C-SCAN, C-LOOK         : (M - H) + M + B     and   (U - H) + (U - L) + (B - L)
                         H head, L lowest and U highest request, M last cylinder, B largest request below H
Buffering per block    : none T + C;  single max(T, C) + M;  double max(T, C)
DMA, % CPU blocked     : burst Ty / (Tx + Ty) x 100;  cycle stealing (Ty / Tx) x 100;  transparent 0
```

## Practice questions

1. Why does contiguous allocation suffer from external fragmentation, while linked and indexed allocation do not?
   **Answer:** A contiguous file needs one unbroken run of free blocks, so many small holes can be useless. Linked and indexed allocation can use any free block.
2. An inode has 12 direct, 1 single indirect and 1 double indirect pointer. Blocks are 1 KB and pointers 4 bytes. What is the largest file?
   **Answer:** P = 1024 / 4 = 256. Blocks = 12 + 256 + 65,536 = 65,804, so 65,804 KB, about **64.26 MB**.
3. How big is the free-space bitmap of a 256 GB disk with 4 KB blocks?
   **Answer:** 2^38 / 2^12 = 2^26 blocks, so 2^26 bits = 2^23 bytes = **8 MB**.
4. Cylinders 0-299, head at 130 moving toward 0, queue 210, 95, 280, 40, 160, 15, 250. Find the head movement for SSTF, SCAN and LOOK.
   **Answer:** SSTF: 160, 210, 250, 280, 95, 40, 15 = **415**. SCAN: 95, 40, 15, (0), 160, 210, 250, 280 = 130 + 280 = **410**. LOOK: 95, 40, 15, 160, 210, 250, 280 = 115 + 265 = **380**. Here SSTF is the worst.
5. A disk spins at 7,500 RPM, has an average seek of 6 ms and 320 sectors per track. How long does it take to read 16 sectors in a row?
   **Answer:** One rotation = 60 / 7,500 s = 8 ms, so latency = 4 ms. Transfer = (16 / 320) x 8 = 0.4 ms. Total = 6 + 4 + 0.4 = **10.4 ms**.
6. In a FAT volume, `a.log` starts at cluster 5. Entries: 2 = 0, 3 = 9, 4 = EOF, 5 = 3, 6 = 0, 7 = 4, 8 = 0, 9 = 7. Which clusters hold `a.log`, and which are free?
   **Answer:** 5 -> 3 -> 9 -> 7 -> 4 -> EOF, so **5, 3, 9, 7, 4**. The free clusters are **2, 6 and 8**.
7. A device prepares 4-byte words at 2 MB/s, and moving a word takes 0.4 microseconds. In cycle stealing, for what percentage of time is the CPU blocked?
   **Answer:** Tx = 4 / (2 x 10^6) s = 2 microseconds. Blocked = (0.4 / 2) x 100 = **20%**.
8. A hard link and a soft link point to one file, and the original name is deleted. What happens to each link?
   **Answer:** The hard link still works, because the link count is above 0. The soft link dangles, because it stores only the deleted path.

---

Source: [Operating System Tutorial](https://www.geeksforgeeks.org/operating-systems/operating-systems/)

Previous: [8.23 DMA and Modes of DMA Transfer](23-dma-and-modes-of-transfer.md) | [Chapter 8 home](README.md) | Next chapter: [Chapter 9: Virtualization](../09-Virtualization/README.md)
