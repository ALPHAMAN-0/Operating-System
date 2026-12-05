# 7.6 Optimal Page Replacement (OPT)

> **In one line:** **Optimal page replacement** (OPT, also called MIN) throws out the page that will not be needed for the longest time.

## Simple idea

You pack a small suitcase and already know your plan for every day of the trip.
You leave behind the thing you will need last.

## Steps

1. Hit: do nothing. Fault with a free frame: load the page.
2. Fault with no free frame: look **forward** in the reference string.
3. A page that is **never** used again is the perfect victim. If there are several, any one may go (here, the oldest).
4. Otherwise remove the page whose next use is **farthest** away.

## Example (common string, 3 frames)

```text
Step   :  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16
Ref    :  2  4  6  2  1  2  1  4  5  1  4  6  4  3  6  5
Frame 0:  2  2  2  2  2  2  2  2  5  5  5  5  5  5  5  5
Frame 1:  -  4  4  4  4  4  4  4  4  4  4  4  4  3  3  3
Frame 2:  -  -  6  6  1  1  1  1  1  1  1  6  6  6  6  6
Result :  F  F  F  H  F  H  H  H  F  H  H  F  H  F  H  H
```

- Step 5 (page 1): next uses are 2 at step 6, 4 at step 8, 6 at step 12. Remove **6** (farthest).
- Step 9 (page 5): page 2 is never used again, so remove **2**. Steps 12 and 14 remove 1 and then 4.
- **Faults = 7**, hits = 9. Six faults are compulsory, so OPT adds only one more.

## Properties

- It gives the **lowest possible number of faults** for a given number of frames.
- It never shows Belady's anomaly, because it is a stack algorithm (7.8).
- It **cannot be implemented**: the OS cannot see the future (like SJF in CPU scheduling).
- It is a **benchmark**: on our string LRU (9 faults) is close to OPT (7), and FIFO (12) is far.

## Remember for exams

- In OPT, look only forward from the current step, never backward.

---

Source: [Optimal Page Replacement Algorithm](https://www.geeksforgeeks.org/dsa/optimal-page-replacement-algorithm/), [Page Replacement Algorithms in Operating Systems](https://www.geeksforgeeks.org/operating-systems/page-replacement-algorithms-in-operating-systems/)

Previous: [7.5 FIFO Page Replacement](05-fifo-page-replacement.md) | [Chapter 7 home](README.md) | Next: [7.7 Least Recently Used (LRU)](07-lru-page-replacement.md)
