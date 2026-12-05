# 2.23 Multilevel Feedback Queue (MLFQ) Scheduling

> **In one line:** **MLFQ** is like MLQ, but processes **move between queues** depending on how they use the CPU.

## Simple idea

Think of a game with levels. A player who uses the whole turn moves down a level. A player who has waited too long moves up.

## Rules (Q1 = RR with q = 3, Q2 = RR with q = 6, Q3 = FCFS)

1. A new process enters Q1, the top queue.
2. If it uses its **whole quantum** without finishing, it is **demoted** one level.
3. If it finishes or blocks for I/O early, it stays in its queue.
4. A queue runs only when all higher queues are empty. A new arrival in a higher queue preempts a lower one. (Here the preempted process goes to the tail of its own queue and later gets a fresh quantum.)
5. The last queue is FCFS, and processes stay there.
6. Against starvation, **aging / priority boost** moves long-waiting processes back up.

So: **multiple queues**, quanta **shorter for higher queues**; CPU-heavy processes sink, while I/O-bound and interactive ones stay on top.

## Example

```text
|P1:Q1|P2:Q1|P3:Q1|P4:Q1|P1:Q2|P5:Q1|P2:Q2| P4:Q2 |  P1:Q2  |P1:Q3|
0     3     6     8     11    13    15    16      21        27    28
```

| Process | AT | BT | CT | TAT | WT | RT |
|---|---|---|---|---|---|---|
| P1 | 0 | 12 | 28 | 28 | 16 | 0 |
| P2 | 1 | 4 | 16 | 15 | 11 | 2 |
| P3 | 5 | 2 | 8 | 3 | 1 | 1 |
| P4 | 7 | 8 | 21 | 14 | 6 | 1 |
| P5 | 13 | 2 | 15 | 2 | 0 | 0 |

Average TAT = 62 / 5 = **12.4**. Average WT = 34 / 5 = **6.8**. Average RT = 4 / 5 = **0.8**.

P1, P2 and P4 use full Q1 quanta and drop to Q2; P3 finishes inside Q1. At 13, P5 arrives in Q1 and preempts P1 (in Q2). P1 drops to Q3 after a full Q2 quantum (21-27) and ends at 28.

A second case: quanta 2, 4, 8, 16 and one job needing 30. It runs 2 + 4 + 8 + 16 = 30, so it is interrupted 3 times and **completes in Q4**.

## Key points

- MLFQ learns from past behaviour, so short jobs run first without known burst times. It acts like SJF/SRTF.
- A process could cheat with a tiny I/O just before its quantum ends. Counting its total CPU time at a level stops this.
- It is defined by: the number of queues, each queue's algorithm, the promote rule, the demote rule, and the entry queue.

## Remember for exams

- MLQ: fixed queues, low queues can starve. MLFQ: queues change, aging prevents starvation.
- Good: the most flexible; fair; quick for interactive work. Bad: hard to tune; more overhead; the most complex.

---

Source: [Multilevel Feedback Queue Scheduling (MLFQ) CPU Scheduling](https://www.geeksforgeeks.org/operating-systems/multilevel-feedback-queue-scheduling-mlfq-cpu-scheduling/), [Multilevel Queue (MLQ) CPU Scheduling](https://www.geeksforgeeks.org/operating-systems/multilevel-queue-mlq-cpu-scheduling/)

Previous: [2.22 Multilevel Queue (MLQ) Scheduling](22-multilevel-queue.md) | [Chapter 2 home](README.md) | Next: [2.24 Comparison of CPU Scheduling Algorithms](24-comparison-of-algorithms.md)
