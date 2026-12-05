# 3.12 Semaphores

> **In one line:** A **semaphore** (Dijkstra, 1965) is an integer changed only by two atomic operations, `wait()` and `signal()`.

## Simple idea

A library has 3 study rooms and a bowl with 3 tokens. Take a token to use a room; if the bowl is empty, sit on the bench. When you leave, you return the token, and the next person on the bench gets it.

## How it works

- **`wait(S)`** = **P(S)** (Dutch *proberen*, "to test") = **down(S)**: decrease S; if nothing is free, wait.
- **`signal(S)`** = **V(S)** (Dutch *verhogen*, "to increase") = **up(S)**: increase S and wake one waiter.
- **Definition 1: busy-waiting semaphore** (a spinlock semaphore): `wait` loops `while (S <= 0);` and then does `S--`, as one atomic action.
- **Definition 2: blocking semaphore** (no busy waiting): a waiter sleeps in a queue.

```c
void wait(semaphore *S) {
    S->value--;
    if (S->value < 0) { add this process to S->list; block(); }
}
void signal(semaphore *S) {
    S->value++;
    if (S->value <= 0) { remove a process P from S->list; wakeup(P); }
}
```

- Value > 0: that many permits are free. Value = 0: none free, nobody waits. Value < 0: |value| processes are blocked.
- `wait` and `signal` are made atomic by disabling interrupts (one CPU) or by a spinlock (many CPUs). So busy waiting stays only in these few lines.
- **Why it works** (S = 1): the first `wait` makes S = 0 and enters. Later callers make S negative and sleep, so only one is inside. Each `signal` lets exactly one sleeper in. With a FIFO queue, nobody waits forever.
- Three uses of semaphores: start at 1 for **mutual exclusion**, at n to **count** n identical resources, and at 0 for **ordering**. For ordering, P1 runs `S1; signal(done)` and P2 runs `wait(done); S2`, so S1 comes first.

## Example

There are 3 scanners, so S = 3. Five processes A to E call `wait`, then A and B signal.

| Operation | S | Queue |
|---|---|---|
| A, B, C wait | 2, 1, 0 | - |
| D, E wait | -1, -2 | D, E |
| A signals | -1 | E (D gets A's scanner) |
| B signals | 0 | - (E gets B's scanner) |

```text
final value = initial value - (number of waits) + (number of signals)   (after all operations finish)
```

## Remember for exams

- Start value 1 = mutual exclusion, n = n resources, 0 = ordering.

---

Source: [Semaphores in Process Synchronization](https://www.geeksforgeeks.org/operating-systems/semaphores-in-process-synchronization/), [OS Based Solutions in Process Synchronization](https://www.geeksforgeeks.org/gate/os-based-solutions/)

Previous: [3.11 Sleep and Wakeup](11-sleep-and-wakeup.md) | [Chapter 3 home](README.md) | Next: [3.13 Counting and Binary Semaphores, and Mutex vs Semaphore](13-semaphore-types-and-mutex.md)
