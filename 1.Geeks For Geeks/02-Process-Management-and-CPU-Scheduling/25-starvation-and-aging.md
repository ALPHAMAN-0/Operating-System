# 2.25 Starvation and Aging

> **In one line:** **Starvation** means a ready process waits forever because others always go first; **aging** fixes it by slowly raising its priority.

## Simple idea

A shop always serves VIP customers first, so an ordinary customer may wait all day. With the rule "every 10 minutes of waiting moves you up one place", the ordinary customer is served too.

## Starvation

- Also called **indefinite blocking**. The process is able to run; it is just never picked.
- It happens with priority scheduling (low priority), SJF and SRTF (long jobs), MLQ (low queues) and MLFQ without aging.
- Cause 1, unfair scheduling: better or shorter processes are always there. Even random picking can keep missing one process.
- Cause 2, limited resources: many processes fight for few resources, and one keeps losing.
- A famous story: when MIT shut down its IBM 7094 in 1973, a low-priority job from 1967 was reportedly still waiting.

```text
| H1 | H2 | H3 | H4 | H5 | H6 | ...   L (priority 9, needs 3) is ready at 0 but never runs
0    2    4    6    8    10   12      a new H (priority 1, needs 2) arrives every 2 units
```

## Aging

- The priority of a process rises the longer it waits, so it finally reaches the top and runs.
- Example: priorities go from 0 (highest) to 50 (lowest). Every 4 seconds of waiting improves the priority by 1. A process at 50 reaches 0 in at most 50 x 4 = **200 seconds**.
- It is used with priority scheduling and RR. MLFQ uses it as a priority boost. HRRN has it built in, because the ratio grows while a process waits.

| Starvation | Deadlock (Chapter 4) |
|---|---|
| One process keeps being skipped while others make progress | A group of processes wait for each other; nobody moves |
| May end if the load drops | Never ends without outside help |
| Fixed by aging | Fixed by prevention, avoidance, or detection and recovery |

## Remember for exams

- Starvation is the problem (the priority never changes, so it keeps losing); aging is the cure (the priority rises until it runs).

---

Source: [Starvation and Aging  in Operating Systems](https://www.geeksforgeeks.org/operating-systems/starvation-and-aging-in-operating-systems/), [Process Scheduling in Operating System](https://www.geeksforgeeks.org/operating-systems/process-schedulers-in-operating-system/)

Previous: [2.24 Comparison of CPU Scheduling Algorithms](24-comparison-of-algorithms.md) | [Chapter 2 home](README.md) | Next: [2.26 Summary and Practice](26-summary-and-practice.md)
