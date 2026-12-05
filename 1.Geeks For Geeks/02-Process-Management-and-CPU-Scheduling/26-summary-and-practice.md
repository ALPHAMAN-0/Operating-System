# 2.26 Summary and Practice

## Quick summary

- A **process** is a program in execution (active). A program is a passive file on disk.
- A process's memory has text (code), data (globals), heap (grows up) and stack (grows down).
- The **PCB** stores a process's PID, state, PC, registers and more. The process table holds all PCBs.
- UNIX: `fork()` (returns 0 to the child), `exec()`, `wait()`, `exit()`. Windows: `CreateProcess()`.
- States: New, Ready, Running, Blocked, Exit. The seven-state model adds Ready/Suspend and Blocked/Suspend.
- Zombie: finished child not yet reaped. Orphan: running child whose parent died; `init` adopts it.
- A context switch saves one process's state and loads another's. It is pure overhead.
- Long-term scheduler admits jobs, short-term picks the next process, medium-term swaps. The dispatcher does the switch.
- Goals: high CPU utilisation and throughput; low turnaround, waiting and response time; fairness.
- Non-preemptive: FCFS, SJF/SJN, HRRN, non-preemptive priority. Preemptive: SRTF, RR, preemptive priority, MLFQ.
- SJF and SRTF give the minimum average waiting time but can starve long jobs. RR gives the best response time.
- Starvation is endless waiting; aging cures it.

## Formulas

```text
TAT = CT - AT                    turnaround = completion time - arrival time
WT  = TAT - BT                   waiting = turnaround - burst (also minus I/O time, if any)
RT  = first time on CPU - AT     response time
Throughput = processes completed / total time
CPU utilisation = busy time / total time x 100 %
Next burst: tau(n+1) = alpha * t(n) + (1 - alpha) * tau(n)
HRRN: Response Ratio = (W + S) / S          W = time waited, S = burst time
RR: wait for next turn <= (n - 1) x q;  useful CPU time = q / (q + s)
fork(): n calls in a row -> 2^n processes (2^n - 1 children)
Aging: longest wait to reach the top = levels to climb x aging interval
```

## Practice questions

1. How many times does `fork(); fork(); fork(); printf("hello\n");` print "hello"?
   **Answer:** **8**. Each `fork()` doubles the processes (1, 2, 4, 8). 7 of them are new children.
2. Which transition is impossible: Ready -> Running, Blocked -> Ready, Blocked -> Running, Running -> Ready?
   **Answer:** **Blocked -> Running**. A blocked process must first become Ready.
3. A child exits, and the parent never calls `wait()`. What is the child? How do you avoid it?
   **Answer:** A **zombie**. Use `wait()`/`waitpid()`, a `SIGCHLD` handler, `SIG_IGN`, or a double fork.
4. P1 (AT 0, BT 6), P2 (1, 3), P3 (2, 1), P4 (4, 4). Average WT under SJF and under SRTF?
   **Answer:** SJF runs P1 0-6, P3 6-7, P2 7-10, P4 10-14. WT 0, 6, 4, 6, so the average is **4.0**. SRTF runs P1 0-1, P2 1-2, P3 2-3, P2 3-5, P4 5-9, P1 9-14. WT 8, 1, 0, 1, so the average is **2.5**.
5. P1, P2, P3 arrive at 0 with bursts 4, 7 and 2. Round Robin, q = 2: completion times, average WT, context switches?
   **Answer:** P1 0-2, P2 2-4, P3 4-6, P1 6-8, P2 8-13. CT: P1 8, P2 13, P3 6. WT 4, 6, 4; average **4.67**. Switches: **4**.
6. alpha = 0.6, tau(0) = 10, and the first two bursts are 4 and 8. What are the next two predictions?
   **Answer:** tau(1) = 0.6 x 4 + 0.4 x 10 = **6.4**. tau(2) = 0.6 x 8 + 0.4 x 6.4 = **7.36**.
7. HRRN, the CPU is free at t = 10. A (AT 2, BT 4), B (AT 6, BT 1), C (AT 4, BT 12). Which runs next?
   **Answer:** A = 12 / 4 = 3.0, B = 5 / 1 = 5.0, C = 18 / 12 = 1.5. So **B** runs.
8. RR with q = 10 ms and a 2 ms switch: useful CPU fraction? Longest wait with 6 processes? A very large q?
   **Answer:** 10 / 12 = **83.3 %**. (6 - 1) x 10 = **50 ms**. With a huge q, RR becomes **FCFS**.

---

Source: [Operating System Tutorial](https://www.geeksforgeeks.org/operating-systems/operating-systems/)

Previous: [2.25 Starvation and Aging](25-starvation-and-aging.md) | [Chapter 2 home](README.md) | Next chapter: [Chapter 3: Process Synchronization and IPC](../03-Process-Synchronization-and-IPC/README.md)
