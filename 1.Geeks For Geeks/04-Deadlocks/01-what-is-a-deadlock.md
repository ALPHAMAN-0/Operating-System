# 4.1 What Is a Deadlock?

> **In one line:** A **deadlock** is when a group of processes wait for each other forever, because each holds something another one needs.

## Simple idea

Two cooks share a tiny kitchen. Cook A takes the only knife, and cook B takes the only cutting board. Each needs both things, nobody lets go, so both wait forever.

## Key points

- The processes are **blocked** (waiting, not running) **permanently**. Only a process in the group could free a resource, and it is stuck too.
- A deadlock never ends by itself, and it wastes the resources the stuck processes hold. The OS or a person must break it, for example by killing a process.
- **The system model: request, use, release.** A process asks for a resource (and waits if it is busy), uses it, then gives it back.
- **Resource types** are kinds of resources: CPU time, memory, printers, files, locks. A type has one or more identical **instances** (3 printers = 3 instances).
- **Reusable** resources (printer, memory) can be used again. Consumable ones (messages, signals) are used up. This chapter is about reusable ones.
- **Preemptable** resources can be taken away and given back safely (CPU, memory). **Non-preemptable** ones cannot (a printer in the middle of a job, a locked mutex). Deadlocks usually involve these.

## Examples

- P1 takes the disk and P2 takes the scanner. Then P1 asks for the scanner and P2 asks for the disk. Both wait forever.
- If P1 had taken both first, all would be fine. Deadlocks depend on timing, so tests often miss them. Two threads that lock two mutexes in opposite order get stuck the same way.
- **Everyday examples:** two trains meeting on a single-track railway, gridlock at a crossroads, two cars meeting on a one-lane bridge.

## Remember for exams

- Deadlock = waiting forever for an event that only another waiting process can cause. Slow progress is not a deadlock.

---

Source: [Deadlock in Operating System](https://www.geeksforgeeks.org/operating-systems/introduction-of-deadlock-in-operating-system/), [Conditions for Deadlock in Operating System](https://www.geeksforgeeks.org/operating-systems/conditions-for-deadlock-in-operating-system/)

[Chapter 4 home](README.md) | Next: [4.2 Necessary Conditions (Coffman Conditions)](02-necessary-conditions.md)
