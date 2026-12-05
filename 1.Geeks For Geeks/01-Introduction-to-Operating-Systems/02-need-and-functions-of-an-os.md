# 1.2 Need and Functions of an OS

> **In one line:** We need an OS so that programs do not each drive the hardware; the OS does this shared work once.

## Simple idea

A football match with no referee soon turns into a fight.
The OS is the referee between programs.

## Why do we need an OS?

It is the platform that apps run on. It shares the screen, keyboard and printer, and it runs many programs at once, each in its own memory.
It also keeps data in files, checks who may do what (security), and starts the computer.

## Functions of an OS

- **Process management**: a **process** is a running program. The OS **schedules** processes (for example SJF, Round Robin, priority). A **context switch** saves one process and loads the next. The OS also **synchronises** processes, **handles deadlocks** and gives **inter-process communication (IPC)**.
- **Memory management**: gives memory, takes it back and protects it. **Fixed partitioning** sets part sizes in advance; **variable partitioning** cuts each part to fit. Small free holes are **fragmentation**, and **compaction** joins them. Virtual memory runs programs bigger than RAM.
- **File system management**: creates, reads, writes and deletes files, and checks access rights. It records each file in a **File Allocation Table (FAT)** or an **inode**.
- **Device management**: drivers talk to the devices. A **buffer** holds data, so the fast CPU and a slow device each work at their own speed. Spooling keeps print jobs in a queue on disk, the **spool**.
- **Protection and security**: access control, passwords and defence against malware and DoS attacks.
- **Other functions**: performance monitoring, job accounting (who used what), error detection and disk management.
- **Services the OS offers**: program execution, I/O operations (programs never touch devices directly) and communication (**message passing** or shared memory). Also file handling, resource allocation and protection.

## Advantages and disadvantages of an OS

| Advantages | Disadvantages |
|---|---|
| Runs many apps at once and keeps the system responsive | A big failure can lose data, so keep backups |
| Manages devices and provides drivers | Viruses and other attacks target the OS |
| Shares resources and keeps files in order | The OS itself uses CPU time, memory and disk |

## Remember for exams

- Five classic functions: process, memory, file and device management, plus protection and security.

---

Source: [Need and Functions of Operating Systems](https://www.geeksforgeeks.org/operating-systems/need-and-functions-of-operating-systems/), [Functions of Operating System](https://www.geeksforgeeks.org/operating-systems/functions-of-operating-system/), [Introduction to Operating System](https://www.geeksforgeeks.org/operating-systems/introduction-of-operating-system-set-1/), [History of Operating System](https://www.geeksforgeeks.org/operating-systems/evolution-of-operating-system/)

Previous: [1.1 What Is an Operating System?](01-what-is-an-operating-system.md) | [Chapter 1 home](README.md) | Next: [1.3 History of Operating Systems](03-history-of-operating-systems.md)
