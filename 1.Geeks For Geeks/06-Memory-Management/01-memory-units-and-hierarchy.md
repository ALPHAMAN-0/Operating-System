# 6.1 Memory Units and the Memory Hierarchy

> **In one line:** **Memory** holds the instructions and data the CPU needs, in layers from small and fast to big and slow.

## Simple idea

Memory is a long corridor of numbered lockers. Each locker holds a little data, and its number is its **address**. The CPU names an address to read or write that locker.

## Basic terms

- **Bit**: one 0 or 1, kept in a tiny circuit called a **memory cell**. A **nibble** = 4 bits, and a **byte** = 8 bits.
- **Word**: the bits the CPU handles in one go. Its length is the **word size** (4 bytes on a 32-bit CPU).
- **Byte-addressable**: each address names one byte. **Word-addressable**: each address names one word.
- **Capacity** = number of locations × size of one location. **Address bits** = log2(number of locations).
- **Memory units** grow by 1024: KB = 2^10 B, MB = 2^20, GB = 2^30, TB = 2^40. Then PB = 2^50, EB = 2^60, ZB = 2^70, YB = 2^80.
- Disk makers often use 1 KB = 1000 B (binary units are then written KiB, MiB, GiB). OS exams use 1 K = 2^10.
- Examples: 4 GB of byte-addressable memory = 2^32 bytes, so it needs **32-bit** addresses. A chip of 2^16 locations × 32 bits holds 2^21 bits = **256 KB**.

## Primary and secondary memory

| Point | Primary (main) memory | Secondary memory |
|---|---|---|
| CPU access | direct | only after copying into RAM |
| Speed, size, cost per bit | fast, small (GB), high | slow, large (TB), low |
| **Volatility** (data lost without power) | RAM: yes. ROM: no | no |
| Examples | RAM, ROM, cache, registers | HDD, SSD, USB drive, CD/DVD, tape, cloud |

## The memory hierarchy

```text
 Registers      < 1 ns      bytes      top: fastest, smallest, costliest per bit
 Cache (SRAM)   1-20 ns     KB to MB
 RAM (DRAM)     50-100 ns   GB
 SSD / HDD      0.1-10 ms   TB
 Tape, cloud    seconds     huge       bottom: slowest, biggest, cheapest (tertiary)
```

## Remember for exams

- Going down the hierarchy, access time and size go up, and cost per bit goes down. It works because of **locality of reference** (6.4).

---

Source: [Introduction to Memory and Memory Units](https://www.geeksforgeeks.org/computer-organization-architecture/introduction-to-memory-and-memory-units/)

[Chapter 6 home](README.md) | Next: [6.2 Random Access Memory (RAM)](02-ram.md)
