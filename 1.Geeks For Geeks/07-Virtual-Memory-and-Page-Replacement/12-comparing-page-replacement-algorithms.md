# 7.12 Comparing Page Replacement Algorithms

> **In one line:** OPT gives the fewest faults but cannot be built. LRU comes close but is costly; Clock is cheap and practical.

## Simple idea

Choosing a page to throw out is like choosing a player to leave a team.
Some rules are smart but need facts you do not have. Others are cheap but often wrong.

## Comparison (common string, 3 frames)

| Algorithm | Victim | Faults | Belady's anomaly? | Overhead | Used in practice? |
|---|---|---|---|---|---|
| OPT | Not needed for the longest time | **7** (minimum) | No | Impossible online | Only as a benchmark |
| LRU | Unused for the longest time | 9 | No | High (work on every reference) | In approximate form |
| MRU | Most recently used | 9 | No | Very low | Cyclic scans |
| Second Chance / Clock | Oldest page with R = 0 | 10 | Yes | Low (one bit per page) | Yes, very widely |
| Enhanced second chance / NRU | Lowest (R, M) class | Not counted (needs write data) | Yes | Low | Yes |
| FIFO | Loaded earliest | 12 | Yes | Very low (a queue) | Rarely on its own |
| LFU | Smallest use count | 12 | Yes (usual form) | Medium (counters) | Rarely |
| MFU | Largest use count | 12 | Yes | Medium (counters) | Rarely |
| Random | Any page | Changes every run | Yes | Lowest | Some hardware caches |

## Remember for exams

- OPT ≤ every algorithm, and every algorithm ≥ the number of different pages (empty start).
- LRU is usually between OPT and FIFO, but not always. On the string in 7.8, LRU had 11 faults and FIFO 10.

---

Source: [Page Replacement Algorithms in Operating Systems](https://www.geeksforgeeks.org/operating-systems/page-replacement-algorithms-in-operating-systems/), [Demand Paging in Operating System](https://www.geeksforgeeks.org/operating-systems/what-is-demand-paging-in-operating-system/), [Second Chance (or Clock) Page Replacement Policy](https://www.geeksforgeeks.org/operating-systems/second-chance-or-clock-page-replacement-policy/)

Previous: [7.11 MRU, LFU, MFU and Random](11-mru-lfu-mfu-and-random.md) | [Chapter 7 home](README.md) | Next: [7.13 Frame Allocation](13-frame-allocation.md)
