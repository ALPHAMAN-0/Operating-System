# 8.10 Free-Space Management

> **In one line:** The OS tracks empty disk blocks in a **free-space list**, so it can quickly give them to files.

## Simple idea

A deleted file leaves empty parking spaces. The OS needs a fast way to find them again. Each method below keeps this "list" in a different way.

## Types

1. **Bit vector (bitmap):** one bit per block. Here **0 = free and 1 = used** (some books use the opposite).
   - Words full of 1s are skipped with one test each, so a free block is found fast.
   - **Good:** simple and compact. **Bad:** it must sit in RAM to be fast, and big disks need big bitmaps.
2. **Linked list:** each free block holds the address of the next one: `head -> 3 -> 7 -> 12 -> null`. Walking it costs one disk read per block.
3. **Grouping:** the first free block stores the addresses of n free blocks. The last of these stores the next n addresses.
4. **Counting:** keep pairs **(first free block, count)**. Free blocks 10-14, 30 and 41-48 become (10, 5), (30, 1), (41, 8).
5. **Free list (free-block list):** the numbers of all free blocks, kept in a reserved area of the disk.
6. **Boundary tags:** each block has a tag with its size and its free or used state. Free neighbours are merged (**coalescing**).

## Example

```text
Blocks 0-31 : 11111111 11111111 11101101 00110000      (8-bit words)
Free blocks : 19, 22, 24, 25, 28, 29, 30, 31
First free  = bits per word x full words skipped + position of first 0
            = 8 x 2 + 3 = 19
```

Bitmap size: a 2 TB disk with 4 KB blocks has 2^41 / 2^12 = 2^29 blocks. So its bitmap needs 2^29 bits = **64 MB**.

## Remember for exams

- Bitmap size in bits = number of blocks = disk size / block size.

---

Source: [Free Space Management in Operating System](https://www.geeksforgeeks.org/operating-systems/free-space-management-in-operating-system/), [File Systems in Operating System](https://www.geeksforgeeks.org/operating-systems/file-systems-in-operating-system/)

Previous: [8.9 File Access Methods](09-file-access-methods.md) | [Chapter 8 home](README.md) | Next: [8.11 Secondary Memory](11-secondary-memory.md)
