# 10.12 Study Plan

There are two plans. The 4-week plan (about 2 hours a day) is for a first full pass. The 2-week fast track is for students who studied OS before.
Solve each problem yourself before you read its solution.

- **Q** = interview questions: Q1-Q37 in [10.5](05-interview-questions-basics-processes-threads.md), Q38-Q63 in [10.6](06-interview-questions-synchronization-and-deadlocks.md), Q64-Q89 in [10.7](07-interview-questions-memory-and-virtual-memory.md), Q90-Q103 in [10.8](08-interview-questions-files-disks-and-io.md).
- **Problems** = solved problems: 1-8 in [10.9](09-solved-problems-scheduling-sync-deadlocks.md), 9-20 in [10.10](10-solved-problems-memory-disks-files.md). **Quiz** links are in [10.11](11-quizzes-and-practice-links.md).

## 4-Week Plan

| Days | Study | Practise |
|---|---|---|
| 1-2 | [Chapter 1](../01-Introduction-to-Operating-Systems/README.md): OS types, kernel, system calls, interrupts, booting | Q1-Q17 aloud; Chapter 1 practice questions |
| 3-6 | [Chapter 2](../02-Process-Management-and-CPU-Scheduling/README.md): processes, PCB, states, schedulers, all scheduling algorithms | Gantt charts for your own process sets; Problems 1-4; CPU Scheduling quiz |
| 7-9 | [Chapter 3](../03-Process-Synchronization-and-IPC/README.md): critical section, Peterson, semaphores, classic problems, IPC | Trace semaphore and entry-protocol code; Problems 5-6; Process Synchronization quiz |
| 10-11 | [Chapter 4](../04-Deadlocks/README.md): deadlock conditions, prevention, Banker's algorithm, detection, recovery | Banker's tables by hand; Problems 7-8; Deadlock quiz |
| 12 | [Chapter 5](../05-Threads-and-Multithreading/README.md): threads, user vs kernel threads, models | Threads quiz; Q33-Q37 |
| 13-16 | [Chapter 6](../06-Memory-Management/README.md): partitions, fragmentation, paging, TLB, segmentation | Address-bit and page-table sums; Problems 9-11 and 13 |
| 17-19 | [Chapter 7](../07-Virtual-Memory-and-Page-Replacement/README.md): virtual memory, demand paging, page replacement, thrashing | FIFO/LRU/OPT tables; Problems 12, 14, 15; Memory Management quiz |
| 20-23 | [Chapter 8](../08-File-Systems-Disk-and-IO/README.md): file systems, allocation, free space, disk scheduling, I/O | Head-movement and disk-time sums; Problems 16-20; Input Output Systems quiz |
| 24 | [Chapter 9](../09-Virtualization/README.md): virtualization | Explain hypervisor types and containers aloud |
| 25-27 | GATE OS sets 1-16 (timed) and the 50 OS MCQs | Redo every wrong question; keep a personal mistakes list |
| 28 | Notes and formula sheets (10.1-10.4) and your mistakes list | One timed mixed test, then rest |

## 2-Week Fast Track

| Day | Study | Practise |
|---|---|---|
| 1 | Chapters 1 and 5 | Q1-Q17 and Q33-Q37; Threads quiz |
| 2-3 | Chapter 2 | Problems 1-4; CPU Scheduling quiz |
| 4-5 | Chapter 3 | Problems 5-6; Process Synchronization quiz |
| 6 | Chapter 4 | Problems 7-8; Deadlock quiz |
| 7-8 | Chapter 6 | Problems 9-11 and 13 |
| 9 | Chapter 7 | Problems 12, 14, 15; Memory Management quiz |
| 10-11 | Chapter 8, plus a quick read of Chapter 9 | Problems 16-20; Input Output Systems quiz |
| 12-13 | GATE OS sets and the 50 OS MCQs | Timed; review every mistake |
| 14 | Notes, formula sheets and interview questions (10.1-10.8) | Light revision only |

## Daily Habits

- Start each session by solving again one question you got wrong the day before. Spaced repetition works better than re-reading.
- Use the formula sheets openly in the first week, then practise without them.
- For every numerical, write the formula and the units first, and end with a quick sanity check.
- Quick checks: in Banker's, Work ends equal to the total. After unconditional `fork()` calls, the process count is a power of two. OPT never has more faults than LRU or FIFO.
- For interviews, answer ten questions aloud every day, each in under a minute.
- GATE questions on scheduling, paging and disks are mostly calculation. Speed comes only from solving many of them by hand.

---

Source: [Operating System Tutorial](https://www.geeksforgeeks.org/operating-systems/operating-systems/), [Last Minute Notes – Operating Systems](https://www.geeksforgeeks.org/operating-systems/last-minute-notes-operating-systems/)

Previous: [10.11 Quizzes and Practice Links](11-quizzes-and-practice-links.md) | [Chapter 10 home](README.md) | [All chapters](../README.md)
