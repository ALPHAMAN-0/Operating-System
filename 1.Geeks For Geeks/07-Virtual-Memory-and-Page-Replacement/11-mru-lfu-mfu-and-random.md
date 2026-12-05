# 7.11 MRU, LFU, MFU and Random

> **In one line:** **MRU** removes the most recently used page, **LFU** the least used one, **MFU** the most used one, and **Random** any page.

## Simple idea

Four rules for choosing which toy goes back in the box. MRU: the toy you just played with.
LFU and MFU: the toy you played with least, or most. Random: any toy at all.

## Most Recently Used (MRU)

The victim is the page used **most recently**: the page referenced just before the fault.

```text
Step   :  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16
Ref    :  2  4  6  2  1  2  1  4  5  1  4  6  4  3  6  5
Frame 0:  2  2  2  2  1  2  1  1  1  1  4  4  4  3  3  3
Frame 1:  -  4  4  4  4  4  4  4  5  5  5  5  5  5  5  5
Frame 2:  -  -  6  6  6  6  6  6  6  6  6  6  6  6  6  6
Result :  F  F  F  H  F  F  F  H  F  H  F  H  H  F  H  H
```

**MRU: 9 faults.** At steps 5 to 7, pages 2 and 1 keep throwing each other out ("ping-pong").
MRU is bad for normal programs, but good for **cyclic scans larger than memory**.
On `1, 2, 3, 4` done twice with 3 frames, LRU faults 8 times but MRU only 5, as few as OPT.

## Least Frequently Used (LFU)

The victim has the **smallest count** of uses. A count starts at 1 when the page is loaded (again); ties go by FIFO.

```text
Step   :  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16
Ref    :  2  4  6  2  1  2  1  4  5  1  4  6  4  3  6  5
Frame 0:  2  2  2  2  2  2  2  2  2  2  2  2  2  2  2  2
Frame 1:  -  4  4  4  1  1  1  1  1  1  1  1  1  1  1  1
Frame 2:  -  -  6  6  6  6  6  4  5  5  4  6  4  3  6  5
Result :  F  F  F  H  F  H  H  F  F  H  F  F  F  F  F  F
```

**LFU: 12 faults.** Pages 2 and 1 get big counts early and never leave, so steps 11 to 16 all fault.
The fix is to let old counts fade (shift them right now and then, as in aging).

## Most Frequently Used (MFU)

The victim has the **largest count**. Idea: a page with a small count was just loaded and has not had its chance yet.

```text
Step   :  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16
Ref    :  2  4  6  2  1  2  1  4  5  1  4  6  4  3  6  5
Frame 0:  2  2  2  2  1  1  1  4  4  4  4  6  6  6  6  5
Frame 1:  -  4  4  4  4  2  2  2  2  1  1  1  1  3  3  3
Frame 2:  -  -  6  6  6  6  6  6  5  5  5  5  4  4  4  4
Result :  F  F  F  H  F  F  H  F  F  F  H  F  F  F  H  F
```

**MFU: 12 faults.** At step 5 it throws out page 2, the only page with a count of 2. Step 6 needs it back.

**Random:** pick any page. No bookkeeping, but unpredictable; some hardware caches use it because it is cheap.

## Remember for exams

- MRU is a stack algorithm (no Belady's anomaly). LFU (usual form), MFU and Random can show it.
- LFU and MFU are rarely used: counters cost a lot, and they do not approximate OPT well.

---

Source: [Page Replacement Algorithms in Operating Systems](https://www.geeksforgeeks.org/operating-systems/page-replacement-algorithms-in-operating-systems/), [Demand Paging in Operating System](https://www.geeksforgeeks.org/operating-systems/what-is-demand-paging-in-operating-system/)

Previous: [7.10 Aging, Enhanced Second Chance and NRU](10-aging-enhanced-second-chance-and-nru.md) | [Chapter 7 home](README.md) | Next: [7.12 Comparing Page Replacement Algorithms](12-comparing-page-replacement-algorithms.md)
