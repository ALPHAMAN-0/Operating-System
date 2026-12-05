# 2.17 Shortest Job Next (SJN)

> **In one line:** **Shortest Job Next (SJN)** is SJF without preemption: the shortest waiting job runs next, to the end.

## Simple idea

A barber picks the quickest haircut in the waiting line. Once a haircut starts, it is finished, even if a quicker customer walks in.

## Steps

1. List the processes that have arrived and are not done. If there are none, the CPU idles until the next arrival.
2. Pick the one with the smallest burst time (ties: earlier arrival).
3. Run it to the end: CT = start time + BT. Then TAT = CT - AT and WT = TAT - BT.
4. **Repeat** until all are done.

## Example (different arrival times)

At t = 0 only P1 is here, so it runs to 7. Then the shortest waiting job goes first: P3 (1), P4 (2), P2 (5), P5 (8).

```text
|      P1      | P3 | P4 |    P2    |       P5       |
0              7    8    10         15               23
```

| Process | AT | BT | CT | TAT | WT |
|---|---|---|---|---|---|
| P1 | 0 | 7 | 7 | 7 | 0 |
| P2 | 1 | 5 | 15 | 14 | 9 |
| P3 | 2 | 1 | 8 | 6 | 5 |
| P4 | 3 | 2 | 10 | 7 | 5 |
| P5 | 4 | 8 | 23 | 19 | 11 |

Average TAT = 53 / 5 = **10.6**. Average WT = 30 / 5 = **6.0**.

## Remember for exams

- SJN = SJF without preemption. Each job comes with the time it needs to finish.
- It cannot react to a short job that arrives during a long one. SRTF (2.18) can: average WT 4.4 on this data. Long jobs can starve.

---

Source: [Shortest Job Next (SJN) in Operating System](https://www.geeksforgeeks.org/operating-systems/shortest-job-next-sjn-in-operating-system/), [Shortest Job First or SJF CPU Scheduling](https://www.geeksforgeeks.org/operating-systems/shortest-job-first-or-sjf-cpu-scheduling/)

Previous: [2.16 Shortest Job First (SJF)](16-sjf.md) | [Chapter 2 home](README.md) | Next: [2.18 Shortest Remaining Time First (SRTF)](18-srtf.md)
