# 4.4 Methods for Handling Deadlocks and the Ostrich Algorithm

> **In one line:** An OS handles deadlocks in four ways: **prevention**, **avoidance**, **detection and recovery**, or **ignorance** (the Ostrich algorithm).

## Simple idea

Think of city traffic. You can build roads where jams cannot happen, or let an officer admit a car only if it can surely leave. You can tow cars after a jam, or do nothing and hope jams are rare.

## Types

1. **Deadlock prevention**: fixed rules make one of the four conditions impossible (4.5).
2. **Deadlock avoidance**: the OS decides **dynamically**, at every request. Each process declares its **maximum need** first. A request is granted only if the system stays in a **safe state** (4.6). Tools: the **Banker's algorithm** for many instances (4.7), the **resource-allocation-graph algorithm** for single instances.
3. **Detection and recovery**: requests are granted freely, so deadlocks may happen. The OS looks for them now and then (4.8, 4.9). Then it recovers by **process termination** or **resource preemption** (4.10).
4. **Deadlock ignorance** (**Ostrich algorithm**, like an ostrich hiding its head in the sand): act as if deadlocks never happen. If one happens, kill the stuck program or restart.

## Prevention vs avoidance vs detection vs ignorance

| Feature | Prevention | Avoidance | Detection and recovery | Ignorance |
|---|---|---|---|---|
| When it acts | Design time (rules) | At every request | Now and then | Never |
| Needs max needs early? | Usually no | Yes | No | No |
| Overhead | Low | High | Medium | None |
| Resource use | Low | Medium | High | Highest |
| Main problem | Too strict; may starve | Max needs rarely known | Lost work | System may hang |
| Used in | Lock ordering | Rarely | Databases | UNIX, Linux, Windows |

**Choosing a strategy:** it depends on the workload and on how much risk is OK. A hospital machine needs more care than a home PC. Real systems mix methods.

## Key points

- Why use the Ostrich algorithm: deadlocks are rare, and checking costs time and memory on every request. A restart now and then is fine on a home PC, but **not** for banks, planes or hospitals.
- Real case: a **process table** has 50 slots, and 5 parents each want 12 children. At 9 children each, 5 + 45 = 50 slots are full, and fork() keeps failing. A full open-file table or swap space is similar.
- Good: simple, fast (no overhead), cheap to build. Bad: sudden freezes, lost unsaved work, not acceptable for critical systems. It trades correctness for convenience.

## Remember for exams

- UNIX, Linux and Windows mostly ignore deadlocks (Ostrich algorithm).
- The Banker's algorithm is **avoidance**, not prevention.

---

Source: [Handling Deadlocks](https://www.geeksforgeeks.org/operating-systems/handling-deadlocks/), [Deadlock in Operating System](https://www.geeksforgeeks.org/operating-systems/introduction-of-deadlock-in-operating-system/), [Deadlock Detection And Recovery](https://www.geeksforgeeks.org/operating-systems/deadlock-detection-recovery/), [Deadlock Ignorance](https://www.geeksforgeeks.org/operating-systems/deadlock-ignorance-in-operating-system/)

Previous: [4.3 Resource Allocation Graph (RAG)](03-resource-allocation-graph.md) | [Chapter 4 home](README.md) | Next: [4.5 Deadlock Prevention](05-deadlock-prevention.md)
