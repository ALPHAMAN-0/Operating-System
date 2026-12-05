# 3.22 Summary and Practice

## Quick summary

- **IPC** lets processes share data: **shared memory** (fastest) or **message passing** (safer; works across networks).
- Message links differ in naming (direct or mailbox), blocking (blocking send + receive = rendezvous) and buffering (zero, bounded, unbounded).
- Other IPC methods: pipes (anonymous for related processes, named FIFO for unrelated ones), message queues, sockets and signals.
- A **race condition** makes the result depend on timing; `count++` is not atomic. TOCTOU is a security race between a check and a use.
- A **critical section** solution needs mutual exclusion, progress and bounded waiting.
- The lock variable fails mutual exclusion. Strict alternation fails progress.
- **Peterson** and **Dekker** (2 processes) and **Bakery** (n processes) are correct, but they busy-wait.
- Test-and-Set, Swap and CAS give no bounded waiting unless a `waiting[]` array hands the CS on.
- Sleep/wakeup can lose a wakeup; a **semaphore** counts wakeups. `wait` = P = down, `signal` = V = up.
- A **mutex** has an owner; a **semaphore** has none. A **monitor** locks automatically, and its `signal` is lost if nobody waits.
- **Priority inversion:** H waits for L while M runs. Fix it with priority inheritance or a priority ceiling.
- Producer-consumer: `mutex = 1, empty = N, full = 0`; wait on the counting semaphore first.
- Readers-writers: readers preference starves writers, writers preference starves readers, and FIFO order is fair.
- Dining philosophers: the naive version deadlocks. Fixes: `room = n - 1`, resource ordering, a monitor, Chandy-Misra.
- Sleeping barber: semaphores `customers`, `barber`, `mutex` and a `waiting` counter.

## Formulas

Formulas and numbers to remember:

```text
final semaphore value = initial value - (number of waits) + (number of signals)
    (all operations finished; in the blocking version, a value of -k = k processes blocked)
yield saving = (time slice - cost of one test) / time slice
Bakery ticket: number[i] = 1 + max(number[0..n-1])
Bakery order:  (t1, id1) < (t2, id2) when t1 < t2, or t1 == t2 and id1 < id2   (t = ticket)
producer-consumer: empty + full = N                         (N = buffer slots)
dining philosophers: at most floor(n / 2) eat at once; room = n - 1   (n = philosophers)
longest wait: Peterson = 1 entry of the other; TSL + waiting[] = n - 1 turns
```

## Practice questions

1. Which requirement does strict alternation break? Which does the lock variable break?
   **Answer:** Strict alternation breaks **progress**. The lock variable breaks **mutual exclusion** (and bounded waiting).
2. A counting semaphore starts at 7. Then 20 `wait` and 15 `signal` operations finish. What is its value?
   **Answer:** 7 - 20 + 15 = **2**.
3. A semaphore starts at 2. Six processes call `wait`, then one process calls `signal`. What is the value, and how many are blocked?
   **Answer:** 2 - 6 = -4, then the signal makes it **-3**. So **3** processes are still blocked.
4. In producer-consumer, the consumer calls `wait(mutex)` before `wait(full)`. What can happen?
   **Answer:** **Deadlock.** With an empty buffer, the consumer sleeps while holding `mutex`, so the producer can never add an item.
5. Bakery: P0 to P4 hold `number = [3, 0, 5, 3, 2]`. In which order do they enter?
   **Answer:** **P4, P0, P3, P2** (P1 is not competing). If P4 comes back at once, it takes 1 + 5 = **6**.
6. Seven philosophers sit at the table. How many can eat at once, and what is `room`?
   **Answer:** floor(7 / 2) = **3**, and `room = 6`.
7. L arrives at t = 0 and locks R for its whole 4-unit job. H arrives at t = 1 (needs R, then 3 units). M arrives at t = 2 (5 units, no R). When does H finish?
   **Answer:** Without inheritance at **t = 12** (L 0-2, M 2-7, L 7-9, H 9-12). With inheritance at **t = 7** (L 0-4, H 4-7).
8. Pick an IPC method. (a) Unrelated processes need a one-way stream. (b) A client talks to a server on another computer. (c) Big video frames move on one machine.
   **Answer:** (a) a **named pipe (FIFO)**; (b) a **socket** (TCP); (c) **shared memory** plus a semaphore.

---

Source: [Operating System Tutorial](https://www.geeksforgeeks.org/operating-systems/operating-systems/)

Previous: [3.21 Sleeping Barber Problem](21-sleeping-barber.md) | [Chapter 3 home](README.md) | Next chapter: [Chapter 4: Deadlocks](../04-Deadlocks/README.md)
