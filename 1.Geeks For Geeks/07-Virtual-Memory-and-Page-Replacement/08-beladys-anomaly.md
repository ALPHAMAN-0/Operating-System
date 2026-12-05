# 7.8 Belady's Anomaly and Stack Algorithms

> **In one line:** **Belady's anomaly**: for some algorithms, **more frames** can give **more page faults**. FIFO can show it; OPT and LRU never do.

## Simple idea

A bigger desk should never make a student slower. Belady's anomaly is the rare case where it does.
László Belady found it in 1969. Only some algorithms and some special strings show it.

## Example (FIFO with 3 and 4 frames)

```text
Step     :  1  2  3  4  5  6  7  8  9 10 11 12 13
Ref      :  1  2  3  4  5  2  3  1  2  3  4  5  1
3 frames
 Frame 0 :  1  1  1  4  4  4  3  3  3  3  3  5  5
 Frame 1 :  -  2  2  2  5  5  5  1  1  1  1  1  1
 Frame 2 :  -  -  3  3  3  2  2  2  2  2  4  4  4
 Result  :  F  F  F  F  F  F  F  F  H  H  F  F  H
4 frames
 Frame 0 :  1  1  1  1  5  5  5  5  5  5  4  4  4
 Frame 1 :  -  2  2  2  2  2  2  1  1  1  1  5  5
 Frame 2 :  -  -  3  3  3  3  3  3  2  2  2  2  1
 Frame 3 :  -  -  -  4  4  4  4  4  4  3  3  3  3
 Result  :  F  F  F  F  F  H  H  F  F  F  F  F  F
```

**3 frames: 10 faults. 4 frames: 11 faults.** One more frame gave one more fault.
FIFO on this string with 1 to 5 frames: 13, 13, 10, 11, 5 faults.

## Why it happens

A **stack algorithm** keeps, with n + 1 frames, every page it would keep with n frames:

```text
M(n, t) ⊆ M(n + 1, t)        M(n, t) = the pages in memory at time t with n frames
```

- Then every hit with n frames is also a hit with n + 1 frames, so faults can only go down.
- FIFO breaks this. After step 8, 3 frames hold {1, 2, 3} but 4 frames hold {1, 3, 4, 5}. Page 2 hits at step 9 with 3 frames, but faults with 4.
- The reason: FIFO ranks pages by load time, and load times change with the number of frames.
- LRU ranks pages by last use, and OPT by next use. The frame count does not change these rankings. LRU here gives 11, 9, 5 faults with 3, 4, 5 frames.

| Algorithm | Stack algorithm? | Belady's anomaly? |
|---|---|---|
| OPT, LRU, MRU | Yes | Never |
| LFU, if counts cover the whole run and ties go by recency | Yes | Never |
| LFU as usually built (a count restarts when the page is reloaded) | No | Possible |
| FIFO, Second Chance / Clock, MFU, Random | No | Possible |

## Remember for exams

- "Which algorithm suffers from Belady's anomaly?" **FIFO**. "Which never do?" **OPT and LRU** (stack algorithms).

---

Source: [Belady's Anomaly in Page Replacement Algorithms](https://www.geeksforgeeks.org/operating-systems/beladys-anomaly-in-page-replacement-algorithms/), [FIFO Page Replacement Algorithm](https://www.geeksforgeeks.org/dsa/program-page-replacement-algorithms-set-2-fifo/)

Previous: [7.7 Least Recently Used (LRU)](07-lru-page-replacement.md) | [Chapter 7 home](README.md) | Next: [7.9 Second Chance (Clock) Algorithm](09-second-chance-clock.md)
