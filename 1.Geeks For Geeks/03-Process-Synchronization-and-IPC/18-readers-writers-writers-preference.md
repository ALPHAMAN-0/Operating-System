# 3.18 Readers-Writers: Writers Preference

> **In one line:** In **writers preference**, a waiting writer closes a **gate** so no new reader starts; a **fair** version uses arrival order.

## Simple idea

The teacher hangs a "please wait" sign on the door. Children already reading may finish, but new children wait outside until the teacher has written.

## How it works

`readTry` is the gate: the first waiting writer closes it, and the last writer opens it again. `rqueue` lets only one reader at a time wait at the gate.

```c
int readcount = 0, writecount = 0;
semaphore rmutex = 1, wmutex = 1;  /* protect the two counters         */
semaphore readTry = 1;             /* the gate for new readers         */
semaphore resource = 1;            /* the shared data                  */
semaphore rqueue = 1;              /* one reader at a time at the gate */

reader: wait(rqueue); wait(readTry); wait(rmutex);
        if (++readcount == 1) wait(resource);   /* first reader locks out writers */
        signal(rmutex); signal(readTry); signal(rqueue);
        /* ... read ... */
        wait(rmutex); if (--readcount == 0) signal(resource); signal(rmutex);

writer: wait(wmutex); if (++writecount == 1) wait(readTry); signal(wmutex);   /* close the gate */
        wait(resource);  /* ... write ... */  signal(resource);
        wait(wmutex); if (--writecount == 0) signal(readTry); signal(wmutex); /* open the gate  */
```

- **Why it works:** with no writers, readers flow in together. A writer closes the gate, the readers inside finish, and waiting writers write **one by one** (`resource` keeps each writer alone). Then the gate opens.
- **Pitfall (lock ordering):** do not add one more queue semaphore that readers take before the gate but writers take after it. Each side could then hold what the other needs: **deadlock**. Everyone must take shared semaphores in the same order.
- Limitations: **readers can starve**, there is **less parallelism** (lower throughput), and the code is **more complex**.
- **Fair version:** everyone first passes one FIFO semaphore `order`. A writer does `wait(order); wait(resource); signal(order)`, and a reader takes `order` before `rmutex`. So all are served in arrival order, and nobody starves.
- Real systems offer a **reader-writer lock**, such as `pthread_rwlock_t`.

## Example

R1 is reading. Writer W1 arrives, closes the gate and waits for `resource`. Reader R2 arrives and waits at the gate. R1 finishes and frees `resource`. W1 writes and then opens the gate, so R2 reads. **Order: R1, W1, R2.**

## Remember for exams

- Writers preference: the first writer closes the reader gate, so readers may starve. FIFO order is fair to both.

---

Source: [Readers-Writers Problem | Writers Preference Solution](https://www.geeksforgeeks.org/operating-systems/readers-writers-problem-writers-preference-solution/), [Readers-Writers Problem](https://www.geeksforgeeks.org/operating-systems/readers-writers-problem-set-1-introduction-and-readers-preference-solution/), [Classical IPC Problems](https://www.geeksforgeeks.org/operating-systems/classical-ipc-problems/)

Previous: [3.17 Readers-Writers Problem](17-readers-writers.md) | [Chapter 3 home](README.md) | Next: [3.19 Dining Philosophers Problem](19-dining-philosophers.md)
