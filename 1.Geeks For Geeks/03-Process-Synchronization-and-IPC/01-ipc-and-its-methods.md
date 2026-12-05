# 3.1 Inter-Process Communication (IPC) and Its Methods

> **In one line:** **Inter-Process Communication (IPC)** is how running processes share data and work together safely.

## Simple idea

Each process works in its own locked room. To work as a team, the rooms need a shared notice board or a postman. IPC gives them both.

## Key points

- **Independent and cooperating processes:** an **independent** process shares nothing, so the same input always gives the same output. A **cooperating** process shares data, so it needs IPC and synchronization.
- Why cooperate: **information sharing**, **computation speed-up**, **modularity** (one process per browser tab) and **convenience**.
- Problems that come with IPC: race conditions, deadlock, starvation, data inconsistency, overhead, security and scalability.
- The two basic IPC models are **shared memory** (fastest; the programmer must synchronize) and **message passing** (the kernel copies each message; safer).

## Types

| Method | In simple words |
|---|---|
| **Shared memory** | one common memory area; fastest, but needs locks (topic 3.2) |
| **Message passing** | `send(m)` and `receive(m)` through the kernel; works across a network too |
| **Anonymous (ordinary) pipe** | one-way byte stream made by `pipe()`; only related processes (parent and child) |
| **Named pipe (FIFO)** | made by `mkfifo`; has a file name, so unrelated processes can use it |
| **Message queue** | the kernel keeps separate messages (with a type or priority) until they are read |
| **Socket** | IP address + port; **TCP** is reliable and in order, **UDP** is faster but may lose data |
| **Signal** | a tiny alert that is only a number, like `SIGINT` (Ctrl+C); `SIGKILL` cannot be caught |
| **Semaphore** | carries no data; it only says who may go (topic 3.12) |
| Other methods | **memory-mapped files**, **futures/promises** (a box for a later result), **middleware** (RPC, brokers) |

## How it works

Message passing needs a **communication link** with three design choices:

- **Naming (direct or indirect communication):** `send(P2, m)` names the other process. `send(MB, m)` uses a shared **mailbox** (port).
- **Synchronization (blocking or non-blocking):** a **blocking (synchronous)** call waits; a **non-blocking (asynchronous)** call returns at once. Blocking send + blocking receive = **rendezvous**.
- **Buffering:** **zero capacity** (the sender always waits), **bounded capacity** (it waits when full) or **unbounded capacity** (it never waits).

## Remember for exams

- Fastest IPC: shared memory. Across machines: sockets. An anonymous pipe needs related processes; a named pipe does not.

---

Source: [Inter Process Communication (IPC)](https://www.geeksforgeeks.org/operating-systems/inter-process-communication-ipc/), [Methods in Inter Process Communication](https://www.geeksforgeeks.org/operating-systems/methods-in-interprocess-communication/), [Concurrency in Operating System](https://www.geeksforgeeks.org/operating-systems/concurrency-in-operating-system/), [Process Synchronization in Operating System](https://www.geeksforgeeks.org/operating-systems/introduction-of-process-synchronization/)

[Chapter 3 home](README.md) | Next: [3.2 Shared Memory](02-shared-memory.md)
