# 7.5 FIFO Page Replacement

> **In one line:** **FIFO** (First In, First Out) throws out the page that has been in memory the longest.

## Simple idea

Think of a queue at a ticket counter: whoever came first leaves first.
FIFO only cares when a page arrived, not how often it is used.

## Steps

1. Keep the pages in a queue, oldest at the front. A hit changes **nothing**.
2. On a fault, load the page into a free frame and add it at the back of the queue.
3. If no frame is free, first remove the page at the front (the oldest).

In a program: a set answers "is this page in memory?", and a queue tells which page is oldest.

## Example (common string, 3 frames)

```text
Step   :  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16
Ref    :  2  4  6  2  1  2  1  4  5  1  4  6  4  3  6  5
Frame 0:  2  2  2  2  1  1  1  1  5  5  5  5  4  4  4  4
Frame 1:  -  4  4  4  4  2  2  2  2  1  1  1  1  3  3  3
Frame 2:  -  -  6  6  6  6  6  4  4  4  4  6  6  6  6  5
Result :  F  F  F  H  F  F  H  F  F  F  H  F  F  F  H  F
```

- Step 5: page 2 is the oldest, so it leaves, although it was used at step 4. Step 6 needs it again.
- **Faults = 12**, hits = 4. Page-fault rate = 12 / 16 = 75%.

## Good and bad

| Good | Bad |
|---|---|
| The simplest algorithm; easy to code | May throw out a busy page that came in early |
| Very low overhead: one queue, O(1) work per reference | Usually more faults than LRU or Clock |
| No special hardware needed | Suffers from **Belady's anomaly** (7.8) |

## Remember for exams

- In FIFO a hit changes nothing. If you "refresh" a page on a hit, you are doing LRU.

---

Source: [FIFO Page Replacement Algorithm](https://www.geeksforgeeks.org/dsa/program-page-replacement-algorithms-set-2-fifo/), [Page Replacement Algorithms in Operating Systems](https://www.geeksforgeeks.org/operating-systems/page-replacement-algorithms-in-operating-systems/)

Previous: [7.4 Page Replacement Basics](04-page-replacement-basics.md) | [Chapter 7 home](README.md) | Next: [7.6 Optimal Page Replacement (OPT)](06-optimal-page-replacement.md)
