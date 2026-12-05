# 1.6 Multiprogramming

> **In one line:** **Multiprogramming** keeps several programs in memory, and when the running one waits for I/O, the CPU switches to another.

## Simple idea

A cook does not stand and watch the rice boil.
While the rice cooks, the cook chops vegetables for another dish. The cook is the CPU.

## How it works

1. Several jobs are loaded into memory, each in its own part.
2. The scheduler picks one, and the CPU runs it.
3. The job asks for I/O, so it goes to the **waiting** state. It stays in memory.
4. The CPU switches to another ready job (a context switch).
5. When the I/O ends, an interrupt makes the first job **ready** again.

- Before this (**uniprogramming**), the CPU sat idle while the only program waited.
- Goal: **maximise CPU utilisation**. The **degree of multiprogramming** is the number of processes in memory.
- One CPU still runs only one program at a time. It only looks parallel.

## Example: CPU utilisation

```text
CPU Utilisation = (time the CPU is busy / total time) x 100%
```

P needs CPU 4, I/O 5, CPU 2 ms. Q needs CPU 3, I/O 4, CPU 3 ms. The CPU is busy for 12 ms in both cases.

| Method | Order on the CPU | Total | Utilisation |
|---|---|---|---|
| Uniprogramming | P 0-4, idle, P 9-11, Q 11-14, idle, Q 18-21 | 21 ms | 12 / 21 = **57.1%** |
| Multiprogramming | P 0-4, Q 4-7, idle 7-9, P 9-11, Q 11-14 | 14 ms | 12 / 14 = **85.7%** |

## Good and bad

- **Advantages of multiprogramming**: higher CPU use and **throughput** (jobs done per hour). One waiting job no longer stops the whole computer.
- **Disadvantages of multiprogramming**: long jobs may wait long, and the OS needs memory protection and **CPU scheduling**.
- Scheduling is **preemptive** (the OS can take the CPU away) or **non-preemptive** (a job keeps the CPU until it waits or ends).
- Too many jobs cause **thrashing**: each gets too little memory, so the system only moves pages (Chapter 7).

## Remember for exams

- Multiprogramming = many programs on ONE CPU. The switch happens when the running job waits.

---

Source: [Multiprogramming in Operating System](https://www.geeksforgeeks.org/operating-systems/multiprogramming-in-operating-system/), [Types of Operating Systems](https://www.geeksforgeeks.org/operating-systems/types-of-operating-systems/)

Previous: [1.5 Batch Operating System](05-batch-operating-system.md) | [Chapter 1 home](README.md) | Next: [1.7 Multitasking and Time-Sharing](07-multitasking-and-time-sharing.md)
