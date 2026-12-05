# 2.21 Highest Response Ratio Next (HRRN)

> **In one line:** **HRRN** is non-preemptive: when the CPU is free, it runs the waiting process with the **highest** **response ratio**.

## Simple idea

A fair librarian helps people with quick questions first. But someone with a big request who has waited a long time also gets helped soon.

## How it works

```text
Response Ratio = (W + S) / S = 1 + W / S
W = time waited so far (now - arrival time),  S = burst (service) time
```

- When the CPU is free, compute every waiting process's ratio. Run the highest to the end (ties: earlier arrival), then **repeat**.
- A new process starts at ratio 1, and its ratio grows while it waits.
- Short jobs (small S) get high ratios fast, so they are favoured, as in SJN.
- Long jobs' ratios keep growing too, so they finally get past short jobs. This built-in aging stops starvation.

## Example

| CPU free at | Waiting (W, S) | Ratios | Runs |
|---|---|---|---|
| 0 | P1 (0, 6) | 1.00 | P1 0-6 |
| 6 | P2 (4, 4), P3 (3, 8), P4 (1, 2) | 2.00, 1.375, 1.50 | P2 6-10 |
| 10 | P3 (7, 8), P4 (5, 2), P5 (0, 3) | 1.875, 3.50, 1.00 | P4 10-12 |
| 12 | P3 (9, 8), P5 (2, 3) | 2.125, 1.67 | P3 12-20 |
| 20 | P5 (10, 3) | 4.33 | P5 20-23 |

```text
|     P1     |   P2   | P4 |       P3       |  P5  |
0            6        10   12               20     23
```

| Process | AT | BT | CT | TAT | WT |
|---|---|---|---|---|---|
| P1 | 0 | 6 | 6 | 6 | 0 |
| P2 | 2 | 4 | 10 | 8 | 4 |
| P3 | 3 | 8 | 20 | 17 | 9 |
| P4 | 5 | 2 | 12 | 7 | 5 |
| P5 | 10 | 3 | 23 | 13 | 10 |

Average TAT = 51 / 5 = **10.2**. Average WT = 28 / 5 = **5.6**. SJF has a lower average WT here (4.2), but there the long P3 waits 12, not 9.

## Remember for exams

- HRRN balances FCFS (waiting time) and SJN (job length).
- Good: fair; **better response for long-waiting processes** than FCFS; no starvation; simple. Bad: burst times must be estimated; computing ratios costs time; non-preemptive.

---

Source: [Highest Response Ratio Next (HRRN) CPU Scheduling](https://www.geeksforgeeks.org/operating-systems/highest-response-ratio-next-hrrn-cpu-scheduling/)

Previous: [2.20 Priority Scheduling](20-priority-scheduling.md) | [Chapter 2 home](README.md) | Next: [2.22 Multilevel Queue (MLQ) Scheduling](22-multilevel-queue.md)
