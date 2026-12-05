# 3.2 Shared Memory

> **In one line:** With **shared memory**, the OS maps one memory area into several processes, so they use it like a normal variable.

## Simple idea

Think of a notice board between two offices. Anyone can pin a note or read it, with no postman. But if two people write on the same spot at once, the note becomes a mess.

## Steps

1. P1 asks the OS to create a shared segment S. P1 is the **creator (owner)** and decides who may use it.
2. P1 and P2 attach S to their address spaces (maybe at different addresses).
3. With **read-only** rights, P2 only reads. With **write** rights, both write, so they must synchronize.
4. Both detach S. Only the owner may destroy it.

UNIX calls: `shmget()` (create), `shmat()` (attach), `shmdt()` (detach), `shmctl(IPC_RMID)` (destroy). POSIX uses `shm_open()` and `mmap()`.

## Good and bad

| Advantages | Disadvantages |
|---|---|
| One of the fastest IPC methods: no copying, no system call per access | No built-in synchronization: the programmer must add it |
| After setup, it is used like a normal variable | APIs differ between systems, so access-control code is hard to port |
| Memory-efficient: the data is stored only once | A segment nobody destroys leaks memory |

**Use cases:** IPC, parallel processing, databases (a shared buffer pool), graphics (CPU and GPU buffers) and **distributed shared memory**.

## Remember for exams

- Shared memory is fast because the kernel steps out after setup. It is risky for the same reason.

---

Source: [What is a Shared Memory?](https://www.geeksforgeeks.org/computer-organization-architecture/what-is-a-shared-memory/)

Previous: [3.1 Inter-Process Communication (IPC) and Its Methods](01-ipc-and-its-methods.md) | [Chapter 3 home](README.md) | Next: [3.3 Process Synchronization and Concurrency](03-synchronization-and-concurrency.md)
