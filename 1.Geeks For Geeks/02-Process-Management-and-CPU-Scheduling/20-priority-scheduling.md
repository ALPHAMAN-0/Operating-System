# 2.20 Priority Scheduling

> **In one line:** **Priority scheduling** gives the CPU to the ready process with the **highest priority**; equal priorities go in FCFS order.

## Simple idea

A hospital emergency room treats the most serious patient first, not the one who came first.

## How it works

- Each process has a **priority number**. **Internal** priorities come from the OS (memory needs, time limits, open files). **External** ones come from outside (job importance, the user, money paid).
- In some systems a **small number means high priority**; in others it is the opposite. Here, a **lower number means higher priority**.
- **Non-preemptive**: a new high-priority process waits until the running one finishes.
- **Preemptive**: a new higher-priority process takes the CPU at once.
- If all arrive together, both versions give the same schedule.

## Example

```text
Non-preemptive: | P1 | P2  | P5 | P4 |   P3   |
                0    4     7    8    10       15
Preemptive:     | P1 | P2  | P4 | P5 | P4 | P1  |   P3   |
                0    1     4    5    6    7     10       15
```

| Process | AT | BT | Priority | Non-preemptive CT / TAT / WT | Preemptive CT / TAT / WT |
|---|---|---|---|---|---|
| P1 | 0 | 4 | 3 | 4 / 4 / 0 | 10 / 10 / 6 |
| P2 | 1 | 3 | 1 | 7 / 6 / 3 | 4 / 3 / 0 |
| P3 | 2 | 5 | 4 | 15 / 13 / 8 | 15 / 13 / 8 |
| P4 | 3 | 2 | 2 | 10 / 7 / 5 | 7 / 4 / 2 |
| P5 | 5 | 1 | 1 | 8 / 3 / 2 | 6 / 1 / 0 |

- Non-preemptive: average TAT = 33 / 5 = **6.6**, average WT = 18 / 5 = **3.6**.
- Preemptive: average TAT = 31 / 5 = **6.2**, average WT = 16 / 5 = **3.2**.

## Remember for exams

- Always check whether a small number means high or low priority.
- Good: urgent work first; flexible; often less waiting than FCFS. Bad: **starvation** (**indefinite blocking**) of low priorities, fixed by **aging** (2.25); priority inversion (Chapter 3).

---

Source: [Priority Scheduling in Operating System](https://www.geeksforgeeks.org/operating-systems/priority-scheduling-in-operating-system/)

Previous: [2.19 Round Robin (RR)](19-round-robin.md) | [Chapter 2 home](README.md) | Next: [2.21 Highest Response Ratio Next (HRRN)](21-hrrn.md)
