# 2.18 Shortest Remaining Time First (SRTF)

> **In one line:** **SRTF** is the **preemptive version of SJF**: the process with the **least remaining time** always runs.

## Simple idea

At a photocopy shop, a customer with 200 pages is being served. Someone arrives with one page. The shop pauses the big job, copies the single page, then goes back.

## Steps

1. Re-decide only when a process **arrives** or **finishes**.
2. Run the process with the least remaining time (ties: earlier arrival).
3. If a new process needs less than the running one has left, the running one is preempted.
4. If all arrive at time 0, nothing is preempted, so SRTF gives the same schedule as SJF.

## Example (same data as SJN, 2.17)

At t = 1, P2 (needs 5) preempts P1 (6 left). At t = 4, P5 (needs 8) arrives, but P4 (1 left) keeps the CPU.

```text
| P1 | P2 | P3 | P4 |   P2   |     P1     |       P5       |
0    1    2    3    5        9            15               23
```

| Process | AT | BT | CT | TAT | WT | RT |
|---|---|---|---|---|---|---|
| P1 | 0 | 7 | 15 | 15 | 8 | 0 |
| P2 | 1 | 5 | 9 | 8 | 3 | 0 |
| P3 | 2 | 1 | 3 | 1 | 0 | 0 |
| P4 | 3 | 2 | 5 | 2 | 0 | 0 |
| P5 | 4 | 8 | 23 | 19 | 11 | 11 |

Average TAT = 45 / 5 = **9.0**. Average WT = 22 / 5 = **4.4** (SJN: 6.0). Average RT = 11 / 5 = **2.2**.

## Remember for exams

- A longer new arrival never interrupts the running process.
- Good: minimum average waiting time; short jobs finish fast. Bad: long jobs may **starve**; remaining times must be known; more context switches.

---

Source: [Shortest Remaining Time First (Preemptive SJF) Scheduling Algorithm](https://www.geeksforgeeks.org/dsa/shortest-remaining-time-first-preemptive-sjf-scheduling-algorithm/), [CPU Scheduling in Operating Systems](https://www.geeksforgeeks.org/operating-systems/cpu-scheduling-in-operating-systems/)

Previous: [2.17 Shortest Job Next (SJN)](17-sjn.md) | [Chapter 2 home](README.md) | Next: [2.19 Round Robin (RR)](19-round-robin.md)
