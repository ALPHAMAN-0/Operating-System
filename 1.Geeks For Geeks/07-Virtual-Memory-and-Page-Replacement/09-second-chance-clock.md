# 7.9 Second Chance (Clock) Algorithm

> **In one line:** **Second chance** (clock) is FIFO with a pardon: a page whose reference bit is 1 is skipped once.

## Simple idea

Put a sticky note on a book whenever you use it, and remove the notes now and then.
A book with no note has not been used lately, so it can go back to the shelf.

## How it works

- Hardware sets **the reference bit** R (use bit) of a page on every read or write. Only the OS clears it.
- R = 1: used recently, so the page gets a second chance. R = 0: it can be replaced.
- R says *whether* a page was used, not *when*. So these methods are **LRU approximations**.

## Steps

1. Put the frames in a **circle**. A pointer, the **clock hand**, points at the oldest page.
2. On a hit, set the page's R to 1. The hand does not move.
3. On a fault, look at the page under the hand. If R = 0, replace it and move the hand one step.
4. If R = 1, set R = 0 (its second chance), move the hand one step, and look again.

## Example (common string, 3 frames)

`*` means R = 1. A new page starts with R = 0 (some books use 1; follow your question). Hand = position after the step.

```text
Step   :   1   2   3   4   5   6   7   8   9  10  11  12  13  14  15  16
Ref    :   2   4   6   2   1   2   1   4   5   1   4   6   4   3   6   5
Frame 0:   2   2   2  2*   2  2*  2*  2*   2   2   4   4  4*   4   4   5
Frame 1:   -   4   4   4   1   1  1*  1*   1  1*  1*   1   1   3   3   3
Frame 2:   -   -   6   6   6   6   6   4   5   5   5   6   6   6  6*   6
Hand   :   1   2   0   0   2   2   2   0   0   0   1   0   0   2   2   1
Result :   F   F   F   H   F   H   H   F   F   H   F   F   H   F   H   F
```

- Step 5 (page 1): the hand sees 2 with R = 1, clears it and moves on. Page 4 has R = 0, so it leaves.
- Step 9 (page 5): pages 2 and 1 both have R = 1. Both are cleared and skipped, and page 4 leaves.
- **Faults = 10** (FIFO had 12). The bit saved page 2 at step 5 and page 1 at step 9.

## Key points

- If **every** page has R = 1, the hand clears them all and comes back to the start: Clock **degenerates to FIFO**.
- Good: one bit per page, and the hand moves only on faults. It is close to LRU and used in real systems.
- Bad: one fault may sweep the whole circle. It can also show Belady's anomaly. With our rule (new page R = 0), `1, 2, 1, 2, 3, 4, 3` gives 4 faults with 2 frames, but 5 with 3.

## Remember for exams

- Clock = FIFO + reference bit. When all bits are 1 (or all are 0), it acts exactly like FIFO.

---

Source: [Second Chance (or Clock) Page Replacement Policy](https://www.geeksforgeeks.org/operating-systems/second-chance-or-clock-page-replacement-policy/), [Belady's Anomaly in Page Replacement Algorithms](https://www.geeksforgeeks.org/operating-systems/beladys-anomaly-in-page-replacement-algorithms/)

Previous: [7.8 Belady's Anomaly and Stack Algorithms](08-beladys-anomaly.md) | [Chapter 7 home](README.md) | Next: [7.10 Aging, Enhanced Second Chance and NRU](10-aging-enhanced-second-chance-and-nru.md)
