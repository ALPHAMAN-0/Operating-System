# 5.2 Process vs Thread, and Multitasking

> **In one line:** A **process** is a running program with its own memory. A **thread** is a path of work inside a process that shares this memory.

## Simple idea

A process is a house with its own walls and kitchen. Threads are the family members in one house: they share the rooms and talk easily, but a fire hurts them all.

## Key points

- A process has a **process ID (PID)**, its own address space and its own PCB. Processes talk through **inter-process communication (IPC)**: pipes, message queues or shared memory.
- A thread has a **thread ID (TID)** and shares memory with its sibling threads, so threads talk fast.
- **Similarities**: both are units of execution, both are scheduled and can be preempted, and both have their own PC, registers and stack. Both can create children and communicate, and both free their resources when they end.

## Process vs thread

| Differences | Process | Thread |
|---|---|---|
| Weight | Heavyweight | Lightweight |
| Create and switch | **Slower** (each process needs its own memory map) | Faster (same address space) |
| Memory | Own address space | Shares the address space of its process |
| Communication | Slow, needs IPC | Fast, through shared variables |
| Control block | Own PCB | Own TCB; shares the process's PCB |
| A crash | Stays inside one process | Can bring down the whole process |

## Multitasking

**Multitasking** runs many tasks by switching the CPU between them very fast. It is like a teacher who helps each student for one minute, in turn. It uses:
- **Time slicing**: each task gets a small slice of CPU time, in turn.
- **Context switching**: the OS saves one task's state and loads the next one's.
- **Resource management**: memory, devices and CPU time are shared well.

There are two types:
- **Process-based multitasking**: separate processes run together, like a media player and a code editor. It is safe (isolated) but heavier. Use it for independent or untrusted programs.
- **Thread-based multitasking** (multithreading): threads of one process run together, like a browser's click thread and download thread. It is fast, but threads need locks and semaphores. Use it for cooperating tasks of one app.

## Remember for exams

- Threads of one process do NOT share the stack, the registers or the program counter.
- A thread switch is cheaper: the page tables stay the same, so the TLB is not flushed.
- Process-based multitasking gives isolation. Thread-based multitasking gives speed and easy sharing.

---

Source: [Process vs Thread](https://www.geeksforgeeks.org/operating-systems/difference-between-process-and-thread/), [Thread in Operating System](https://www.geeksforgeeks.org/operating-systems/thread-in-operating-system/), [Process-Based and Thread-Based Multitasking](https://www.geeksforgeeks.org/operating-systems/process-based-and-thread-based-multitasking/)

Previous: [5.1 What Is a Thread?](01-what-is-a-thread.md) | [Chapter 5 home](README.md) | Next: [5.3 Multithreading](03-multithreading.md)
