# 3.5 The Critical Section Problem and Mutual Exclusion

> **In one line:** A **critical section (CS)** is code that touches shared data; **mutual exclusion** keeps all other processes out while one is inside.

## Simple idea

A cafe has one restroom and one key. Take the key (entry), use the room (critical section), hang the key back (exit), then go back to your coffee (remainder).

## How it works

Structure of a process (it repeats these four parts):

```text
entry section       ask for permission (lock)
critical section    use the shared data
exit section        give the permission back (unlock)
remainder section   all other work
```

The **critical section problem** is to design the entry and exit rules. The three requirements (make **no assumptions** about speeds or the number of CPUs):

1. **Mutual exclusion (ME):** if one process is in its CS, no other process is in its CS.
2. **Progress:** if the CS is free and someone wants it, someone gets in soon. A process that does not want the CS must not block others.
3. **Bounded waiting:** others may go first only a limited number of times. This prevents **starvation**.

## Key points

- To test a solution, look for two processes inside together (ME fails). Then look for a free CS that nobody can enter (progress fails). Then look for a process overtaken forever (bounded waiting fails).
- A good solution is also **correct**, **efficient** and **fair**. **Pure software** solutions may assume only that single reads and writes are atomic.
- **Dijkstra** first studied mutual exclusion (1965). Requirements of a mutual exclusion mechanism add two rules: stay inside only for a finite time, and enter an empty CS at once.
- **Real-world critical sections:** a bank balance, the last free seat, a print queue, a shared document.
- **Critical sections inside the kernel:** a **non-preemptive kernel** never switches a process in kernel mode. So on one CPU it has no such races. A **preemptive kernel** responds faster but needs careful locking.
- **Example:** a shared list is A -> B -> C -> D. T1 deletes B (`A.next = C`) while T2 deletes C (`B.next = D`). The result is A -> C -> D, so C was not deleted. Mutual exclusion lets only one thread change the list at a time.

## Remember for exams

- Every solution needs mutual exclusion, progress and bounded waiting.

---

Source: [Critical Section in Synchronization](https://www.geeksforgeeks.org/operating-systems/critical-section-in-synchronization/), [Mutual Exclusion in Synchronization](https://www.geeksforgeeks.org/operating-systems/mutual-exclusion-in-synchronization/)

Previous: [3.4 Race Condition and TOCTOU](04-race-condition.md) | [Chapter 3 home](README.md) | Next: [3.6 Solutions Overview, Lock Variable and Strict Alternation](06-solutions-and-simple-locks.md)
