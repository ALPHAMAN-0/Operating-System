# 2.8 Suspended States: the Seven-State Model

> **In one line:** The seven-state model adds two **suspended** states for processes that the OS has moved from memory to disk.

## Simple idea

A classroom is full. The teacher sends a few students who are only waiting to the library. They come back when a desk is free.

## Key points

- I/O is slow, so often every process in memory is blocked. The **medium-term scheduler** (2.11) can then **swap out** (suspend) one to disk to free memory.
- **Blocked/Suspend**: on disk, still waiting for an event. **Ready/Suspend**: on disk, ready to run once brought back.
- The seven states: New, Ready, Running, Blocked, Ready/Suspend, Blocked/Suspend, Exit.
- **Degree of multiprogramming**: the largest number of processes kept in memory at once (for example 40).
- **Preemption**: forcing a running process back to Ready (2.14).

| New transition | When |
|---|---|
| Blocked -> Blocked/Suspend | Memory is needed; a blocked process cannot run anyway |
| Blocked/Suspend -> Ready/Suspend | Its event happens while it is on disk |
| Ready/Suspend -> Ready | It is swapped back in |
| Ready -> Ready/Suspend | Rare: to free a big block of memory |
| Blocked/Suspend -> Blocked | Swapped in early, because it has high priority |
| New -> Ready/Suspend | Memory is full, so a new process starts on disk |
| Running -> Ready/Suspend | A higher-priority suspended process needs the room |

## Remember for exams

- CPU-bound and I/O-bound describe behaviour; they are not states.

---

Source: [States of a Process in Operating Systems](https://www.geeksforgeeks.org/operating-systems/states-of-a-process-in-operating-systems/), [5 State Process Model in Operating System](https://www.geeksforgeeks.org/operating-systems/5-state-process-model-in-operating-system/)

Previous: [2.7 Process States](07-process-states.md) | [Chapter 2 home](README.md) | Next: [2.9 Zombie and Orphan Processes](09-zombie-and-orphan-processes.md)
