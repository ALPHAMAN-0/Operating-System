# 2.19 Round Robin (RR)

> **In one line:** **Round Robin (RR)** runs each process for one **time quantum**, then moves it to the back of the queue.

## Simple idea

Children share one swing on the playground. Each child gets one minute, then goes to the end of the line. Nobody waits forever and nobody hogs the swing.

## Steps

1. The ready queue is a circular FIFO queue. A new process joins the **tail** as soon as it arrives.
2. The process at the head runs for at most one quantum `q` (often 10 to 100 ms).
3. If it finishes or blocks early, the next process starts at once.
4. If the quantum ends first, a timer interrupt stops it. It is **preempted** and goes to the tail.
5. **Repeat** until every process is done.

**Tie rule:** a process may arrive just as a quantum ends. Then the **new process enters the queue first**, and the preempted one goes behind it.

## Example (different arrival times, q = 2)

```text
| P1 | P2 | P3 | P1 | P4 | P2 | P1 | idle | P5 |
0    2    4    5    7    9    10   11     12   15
```

| Process | AT | BT | CT | TAT | WT | RT |
|---|---|---|---|---|---|---|
| P1 | 0 | 5 | 11 | 11 | 6 | 0 |
| P2 | 1 | 3 | 10 | 9 | 6 | 1 |
| P3 | 2 | 1 | 5 | 3 | 2 | 2 |
| P4 | 4 | 2 | 9 | 5 | 3 | 3 |
| P5 | 12 | 3 | 15 | 3 | 0 | 0 |

Average TAT = 31 / 5 = **6.2**. Average WT = 17 / 5 = **3.4**. Average RT = 6 / 5 = **1.2**.

At t = 2, P3 arrives just as P1's quantum ends, so P3 goes first (tie rule). From 11 to 12 the queue is empty, so the CPU idles. Every process gets the same quantum, so every delay is bounded.

## Choosing the time quantum

- q very large (bigger than every burst): RR becomes **FCFS**.
- q very small: too many context switches. Useful CPU time = q / (q + s), with switch time s.
- Rule of thumb: q much bigger than s, and about 80 % of CPU bursts shorter than q.
- With n processes, a process waits at most (n - 1) x q for its next turn. 5 processes, q = 20 ms: at most 80 ms.

## Remember for exams

- RR = FCFS + preemption after each time quantum. It suits **time-sharing** systems.
- Good: fair, no starvation, no burst times needed, good response. Bad: many context switches; more waiting than SJF; all work is equally important.

---

Source: [Round Robin Scheduling in Operating System](https://www.geeksforgeeks.org/operating-systems/round-robin-scheduling-in-operating-system/), [Round Robin Scheduling Algorithm with Different Arrival Time](https://www.geeksforgeeks.org/dsa/round-robin-scheduling-with-different-arrival-times/)

Previous: [2.18 Shortest Remaining Time First (SRTF)](18-srtf.md) | [Chapter 2 home](README.md) | Next: [2.20 Priority Scheduling](20-priority-scheduling.md)
