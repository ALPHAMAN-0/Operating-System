# 4.12 Resource Allocation Techniques for Processes

> **In one line:** The OS gives out resources as fixed bundles (**resource partitioning**) or on demand from a shared **pool**.

## Simple idea

At school lunch, each child gets a fixed lunch box (partitioning), or the children take what they need from a buffet (pool).

## Types

**Resource partitioning approach:** at boot, the OS makes fixed **partitions**, for example 4 MB memory + 200 disk blocks + 1 printer.
- A **resource table** marks each partition Allocated or Free. A program gets one whole partition at the start and frees it at the end.
- Good: simple, low overhead. Bad: rigid (a 6 MB job never fits) and wasteful (unused memory in a partition sits idle).

**Pool-based approach:** all resources sit in one common pool. The OS hands one out if it is free, and a released one goes back.
- Good: efficient and flexible. Bad: more overhead, and complex (synchronization, deadlocks, fairness).

## Partitioning vs pool

| Criteria | Resource partitioning | Pool-based |
|---|---|---|
| When resources are given | Before the program runs | On demand, while it runs |
| Flexibility and resource use | Rigid, static, may waste | Dynamic, efficient |
| Overhead and implementation | Low, simple | High, complex |
| Deadlock risk | None (all given at the start) | Possible |
| Typical use | Embedded or static systems | Modern multitasking OSes |

## Remember for exams

- Partitioning is the "request everything at the start" rule (4.5), so it is deadlock-free but wasteful.

---

Source: [Resource Allocation Techniques for Processes](https://www.geeksforgeeks.org/operating-systems/resource-allocation-techniques-for-processes/)

Previous: [4.11 Deadlock vs Starvation vs Livelock](11-deadlock-starvation-livelock.md) | [Chapter 4 home](README.md) | Next: [4.13 Deadlock-Free Condition (Minimum Resources)](13-deadlock-free-condition.md)
