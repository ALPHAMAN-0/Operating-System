# 2.12 Dispatcher vs Scheduler

> **In one line:** The **scheduler** decides which process runs next; the **dispatcher** actually gives the CPU to that process.

## Simple idea

In a football game on the playground, the coach decides which player goes on next (scheduler). The referee at the side line makes the change happen (dispatcher).

## What the dispatcher does

1. **Context switch**: save the old process's state, load the new one's.
2. **Switch to user mode**.
3. **Jump to the right instruction** (the saved PC), so the program restarts where it stopped.

**Dispatch latency** is the time the dispatcher needs to stop one process and start another. It happens on every switch, so it must be tiny.

## Dispatcher vs scheduler

| Point | Scheduler | Dispatcher |
|---|---|---|
| Job | Decides which process runs next | Starts the chosen process on the CPU |
| Kinds | Long-term, medium-term, short-term | Only one |
| Algorithm | FCFS, SJF, RR, Priority ... | None; it carries out the decision |
| Works with | Ready queue (and job and suspended queues) | CPU registers and the chosen process |
| How often | Long-term rarely; short-term on every switch | On every switch |
| Overhead | Time to make the decision | Context-switch time (must be very small) |

## Remember for exams

- The dispatcher acts only on the short-term scheduler's decision.

---

Source: [Dispatcher vs Scheduler in OS](https://www.geeksforgeeks.org/operating-systems/difference-between-dispatcher-and-scheduler/)

Previous: [2.11 Process Schedulers and Scheduling Queues](11-process-schedulers.md) | [Chapter 2 home](README.md) | Next: [2.13 CPU Scheduling Basics](13-cpu-scheduling-basics.md)
