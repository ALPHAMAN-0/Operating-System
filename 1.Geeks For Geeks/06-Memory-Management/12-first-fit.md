# 6.12 First Fit

> **In one line:** **First fit** gives a process the first hole, counted from the **beginning** of memory, that is big enough.

## Simple idea

You look for a parking space starting from the gate. You park in the first space your car fits into.

## Steps

1. Take the processes one by one, in arrival order.
2. Check the holes from the start of memory, and stop at the first one that is big enough.
3. Give it to the process; the rest stays as a smaller hole. If no hole fits, the process waits.

The rule for choosing a hole is a **placement algorithm** (or **partition allocation method**). With **variable partitions** the hole is split as above. With **fixed partitions** the whole partition is used, and its unused part is internal fragmentation.

## Example

Holes in memory order: H1 = 150, H2 = 450, H3 = 200, H4 = 550, H5 = 500 KB. Processes: P1 = 200, P2 = 390, P3 = 250, P4 = 440 KB. (6.13-6.15 use the same data.)

| Process | Goes to | Holes after (H1 to H5) |
|---|---|---|
| P1 = 200 | H2 (H1 is too small) | 150, 250, 200, 550, 500 |
| P2 = 390 | H4 (H1 to H3 are too small) | 150, 250, 200, 160, 500 |
| P3 = 250 | H2 (fits exactly) | 150, 0, 200, 160, 500 |
| P4 = 440 | H5 | 150, 0, 200, 160, 60 |

**Answer: all four processes fit**, and 570 KB stays free.

## Remember for exams

- First fit is simple and usually the fastest. Its weak point: small leftover holes pile up near the start, and every search must walk past them.

---

Source: [First-Fit Allocation in Operating Systems](https://www.geeksforgeeks.org/operating-systems/first-fit-allocation-in-operating-systems/), [Partition Allocation Methods in Memory Management](https://www.geeksforgeeks.org/operating-systems/partition-allocation-methods-in-memory-management/)

Previous: [6.11 Variable (Dynamic) Partitioning](11-variable-partitioning.md) | [Chapter 6 home](README.md) | Next: [6.13 Next Fit](13-next-fit.md)
