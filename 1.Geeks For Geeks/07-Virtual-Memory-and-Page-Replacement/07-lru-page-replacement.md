# 7.7 Least Recently Used (LRU)

> **In one line:** **LRU** throws out the page that has not been used for the longest time.

## Simple idea

A toy you have not touched for weeks is probably not needed tomorrow.
LRU guesses the future from the recent past: it is OPT looking backward instead of forward.

## Steps

1. On every reference (hit or fault), note that the page was used now.
2. On a fault, load the page into a free frame.
3. If no frame is free, first remove the page whose last use is the oldest.

## Example (common string, 3 frames)

```text
Step   :  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16
Ref    :  2  4  6  2  1  2  1  4  5  1  4  6  4  3  6  5
Frame 0:  2  2  2  2  2  2  2  2  5  5  5  6  6  6  6  6
Frame 1:  -  4  4  4  1  1  1  1  1  1  1  1  1  3  3  3
Frame 2:  -  -  6  6  6  6  6  4  4  4  4  4  4  4  4  5
Result :  F  F  F  H  F  H  H  F  F  H  H  F  H  F  H  F
```

- Step 5 (page 1): last uses are 2 at step 4, 4 at step 2, 6 at step 3. Remove **4**. (FIFO removed 2 here.)
- **Faults = 9**, hits = 7: better than FIFO (12), worse than OPT (7).

## Implementing exact LRU

LRU must update its record on **every** memory reference, so it needs special hardware:
- **Counters (time stamps):** a clock ticks on every reference and is copied into the page's entry. On a fault, find the smallest time.
- **Stack:** a doubly linked list of pages. A used page moves to the top. The LRU page is always at the bottom, so no search is needed.
- **LRU in a program (simulation):** store each page's last-use time, or keep a list from least to most recent. A hash map plus a linked list makes each step O(1).
- Without that hardware, every access would be about 10 times slower. So real systems use **LRU approximations** (7.9, 7.10).

## Good and bad

| Good | Bad |
|---|---|
| Uses locality, so it is usually close to OPT | Exact LRU needs hardware help on every reference |
| Never shows Belady's anomaly | Extra data per page (time stamps or links) |
| Fewer faults than FIFO on typical programs | Worst on big loops: 1, 2, 3, 4 repeated with 3 frames faults every time |

## Remember for exams

- **OPT and LRU** are the two classic **stack algorithms**: neither can show Belady's anomaly.

---

Source: [Program for Least Recently Used (LRU) Page Replacement algorithm](https://www.geeksforgeeks.org/dsa/program-for-least-recently-used-lru-page-replacement-algorithm/), [Page Replacement Algorithms in Operating Systems](https://www.geeksforgeeks.org/operating-systems/page-replacement-algorithms-in-operating-systems/)

Previous: [7.6 Optimal Page Replacement (OPT)](06-optimal-page-replacement.md) | [Chapter 7 home](README.md) | Next: [7.8 Belady's Anomaly and Stack Algorithms](08-beladys-anomaly.md)
