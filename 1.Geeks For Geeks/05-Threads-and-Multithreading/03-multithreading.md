# 5.3 Multithreading

> **In one line:** **Multithreading** splits one process into several threads that run at the same time and share its memory.

## Simple idea

In a word processor, one helper takes your typing, another arranges the page, and a third checks spelling. They all work at the same time.

## Key points

- Examples: a web browser (draw the page, download, play a video) and a web server (one thread for each client).
- **A tiny multithreaded program**: two threads each add 1 to a shared `total`, 1000 times. `total` is shared (data section), but each loop counter is private (on its own stack). With a mutex, the answer is 2000. Without it, updates can be lost: a race condition (Chapter 3).
- **Is multithreading possible without OS support?** Yes. A **user-level thread library** can create and switch threads inside the process, while the OS sees just one thread. Early Java "green threads" worked like this.
- **Applications**: payments and other transaction processing, web and chat servers, banking systems, telecom and recharge services.

## Concurrency versus parallelism

On one core, threads take turns (concurrency). On many cores, they run at the very same moment (parallelism).

```text
 One core:   core 0 | T1 | T2 | T3 | T1 | T2 | T3 |   -> time
 Two cores:  core 0 | T1        | T3        | T1  |
             core 1 | T2        | T2        | T3  |
```

## Remember for exams

- One core gives concurrency (taking turns). Many cores give true parallelism.

---

Source: [Multithreading in OS - Different Models](https://www.geeksforgeeks.org/operating-systems/multithreading-in-operating-system/), [Multi Threading Models in Process Management](https://www.geeksforgeeks.org/operating-systems/multi-threading-models-in-process-management/)

Previous: [5.2 Process vs Thread, and Multitasking](02-process-vs-thread-and-multitasking.md) | [Chapter 5 home](README.md) | Next: [5.4 User-Level vs Kernel-Level Threads](04-user-vs-kernel-threads.md)
