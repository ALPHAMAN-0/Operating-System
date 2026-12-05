# 8.7 Linked Allocation and FAT

> **In one line:** In **linked allocation** each block points to the next one, and **FAT** keeps all these pointers together in one table.

## Simple idea

It is a treasure hunt: each note says where the next note is hidden. FAT is like copying all the clues onto one card in your pocket.

## How it works

**Linked allocation:** blocks can be anywhere. Each block holds data and the number of the next block; the last one holds -1. The directory keeps the first and last block.

```text
diary.txt (start 4, end 19):   4 -> 14 -> 7 -> 22 -> 19 -> -1
```

- **Good:** no external fragmentation; a file grows easily. **Bad:** no direct access (to reach block 22, read 4, 14 and 7 first).
- Also bad: many seeks; pointers use space; one broken pointer loses the rest. **Clusters** (groups of blocks) mean fewer pointers.

**FAT (File Allocation Table):** one table entry per **cluster**. It holds the next cluster, **EOF** (end of file), 0 (free) or a bad mark.

```text
cluster:  |  2 |  3 |  4  |  5 |  6 |  7  |  8 |  9 | 10  | 11 |
entry  :  |  0 |  8 | EOF |  0 | 11 | BAD |  4 |  0 | EOF | 10 |
pic.jpg  starts at 3:   3 -> 8 -> 4 -> EOF
memo.txt starts at 6:   6 -> 11 -> 10 -> EOF      free: 2, 5, 9    bad: 7
```

- The table is cached in RAM, so direct access is fast. It also tracks free space (0 = free).
- Losing the table loses every file, so FAT keeps two copies. Data clusters start at 2.
- **The FAT family** (Microsoft, since 1977): FAT12, FAT16, FAT32, exFAT. The number is the size of a table entry.
- FAT32 works almost everywhere (USB drives, cameras). But it has no permissions or journaling, and one file is at most 4 GB.

## Remember for exams

- FAT = linked allocation with the links moved into one table.

---

Source: [File Allocation Methods](https://www.geeksforgeeks.org/operating-systems/file-allocation-methods/), [FAT Full Form](https://www.geeksforgeeks.org/operating-systems/fat-full-form/)

Previous: [8.6 Contiguous Allocation](06-contiguous-allocation.md) | [Chapter 8 home](README.md) | Next: [8.8 Indexed Allocation and the Inode](08-indexed-allocation-and-inode.md)
