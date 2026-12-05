# 7.10 Aging, Enhanced Second Chance and NRU

> **In one line:** More **LRU approximations**: aging keeps a history of reference bits; enhanced second chance and NRU also use the dirty bit.

## Simple idea

Aging is a tiny diary: for each of the last 8 periods it writes 1 if the page was used.
Enhanced second chance also prefers clean pages, because a dirty page must be saved to disk before it can go.

## Additional-reference-bits algorithm (aging)

1. Keep an 8-bit history byte for each page.
2. At every timer tick (e.g. every 100 ms), shift the byte one bit right, copy R into the leftmost bit, and clear R.
3. On a fault, remove the page with the **smallest** history value. If there is a tie, use FIFO.

| Tick | R of pages 3, 5, 8 | Page 3 | Page 5 | Page 8 |
|---|---|---|---|---|
| 1 | 1, 0, 1 | 10000000 | 00000000 | 10000000 |
| 2 | 0, 1, 1 | 01000000 | 10000000 | 11000000 |
| 3 | 1, 0, 0 | 10100000 | 01000000 | 01100000 |
| 4 | 0, 0, 1 | 01010000 = 80 | 00100000 = 32 | 10110000 = 176 |

**Victim: page 5** (smallest value, 32). LRU agrees: page 5 was last used at tick 2, the oldest use.

## Enhanced second chance (reference bit + modify bit)

| Class | (R, M) | Meaning | As a victim |
|---|---|---|---|
| 0 | (0, 0) | Not used lately, clean | Best: no write-back needed |
| 1 | (0, 1) | Not used lately, dirty (R was cleared after a write) | Good, but write it to disk first |
| 2 | (1, 0) | Used lately, clean | Probably needed again soon |
| 3 | (1, 1) | Used lately, dirty | Worst choice |

1. Pass 1: go round once from the hand and look for (0, 0). Change no bits.
2. Pass 2: look for (0, 1), and clear R of every page you pass.
3. If both fail, all R bits are now 0, so repeat. A victim is always found.

Example: hand at frame 0; pages 7 (1, 0), 2 (1, 1), 9 (1, 0), 4 (1, 1). Pass 1 finds nothing.
Pass 2 finds nothing but clears every R. Pass 1 again: page 7 is (0, 0). **Victim: page 7**, with no disk write.

## NRU (Not Recently Used)

NRU uses the same four classes. A timer clears all R bits now and then. On a fault, NRU removes a random page from the lowest class that is not empty.
Example: A (1, 1), B (0, 1), C (1, 0), D (0, 1). The lowest class is 1, so NRU removes B or D.

## Remember for exams

- **In real systems**, clock variants are used, not exact LRU (Linux active and inactive lists, Windows working-set trimming).

---

Source: [Second Chance (or Clock) Page Replacement Policy](https://www.geeksforgeeks.org/operating-systems/second-chance-or-clock-page-replacement-policy/), [Belady's Anomaly in Page Replacement Algorithms](https://www.geeksforgeeks.org/operating-systems/beladys-anomaly-in-page-replacement-algorithms/)

Previous: [7.9 Second Chance (Clock) Algorithm](09-second-chance-clock.md) | [Chapter 7 home](README.md) | Next: [7.11 MRU, LFU, MFU and Random](11-mru-lfu-mfu-and-random.md)
