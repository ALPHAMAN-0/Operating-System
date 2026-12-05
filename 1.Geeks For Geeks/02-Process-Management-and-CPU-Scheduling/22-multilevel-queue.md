# 2.22 Multilevel Queue (MLQ) Scheduling

> **In one line:** **Multilevel queue (MLQ)** scheduling uses **several separate queues**, and each process stays **permanently** in one.

## Simple idea

A school canteen has three lines: teachers, older students and younger students. The teachers' line is always served first, and nobody can change lines.

## How it works

- Each process goes into one queue by its type (priority, memory size, needs). Each queue has its **own scheduling algorithm**.
- Common split: system processes (top), interactive processes (RR), batch processes (FCFS, bottom).
- A second rule chooses **between** the queues:
  1. **Fixed-priority preemptive scheduling**: a lower queue runs only when all higher queues are empty. A new higher process preempts it.
  2. **Time slicing**: each queue gets a share of CPU time, for example 60 %, 30 % and 10 %.

```text
Q1: system processes      (RR, q = 2)  --+
Q2: interactive processes (RR, q = 3)  --+-->  CPU      priority: Q1 > Q2 > Q3
Q3: batch processes       (FCFS)       --+
```

## Example (fixed priority, queues as in the picture)

At t = 1, P2 (Q1) preempts the batch job P1. P1 can continue only at t = 13, when Q1 and Q2 are empty.

```text
| P1 |   P2   |  P4  |   P3   |   P5   | P3 |   P1   |
0    1        4      6        9        12   13       17
```

| Process | Queue | AT | BT | CT | TAT | WT |
|---|---|---|---|---|---|---|
| P1 | Q3 | 0 | 5 | 17 | 17 | 12 |
| P2 | Q1 | 1 | 3 | 4 | 3 | 0 |
| P3 | Q2 | 2 | 4 | 13 | 11 | 7 |
| P4 | Q1 | 4 | 2 | 6 | 2 | 0 |
| P5 | Q2 | 6 | 3 | 12 | 6 | 3 |

Average TAT = 39 / 5 = **7.8**. Average WT = 22 / 5 = **4.4**. P1 came first but finished last.

## Remember for exams

- MLQ = permanent queues. If processes can move between queues, it is MLFQ (2.23).
- Good: classes kept apart; predictable; fast for system and interactive work; low overhead. Bad: low queues can **starve**; no moving between queues; unused time shares can be wasted.

---

Source: [Multilevel Queue (MLQ) CPU Scheduling](https://www.geeksforgeeks.org/operating-systems/multilevel-queue-mlq-cpu-scheduling/)

Previous: [2.21 Highest Response Ratio Next (HRRN)](21-hrrn.md) | [Chapter 2 home](README.md) | Next: [2.23 Multilevel Feedback Queue (MLFQ) Scheduling](23-multilevel-feedback-queue.md)
