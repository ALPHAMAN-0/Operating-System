# 5.1 What Is a Thread?

> **In one line:** A **thread** is one path of work inside a process. It is the smallest unit of work the CPU can run.

## Simple idea

A kitchen is the process: it has the food, the tools and the recipe book. The cooks are threads: they share the kitchen, but each cook works on a different dish. Adding a cook is much cheaper than building a new kitchen.

## Key points

- Every process has at least one thread (the main thread) and can make more. Threads are called **lightweight processes**, because they are fast to create and switch.
- On a **single-core** CPU, threads take turns very fast, so they seem to run together. On a **multi-core** CPU, they can run truly **in parallel**.
- The OS keeps each thread's details in a **thread control block (TCB)**: ID, state, saved PC and registers, stack pointer and priority. It also points to the process's PCB and to the thread-local storage (5.6). On a thread switch, the OS saves the old thread's registers and PC in its TCB, then loads the new thread's.
- **Thread states** are like process states: new, **ready**, **running**, **waiting** (blocked on I/O, a lock or an event) and **terminated**.
- **Types of threads**: **user-level threads (ULT)**, run by a library, and **kernel-level threads (KLT)**, run by the OS (5.4).
- Why we need threads: speed, quick answers to the user, doing jobs together, busy CPU cores and cheap memory sharing.

## Private vs shared

| Each thread has its own | All threads of a process share |
|---|---|
| **Thread ID (TID)** | Code section (the instructions) |
| **Program counter** (the next instruction) | Data section (global variables) |
| **Register set** | Heap (memory asked for while running) |
| **Stack** (local variables, function calls) | Open files and signal handlers |
| State and priority | Address space and **process ID** |

## Remember for exams

- The stack, the register set and the program counter are the basic parts of a thread. Code, data, heap and files are shared.

---

Source: [Thread in Operating System](https://www.geeksforgeeks.org/operating-systems/thread-in-operating-system/)

[Chapter 5 home](README.md) | Next: [5.2 Process vs Thread, and Multitasking](02-process-vs-thread-and-multitasking.md)
