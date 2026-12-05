# 3.6 Solutions Overview, Lock Variable and Strict Alternation

> **In one line:** Solutions grew step by step (disable interrupts, then locks, then OS tools), and the two simplest locks fail.

## Simple idea

First people held the bathroom door shut. Then they built a lock. Then they added a bench, so you can rest instead of knocking again and again. A home-made "free/busy" sign is not enough: two people can read "free" at the same moment.

## How it works

- **Disabling interrupts:** no timer interrupt means no switch inside the CS. It works only on a **uniprocessor** (one CPU). Only the kernel uses it, for a few instructions.
- **Locks:** **acquire** the lock before the CS and **release** it after.
  - **Software locks** (Peterson, Dekker, Bakery) use only shared variables. They **busy wait** (loop and check) and need **memory fences** on modern CPUs.
  - **Hardware locks** use **atomic** (indivisible) CPU instructions, such as Test-and-Set and CAS. They work on many CPUs but still busy-wait.
  - **Mutex:** if the lock is taken, the caller is **blocked and put to sleep**, so no CPU time is wasted.
- **OS tools:** **semaphores and monitors** block instead of spinning, and they can wait for a condition.

Comparison of the approaches to implementing mutual exclusion:

| Approach | Busy waiting? | Many CPUs? | Main weakness |
|---|---|---|---|
| Disable interrupts | no | no | unsafe for user code |
| Software locks | yes | only with memory fences | complex, mostly 2 processes |
| Hardware locks, spinlocks | yes | yes | wastes CPU, unfair |
| Mutex | no | yes | context-switch cost |
| Semaphores, monitors | no | yes | easy to misuse; need OS or language support |

## Simple software locks that fail

- **Lock variable** (any number of processes): wait while `lock == 1`, then set `lock = 1` and enter. On exit, set `lock = 0`.
- **Strict alternation (turn variable)**, for 2 processes: P0 waits while `turn != 0`. After its CS it sets `turn = 1`, so P1 goes next.
- In strict alternation, **mutual exclusion: yes**, because `turn` has one value at a time. **Bounded waiting: yes**, because each waits for at most one turn.
- **Progress: no.** If P1 stays in its remainder section, P0 cannot enter again, although the CS is free. It also forces **lockstep synchronization**: the fast process always waits for the slow one.

## Example

Why the lock variable fails: checking and setting are two separate steps.

| Step | P0 | P1 | lock |
|---|---|---|---|
| 1 | sees `lock == 0` | | 0 |
| 2 | (preempted) | sees `lock == 0`, sets 1, **enters CS** | 1 |
| 3 | sets `lock = 1`, **enters CS** | | 1 |

Both are inside, so mutual exclusion fails. Bounded waiting also fails, but progress holds.

## Remember for exams

- Summary of the simple attempts: the lock variable fails mutual exclusion, and strict alternation fails progress.

---

Source: [Solutions to Process Synchronization Problems](https://www.geeksforgeeks.org/operating-systems/solutions-to-critical-section-problem/), [Software Based Solutions in Process Synchronization](https://www.geeksforgeeks.org/gate/software-based-solutions/)

Previous: [3.5 The Critical Section Problem and Mutual Exclusion](05-critical-section-and-mutual-exclusion.md) | [Chapter 3 home](README.md) | Next: [3.7 Peterson's Algorithm](07-petersons-algorithm.md)
