# Chapter 3: Process Synchronization and IPC

Programs often work as a team: they send data to each other (**IPC**) and take turns on shared data (**synchronization**). Without turns, shared data breaks. This chapter shows the problem, the tools that fix it, and four famous practice problems.

## Topics

1. [Inter-Process Communication (IPC) and Its Methods](01-ipc-and-its-methods.md)
2. [Shared Memory](02-shared-memory.md)
3. [Process Synchronization and Concurrency](03-synchronization-and-concurrency.md)
4. [Race Condition and TOCTOU](04-race-condition.md)
5. [The Critical Section Problem and Mutual Exclusion](05-critical-section-and-mutual-exclusion.md)
6. [Solutions Overview, Lock Variable and Strict Alternation](06-solutions-and-simple-locks.md)
7. [Peterson's Algorithm](07-petersons-algorithm.md)
8. [Dekker's Algorithm](08-dekkers-algorithm.md)
9. [Bakery Algorithm](09-bakery-algorithm.md)
10. [Hardware Solutions (Test-and-Set, Swap, CAS)](10-hardware-solutions.md)
11. [Sleep and Wakeup](11-sleep-and-wakeup.md)
12. [Semaphores](12-semaphores.md)
13. [Counting and Binary Semaphores, and Mutex vs Semaphore](13-semaphore-types-and-mutex.md)
14. [Monitors](14-monitors.md)
15. [Priority Inversion](15-priority-inversion.md)
16. [Classical Problems and Producer-Consumer](16-producer-consumer.md)
17. [Readers-Writers Problem](17-readers-writers.md)
18. [Readers-Writers: Writers Preference](18-readers-writers-writers-preference.md)
19. [Dining Philosophers Problem](19-dining-philosophers.md)
20. [Dining Philosophers Using a Monitor](20-dining-philosophers-monitor.md)
21. [Sleeping Barber Problem](21-sleeping-barber.md)
22. [Summary and Practice](22-summary-and-practice.md)

---

[All chapters](../README.md) | Previous chapter: [Chapter 2: Process Management and CPU Scheduling](../02-Process-Management-and-CPU-Scheduling/README.md) | Next chapter: [Chapter 4: Deadlocks](../04-Deadlocks/README.md)
