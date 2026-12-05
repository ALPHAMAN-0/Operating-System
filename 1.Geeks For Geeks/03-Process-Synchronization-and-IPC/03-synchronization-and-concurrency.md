# 3.3 Process Synchronization and Concurrency

> **In one line:** **Concurrency** means many processes are in progress at once; **synchronization** makes them take turns on shared data.

## Simple idea

One cook makes three dishes by switching between them: that is concurrency. Traffic lights make cars take turns at one crossing: that is synchronization.

## Key points

- Synchronization gives **mutual exclusion** (one at a time), **data consistency** (no half-updated data) and **correct ordering** (produce before consume).
- Only **cooperating** processes need it. In **competition**, processes fight for one resource. In **cooperation (ordering)**, one waits for another's result.
- Two key words come next: **race condition** (topic 3.4) and **critical section** (topic 3.5).
- **Interleaving:** one CPU switches fast between processes. **Overlapping (parallel execution):** several CPUs run them at the same instant. Both cause the same problems.
- Why allow it? Physical resource sharing (CPU, printer), logical resource sharing (one file), computation speed-up and modularity.
- **Process operations: creation and termination.** A parent creates children and runs with them or waits for them. When a parent ends, its children may end too (cascading termination).
- **Principles of concurrency:** nobody can predict the relative speed of processes. So a program must be correct for every possible order.
- **Problems in concurrency:** sharing global data safely, optimal resource allocation, and timing bugs that are hard to repeat.
- **Issues of concurrency:** non-atomic operations, race conditions, blocking, starvation and deadlock.
- **Advantages and drawbacks:** better resource use and response time. But programs need protection and coordination, and switching costs time.

## Remember for exams

- Concurrent does not need two CPUs. Parallel means truly at the same instant on different CPUs.

---

Source: [Process Synchronization in Operating System](https://www.geeksforgeeks.org/operating-systems/introduction-of-process-synchronization/), [Concurrency in Operating System](https://www.geeksforgeeks.org/operating-systems/concurrency-in-operating-system/)

Previous: [3.2 Shared Memory](02-shared-memory.md) | [Chapter 3 home](README.md) | Next: [3.4 Race Condition and TOCTOU](04-race-condition.md)
