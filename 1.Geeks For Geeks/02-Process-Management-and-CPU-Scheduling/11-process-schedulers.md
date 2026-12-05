# 2.11 Process Schedulers and Scheduling Queues

> **In one line:** **Schedulers** pick processes: long-term admits jobs, short-term picks the next to run, medium-term swaps.

## Simple idea

Think of a school. The admissions office decides how many new students join (long-term). The timetable decides which class uses the hall now (short-term). Some students take a short leave and come back (medium-term).

## Scheduling queues

**Process scheduling** means taking a process off the CPU and choosing the next one by a rule. Processes move between **scheduling queues**:

- **Job queue (job pool)**: new jobs on disk, waiting to be admitted.
- **Ready queue**: processes in memory, ready for the CPU (a linked list of PCBs).
- **Device (I/O) queues and wait queues**: processes waiting for a device or an event.

```text
job pool --long-term--> ready queue --short-term + dispatcher--> CPU --> exit
                         ^  ^  ^                                  |
                         |  |  +------ time slice expired --------+
                         |  +-- I/O done ---- I/O queue <-- I/O request
                         +----- event ------- wait queue <-- wait for an event
```

## The three schedulers

| Point | Long-term | Short-term | Medium-term |
|---|---|---|---|
| Other name | **Job scheduler** | **CPU scheduler** | Swapper |
| State change | New -> Ready | Ready -> Running | Ready/Blocked <-> Suspended |
| How often | Least often; can be slow | Most often (every few ms); must be very fast | In between |
| Degree of multiprogramming | Sets it | Hardly affects it | Lowers it by swapping out |
| In time-sharing systems | Minimal or absent | Always present | Often present |

- **Long-term scheduler**: it **controls the degree of multiprogramming** and wants a good mix of CPU-bound and I/O-bound jobs. All I/O-bound: the CPU idles. All CPU-bound: the devices idle. It is mainly for **batch systems**. Limits: slow to react, may misjudge resource needs.
- **Short-term scheduler**: picks from the ready queue (FCFS, SJF, Priority, RR). It also does **preempting**, **context switching**, **aging**, **load balancing** across cores and **power management**. Taking 1 ms per 20 ms of work wastes 1 / 21 = 4.8 % of the CPU.
- **Medium-term scheduler**: does **swapping**, mostly of **blocked or waiting** processes, so it **reduces the degree of multiprogramming**. It shares memory and CPU fairly. Limit: swapping costs disk time, so it is bad for strict real-time tasks.

## Remember for exams

- Long-term = admits jobs; short-term = picks the next process; medium-term = swaps out and in.

---

Source: [Process Scheduling in Operating System](https://www.geeksforgeeks.org/operating-systems/process-schedulers-in-operating-system/), [Long Term Scheduler in Operating System](https://www.geeksforgeeks.org/operating-systems/long-term-scheduler-in-operating-system/), [Short Term Scheduler in Operating System](https://www.geeksforgeeks.org/operating-systems/short-term-scheduler-in-operating-system/), [Medium Term Scheduler in Operating System](https://www.geeksforgeeks.org/operating-systems/medium-term-scheduler-in-operating-system/), [States of a Process in Operating Systems](https://www.geeksforgeeks.org/operating-systems/states-of-a-process-in-operating-systems/)

Previous: [2.10 Context Switching](10-context-switching.md) | [Chapter 2 home](README.md) | Next: [2.12 Dispatcher vs Scheduler](12-dispatcher-vs-scheduler.md)
