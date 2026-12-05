# 2.10 Context Switching

> **In one line:** A **context switch** saves the running process's state in its PCB and **loads the saved state** of the next one.

## Simple idea

You read several library books at once. Before you switch, you put a bookmark in the old book. The PCB is the CPU's bookmark.

## Key points

- One CPU runs one process at a time. Fast switching makes many processes look as if they run together.
- The saved context: PC, registers, stack pointer, flags and memory information. The **dispatcher** does the switch (2.12).
- When: an **interrupt** (timer or I/O done), a process with **higher priority** becomes ready, or the running process **blocks** or **terminates**.
- A system call moves between **user mode and kernel mode**. That alone is a mode switch, not a context switch.
- Steps: save P0 into PCB0 and set its state; load P1 from PCB1; P1 runs; later P0 is loaded back and continues.

## Overhead

- Switching is **pure overhead**: no useful work (a few microseconds), and the caches and TLB start cold.
- Useful CPU fraction = q / (q + s), with time slice q and switch time s. q = 4 ms, s = 1 ms: **80 %**. q = 20 ms: 95.2 %.
- Switch time depends on hardware support (several register sets), the **number of registers**, **memory speed** and kernel complexity.

| Point | Mode switch | Context switch |
|---|---|---|
| What changes | Privilege level (user <-> kernel) | The process that owns the CPU |
| Cost | Cheaper (little state saved) | Dearer (full context, cold caches) |

## Remember for exams

- The time quantum must be much larger than the context-switch time.

---

Source: [Context Switching in Operating System](https://www.geeksforgeeks.org/operating-systems/context-switch-in-operating-system/), [Introduction of Process Management](https://www.geeksforgeeks.org/operating-systems/introduction-of-process-management/)

Previous: [2.9 Zombie and Orphan Processes](09-zombie-and-orphan-processes.md) | [Chapter 2 home](README.md) | Next: [2.11 Process Schedulers and Scheduling Queues](11-process-schedulers.md)
