# 3.11 Sleep and Wakeup

> **In one line:** **OS-based solutions** let a waiting process **block** (sleep) instead of busy waiting, using `sleep()` and `wakeup()`.

## Simple idea

Do not knock on a busy door every second. Leave your phone number and sit down. The person inside calls you when they leave.

## How it works

- `sleep()`: the caller is blocked and gives up the CPU.
- `wakeup(P)`: process P goes back to the ready queue.
- Example: P2 wants the scanner while P1 uses it. P2 sleeps, and P1 calls `wakeup(P2)` when it is done.
- There is no busy waiting, so the CPU does useful work meanwhile.
- The OS gives three such tools: **sleep/wakeup**, semaphores and monitors.

## Example

The lost wakeup problem, in a producer-consumer with a shared `count`:

| Step | Consumer | Producer | count |
|---|---|---|---|
| 1 | sees `count == 0`, decides to sleep | | 0 |
| 2 | (preempted before `sleep()`) | adds an item, calls `wakeup(consumer)` | 1 |
| 3 | | the consumer is not asleep yet: the wakeup is **lost** | 1 |
| 4 | calls `sleep()` | fills the buffer, then sleeps | N |
| 5 | sleeps forever | sleeps forever | N |

Cause: "test `count`" and "go to sleep" are two separate steps. A one-bit "wakeup waiting" flag helps only for two processes.

## Remember for exams

- Sleep/wakeup removes busy waiting but can lose a wakeup. The **semaphore** fixes it: it counts wakeups and makes "test and sleep" one atomic step.

---

Source: [OS Based Solutions in Process Synchronization](https://www.geeksforgeeks.org/gate/os-based-solutions/)

Previous: [3.10 Hardware Solutions (Test-and-Set, Swap, CAS)](10-hardware-solutions.md) | [Chapter 3 home](README.md) | Next: [3.12 Semaphores](12-semaphores.md)
