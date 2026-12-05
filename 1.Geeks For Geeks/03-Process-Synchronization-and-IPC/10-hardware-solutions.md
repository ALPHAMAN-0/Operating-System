# 3.10 Hardware Solutions (Test-and-Set, Swap, CAS)

> **In one line:** The CPU offers **atomic** instructions that test and change a memory word in one unbreakable step.

## Simple idea

A metro turnstile checks your ticket and turns in one motion. Two people can never pass on one turn.

## How it works

```c
bool test_and_set(bool *t) {      /* ONE atomic instruction (TSL)     */
    bool old = *t;  *t = true;  return old;
}
void swap(bool *a, bool *b) {     /* atomic exchange                  */
    bool tmp = *a;  *a = *b;  *b = tmp;
}

while (test_and_set(&lock)) ;     /* TSL lock: spin while it was busy */
/* critical section */
lock = false;

key = true;                       /* Swap lock; key is local          */
while (key) swap(&lock, &key);    /* key gets the old value of lock   */
/* critical section */
lock = false;
```

- **Test-and-Set (TSL):** returns the old value and leaves `true`. Only one process gets `false`, so only one enters.
- **Swap (exchange):** if `lock` was false, `key` becomes false and the process enters.
- **Compare-and-Swap (CAS):** `CAS(&x, expected, new)` writes `new` only if `x` still equals `expected`, and returns the old value. It allows **lock-free** code: a safe `count++` retries `CAS(&count, old, old + 1)` until it works.
- All three give mutual exclusion and progress, but **not** bounded waiting: one unlucky process can starve.
- **Adding bounded waiting:** keep an array `waiting[n]`. On exit, Pi looks at i+1, i+2, ... in a circle. It **hands the CS directly** to the first waiting process (the lock stays busy), or unlocks if nobody waits. So each process waits at most **n - 1** turns.

## Example

`lock = false`. P0 runs TSL: it gets **false** and enters (lock is now true). P1 runs TSL: it gets **true** and spins. P0 leaves and sets `lock = false`. P1's next TSL gets false, so P1 enters.

## Key points

- A **spinlock** is a lock built on TSL or CAS that spins (busy waits). It is fast for short waits (no context switch), so kernels use it on multiprocessors.
- Spinlocks waste CPU on long waits and are not fair. On one CPU, spinning is useless, because the lock holder cannot run. With priority scheduling, a high-priority spinner can even block a low-priority holder forever.

## Remember for exams

- TSL, Swap and CAS: mutual exclusion yes, progress yes, bounded waiting no (unless `waiting[]` is added).

---

Source: [Hardware Based Solutions in Process Synchronization](https://www.geeksforgeeks.org/operating-systems/hardware-based-solutions/), [Solutions to Process Synchronization Problems](https://www.geeksforgeeks.org/operating-systems/solutions-to-critical-section-problem/)

Previous: [3.9 Bakery Algorithm](09-bakery-algorithm.md) | [Chapter 3 home](README.md) | Next: [3.11 Sleep and Wakeup](11-sleep-and-wakeup.md)
