# 6.15 Worst Fit and the Four Methods Compared

> **In one line:** **Worst fit** checks all holes and gives the process the **largest** hole, so the leftover is as big as possible.

## Simple idea

You always cut your slice from the biggest cake on the table. The leftover is big, but soon no big cake is left for a hungry guest.

## Steps

1. For each process, find the largest hole.
2. If it is big enough, give it; the leftover stays as a hole.
3. If even the largest hole is too small, no hole fits, so the process waits.

## Example

Same data: holes H1 to H5 = 150, 450, 200, 550, 500 KB; processes 200, 390, 250, 440 KB.

| Process | Largest hole | Goes to | Holes after (H1 to H5) |
|---|---|---|---|
| P1 = 200 | 550 | H4 | 150, 450, 200, 350, 500 |
| P2 = 390 | 500 | H5 | 150, 450, 200, 350, 110 |
| P3 = 250 | 450 | H2 | 150, 200, 200, 350, 110 |
| P4 = 440 | 350, too small | none | P4 waits |

**Answer: P4 waits.** 1010 KB is free, but worst fit used up every large hole.

## Comparison of the methods

| Method | Search | Leftover | Result above | **The same data with fixed partitions** |
|---|---|---|---|---|
| First fit | from the start, stops early | any | all 4 placed | P4 waits; 660 KB wasted inside |
| Next fit | from the last place, in a circle | any | P4 waits | P4 waits; 660 KB wasted |
| Best fit | all holes | smallest | all 4 placed | all 4 placed; 420 KB wasted |
| Worst fit | all holes | largest | P4 waits | P4 waits; 660 KB wasted |

- Worst fit: the leftover stays usable and the logic is simple. But it is slow, and big processes may later find no hole.
- **Complexity**: with a plain list, each method takes O(N × M) time for N processes and M holes.
- One function for all four methods is easy to write: only the rule that picks the hole changes.

## Remember for exams

- First fit and best fit usually beat worst fit, and first fit is usually fastest. No method wins every time.

---

Source: [Worst-Fit Allocation in Operating Systems](https://www.geeksforgeeks.org/operating-systems/worst-fit-allocation-in-operating-systems/), [Partition Allocation Methods in Memory Management](https://www.geeksforgeeks.org/operating-systems/partition-allocation-methods-in-memory-management/)

Previous: [6.14 Best Fit](14-best-fit.md) | [Chapter 6 home](README.md) | Next: [6.16 Internal and External Fragmentation](16-fragmentation.md)
