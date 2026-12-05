# 10.3 Formula Sheet: Scheduling, Synchronization and Deadlocks

Before you calculate, change all values to the same unit. Write the formula first: examiners give marks for the method.

## Powers of Two and Units

```text
2^10 = 1,024 = 1 K     2^20 = 1 M     2^30 = 1 G     2^40 = 1 T     2^50 = 1 P
1 byte = 8 bits                      (a 4-byte entry = 32 bits)
1 s = 1,000 ms = 10^6 us = 10^9 ns
Bits needed to number N items = log2(N)   (round up if N is not a power of two)
```

- K, M, G, T, P are binary units, used for memory sizes. ms = millisecond, us = microsecond, ns = nanosecond.

## CPU Scheduling ([Chapter 2](../02-Process-Management-and-CPU-Scheduling/README.md))

```text
TAT = CT - AT
WT  = TAT - BT
RT  = FR - AT
Average X = (X1 + X2 + ... + Xn) / n
Throughput = n / L
CPU utilization = busy time / total time × 100%
Response ratio (HRRN) = (W + S) / S = 1 + W / S
Next burst guess: T(n+1) = a × t(n) + (1 - a) × T(n)
Longest wait for the first response in RR = (n - 1) × q
RR useful fraction = q / (q + s)
CPU utilization with n processes in memory = 1 - p^n
```

- AT = arrival time; BT = burst time (CPU time needed); CT = completion time; FR = first time on the CPU.
- TAT = turnaround time (all the time spent in the system); RT = response time. WT = time spent waiting in the ready queue (if the process also does I/O, subtract the I/O time too).
- X = the TAT, WT or RT of each process; n = number of processes. Throughput: n = processes finished; L = length of the schedule (last finish minus first arrival). Busy time = time spent running processes. Total time also counts idle time and context-switch time.
- HRRN: W = time waited so far; S = burst (service) time. Run the process with the largest ratio.
- Exponential averaging: T(n+1) = the next guess; t(n) = the real length of the last burst; T(n) = the last guess. The weight a is between 0 and 1: a = 0 ignores recent history; a = 1 trusts only the last burst.
- RR: n = processes in the ready queue; q = time quantum; s = context-switch time. If every switch costs s, add (n - 1) × s to the longest wait.
- 1 - p^n: p = the part of its time a process waits for I/O; n = processes in memory (degree of multiprogramming).

## Processes and Synchronization ([Chapters 2](../02-Process-Management-and-CPU-Scheduling/README.md) and [3](../03-Process-Synchronization-and-IPC/README.md))

```text
Total processes after n fork() calls = 2^n
Child processes created = 2^n - 1
S(final) = S(initial) - (number of P) + (number of V)
Blocked processes = -S          (when S is negative)
S(initial) = k
```

- n = `fork()` calls run one after another by every process, with no conditions around them. The original parent is not counted as a child.
- S = semaphore value; P = wait (takes 1 away); V = signal (adds 1). The -S rule is for a blocking (queue-based) counting semaphore.
- k = number of identical copies of the resource. A binary semaphore used as a lock starts at 1; one used only for signalling (ordering) starts at 0.

## Deadlocks ([Chapter 4](../04-Deadlocks/README.md))

```text
Need[i][j] = Max[i][j] - Allocation[i][j]
Available[j] = Total[j] - (sum of Allocation[i][j] over all i)
Pi can finish if Need[i] <= Work;  then Work = Work + Allocation[i]
Grant a request only if Request[i] <= Need[i] and Request[i] <= Available
      and the new state is safe
No deadlock if R >= P × (N - 1) + 1
Needs differ:  R >= (N1 - 1) + (N2 - 1) + ... + (NP - 1) + 1
      (the same as N1 + N2 + ... + NP < R + P)
Pmax = floor((R - 1) / (N - 1))
Banker's safety check cost = O(m × n^2)
```

- i = process number; j = resource type. Max = the declared maximum; Allocation = what Pi holds now; Need = what Pi may still ask for.
- Total = all copies of resource type j in the system. Request[i] = the vector Pi asks for now.
- Work = the free resources during the safety check; it starts equal to Available. Compare Need[i] <= Work for every type j.
- R = copies of one resource type; P = processes; N = the maximum need of each process; Ni = the maximum need of process i.
- Pmax = the largest number of processes (each needing N) that can share R copies with no deadlock. m = resource types; n = processes.

---

Source: [Last Minute Notes – Operating Systems](https://www.geeksforgeeks.org/operating-systems/last-minute-notes-operating-systems/), [CPU Scheduling in Operating Systems](https://www.geeksforgeeks.org/operating-systems/cpu-scheduling-in-operating-systems/), [Highest Response Ratio Next (HRRN) CPU Scheduling](https://www.geeksforgeeks.org/operating-systems/highest-response-ratio-next-hrrn-cpu-scheduling/), [Shortest Job First or SJF CPU Scheduling](https://www.geeksforgeeks.org/operating-systems/shortest-job-first-or-sjf-cpu-scheduling/), [Banker's Algorithm](https://www.geeksforgeeks.org/operating-systems/bankers-algorithm-in-operating-system-2/), [Program for Deadlock Free Condition in Operating System](https://www.geeksforgeeks.org/operating-systems/program-for-deadlock-free-condition-in-operating-system/)

Previous: [10.2 Last-Minute Notes: Chapters 5-9](02-last-minute-notes-chapters-5-to-9.md) | [Chapter 10 home](README.md) | Next: [10.4 Formula Sheet: Memory, Disks and Files](04-formula-sheet-memory-disks-and-files.md)
