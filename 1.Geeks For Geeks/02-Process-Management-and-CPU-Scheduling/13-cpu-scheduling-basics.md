# 2.13 CPU Scheduling Basics

> **In one line:** **CPU scheduling** decides which process in the ready queue gets the CPU next.

## Simple idea

A shop has one cashier and a line of customers. CPU scheduling is the cashier's rule for who goes next. The times below show how well the customers are treated.

## Key points

- **CPU-I/O burst cycle**: a process switches between **CPU bursts** (computing) and I/O bursts (waiting for I/O). It ends with a CPU burst.
- The scheduler runs when a process: (1) goes Running -> Waiting, (2) goes Running -> Ready, (3) goes Waiting -> Ready, or (4) terminates.
- Scheduling only in cases 1 and 4 is **non-preemptive**. Also in cases 2 and 3, it is **preemptive** (2.14).

## Terms and formulas

```text
AT  = arrival time: when the process enters the ready queue
BT  = burst time (service time): the CPU time it needs
CT  = completion time: when it finishes
TAT = CT - AT          turnaround time: from arrival to completion
WT  = TAT - BT         waiting time in the ready queue (if it does I/O: TAT - BT - I/O time)
RT  = first run - AT   response time: from arrival to its first turn on the CPU
Average = sum / number of processes;   Throughput = processes completed / total time
CPU utilisation = busy time / total time x 100 %;   non-preemptive, one burst each: RT = WT
```

## Scheduling criteria

- Maximise **CPU utilisation** (real systems: about 40 % to 90 %) and **throughput** (long processes lower it).
- Minimise turnaround, waiting and response time. Response time matters most for interactive users.
- Be fair: no process should starve.

## How to solve a numerical

1. Draw a **Gantt chart** (a timeline of who runs when). Re-decide at every arrival, completion or end of a time slice.
2. Read each CT from the chart. Then TAT = CT - AT and WT = TAT - BT.
3. Average each column. Ties: earlier arrival first, then the smaller process number.

## Remember for exams

- An algorithm cannot change burst or I/O time; it only changes how long a process **waits in the ready queue**.

---

Source: [CPU Scheduling in Operating Systems](https://www.geeksforgeeks.org/operating-systems/cpu-scheduling-in-operating-systems/)

Previous: [2.12 Dispatcher vs Scheduler](12-dispatcher-vs-scheduler.md) | [Chapter 2 home](README.md) | Next: [2.14 Preemptive vs Non-Preemptive Scheduling](14-preemptive-vs-non-preemptive.md)
