# 2.16 Shortest Job First (SJF)

> **In one line:** **SJF** runs the ready process with the **smallest burst time** next, which gives the **minimum average waiting time**.

## Simple idea

At a shop, the customer with two items goes before the one with a full trolley. The quick customer saves a long wait, and the big one is barely delayed.

## How it works

- Pick the ready process with the smallest burst (service) time. Ties: earlier arrival.
- **Non-preemptive** SJF is also called **Shortest Job Next (SJN)** (2.17). **Preemptive** SJF is SRTF (2.18).
- SJF is a kind of priority scheduling: the shorter the (predicted) burst, the higher the priority.
- Why it is best: each burst is added to the wait of every job after it, so the shortest should go first. With different arrival times, SRTF gives the minimum.

## Example (all arrive at 0)

```text
| P2 |  P4  |   P1   |     P3     |
0    2      6        12           21
```

| Process | AT | BT | CT | TAT | WT |
|---|---|---|---|---|---|
| P1 | 0 | 6 | 12 | 12 | 6 |
| P2 | 0 | 2 | 2 | 2 | 0 |
| P3 | 0 | 9 | 21 | 21 | 12 |
| P4 | 0 | 4 | 6 | 6 | 2 |

Average TAT = 41 / 4 = **10.25**. Average WT = 20 / 4 = **5.0**. FCFS on the same data gives 7.75.

## Predicting the next CPU burst (exponential averaging)

The OS cannot know the next burst. Batch users give a time limit, so SJF suits **long-term (job) scheduling**. For short-term scheduling the OS **predicts** the burst:

```text
tau(n+1) = alpha * t(n) + (1 - alpha) * tau(n)
t(n) = the last real burst, tau(n) = the last guess, alpha = a weight from 0 to 1 (often 1/2)
```

alpha = 0 ignores the last burst; alpha = 1 uses only the last burst. Older bursts count less and less. Example: tau(0) = 12, alpha = 0.5, real bursts 8, 6, 10, 4. The guesses are 10, 8, 9 and then **6.5**.

## Remember for exams

- "SJF gives the minimum average waiting time" and "SJF can cause starvation" are **both true**.
- Good: least waiting; short jobs finish fast; fits batch jobs with known times. Bad: long jobs can **starve** (fix: aging, 2.25); bursts must be known or guessed.

---

Source: [Shortest Job First or SJF CPU Scheduling](https://www.geeksforgeeks.org/operating-systems/shortest-job-first-or-sjf-cpu-scheduling/), [Shortest Job Next (SJN) in Operating System](https://www.geeksforgeeks.org/operating-systems/shortest-job-next-sjn-in-operating-system/)

Previous: [2.15 First Come First Serve (FCFS)](15-fcfs.md) | [Chapter 2 home](README.md) | Next: [2.17 Shortest Job Next (SJN)](17-sjn.md)
