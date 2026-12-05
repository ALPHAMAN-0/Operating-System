# 2.5 Process Management Overview

> **In one line:** **Process management** is the part of the OS that creates, schedules, coordinates and ends processes.

## Simple idea

A kitchen has one stove and many cooks. The manager decides who cooks when, hands out ingredients, and cleans up after each cook.

## Key points

- A **single-tasking** system (like MS-DOS) runs one process at a time, so this is easy.
- A **multiprogramming/multitasking** system shares the CPU among many processes, so the OS must decide who runs.
- Its tasks: creation and termination, CPU scheduling, context switching and deadlock handling. It also handles IPC and **process synchronization** (Chapter 3).
- **Operations on a process**: creation, scheduling, execution, blocking (waiting for I/O), context switching, communication, termination.

## CPU-bound vs I/O-bound

| Point | CPU-bound process | I/O-bound process |
|---|---|---|
| Spends most time | Computing (usually Running) | Waiting for input/output (usually Blocked) |
| **CPU bursts** | Few, long | Many, short |
| Examples | Video encoding, simulations | Text editor, file copy, web server |

The CPU is much faster than I/O. So while one process waits for I/O, the OS gives the CPU to another.

## Remember for exams

- Goal: keep the CPU busy by overlapping one process's I/O with another's computing.

---

Source: [Introduction of Process Management](https://www.geeksforgeeks.org/operating-systems/introduction-of-process-management/), [States of a Process in Operating Systems](https://www.geeksforgeeks.org/operating-systems/states-of-a-process-in-operating-systems/)

Previous: [2.4 Process Control Block (PCB) and Process Table](04-pcb-and-process-table.md) | [Chapter 2 home](README.md) | Next: [2.6 Process Creation and Termination](06-process-creation-and-termination.md)
