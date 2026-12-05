# 1.10 Real-Time Systems and RTOS

> **In one line:** A **real-time system** must answer before a **deadline**; a **Real-Time Operating System (RTOS)** is built to always do that.

## Simple idea

When a car skids, the brake computer must react within milliseconds.
The right answer one second late is a wrong answer.

## Real-time system and RTOS

- Correct means the right result AND on time. An RTOS reacts fast and **predictably** (always within a known time).
- It uses **priority-based preemptive scheduling**: the most urgent task runs at once. Task switches take microseconds.
- It is small, so it fits **embedded systems** (computers inside cars, machines and devices).
- A hard RTOS avoids virtual memory and paging, because a page fault adds a surprise delay.
- **FreeRTOS** is a small, free RTOS for IoT and embedded devices. Others: VxWorks and QNX.
- **Advantages and disadvantages of an RTOS**: it is fast, reliable and small. But it runs only a few tasks, and its scheduling and priorities are hard to get right.

## Hard, firm and soft real-time

| Type | After the deadline | Examples |
|---|---|---|
| **Hard** | Failure; it can even be dangerous | Airbags, pacemakers, anti-lock brakes, flight control |
| **Firm** | The result is useless and is thrown away | Online trading, auctions, reservations |
| **Soft** | The result is still used, at lower quality | Video streaming, games, VoIP, DVD players |

## Reference model and terms

A **reference model** has a **workload model** (the apps), a **resource model** (what they can use) and **algorithms** (how they use it).
A **job** is one unit of work; a task is a set of related jobs. **Processors** are **active resources** (a job needs one).
Memory and locks are **passive** resources. Two resources are **identical** if one can replace the other, otherwise **heterogeneous**.

```text
Response Time     = Finish Time - Release Time
Absolute Deadline = Release Time + Relative Deadline
Tardiness         = max(0, Finish Time - Absolute Deadline)
```

Release time = when the job is ready. Relative deadline = the most time allowed. **Tardiness** = how late it is.

## Example

A job is released at 40 ms, has a relative deadline of 15 ms and needs 9 ms. Absolute deadline = 40 + 15 = **55 ms**.

| Case | Runs | Response | Tardiness | Meaning |
|---|---|---|---|---|
| Starts at once | 40-49 ms | 9 ms | 0 | Deadline **met** |
| Delayed by 10 ms | 50-59 ms | 19 ms | **4 ms** | Hard: failure. Firm: thrown away. Soft: used, lower quality |

## Hard vs soft real-time systems

| Point | Hard | Soft |
|---|---|---|
| Deadline | Must always be met | May be missed now and then |
| A miss means | Disaster (lives, damage) | Lower quality |
| Predictability | Fully predictable, even at peak load | Depends on the load |
| Errors | Fixed at once, often with duplicate parts | Roll back to a checkpoint and redo |
| Cost | High; complex special design | Lower; more flexible |

## Remember for exams

- Hard = a miss is a failure. Firm = a late result is useless. Soft = a late result is still useful.

---

Source: [Real Time Operating System (RTOS)](https://www.geeksforgeeks.org/operating-systems/real-time-operating-system-rtos/), [Real Time Systems](https://www.geeksforgeeks.org/computer-science-fundamentals/real-time-systems/), [Difference Between Hard Real Time and Soft Real Time System](https://www.geeksforgeeks.org/operating-systems/difference-between-hard-real-time-and-soft-real-time-system/), [Types of Operating Systems](https://www.geeksforgeeks.org/operating-systems/types-of-operating-systems/)

Previous: [1.9 Distributed and Network Operating Systems](09-distributed-and-network-os.md) | [Chapter 1 home](README.md) | Next: [1.11 32-bit vs 64-bit Operating Systems](11-32-bit-vs-64-bit-os.md)
