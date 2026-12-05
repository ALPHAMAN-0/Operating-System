# 3.13 Counting and Binary Semaphores, and Mutex vs Semaphore

> **In one line:** A **counting semaphore** guards **n identical instances**, a **binary semaphore** guards one, and a **mutex** is a lock with an owner.

## Simple idea

A car park with 50 spaces uses a counter: a counting semaphore. A single bathroom key is on the hook (1) or not (0): a binary semaphore. A mutex is a room key: only the person who locked the door may unlock it.

## Counting vs binary semaphore

| Point | Binary semaphore | Counting semaphore |
|---|---|---|
| Values | 0 or 1 | 0 to n (negative = waiters, in the blocking version) |
| Used for | **mutual exclusion** on one resource | n copies of a resource (5 printers) |
| Good | simple, low overhead | many instances at once |
| Bad | cannot manage many instances | harder with many resource types |

- A **strong** semaphore has a FIFO queue, so no starvation. A **weak** semaphore has no fixed order. So bounded waiting depends on the queue, not on binary vs counting.
- **Features and limitations:** semaphores give mutual exclusion, ordering and resource counting. But they can suffer priority inversion, deadlock, and starvation (with a non-FIFO queue).
- **Easy to misuse:** `signal` before the CS lets many in. `wait` twice deadlocks. A missing `signal` blocks everyone forever. If P0 runs `wait(S); wait(Q)` and P1 runs `wait(Q); wait(S)`, both can wait forever: **deadlock**.

## Mutex vs semaphore

Both are kernel-supported **synchronization primitives**, with these differences:

| Mutex | Semaphore |
|---|---|
| an object (a lock) | an integer |
| **locking** mechanism: lock and unlock | **signalling** mechanism: wait and signal |
| has an owner: only the locker unlocks | no owner: any thread may signal |
| one thread in the CS at a time | up to n threads (counting type) |
| supports **priority inheritance** (topic 3.15) | usually cannot (no known owner) |

- Example: a producer and a consumer share an 8 KB buffer. One mutex gives the **whole** buffer to one thread at a time. A counting semaphore can split it into four 2 KB slots, so both work at once.
- Mutex: simple, but a missing `unlock` deadlocks, and blocking costs context switches. Semaphore: flexible, but the calls must be placed exactly right.

## Remember for exams

- A common misconception: "a mutex is just a binary semaphore". No: a mutex is for **locking** and has an owner. A semaphore is for **signalling** between threads.

---

Source: [Difference Between Counting and Binary Semaphores](https://www.geeksforgeeks.org/operating-systems/difference-between-counting-and-binary-semaphores/), [Semaphores in Process Synchronization](https://www.geeksforgeeks.org/operating-systems/semaphores-in-process-synchronization/), [Mutex vs Semaphore](https://www.geeksforgeeks.org/operating-systems/mutex-vs-semaphore/)

Previous: [3.12 Semaphores](12-semaphores.md) | [Chapter 3 home](README.md) | Next: [3.14 Monitors](14-monitors.md)
