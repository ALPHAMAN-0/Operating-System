# 4.5 Deadlock Prevention

> **In one line:** **Deadlock prevention** makes one of the four Coffman conditions impossible, so a deadlock can never form.

## Simple idea

One-way streets that never make a loop stop traffic jams before they start. Prevention makes rules like that for resources.

## How it works

| Condition | How to break it | Main cost |
|---|---|---|
| **Eliminate mutual exclusion** | Make resources **shareable** (read-only files); use **spooling** for printers | Many resources are **inherently non-shareable** (printer, mutex) |
| **Eliminate hold and wait** | Get everything at the start, or hold nothing while asking | Low resource use, **starvation**, all needs must be known early |
| **Eliminate no preemption** (allow preemption) | If a request must wait, give back everything; or take the resource from a holder that is itself waiting | Lost work; only for CPU and memory; may cause livelock |
| **Eliminate circular wait** (resource ordering) | Number all resources; ask only in increasing order | Everyone must follow the order |

- **Spooling**: programs write their output to a spool file on disk. One printer daemon prints the files one by one, so nobody waits for the printer itself.
- Hold and wait, way 1: **request everything at the start** (eliminate the wait). Way 2: **release everything before asking again** (eliminate the hold).

## Example

Resource ordering: tape = 1, scanner = 4, disk = 6, plotter = 10. A process holding the scanner (4) may ask for the disk (6) or the plotter (10). To get the tape (1), it must first release the scanner.
Why it works: a circle would need F(R0) < F(R1) < ... < F(R0), and that is **impossible**.

## Remember for exams

- Resource ordering (break circular wait) is the most practical method. Kernels use a fixed lock order, and Linux's lockdep tool checks it.

---

Source: [Deadlock Prevention](https://www.geeksforgeeks.org/operating-systems/deadlock-prevention/)

Previous: [4.4 Methods for Handling Deadlocks and the Ostrich Algorithm](04-methods-for-handling-deadlocks.md) | [Chapter 4 home](README.md) | Next: [4.6 Deadlock Avoidance: Safe State and Safe Sequence](06-deadlock-avoidance-safe-state.md)
