# 4.10 Recovery from Deadlock

> **In one line:** To break a deadlock, the OS kills processes (**process termination**) or takes resources away from them (**resource preemption**, with rollback).

## Simple idea

In a jam on a narrow road, some cars are towed away, or some cars back up so the others can pass.

## Types

1. **Process termination**: killing a process frees all its resources.
   - Abort all deadlocked processes: quick, but much work is lost.
   - **Abort one process at a time** until the cycle is gone: less loss, but detection must run again after each kill.
2. **Resource preemption**: take resources from a **victim** and give them to others.
   - Pick the victim with the lowest cost: priority, time used and left, resources held and needed, interactive or batch.
   - **Rollback**: the victim goes back to an earlier safe state. **Total rollback** restarts it from the beginning. **Partial rollback** goes back only as far as needed, but needs more saved data.
   - Starvation: the same victim may be picked every time. Fix: count its rollbacks in its cost.
3. **Rollback with checkpoints**: the OS saves each process's state (a **checkpoint**) now and then. After a deadlock, a process goes back to a checkpoint from before it got the disputed resource.
4. **Concurrency control** (databases): a transaction is aborted and **rolled back**, its locks are freed, and it restarts later. The data stays correct.

## Good and bad

- Good: the system keeps running, and resources are used freely. Seeing which processes clash helps to improve the design.
- Bad: regular checks cost performance, and the algorithms are complex. Old information can give false alarms or miss a deadlock. Killing or rollback can lose data.

## Remember for exams

- Termination: abort all, or one at a time. Preemption has three issues: victim, rollback, starvation.
- Windows has no automatic recovery: the user ends the stuck program. Databases and some real-time systems recover by themselves, or an operator does it by hand.

---

Source: [Deadlock Detection And Recovery](https://www.geeksforgeeks.org/operating-systems/deadlock-detection-recovery/), [Handling Deadlocks](https://www.geeksforgeeks.org/operating-systems/handling-deadlocks/)

Previous: [4.9 Deadlock Detection Algorithm](09-deadlock-detection-algorithm.md) | [Chapter 4 home](README.md) | Next: [4.11 Deadlock vs Starvation vs Livelock](11-deadlock-starvation-livelock.md)
