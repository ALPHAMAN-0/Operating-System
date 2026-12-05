# 3.17 Readers-Writers Problem

> **In one line:** Many **readers** may read shared data together, but a **writer** needs the data alone (**exclusive** access).

## Simple idea

Think of a class notice board. Everyone can read it at the same time. But while the teacher rewrites a notice, nobody else should read or write it.

## Key points

- Only reading + reading is allowed together. Any pair with a writer (write + write, write + read) is not.
- Variants: **readers preference** (writers may starve), **writers preference** (readers may starve, topic 3.18) and a **fair** version (nobody starves).

## How it works

Readers preference (the first readers-writers problem). `mutex` protects `readcount`, and `wrt` guards the data.

```c
semaphore mutex = 1, wrt = 1;   int readcount = 0;

writer: wait(wrt);  /* ... write ... */  signal(wrt);

reader: wait(mutex);
        if (++readcount == 1) wait(wrt);    /* FIRST reader locks writers out */
        signal(mutex);
        /* ... read (many readers together) ... */
        wait(mutex);
        if (--readcount == 0) signal(wrt);  /* LAST reader lets writers in    */
        signal(mutex);
```

- **Why it works:** a writer needs `wrt`, so it is always alone. The first reader takes `wrt` for the whole group of readers, and the last reader gives it back.
- Weakness: if new readers keep coming, `readcount` never reaches 0, so **writers starve** (no bounded waiting for writers).

## Example

A writer is writing when readers R1, R2 and R3 arrive. R1 takes `mutex`, sets `readcount = 1` and blocks on `wait(wrt)`, still holding `mutex`. R2 and R3 block on `wait(mutex)`. When the writer signals `wrt`, R1 goes on and frees `mutex`. Then R2 and R3 enter, and **all three read together**.

## Remember for exams

- The first reader locks `wrt` and the last reader unlocks it. Readers preference can starve writers.

---

Source: [Readers-Writers Problem](https://www.geeksforgeeks.org/operating-systems/readers-writers-problem-set-1-introduction-and-readers-preference-solution/), [Classical IPC Problems](https://www.geeksforgeeks.org/operating-systems/classical-ipc-problems/)

Previous: [3.16 Classical Problems and Producer-Consumer](16-producer-consumer.md) | [Chapter 3 home](README.md) | Next: [3.18 Readers-Writers: Writers Preference](18-readers-writers-writers-preference.md)
