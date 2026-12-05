# 5.4 User-Level vs Kernel-Level Threads

> **In one line:** **User-level threads (ULT)** are run by a library inside the program. **Kernel-level threads (KLT)** are run by the OS kernel.

## Simple idea

ULTs are like a team whose captain shares out work in secret: the manager sees only one worker. KLTs are workers the manager knows by name and can send to any desk (CPU).

## Key points

- ULT: a **thread library** in user space creates, schedules and switches these threads with **no system calls**. They are fast and **portable** to any OS. The program picks its own scheduling, but without the kernel's knowledge. A thread that never yields can make the others wait.
- But with ULTs, one **blocking system call** stops the **whole process**, and the threads cannot run in parallel. Examples: GNU Portable Threads, Mach C-threads, early Java green threads.
- KLT: the **OS kernel** keeps each thread's state, ID and priority in its **thread table**. It schedules each thread **independently**, and can spread them over all CPUs to balance the load. If one blocks, the kernel runs **another thread**.
- But KLTs are slower to create and switch (kernel mode each time) and harder to build. Very many threads also load the kernel. Examples: Windows threads, Linux threads (NPTL), Java threads on modern JVMs.

## ULT vs KLT

| Basis | User-level thread (ULT) | Kernel-level thread (KLT) |
|---|---|---|
| Managed by | A thread library (the program) | The OS kernel |
| Known to the OS? | No | Yes |
| Create and switch | Fast, no kernel mode | Slower, needs kernel mode |
| Blocking system call | Blocks the whole process | Blocks only that thread |
| Many CPUs | No parallelism | True parallelism |
| Portability | Works on any OS | Tied to its OS |

## Remember for exams

- ULTs and KLTs both share their process's address space. Only different processes have separate address spaces.

---

Source: [User Level  vs Kernel Level Threads](https://www.geeksforgeeks.org/operating-systems/difference-between-user-level-thread-and-kernel-level-thread/), [Thread in Operating System](https://www.geeksforgeeks.org/operating-systems/thread-in-operating-system/), [Multi Threading Models in Process Management](https://www.geeksforgeeks.org/operating-systems/multi-threading-models-in-process-management/)

Previous: [5.3 Multithreading](03-multithreading.md) | [Chapter 5 home](README.md) | Next: [5.5 Multithreading Models](05-multithreading-models.md)
