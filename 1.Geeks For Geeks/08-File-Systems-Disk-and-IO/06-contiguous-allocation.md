# 8.6 Contiguous Allocation

> **In one line:** In **contiguous allocation** a file gets one unbroken row of blocks, so the directory keeps just the **starting block** and **length**.

## Simple idea

An **allocation method** decides which disk blocks a file gets. Contiguous is like seating friends side by side in one cinema row. They are easy to find, but a big group needs a big empty row.

## How it works

- A file that starts at block b uses blocks b, b+1, ..., b+n-1. Block k of the file is at **b + k**, so direct access is easy.
- **Good:** sequential and direct access; very fast (little seeking); simple (two numbers per file).
- **Bad:** **external fragmentation** (free space breaks into small holes); slow compaction to fix it; files are hard to grow.
- A hole is chosen by first fit or best fit. Modern file systems (ext4, NTFS) use **extents**: a short list of contiguous runs.

## Example

```text
File   Start  Length     block:  0   1   2   3   4   5   6   7
A.txt    1      3               [ ] [A] [A] [A] [ ] [ ] [B] [B]
B.mp3    6      5        block:  8   9  10  11  12  13  14  15
C.c     12      2               [B] [B] [B] [ ] [C] [C] [ ] [ ]
```

Block 3 of `B.mp3` is at 6 + 3 = **block 9**. Six blocks are free, yet a new 3-block file cannot fit: the biggest hole has only 2 blocks.

## Remember for exams

- Contiguous allocation is fast and simple, but suffers from external fragmentation.

---

Source: [File Allocation Methods](https://www.geeksforgeeks.org/operating-systems/file-allocation-methods/)

Previous: [8.5 Tree and Graph Directories](05-tree-and-graph-directories.md) | [Chapter 8 home](README.md) | Next: [8.7 Linked Allocation and FAT](07-linked-allocation-and-fat.md)
