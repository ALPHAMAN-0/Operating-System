# 10.1 Last-Minute Notes: Chapters 1-4

Read this the night before an exam. If a line is not clear, open its chapter (the link is in each heading).

## Introduction to Operating Systems ([Chapter 1](../01-Introduction-to-Operating-Systems/README.md))

- **Operating system (OS):** the main program that manages the hardware and software and gives services to programs. It is the middle layer between the user and the hardware.
- Think of a hotel manager. It hands out rooms (memory), staff time (CPU) and keys (files), so the guests (programs) never fight.

| Type of OS | Main idea | Remember |
|---|---|---|
| Batch | Similar jobs are grouped and run one at a time | No interaction; CPU idle during I/O |
| Multiprogramming | Many jobs in memory; when one waits for I/O, the CPU runs another | Goal: keep the CPU busy |
| Time-sharing (multitasking) | Each process gets a small time slice (quantum) in turn | Goal: short response time |
| Multiprocessing | More than one CPU runs processes | Higher throughput and reliability |
| Multi-user | Many users work at the same time | One or many CPUs |
| Distributed | Networked computers, each with its own CPU and memory, act as one system | Resource sharing, fault tolerance |
| Network OS | A server manages files, users and security over a network | Shared printers and files |
| Real-time (RTOS) | Fixed jobs with strict deadlines | Embedded, medical, industrial; **hard** or **soft** |

- **Kernel:** the core of the OS. It stays in memory and runs in kernel (privileged) mode. Kernel types: monolithic (all services inside, fast: Linux) and microkernel (only the minimum inside, more reliable: Minix 3). Also hybrid (Windows NT, macOS XNU), nanokernel and exokernel (very small).
- **Dual mode:** a mode bit separates user mode from kernel mode. Privileged instructions run only in kernel mode.
- **System call:** the safe way for a program to ask the kernel for a service (it traps into kernel mode). Groups: process control, file management, device management, information maintenance, communication, protection.
- **Interrupt:** a signal that makes the CPU save its state, run an interrupt service routine (ISR), then resume. Hardware interrupts come from devices; software interrupts (traps, exceptions) come from programs.
- **Booting:** at power on, the firmware (BIOS/UEFI) runs the power-on self-test (POST) and finds the boot device. The boot loader (bootstrap program) loads the kernel into RAM. The kernel starts the first process (init/systemd), then the login screen appears.
- Exam tip: multiprogramming maximizes CPU utilization; time-sharing minimizes response time. Questions often swap the two.

## Processes and CPU Scheduling ([Chapter 2](../02-Process-Management-and-CPU-Scheduling/README.md))

- A **process** is a **program** in execution (active); a program is a passive file on the disk. A process has **one or more threads**. Its **program counter (PC)** holds the address of the next instruction to run.
- **Process control block (PCB):** the OS record of one process: PID, state, PC, registers, priority, memory info, open files, accounting data.
- States: New -> Ready -> Running -> Terminated. Running -> Ready when an interrupt comes or the quantum ends. Running -> Waiting for I/O or an event, and back to Ready when it is done.
- With swapping, two more states appear: **Suspended Ready** and **Suspended Waiting** (the process image is moved to disk).

| Scheduler | Job | Move | How often |
|---|---|---|---|
| Long-term (job) | Lets new processes into memory; controls the degree of multiprogramming | New -> Ready | Rarely |
| Medium-term | Swap-out (RAM to disk) and swap-in (disk to RAM) | Ready/Waiting <-> Suspended | Sometimes |
| Short-term (CPU) | Picks the next process from the ready queue | Ready -> Running | Very often (milliseconds) |

- **Dispatcher:** puts the chosen process on the CPU. It does the **context switch**: it saves the old state in the PCB and loads the next one. Then it switches to user mode and jumps to the right instruction. The time this takes is the **dispatch latency**.
- Why we schedule: a process switches between CPU bursts and I/O bursts. With only one program, the CPU would sit idle in every I/O wait.
- Times: AT = arrival time, BT = burst time (CPU time needed), CT = completion time. `TAT = CT - AT`, `WT = TAT - BT`, `RT = first time on the CPU - AT`.
- Goals: maximum CPU utilization and throughput (jobs finished per unit time), fair sharing, and minimum turnaround, waiting and response time.

| Algorithm | Preemptive? | Picks | Starvation? | Key facts |
|---|---|---|---|---|
| FCFS | No | Earliest arrival (tie: smaller ID) | No | Like a shop queue; one long job first makes all wait (convoy effect) |
| SJF (SJN) | No | Smallest burst | Yes | Minimum average WT (and response time); bursts must be known or predicted; equal bursts = FCFS |
| SRTF | Yes | Smallest remaining burst | Yes | Preemptive SJF; minimum average TAT; equal arrival times = SJF |
| Round Robin (RR) | Yes | Next in FIFO order, for at most one quantum q | No | Small q: more switches, faster response; q bigger than every burst = FCFS |
| Priority | Either | Highest priority (tie: earlier arrival) | Yes (cure: aging) | Preemptive version kicks out the running process; equal priorities = FCFS |
| HRRN | No | Largest `(WT + BT) / BT` | No | Favours short jobs; a waiting long job's ratio keeps growing |
| Multilevel queue | Either | Fixed priority between queues (system, interactive, batch) | Yes | Each queue has its own algorithm |
| Multilevel feedback queue | Yes | Processes move between queues by their CPU use | Avoided with aging | Most general; favours short and I/O-bound jobs |

