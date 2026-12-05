# 2.14 Preemptive vs Non-Preemptive Scheduling

> **In one line:** In **preemptive** scheduling the OS can take the CPU from a running process; in **non-preemptive** scheduling it cannot.

## Simple idea

Non-preemptive is like a slide: whoever is on it goes all the way down. Preemptive is like a shared toy with a parent nearby who can say "your turn is over".

## Example

P1 arrives at 0 and needs 5 (low priority). P2 arrives at 2 and needs 2 (high priority).

```text
Non-preemptive: | P1 0-5 | P2 5-7 |            P2 waits 3
Preemptive:     | P1 0-2 | P2 2-4 | P1 4-7 |   P2 waits 0; P1 ends at 7, not 5
```

## Preemptive vs non-preemptive

| Point | Preemptive | Non-preemptive |
|---|---|---|
| CPU is held | For a limited time; can be taken back | Until the process ends or blocks |
| Overhead | Higher (many context switches) | Minimal |
| Average response time | Lower | Higher |
| Starvation risk | Low-priority processes may starve | Short jobs wait behind long ones |
| Shared-data risk | Higher: it can stop mid-update (Chapter 3) | Lower |
| Examples | RR, SRTF, preemptive Priority, MLFQ | FCFS, SJF (SJN), non-preemptive Priority, HRRN |
| Also called | **Time sharing**, multitasking | Cooperative scheduling |

- Preemptive: no process can hog the CPU; Windows, Linux and macOS use it; it is harder to build.
- Non-preemptive: simple and cheap (Windows 3.x, classic Mac OS), but a stuck process can hold the CPU.
- In both, a process that starts I/O leaves the CPU. The CPU idles only if no process is ready.

## Remember for exams

- The only question: can the OS take the CPU from a process that still wants it?

---

Source: [Preemptive and Non-Preemptive Scheduling](https://www.geeksforgeeks.org/operating-systems/preemptive-and-non-preemptive-scheduling/), [CPU Scheduling in Operating Systems](https://www.geeksforgeeks.org/operating-systems/cpu-scheduling-in-operating-systems/), [States of a Process in Operating Systems](https://www.geeksforgeeks.org/operating-systems/states-of-a-process-in-operating-systems/)

Previous: [2.13 CPU Scheduling Basics](13-cpu-scheduling-basics.md) | [Chapter 2 home](README.md) | Next: [2.15 First Come First Serve (FCFS)](15-fcfs.md)
