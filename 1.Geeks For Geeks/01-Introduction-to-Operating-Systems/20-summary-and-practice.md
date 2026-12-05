# 1.20 Summary and Practice

## Quick summary

- An **OS** sits between users (and their apps) and the hardware. It is a resource manager, an extended machine and a control program.
- Main functions: process, memory, file and device management, plus protection and security.
- History: no OS, batch (1956), multiprogramming and time-sharing (1960s), Unix and PCs, GUIs, Linux, mobile and cloud, AI.
- **Batch**: jobs run one after another with no user. **Multiprogramming**: the CPU switches when a job waits for I/O.
- **Multitasking** and **time-sharing** give short time slices; time-sharing serves many users at once.
- **Multiprocessing**: many CPUs. SMP = all CPUs equal; AMP = master and slaves. Tightly coupled = shared memory; loosely coupled = messages.
- **Distributed OS**: many computers look like one. **Network OS**: a server shares its resources.
- **Real-time**: hard (a miss is a failure), firm (late = useless), soft (late = lower quality).
- **32-bit OS**: 4 GB limit. **64-bit OS**: far more RAM, but it needs a 64-bit CPU.
- **Kernel**: runs in kernel mode (mode bit 0); apps run in user mode (1). Types: monolithic, micro, hybrid, exo, nano.
- **Shell**: the command interpreter (Bash, zsh, PowerShell, or a GUI shell).
- **System calls**: the only door into the kernel; they always cause a mode switch.
- **Interrupts**: hardware (maskable, NMI, spurious) and software (traps, exceptions), handled through the IVT and an ISR.
- **Booting**: power, BIOS/UEFI, POST, MBR or GPT, boot loader, kernel, init/systemd, daemons, login.

## Formulas

```text
CPU Utilisation   = (CPU busy time / total time) x 100%
Turnaround Time   = Completion Time - Submission Time
Maximum wait      = (N - 1) x (q + s)        N users, quantum q, switch time s
CPU efficiency    = q / (q + s)
Speedup (Amdahl)  = 1 / ((1 - P) + P / N)    P = parallel part, N = number of CPUs
Response Time     = Finish Time - Release Time
Absolute Deadline = Release Time + Relative Deadline
Tardiness         = max(0, Finish Time - Absolute Deadline)
Memory reachable  = 2^n bytes                n = number of address bits
Interrupt Latency = finish instruction + save context + find ISR
Largest MBR disk  = 2^32 sectors x 512 bytes = 2 TB
```

## Practice questions

1. Job A needs CPU 2, I/O 6, CPU 2 ms. Job B needs CPU 5, I/O 2, CPU 1 ms. Find the CPU utilisation without and with multiprogramming.
   **Answer:** Without: busy 10 of 18 ms = **55.6%**. With: A 0-2, B 2-7, idle 7-8, A 8-10, B 10-11, so 10 of 11 ms = **90.9%**.
2. A time-sharing system has 10 users, a 30 ms quantum and a 3 ms switch time. Find the worst wait and the CPU efficiency.
   **Answer:** Wait = 9 x 33 = **297 ms**. Efficiency = 30 / 33 = **90.9%**.
3. A job is released at 120 ms with a relative deadline of 25 ms. It finishes at 151 ms. Find its tardiness.
   **Answer:** Absolute deadline = **145 ms**, response time = **31 ms**, tardiness = **6 ms**. Hard: failure. Firm: thrown away. Soft: used, lower quality.
4. 90% of a program can run in parallel. What speedup do 6 CPUs give, and what is the most possible?
   **Answer:** 1 / (0.1 + 0.9 / 6) = **4**. The limit is 1 / 0.1 = **10**.
5. How much memory can 40 address bits reach? A 16 GB laptop runs a 32-bit OS without PAE. How much RAM is wasted?
   **Answer:** 2^40 bytes = **1 TB**. At least 16 - 4 = **12 GB** is wasted.
6. Why is a microkernel more reliable but slower than a monolithic kernel?
   **Answer:** Its services are separate user-space servers, so one crash does not stop the system. But every request travels as messages through the kernel.
7. Does every system call cause a context switch?
   **Answer:** No. It always causes a mode switch. A context switch happens only if the process blocks or is preempted.
8. Why does a new 4 TB disk need GPT and not MBR?
   **Answer:** MBR uses 32-bit sector numbers: 2^32 x 512 bytes = 2 TB at most. GPT uses 64-bit numbers.

---

Source: [Operating System Tutorial](https://www.geeksforgeeks.org/operating-systems/operating-systems/)

Previous: [1.19 BIOS vs UEFI and MBR vs GPT](19-bios-uefi-mbr-and-gpt.md) | [Chapter 1 home](README.md) | Next chapter: [Chapter 2: Process Management and CPU Scheduling](../02-Process-Management-and-CPU-Scheduling/README.md)
