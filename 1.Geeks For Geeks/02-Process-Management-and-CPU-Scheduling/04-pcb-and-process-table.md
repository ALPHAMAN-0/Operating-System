# 2.4 Process Control Block (PCB) and Process Table

> **In one line:** The **Process Control Block (PCB)** is the OS's record of one process; the **process table** holds all these records.

## Simple idea

A school keeps one file for every student. The PCB is that file for one process. The process table is the cabinet that holds all the files.

## What a PCB stores

| Field | What it stores |
|---|---|
| Process ID (PID) and state | Unique number (often the parent's too); new, ready, running, waiting, terminated |
| Program counter and CPU registers | Next instruction's address; register values, stack pointer, flags |
| CPU-scheduling information | Priority, time slice, pointers to queues |
| Memory-management information | Base and limit registers, page or segment tables |
| Accounting information | CPU time used, time limits, job numbers |
| I/O status information | Devices given to it, open files, network connections |

It may also keep user and group IDs, signals, and links to parent and children. Other name: **task control block** (`struct task_struct` in Linux).

## Key points

- **Saving and restoring registers**: when a process leaves the CPU, its registers and PC go into its PCB. Later they are loaded back, so it resumes exactly where it stopped.
- **State transitions**: on each state change, the OS updates the PCB and moves it to the right queue.
- **Protection**: PCBs live in kernel memory, so user programs cannot touch them.
- The **process table** has one entry per process: the PCB, or a pointer to it. It finds a PID's PCB fast.
- It has a **fixed, finite size**, so processes that never leave it (zombies, 2.9) are dangerous.
- Schedulers, IPC, security checks and tools like `ps` and `top` all use this data.

## Remember for exams

- A PCB is made when a process is created and removed when it is fully terminated.

---

Source: [Process Control Block  in OS](https://www.geeksforgeeks.org/operating-systems/process-control-block-in-os/), [Process Table in OS](https://www.geeksforgeeks.org/operating-systems/process-table-and-process-control-block-pcb/)

Previous: [2.3 Program Counter (PC)](03-program-counter.md) | [Chapter 2 home](README.md) | Next: [2.5 Process Management Overview](05-process-management.md)
