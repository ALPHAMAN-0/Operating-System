# 8.19 N-Step SCAN, F-SCAN, RSS and LIFO

> **In one line:** **N-step SCAN** and **F-SCAN** serve requests in frozen batches; **RSS** picks at random; **LIFO** serves the newest first.

## Simple idea

A teacher answers questions in rounds. Questions asked during a round wait for the next round. So one noisy student cannot keep the teacher busy forever.

## Key points

- **Arm stickiness:** if a process keeps asking for the cylinder under the head, SSTF, SCAN and LOOK stay there. Everyone else waits.
- **N-step SCAN:** split the queue into **sub-queues of length N**, in arrival order. One sweep serves one whole sub-queue.
  - New requests go into a later sub-queue. Most versions turn at the last request, so it is also called **N-step LOOK**.
  - N = 1 acts like FCFS; a very large N acts like SCAN. Bad: N must be tuned, and there are no priorities.
- **F-SCAN:** uses **two queues**. When a sweep starts, the waiting queue is **frozen**; new requests go into the other queue.
  - It is N-step SCAN with N = all requests waiting at the start. F stands for "freeze".
  - SSTF has the lowest **average response time**, then SCAN, then F-SCAN. But F-SCAN has a low variance and is fair.
- **Other algorithms:** **RSS** (Random Scheduling) picks a random request. It is a baseline for simulations.
  - **LIFO** (Last-In First-Out) serves the newest request first. It helps a process that reads a file in order, but old requests can starve.

## Example

Our queue: cylinders 0-199, head at 65 moving up; requests 120, 30, 185, 90, 10, 150, 45, 170.

| Algorithm | Head movement order | Total |
|---|---|---|
| N-step SCAN, N = 4 (60 arrives during sweep 1 and goes to Q3) | Q1: 65 -> 90 -> 120 -> 185 -> 30; Q2: -> 10 -> 45 -> 150 -> 170; Q3: -> 60 | 275 + 180 + 110 = **565** |
| F-SCAN (130 and 70 arrive when the head is at 120) | 65 -> 90 -> 120 -> 150 -> 170 -> 185 -> 45 -> 30 -> 10; then -> 70 -> 130 | 295 + 120 = **415** |
| RSS (one random run) | 65 -> 90 -> 45 -> 30 -> 150 -> 170 -> 120 -> 10 -> 185 | **560** (changes every run) |
| LIFO (all 8 waiting, newest first) | 65 -> 170 -> 45 -> 150 -> 10 -> 90 -> 185 -> 30 -> 120 | **895** |

In F-SCAN the head passes 130 without stopping, because 130 arrived after the queue was frozen.

In these N-step SCAN and F-SCAN examples, each sweep turns at the last request (like LOOK). If your exam says the head must go to the end of the disk (cylinder 199 or 0) before it turns, add that extra distance.

## Remember for exams

- N-step SCAN uses many sub-queues of fixed size N; F-SCAN uses exactly two queues.

---

Source: [N-Step-SCAN disk scheduling](https://www.geeksforgeeks.org/operating-systems/n-step-scan-disk-scheduling/), [FScan disk scheduling algorithm](https://www.geeksforgeeks.org/operating-systems/fscan-disk-scheduling-algorithm/), [Disk Scheduling Algorithms](https://www.geeksforgeeks.org/operating-systems/disk-scheduling-algorithms/)

Previous: [8.18 LOOK and C-LOOK](18-look-and-c-look.md) | [Chapter 8 home](README.md) | Next: [8.20 Comparison of Disk Scheduling Algorithms](20-comparison-of-disk-scheduling.md)
