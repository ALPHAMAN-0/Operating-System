# 8.21 Spooling

> **In one line:** **Spooling** (**Simultaneous Peripheral Operations On-Line**) queues jobs for a slow device on the disk, so programs need not wait.

## Simple idea

An office has one printer. People drop their papers into a tray and go back to work, and the printer takes them one by one. That tray is the **spool**.

## How it works

```text
Process A --+
Process B --+--> spooler --> SPOOL on disk (FIFO queue) --> printer
Process C --+                [ job A | job B | job C ]      (one job at a time)
```

- **Output spooling:** output goes into the spool on disk, and the device takes it from there later, in order.
- **Input spooling:** data from a slow input device (long ago, a card reader) is first copied to the fast disk.
- A **spooler** (like the print spooler) gives jobs to the device one at a time, in FIFO order. Unix keeps these queues in `/var/spool`.
- Why it is needed: the CPU does not sit idle, and many users share one device without mixed-up output.

## Good and bad

- **Good:** CPU and I/O work in parallel; programs run at CPU speed; output stays clean and in order.
- **Bad:** **high storage requirement**, **disk traffic overhead** and **storage limits** (a full spool makes new jobs wait).

## Remember for exams

- Spooling overlaps the I/O of one job with the work of **another** job.

---

Source: [Spooling in Operating System](https://www.geeksforgeeks.org/operating-systems/spooling-in-operating-system/), [Spooling in Operating System](https://www.geeksforgeeks.org/operating-systems/what-exactly-spooling-is-all-about/)

Previous: [8.20 Comparison of Disk Scheduling Algorithms](20-comparison-of-disk-scheduling.md) | [Chapter 8 home](README.md) | Next: [8.22 Buffering, and Spooling vs Buffering](22-buffering-and-spooling-vs-buffering.md)
