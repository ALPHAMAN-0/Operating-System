# 2.15 First Come First Serve (FCFS)

> **In one line:** **FCFS** runs processes in the order they arrive, and each one keeps the CPU until it finishes.

## Simple idea

It is the queue at a shop counter. Whoever comes first is served first. The shopkeeper finishes one customer before calling the next.

## Steps

1. The ready queue is a FIFO (first in, first out) queue. A new process joins the **tail**.
2. The CPU runs the process at the head to the end (**non-preemptive**). Priority and burst length are ignored.
3. **Repeat** with the next process. If the queue is empty, the CPU idles until the next arrival.

## Example

```text
| P1 |   P2   | P3 | idle | P4 |
0    4        9    11     13   16
```

| Process | AT | BT | CT | TAT = CT - AT | WT = TAT - BT |
|---|---|---|---|---|---|
| P1 | 0 | 4 | 4 | 4 | 0 |
| P2 | 2 | 5 | 9 | 7 | 2 |
| P3 | 3 | 2 | 11 | 8 | 6 |
| P4 | 13 | 3 | 16 | 3 | 0 |

Average TAT = 22 / 4 = **5.5**. Average WT = 8 / 4 = **2.0**. CPU utilisation = 14 / 16 = **87.5 %**. Throughput = 4 / 16 = **0.25** per unit.

## Remember for exams

- **Convoy effect**: short jobs stuck behind one long job, like cars behind a slow truck. Bursts 10, 2, 3 at time 0 give average WT 7.33; short jobs first give only 2.33.
- Good: simplest; fair in arrival order; **no starvation**; fine for batch systems. Bad: convoy effect; high average waiting; poor for time-sharing.

---

Source: [FCFS - First Come First Serve CPU Scheduling](https://www.geeksforgeeks.org/dsa/first-come-first-serve-cpu-scheduling-non-preemptive/)

Previous: [2.14 Preemptive vs Non-Preemptive Scheduling](14-preemptive-vs-non-preemptive.md) | [Chapter 2 home](README.md) | Next: [2.16 Shortest Job First (SJF)](16-sjf.md)
