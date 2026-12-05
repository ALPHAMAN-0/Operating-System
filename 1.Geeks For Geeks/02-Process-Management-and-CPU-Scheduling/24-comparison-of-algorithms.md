# 2.24 Comparison of CPU Scheduling Algorithms

> **In one line:** No algorithm is best everywhere; each one trades simplicity, waiting time, response time and fairness in its own way.

## Simple idea

Different places use different line rules. A shop serves in arrival order, a hospital serves emergencies first, and a playground swing gives everyone a short turn.

## Side by side

| Algorithm | Preemptive? | Picks next by | Starvation? | Average waiting | Best for |
|---|---|---|---|---|---|
| FCFS | No | Earliest arrival | No | Usually large | Simple batch systems |
| SJF / SJN | No | Smallest burst | Yes (long jobs) | Minimum without preemption | Batch jobs with known times |
| SRTF | Yes | Smallest remaining time | Yes (long jobs) | Minimum overall | Short jobs that must finish fast |
| Round Robin | Yes | Arrival order, one quantum each | No | Larger, but good response | Time-sharing, interactive |
| Priority | Either | Highest priority | Yes (low priority) | Often less than FCFS | Urgent and real-time work |
| HRRN | No | Highest (W + S) / S | No | Between FCFS and SJF | Batch systems wanting fairness |
| MLQ | Usually yes | Queue first, then its own rule | Yes (low queues) | Small for high queues | Clearly separate process classes |
| MLFQ | Yes | Current level, which changes | Only without aging | Often small | General-purpose systems |

Simplest: FCFS. Most complex: MLFQ.

## The same workload under every algorithm

P1 (AT 0, BT 9, priority 3), P2 (1, 4, 2), P3 (2, 2, 4), P4 (4, 5, 1). Lower number = higher priority. RR uses q = 3.

| Algorithm | Order (time ranges) | Avg TAT | Avg WT | Avg RT |
|---|---|---|---|---|
| FCFS | P1 0-9, P2 9-13, P3 13-15, P4 15-20 | 12.50 | 7.50 | 7.50 |
| SJF | P1 0-9, P3 9-11, P2 11-15, P4 15-20 | 12.00 | 7.00 | 7.00 |
| SRTF | P1 0-1, P2 1-2, P3 2-4, P2 4-7, P4 7-12, P1 12-20 | **9.00** | **4.00** | **0.75** |
| RR (q = 3) | P1 0-3, P2 3-6, P3 6-8, P1 8-11, P4 11-14, P2 14-15, P1 15-18, P4 18-20 | 13.50 | 8.50 | 3.25 |
| Priority, non-preemptive | P1 0-9, P4 9-14, P2 14-18, P3 18-20 | 13.50 | 8.50 | 8.50 |
| Priority, preemptive | P1 0-1, P2 1-4, P4 4-9, P2 9-10, P1 10-18, P3 18-20 | 12.50 | 7.50 | 4.00 |
| HRRN | Same as SJF (at t = 9: P3 4.5, P2 3.0, P4 2.0) | 12.00 | 7.00 | 7.00 |

- SRTF wins on waiting and turnaround time, as theory says.
- RR has the worst turnaround, but a much better response time than the non-preemptive ones.
- The non-preemptive ones suffer because the long P1 came first and held the CPU for 9 units.
- Priority serves P4 fast, but the least important P3 waits 16.

## Remember for exams

- Minimum average waiting time: SJF (non-preemptive) or SRTF (preemptive). Best response time: RR.
- FCFS and RR never starve a process; SJF, SRTF, priority and MLQ can.

---

Source: [CPU Scheduling in Operating Systems](https://www.geeksforgeeks.org/operating-systems/cpu-scheduling-in-operating-systems/), [Process Scheduling in Operating System](https://www.geeksforgeeks.org/operating-systems/process-schedulers-in-operating-system/)

Previous: [2.23 Multilevel Feedback Queue (MLFQ) Scheduling](23-multilevel-feedback-queue.md) | [Chapter 2 home](README.md) | Next: [2.25 Starvation and Aging](25-starvation-and-aging.md)
