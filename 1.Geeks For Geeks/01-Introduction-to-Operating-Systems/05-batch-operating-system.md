# 1.5 Batch Operating System

> **In one line:** A **batch operating system** groups similar jobs into **batches** and runs them one after another, with no user present.

## Simple idea

A laundry shop washes all the white clothes together, then all the coloured ones.
You drop your clothes off and come back later.

## How it works

1. Users prepare a **job** offline (program + data + control cards) and hand it to the operator.
2. The operator puts jobs with the same needs into one batch. This saves setup time.
3. The batches wait in a queue, and the OS chooses the order.
4. A small program that always stays in memory, the **resident monitor**, starts each job.
5. Jobs run one by one with no user help. The results (printouts) come back later.

## Example: turnaround time

```text
Turnaround Time = Completion Time - Submission Time
```

It is the time from handing in a job to getting its result.
Jobs of 30, 10 and 20 minutes all arrive at 9:00 and run in that order. They finish after 30, 40 and 60 minutes: average **43.3 min**.
If the shortest job runs first (10, 20, 30), they finish after 10, 30 and 60 minutes: average **33.3 min**. Order matters.

## Good and bad

| Good | Bad |
|---|---|
| **Good for big repetitive tasks** (payroll, bills); high throughput | The CPU sits idle during I/O (only one job is in memory) |
| Little idle time between jobs; fewer human errors | Long turnaround; no interaction, so one mistake means a long wait |
| **Lower cost**; jobs can run at night when machines are free | One bad or long job delays all the others |

Examples: IBM z/OS, Unisys MCP. Used for payroll, bank statements and bills.

## Remember for exams

- Batch = no interaction, jobs one after another, CPU idle during I/O, long turnaround.

---

Source: [Batch Processing Operating System](https://www.geeksforgeeks.org/operating-systems/batch-processing-operating-system/), [Types of Operating Systems](https://www.geeksforgeeks.org/operating-systems/types-of-operating-systems/), [History of Operating System](https://www.geeksforgeeks.org/operating-systems/evolution-of-operating-system/)

Previous: [1.4 Types of Operating Systems](04-types-of-operating-systems.md) | [Chapter 1 home](README.md) | Next: [1.6 Multiprogramming](06-multiprogramming.md)
