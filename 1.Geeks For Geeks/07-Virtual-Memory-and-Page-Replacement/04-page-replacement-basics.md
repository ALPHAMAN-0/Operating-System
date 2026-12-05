# 7.4 Page Replacement Basics

> **In one line:** If a page fault finds no free frame, the OS must **replace a page**: it throws out a **victim**.

## Simple idea

A car park is full and a new car arrives, so one parked car must leave.
The best car to send away is one that will not come back soon.

## Basic procedure

1. Find the wanted page on disk.
2. No free frame? A **page-replacement algorithm** picks a victim. Mark it `i`, and write it to disk if it is dirty.
3. Read the wanted page into the frame, update the page table, and restart the instruction.

## Key points

- **The dirty bit** (modify bit) is set when a page is written. A clean victim is just overwritten, so this bit can halve the fault time.
- **The reference bit** is set on every use of a page. LRU approximations use it (7.9).
- **Two problems to solve:** how many frames each process gets (frame allocation, 7.13), and which page to remove. Goal: the **lowest page-fault rate**.
- **Page buffering** (works with any algorithm): keep a **pool of free frames**. Load the new page at once and write the victim out later.
- A freed page can be taken back with no disk I/O. Idle disk time is used to write dirty pages out.

## Reference strings

- A **reference string** is the list of pages a process uses, in order. Algorithms are compared on it.
- Page number = address ÷ page size (with 4 KB pages, address 0x3A10 is in page 3). Repeats next to each other are dropped.
- **Hit:** the page is already in a frame. **Page fault (miss):** it is not. **Compulsory fault:** the first use of a page.

```text
Page-fault rate = faults ÷ references        Hit ratio = hits ÷ references = 1 - page-fault rate
different pages ≤ faults ≤ length of the string            (frames start empty)
Common string for 7.5 to 7.12 (3 frames, empty at start):  2 4 6 2 1 2 1 4 5 1 4 6 4 3 6 5
```

More frames usually means fewer faults. LRU on the common string gives 16, 13, 9, 8, 6, 6 faults with 1 to 6 frames.

## Remember for exams

- Say if the frames start empty and how you break ties. Show the frames after every reference.

---

Source: [Page Replacement Algorithms in Operating Systems](https://www.geeksforgeeks.org/operating-systems/page-replacement-algorithms-in-operating-systems/), [FIFO Page Replacement Algorithm](https://www.geeksforgeeks.org/dsa/program-page-replacement-algorithms-set-2-fifo/)

Previous: [7.3 Page Faults and Effective Access Time](03-page-faults-and-eat.md) | [Chapter 7 home](README.md) | Next: [7.5 FIFO Page Replacement](05-fifo-page-replacement.md)
