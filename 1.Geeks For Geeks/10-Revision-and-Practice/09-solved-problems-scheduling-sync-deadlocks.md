# 10.9 Solved Problems: Scheduling, Synchronization and Deadlocks

Twenty exam-style problems (9-20 are in [10.10](10-solved-problems-memory-disks-files.md)). Try each one on paper first. Formulas: [10.3](03-formula-sheet-scheduling-and-deadlocks.md).

## CPU Scheduling Problems

**Problem 1 (SRTF averages).** Given (arrival, burst): P1 (0, 7), P2 (2, 3), P3 (3, 6), P4 (5, 1), P5 (6, 4). Use SRTF (preemptive SJF). Find the average TAT, WT and RT.

- Re-check the shortest remaining time at every arrival and every finish. At t = 2, P2 (3) beats P1 (5 left). At t = 3, P3 (6) cannot beat P2 (2 left). At t = 5, P4 (1) is the shortest. At t = 6, P5 (4) beats P1 (5) and P3 (6). At t = 10, P1 runs, then P3.

```text
| P1 | P2 | P4 | P5 | P1 | P3 |
0    2    5    6    10   15   21
```

- CT = 15, 5, 21, 6, 10. TAT = 15, 3, 18, 1, 4 (sum 41). WT = 8, 0, 12, 0, 0 (sum 20). RT = 0, 0, 12, 0, 0 (sum 12).
- **Answer:** average TAT = 41 / 5 = **8.2**, average WT = 20 / 5 = **4.0**, average RT = 12 / 5 = **2.4**.

**Problem 2 (Round Robin, q = 3).** Given (arrival, burst): P1 (0, 5), P2 (1, 7), P3 (3, 2), P4 (5, 4). Find the average TAT and WT and the number of context switches. Rule: a process that arrives just when a quantum ends joins the queue before the preempted process.

- At t = 3, P3 arrives, then P1 re-joins: queue = P2, P3, P1. At t = 6 (P4 came at 5): queue = P3, P1, P4, P2.

```text
| P1 | P2 | P3 | P1 | P4 | P2 | P4 | P2 |
0    3    6    8    10   13   16   17   18
```

- CT = 10, 18, 8, 17. TAT = 10, 17, 5, 12 (sum 44). WT = 5, 10, 3, 8 (sum 26). 8 slices, so 7 context switches after the first dispatch. With the opposite tie rule, P1 and P3 swap places in 6-10, and the averages stay the same.
- **Answer:** average TAT = 44 / 4 = **11**, average WT = 26 / 4 = **6.5**, **7** context switches.

**Problem 3 (HRRN and exponential averaging).** (a) Given (arrival, burst): A (0, 6), B (2, 8), C (4, 3), D (5, 5), E (7, 2). Use HRRN. (b) With a = 0.4 and a first guess of 10 ms, a process has real bursts of 5, 8 and 3 ms. Predict its fourth burst.

- (a) HRRN is non-preemptive. Each time the CPU is free, compute (waiting + burst) / burst and run the largest. t = 0: only A, so A runs 0-6. t = 6: B 1.50, C 1.67, D 1.20, so C runs 6-9. t = 9: B 1.88, D 1.80, E 2.00, so E runs 9-11. t = 11: B 2.13, D 2.20, so D runs 11-16, then B runs 16-24.
- WT: A 0, C 2, E 2, D 6, B 14 (sum 24). TAT: 6, 5, 4, 11, 22 (sum 48). B, the longest job, is not starved: its ratio keeps rising while it waits.
- (b) T2 = 0.4 × 5 + 0.6 × 10 = 8. T3 = 0.4 × 8 + 0.6 × 8 = 8. T4 = 0.4 × 3 + 0.6 × 8 = 1.2 + 4.8 = 6.
- **Answer:** (a) order A, C, E, D, B, average WT = **4.8**, average TAT = **9.6**; (b) the fourth burst is predicted as **6 ms**.

## Process and Synchronization Problems

**Problem 4 (counting fork() calls).** How many times is X printed in (a), and how many processes exist? How many times is A printed in (b)?

```c
/* (a) */                          /* (b) */
for (int i = 0; i < 3; i++)        if (fork() || fork())
    fork();                            fork();
if (fork() == 0)                   printf("A\n");
    printf("X\n");
```

- (a) Each loop pass doubles the processes: 2^3 = 8. The last `fork()` doubles them again: 16. It returns 0 only in the 8 new children, so only they print X.
- (b) `||` skips its right side when the left side is true (non-zero).
- Parent P: fork 1 returns a child PID (true), so P skips fork 2, and the inner fork makes D1. Child C1 gets 0 (false), so it runs fork 2. C1 gets a PID (true) and makes D2. Its new child C2 gets 0 || 0 (false) and makes nothing.
- **Answer:** (a) X is printed **8** times; **16** processes in total (15 children). (b) A is printed **5** times (by P, D1, C1, D2, C2).

**Problem 5 (semaphore value tracing).** (a) A counting semaphore S starts at 4. Processes do 6 P, then 3 V, then 2 P, then 4 V (blocking semaphore). Find the lowest value, the final value and the blocked processes at the end. (b) Both semaphores start at 0. Which outputs are possible?

```c
/* Process A */      /* Process B */
printf("a");         wait(s1);
signal(s1);          printf("b");
wait(s2);            signal(s2);
printf("c");         printf("d");
```

