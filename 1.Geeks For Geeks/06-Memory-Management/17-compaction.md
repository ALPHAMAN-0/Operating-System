# 6.17 Compaction

> **In one line:** **Compaction** moves all processes to one end of memory, so the free holes join into one big hole.

## Simple idea

Push all the books on a shelf to one side. The small gaps join into one big empty space at the other end.

## Key points

- It needs **dynamic relocation** (execution-time binding, 6.7). After a move, the OS only loads the new start into the relocation register.
- With static relocation (compile or load time), compaction is impossible.
- It is costly: the CPU copies memory instead of doing work, processes must pause, and memory used for I/O cannot move.

## Example

1000 KB of memory, with the OS in the first 100 KB. A new process P5 needs 250 KB.

```text
 Before                          After moving P2, P3, P4 down
 100-250   P1    (150)           100-250    P1    (150)
 250-330   hole  (80)            250-350    P2    (100)
 330-430   P2    (100)           350-550    P3    (200)
 430-550   hole  (120)           550-700    P4    (150)
 550-750   P3    (200)           700-1000   hole  (300)
 750-850   hole  (100)
 850-1000  P4    (150)
```

- Before: free = 80 + 120 + 100 = 300 KB, but the largest hole is 120 KB, so P5 cannot load.
- After: one **300 KB** hole, and P5 fits at 700. The cost is copying 100 + 200 + 150 = **450 KB**.
- A cheaper plan: move only P2 (100 KB) into the hole at 750. Then 250 to 549 is one 300 KB hole. Finding the cheapest plan is hard.

## Remember for exams

- Compaction removes external fragmentation, but it is slow and stops useful work. It needs execution-time binding (dynamic relocation).

---

Source: [Compaction in Operating System](https://www.geeksforgeeks.org/operating-systems/compaction-in-operating-system/)

Previous: [6.16 Internal and External Fragmentation](16-fragmentation.md) | [Chapter 6 home](README.md) | Next: [6.18 Non-Contiguous Allocation and Paging](18-paging.md)
