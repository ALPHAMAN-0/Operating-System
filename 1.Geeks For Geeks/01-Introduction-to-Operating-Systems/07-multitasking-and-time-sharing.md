# 1.7 Multitasking and Time-Sharing

> **In one line:** **Multitasking** gives each task a short **time slice** in turn; **time-sharing** does this for **many users** at once.

## Simple idea

One teacher helps ten students, one minute each, again and again.
Every student feels that the teacher is always there for them.

## Multitasking

- Tasks run in an **interleaved** way: each one uses the CPU for a short **time slice**, also called a **quantum**.
- It extends multiprogramming: it switches when a task waits AND when its slice ends.
- Building blocks: time sharing, context switching, multithreading, timer interrupts, process scheduling, synchronisation.

| Point | Preemptive multitasking | Cooperative multitasking |
|---|---|---|
| Who switches | The OS (it uses the timer interrupt) | The task itself (it yields or waits) |
| Can one task hog the CPU? | No | Yes: a task that never yields freezes everything |
| Examples | Windows 95 and later, Linux, UNIX | Windows 3.x, classic Mac OS (8.0 to 9.2.2) |

## Time-sharing operating system

- A **time-sharing operating system** serves many users at terminals at once. Each gets a quantum of about 10 to 100 ms.
- It needs a timer that interrupts the CPU after each slice, and memory protection between users.
- Jobs may be swapped to disk (the **backing store**), often with virtual memory.
- A program is **active** (on the CPU), **ready** (waiting for its turn) or **waiting** (for I/O).
- Good: quick answers for all, little idle CPU. Bad: if the computer fails, every user suffers; data must be protected.
- Examples: CTSS, Multics, Unix, IBM VM/CMS, TSO.

## Example: wait and efficiency

```text
Maximum wait   = (N - 1) x (q + s)
CPU efficiency = q / (q + s)
```

N = number of users, q = quantum, s = switch time. With N = 8 users and s = 2 ms:

| q | Maximum wait | CPU efficiency |
|---|---|---|
| 20 ms | 7 x 22 = **154 ms** | 20 / 22 = **90.9%** |
| 4 ms | 7 x 6 = **42 ms** | 4 / 6 = **66.7%** |

A small quantum answers faster but wastes more time on switching.

## Multiprogramming vs multitasking vs time-sharing

| Point | Multiprogramming | Multitasking | Time-sharing |
|---|---|---|---|
| A switch happens | When a job waits | Also when the slice ends | When the slice ends or the job waits |
| Main goal | Keep the CPU busy | Quick response for one user | Quick response for many users |
| User interaction | Not needed | Yes | Yes, from many terminals |

## Remember for exams

- Time-sharing = multiprogramming + short time slices for many interactive users.

---

Source: [Multitasking Operating System](https://www.geeksforgeeks.org/operating-systems/multitasking-operating-system/), [Time Sharing Operating System](https://www.geeksforgeeks.org/operating-systems/time-sharing-operating-system/), [Multiprogramming in Operating System](https://www.geeksforgeeks.org/operating-systems/multiprogramming-in-operating-system/), [Types of Operating Systems](https://www.geeksforgeeks.org/operating-systems/types-of-operating-systems/)

Previous: [1.6 Multiprogramming](06-multiprogramming.md) | [Chapter 1 home](README.md) | Next: [1.8 Multiprocessing and Multiprocessors](08-multiprocessing-and-multiprocessors.md)