- (a) 6 × P: 4 -> -2, so the fifth and sixth callers sleep (2 blocked). 3 × V: -2 -> 1; the first two V wake both sleepers (0 blocked). 2 × P: 1 -> -1 (1 blocked). 4 × V: -1 -> 3 (0 blocked). Shortcut check: 4 - (6 + 2) + (3 + 4) = 3.
- (b) "b" needs `signal(s1)`, which comes after "a". "c" needs `signal(s2)`, which comes after "b". "d" comes after "b" in B. So "a", then "b", then "c" and "d" in either order.
- **Answer:** (a) lowest **-2**, final **3**, **no** blocked process; (b) only **abcd** and **abdc**.

**Problem 6 (critical-section reasoning).** Pi and Pj share `bool flag[2] = {false, false}` and `int turn`. Does each protocol give mutual exclusion (ME), progress and bounded waiting (BW)?

```c
/* Protocol A */           /* Protocol B */           /* Protocol C */
while (turn != i) ;        flag[i] = true;            while (flag[j]) ;
/* critical section */     while (flag[j]) ;          flag[i] = true;
turn = j;                  /* critical section */     /* critical section */
                           flag[i] = false;           flag[i] = false;
```

| Protocol | ME | Progress | BW | Why |
|---|---|---|---|---|
| A: turn only (strict alternation) | Yes | No | Yes | If Pj never wants to enter, Pi cannot enter twice in a row; a waiter is passed at most once |
| B: raise flag, then check | Yes | No (deadlock) | Yes | If both raise their flags at once, both spin forever; BW holds only formally |
| C: check, then raise flag | No | Yes | No | Both can see the other flag down and enter together; a fast process can re-enter again and again |
| Peterson | Yes | Yes | Yes | `flag[i] = true; turn = j; while (flag[j] && turn == j);` |

- **Answer:** only **Peterson's algorithm** meets all three conditions. It combines both ideas: the flags remove strict alternation, and `turn` breaks the tie that deadlocks B.

## Deadlock Problems

**Problem 7 (Banker's algorithm).** Total: A = 9, B = 7, C = 7. (a) Is this state safe? (b) Can P4's request (1, 0, 2) be granted? (c) Can P1's request (1, 0, 0) be granted?

| Process | Allocation (A B C) | Max (A B C) | Need = Max - Allocation |
|---|---|---|---|
| P0 | 1 1 2 | 4 3 3 | 3 2 1 |
| P1 | 2 0 1 | 3 2 2 | 1 2 1 |
| P2 | 3 1 1 | 5 1 3 | 2 0 2 |
| P3 | 0 2 1 | 1 4 2 | 1 2 1 |
| P4 | 1 1 0 | 3 2 4 | 2 1 4 |

- (a) Allocated = (7, 5, 5), so Available = (9, 7, 7) - (7, 5, 5) = (2, 2, 2). Start with Work = (2, 2, 2).
- P0 needs 3 A but only 2 are free: skip it. P1 fits: Work = (4, 2, 3). Then P2: (7, 3, 4). P3: (7, 5, 5). P4: (8, 6, 5). P0: (9, 7, 7). Work ends equal to the total, a good check.
- (b) (1, 0, 2) is within P4's Need and within Available. Pretend: Available = (1, 2, 0), P4's Need = (1, 1, 2). No C is free, but every process still needs at least one C, so nobody can finish.
- (c) Pretend: Available = (1, 2, 2), P1's Need = (0, 2, 1). P1 finishes (Work = (4, 2, 3)), then P2, P3, P4 and P0 do too.
- **Answer:** (a) **Safe**, with the sequence P1, P2, P3, P4, P0. (b) **No**: the state would be unsafe, so P4 waits. (c) **Yes**, the new state is safe.

**Problem 8 (minimum resources for deadlock freedom).** (a) 5 processes share tape drives, and each needs at most 4. What is the minimum number of drives with no deadlock? (b) 3 processes need at most 3, 5 and 6 units. Minimum units? (c) With 13 drives and a maximum need of 4 each, how many processes are safe?

- (a) Worst case: each holds N - 1 = 3 and waits for one more. That uses 5 × 3 = 15 drives: deadlock. One extra drive lets one process finish: R = 15 + 1 = 16.
- (b) R = (3 - 1) + (5 - 1) + (6 - 1) + 1 = 2 + 4 + 5 + 1 = 12.
- (c) P <= (R - 1) / (N - 1) = 12 / 3 = 4. Check: 5 processes could hold 3, 3, 3, 2, 2 (all 13), and nobody could finish.
- **Answer:** (a) **16** drives; (b) **12** units; (c) at most **4** processes.

---

Source: [Last Minute Notes – Operating Systems](https://www.geeksforgeeks.org/operating-systems/last-minute-notes-operating-systems/), [Operating Systems - GATE CSE Previous Year Questions](https://www.geeksforgeeks.org/operating-systems/operating-systems-gate-questions/), [CPU Scheduling in Operating Systems](https://www.geeksforgeeks.org/operating-systems/cpu-scheduling-in-operating-systems/), [Process Creation and Deletions in Operating Systems](https://www.geeksforgeeks.org/operating-systems/process-creation-and-deletions-in-operating-systems/), [Semaphores in Process Synchronization](https://www.geeksforgeeks.org/operating-systems/semaphores-in-process-synchronization/), [Peterson's Algorithm in Process Synchronization](https://www.geeksforgeeks.org/dsa/petersons-algorithm-in-process-synchronization/), [Banker's Algorithm](https://www.geeksforgeeks.org/operating-systems/bankers-algorithm-in-operating-system-2/), [Program for Deadlock Free Condition in Operating System](https://www.geeksforgeeks.org/operating-systems/program-for-deadlock-free-condition-in-operating-system/)

Previous: [10.8 Interview Questions: Files, Disks and I/O](08-interview-questions-files-disks-and-io.md) | [Chapter 10 home](README.md) | Next: [10.10 Solved Problems: Memory, Disks and Files](10-solved-problems-memory-disks-files.md)