- SJF is optimal for average WT, but the next burst must be guessed (exponential averaging, see [10.3](03-formula-sheet-scheduling-and-deadlocks.md)).
- **fork()** creates a new **process** (a copy of the caller), not a thread. n calls in a row give 2^n processes, so **2^n - 1 child processes**.
- **Zombie:** a finished child whose exit status the parent has not collected yet. **Orphan:** a running child whose parent has exited; init/systemd adopts it.
- Exam tip (RR): a new process may arrive just as a quantum ends. The usual rule puts the new arrival in the queue before the preempted process.

## Process Synchronization and IPC ([Chapter 3](../03-Process-Synchronization-and-IPC/README.md))

- **Critical section (CS):** the code that reads or changes shared variables. **Remainder section:** the rest of the program. Entry and exit sections surround the CS. **Race condition:** the final result depends on the order (timing) in which processes touch the shared data.
- A correct solution needs three things:
  1. **Mutual exclusion:** if Pi is in its CS, no other process is in its CS.
  2. **Progress:** if the CS is free, the choice of who enters next cannot wait forever. Only processes that want to enter take part.
  3. **Bounded waiting:** after a process asks, others may enter only a limited number of times first. Nobody waits forever.
- Software solutions: **Peterson** (2 processes), Dekker, Bakery (n processes). Hardware: disable interrupts (one CPU only), Test-and-Set, Compare-and-Swap. OS tools: semaphores, mutex locks, monitors, condition variables.
- **Semaphore:** an integer that only two **atomic** operations can change, so it prevents race conditions. Atomic = done as one step that cannot be split (no preemption in the middle).
- `wait(S)` (also `P()` or down): S = S - 1; if S < 0, the caller joins the queue of S and blocks. `signal(S)` (also `V()` or up): S = S + 1; if S <= 0, one process from the queue wakes up.
- **Counting semaphore:** any integer value, for a resource with several identical copies (start value = number of copies). A negative value = the number of blocked processes. **Binary semaphore** (values 0 and 1) used as a "mutex": only one process in the CS, for example the buffer lock in producer-consumer.
- Careful: a real **mutex** lock is not the same as a binary semaphore. A mutex has an owner (only the thread that locked it may unlock it). A semaphore is a signalling tool (any process may signal it).
- Busy waiting (spinlock) wastes CPU but avoids a context switch. Blocking semaphores put the waiting process to sleep.
- Classic problems: producer-consumer (bounded buffer), readers-writers, dining philosophers, sleeping barber.
- **Priority inversion** (a high-priority process waits for a low-priority lock holder) is fixed by **priority inheritance**.
- IPC models: shared memory (fast, needs synchronization) and message passing (pipes, named pipes, message queues, sockets; the kernel is involved).
- Remember: Peterson's algorithm meets all three requirements. Strict alternation (only a `turn` variable) breaks progress.

## Deadlocks ([Chapter 4](../04-Deadlocks/README.md))

- **Deadlock:** a set of processes is blocked forever. Each one holds a resource and waits for a resource held by another process in the set.
- Four necessary conditions, all at the same time:
  1. Mutual exclusion: a resource can be used by only one process at a time (non-sharable).
  2. Hold and wait: a process holds one resource while it waits for another.
  3. No preemption: a resource is given back only by its holder, freely.
  4. Circular wait: P1 waits for P2, P2 waits for P3, and the last one waits for P1.
- Four ways to handle it: **prevention**, avoidance, detection and recovery, ignorance.

| Prevention: break this | How | Price |
|---|---|---|
| Mutual exclusion | Cannot really be removed: a printer or a write lock serves one process at a time | Rarely possible |
| Hold and wait | (a) Get every resource before starting, or (b) release everything before asking for more | (a) low resource use; (b) starvation |
| No preemption | P1 asks for R held by P2. If P2 is running, P1 waits; if P2 is waiting, take R from P2 | Only for resources whose state can be saved |
| Circular wait | Number every resource; request only in increasing (or only decreasing) order | Requests must follow the order |

- **Avoidance:** each process declares its maximum need first. The OS grants a request only if the system stays in a **safe state** (at least one safe sequence lets every process finish). Avoidance **guarantees** no deadlock. (Some notes say it does not and talk about rollback, but rollback belongs to recovery.)
- Two avoidance techniques. **Process initiation denial:** do not start a process whose maximum claims could cause deadlock. **Resource allocation denial:** refuse a request that makes the state unsafe (the Banker's algorithm).
- **Banker's algorithm data structures** (n processes, m resource types): Available[m] = free copies of each type. Max[n][m] = the most Pi may ask for. Allocation[n][m] = what Pi holds now. Need[n][m] = Max - Allocation.
- Detection: with one copy of each resource, a cycle in the resource-allocation graph (RAG) means deadlock. With several copies a cycle is not enough, so a detection algorithm (like the safety algorithm) runs. Recovery: kill processes (all deadlocked ones, or one at a time), or preempt resources (take them from a victim and roll it back).
- Ignorance (Ostrich algorithm): pretend deadlocks never happen and reboot if one does. Fine only when deadlocks are very rare; most desktop OSs do this.
- Deadlock-free condition: with R identical copies and P processes that each need at most N, deadlock is impossible if `R >= P(N - 1) + 1`.
- Starvation: one process waits forever while others move on. Deadlock: nobody in the set moves. Livelock: processes keep changing state but make no progress.
- Exam tip: "unsafe" does not mean "deadlocked". It only means a deadlock is possible.

---

Source: [Last Minute Notes – Operating Systems](https://www.geeksforgeeks.org/operating-systems/last-minute-notes-operating-systems/)

[Chapter 10 home](README.md) | Next: [10.2 Last-Minute Notes: Chapters 5-9](02-last-minute-notes-chapters-5-to-9.md)
