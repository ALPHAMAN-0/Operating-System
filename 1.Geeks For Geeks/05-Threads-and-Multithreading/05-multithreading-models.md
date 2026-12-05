# 5.5 Multithreading Models

> **In one line:** A **multithreading model** tells how user threads are **mapped** (connected) to kernel threads. Only kernel threads can get a CPU.

## Simple idea

Kernel threads are like swings in a playground, and user threads are children. Only a child on a swing can swing. Many children can take turns on one swing, each child can get a swing, or many children can share a few swings.

## Three threading approaches

- **User-level threads only**: flexible, portable and fast to switch. But a blocking call blocks all, and there is little parallelism.
- **Kernel-level threads only**: true parallelism, and the others go on when one blocks. But it is slower (system calls) and less portable.
- **Hybrid** (two-level, as in older Solaris): flexible and parallel, with fewer blocking problems. But it is complex and needs more resources.

## The models

```text
 Many-to-one:   U1 U2 U3 U4     ->  K1
 One-to-one:    U1 -> K1   U2 -> K2   U3 -> K3
 Many-to-many:  U1 U2 U3 U4 U5  ->  K1 K2 K3   (shared)
 Two-level:     U1 U2 U3        ->  K1 K2,  and bound U4 -> K3
```

| Feature | **Many-to-one model** | **One-to-one model** | **Many-to-many model** |
|---|---|---|---|
| Parallel on many cores | No | Yes | Yes |
| Blocking system call | The **entire process blocks** | Only that thread blocks | Other threads go on |
| Cost to make a thread | Low | High (a new kernel thread) | Low |
| Building it | Simple | Simple | Hard |
| Examples | Solaris Green Threads, GNU Portable Threads (rare today) | Linux, Windows, modern Java | Older Solaris (two-level) |

- Many-to-many maps any number of user threads to a **smaller or equal number** of kernel threads. A machine with more cores may get more kernel threads. It is the most flexible model, but the hardest to build.
- The **two-level model** is many-to-many, plus an important user thread can be **bound** to its own kernel thread.
- One-to-one needs a kernel thread (time and kernel memory) for every user thread, so some systems limit the thread count.
- Linux and Windows use one-to-one. It gives true parallelism on all cores, a blocking call stops only one thread, and the kernel schedules threads directly. Modern kernels make threads cheaply, so its cost is small.

## Thread libraries

- A **thread library** gives programmers functions to create and manage threads.
- A **user-level library** runs in user space, so its calls are fast function calls. A **kernel-level library** is part of the OS: its calls are system calls, which allow real parallelism.
- Examples: **POSIX Pthreads** (either level), Windows threads (kernel level), Java threads (run by the JVM on kernel threads today).

## Remember for exams

- Many-to-one: no parallelism, and one blocking call blocks all. One-to-one fixes both, but needs one kernel thread per user thread.

---

Source: [Multi Threading Models in Process Management](https://www.geeksforgeeks.org/operating-systems/multi-threading-models-in-process-management/), [Multithreading in OS - Different Models](https://www.geeksforgeeks.org/operating-systems/multithreading-in-operating-system/)

Previous: [5.4 User-Level vs Kernel-Level Threads](04-user-vs-kernel-threads.md) | [Chapter 5 home](README.md) | Next: [5.6 Threading Issues](06-threading-issues.md)
