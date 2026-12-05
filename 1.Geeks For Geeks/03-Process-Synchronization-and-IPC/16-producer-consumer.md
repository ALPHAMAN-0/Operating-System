# 3.16 Classical Problems and Producer-Consumer

> **In one line:** In the first classical problem, **producers** put items into a shared buffer of N slots and **consumers** take them out.

## Simple idea

A baker puts loaves on a belt with room for 5, and a packer takes them off. The baker stops when the belt is full. The packer waits when it is empty.

## Key points

Four **classical synchronization (IPC) problems** are used to test every new tool:

- **Producer-consumer (bounded buffer):** data passes through a fixed-size buffer. Danger: overflow, underflow, or two processes in the buffer at once.
- **Readers-writers** (topic 3.17): a shared file. Many readers may read together, but a writer must be alone.
- **Dining philosophers** (topic 3.19): each process needs several resources. Danger: deadlock and starvation.
- **Sleeping barber** (topic 3.21): a server with a small waiting room. Danger: lost wakeups.

## How it works

`mutex = 1` locks the buffer, `empty = N` counts free slots, and `full = 0` counts filled slots. Both sides repeat forever.

```c
semaphore mutex = 1, empty = N, full = 0;

producer:  x = produce_item();
           wait(empty);  wait(mutex);       /* a free slot? then lock */
           buffer[in] = x;  in = (in + 1) % N;
           signal(mutex);  signal(full);    /* unlock; one more item  */

consumer:  wait(full);  wait(mutex);        /* an item? then lock     */
           x = buffer[out];  out = (out + 1) % N;
           signal(mutex);  signal(empty);   /* unlock; one more slot  */
           consume_item(x);
```

- **Why it works:** `empty` stops producers when no slot is free. `full` stops consumers when there is no item. `mutex` keeps `buffer`, `in` and `out` safe. So `empty + full = N`, for any number of producers and consumers.
- **Pitfall:** wait on the counting semaphore first, then on `mutex`. If the producer locks `mutex` first while the buffer is full, it sleeps holding the lock. The consumer can never get in: **deadlock**.
- Thread libraries use a mutex, a `count` and two condition variables (`notFull`, `notEmpty`). Each side waits in a `while` loop.

## Example

Worked trace (N = 3):

| Operation | empty | full | Note |
|---|---|---|---|
| start | 3 | 0 | |
| produce items 1 and 2 | 1 | 2 | |
| consume item 1 | 2 | 1 | |
| produce items 3 and 4 | 0 | 3 | buffer full |
| try to produce item 5 | 0 | 3 | `wait(empty)` blocks the producer |
| consume item 2 | 1, then 0 | 2, then 3 | the producer wakes and adds item 5 |

**Final: empty = 0 and full = 3, with items 3, 4 and 5 in the buffer.**

## Remember for exams

- `mutex = 1, empty = N, full = 0`. Always call `wait(empty)` before `wait(mutex)`.

---

Source: [Classical IPC Problems](https://www.geeksforgeeks.org/operating-systems/classical-ipc-problems/), [Producer Consumer Solution using Semaphores](https://www.geeksforgeeks.org/operating-systems/producer-consumer-problem-using-semaphores-set-1/), [Inter Process Communication (IPC)](https://www.geeksforgeeks.org/operating-systems/inter-process-communication-ipc/)

Previous: [3.15 Priority Inversion](15-priority-inversion.md) | [Chapter 3 home](README.md) | Next: [3.17 Readers-Writers Problem](17-readers-writers.md)
