# 6.13 Next Fit

> **In one line:** **Next fit** is first fit, but each search **starts from there**, where the last process was placed.

## Simple idea

You look for a parking space starting from where you parked last time, not from the gate. At the end of the street, you go back to its start.

## Steps

1. A **roving pointer** marks where the last allocation was made (at first, H1).
2. For each process, check the holes from the pointer onward, wrapping round to the start at most once.
3. Use the first hole that fits, and leave the pointer there. If a full circle finds nothing, the process waits.

## Example

Same data: holes H1 to H5 = 150, 450, 200, 550, 500 KB; processes 200, 390, 250, 440 KB.

| Process | Search starts at | Goes to | Holes after (H1 to H5) |
|---|---|---|---|
| P1 = 200 | H1 | H2 | 150, 250, 200, 550, 500 |
| P2 = 390 | H2 | H4 | 150, 250, 200, 160, 500 |
| P3 = 250 | H4 | H5 | 150, 250, 200, 160, 250 |
| P4 = 440 | H5, then a full circle | none | P4 waits |

**Answer: P4 waits**, although 1010 KB is free. The largest hole is only 250 KB, because P3 cut into the big H5.

## Remember for exams

- Next fit spreads allocations evenly and often searches less. But it breaks up the big free area at the end, so it often uses memory a bit worse than first fit.

---

Source: [Program for Next Fit algorithm in Memory Management](https://www.geeksforgeeks.org/dsa/program-for-next-fit-algorithm-in-memory-management/), [Partition Allocation Methods in Memory Management](https://www.geeksforgeeks.org/operating-systems/partition-allocation-methods-in-memory-management/)

Previous: [6.12 First Fit](12-first-fit.md) | [Chapter 6 home](README.md) | Next: [6.14 Best Fit](14-best-fit.md)
