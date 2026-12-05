# 2.1 What Is a Process?

> **In one line:** A **process** is a **program in execution**: a program that is running right now.

## Simple idea

A **program** is a recipe in a cookbook. A process is the cook actually making the dish in the kitchen. Three cooks can use one recipe at once: one program, three processes.

## Program vs process

| Point | Program | Process |
|---|---|---|
| Nature | **Passive**: a file that does nothing | **Active**: it is doing work |
| Lives in | The disk, as an **executable file** | Main memory, and the CPU while it runs |
| Lifetime | Until the file is deleted | From creation until it ends |
| Needs | Only disk space | CPU time, memory, files, I/O devices |

One program can give many processes. Open an editor three times: three processes, each with its own memory and ID.

## Memory layout of a process

Each process has its own **address space** (the memory addresses it may use):

```text
high | Stack: parameters, return addresses and local variables (grows down)
     |   (free space: the stack and the heap grow into it)
     | Heap: memory asked for at run time with malloc()/new (grows up)
     | Data: global and static variables (BSS: the ones with no start value, set to 0)
low  | Text: the program's instructions (read-only, can be shared)
```

## Remember for exams

- Program = passive file on disk. Process = active program in execution.
- **Attributes of a process** (stored in its PCB): PID, state, priority, I/O information, open files, CPU time used and memory information.

---

Source: [Process in Operating System](https://www.geeksforgeeks.org/operating-systems/process-in-operating-system/)

[Chapter 2 home](README.md) | Next: [2.2 Stack vs Heap Memory](02-stack-vs-heap.md)
