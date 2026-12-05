# 6.14 Best Fit

> **In one line:** **Best fit** checks all holes and gives the process the **smallest** hole that is big enough.

## Simple idea

You put a box on the shelf with the least extra room. The big shelves stay free for big boxes.

## Steps

1. For each process, check every hole.
2. Among the holes that are big enough, pick the smallest.
3. Give it; the leftover stays as a small hole. If no hole fits, the process waits.

## Example

Same data: holes H1 to H5 = 150, 450, 200, 550, 500 KB; processes 200, 390, 250, 440 KB.

| Process | Holes that fit | Goes to | Holes after (H1 to H5) |
|---|---|---|---|
| P1 = 200 | 450, 200, 550, 500 | H3 | 150, 450, 0, 550, 500 |
| P2 = 390 | 450, 550, 500 | H2 | 150, 60, 0, 550, 500 |
| P3 = 250 | 550, 500 | H5 | 150, 60, 0, 550, 250 |
| P4 = 440 | 550 | H4 | 150, 60, 0, 110, 250 |

**Answer: all four fit**, but tiny holes (60 KB, 110 KB) are left that few processes can use.

## Is best fit always the best?

No. Holes 140, 500, 380 KB; requests 160, 320, 260, 140 KB.
- First fit: 160 -> 500 (340 left), 320 -> 340, 260 -> 380, 140 -> 140. **All four are placed.**
- Best fit: 160 -> 380 (220 left), 320 -> 500 (180 left). Then 260 **fails**, because the holes are 140, 180 and 220.

## Remember for exams

- Best fit wastes the least per allocation and saves big holes for big processes. But it is slow (a full search, unless holes are sorted by size) and leaves tiny useless holes.

---

Source: [Best-Fit Allocation in Operating System](https://www.geeksforgeeks.org/operating-systems/best-fit-allocation-in-operating-system/), [Partition Allocation Methods in Memory Management](https://www.geeksforgeeks.org/operating-systems/partition-allocation-methods-in-memory-management/)

Previous: [6.13 Next Fit](13-next-fit.md) | [Chapter 6 home](README.md) | Next: [6.15 Worst Fit and the Four Methods Compared](15-worst-fit.md)
