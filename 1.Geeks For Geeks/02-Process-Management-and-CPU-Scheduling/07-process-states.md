# 2.7 Process States

> **In one line:** During its life a process moves between **states**: New, Ready, Running, Blocked (Waiting) and Exit.

## Simple idea

A patient at a clinic registers (New), sits in the waiting room (Ready) and sees the doctor (Running). Then the patient waits for a blood test (Blocked) and goes home (Exit).

## Two-state model

A process is **Running** or **Not Running** (waiting in one queue). The **CPU scheduler** picks the next one, and the **dispatcher** puts it on the CPU. Weak point: one queue mixes processes that can run with ones waiting for I/O.

## Five-state model

**Ready and Blocked** split "Not Running", so the scheduler only looks at processes that can run.

| State | Meaning |
|---|---|
| New | Just created (PCB made), not yet admitted into memory |
| Ready | In memory, waiting for the CPU |
| Running | On the CPU (one process per CPU) |
| Blocked / Waiting | Waiting for an event: I/O, a resource, a message |
| Exit / Terminated | Finished or killed; its resources are released |

```text
        admit          dispatch            release
  New --------> Ready ---------> Running ---------> Exit
                  ^  <------------  |
                  |  timeout or     | waits for I/O or an event
                  |  preempted      v
                  +--- event ---- Blocked
```

- Running -> Ready: the time slice ends, a higher-priority process arrives, or it gives up the CPU.
- Ready -> Exit and Blocked -> Exit: it is killed while waiting.
- Impossible: **Blocked -> Running** (it must become Ready first), **Ready -> Blocked** (only a running process can ask for something) and **New -> Running**.
- Weak point: if all processes in memory are blocked, the CPU idles while memory is full. Suspension (2.8) fixes this.

## Remember for exams

- A process visits Ready, Running and Blocked many times, but New and Exit only once.

---

Source: [States of a Process in Operating Systems](https://www.geeksforgeeks.org/operating-systems/states-of-a-process-in-operating-systems/), [5 State Process Model in Operating System](https://www.geeksforgeeks.org/operating-systems/5-state-process-model-in-operating-system/)

Previous: [2.6 Process Creation and Termination](06-process-creation-and-termination.md) | [Chapter 2 home](README.md) | Next: [2.8 Suspended States: the Seven-State Model](08-seven-state-model.md)
