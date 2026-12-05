# 10.5 Interview Questions: OS Basics, Processes, Scheduling and Threads

Interviewers ask OS questions to see if you know how a computer runs many programs safely and fast.
They ask how the OS manages processes, memory, files, devices and multitasking (on Windows, Linux, macOS, Android and Unix).

- Core topics: kernel, system calls, processes, threads, CPU scheduling, paging, segmentation, page replacement, virtual memory, disk scheduling. Advanced topics: IPC, synchronization, semaphores, the classic problems, deadlock, multithreading, file systems.
- How to answer: give the short first sentence, then one or two details, then an example if they want more. Practise aloud.
- All 103 questions: Q1-Q37 here, [Q38-Q63](06-interview-questions-synchronization-and-deadlocks.md), [Q64-Q89](07-interview-questions-memory-and-virtual-memory.md), [Q90-Q103](08-interview-questions-files-disks-and-io.md).

## OS Basics and System Structure ([Chapter 1](../01-Introduction-to-Operating-Systems/README.md))

- **Q1. What is the main purpose of an operating system?** It manages the computer and shares its resources fairly and safely. The resources are CPU time, memory, storage and devices. It also runs programs, handles their errors and gives an easy interface (GUI, shell, system calls).
- **Q2. What problems would a computer have without an operating system?** Every program would have to drive the hardware itself. There would be no user interface, no file system, no networking and no shared drivers. With no protection, one bad program could overwrite others or crash everything.
- **Q3. What is a kernel?** The **kernel** is the core of the OS. It stays in memory, runs in kernel (privileged) mode and controls the CPU, memory, devices and files. Programs ask it for services through system calls.
- **Q4. How is an operating system different from a kernel?** The kernel is only the core; the OS is the whole package. The kernel (scheduler, memory manager, drivers) talks to the hardware; the OS adds the user interface, utilities, libraries and services. Examples: the Linux kernel in Linux distributions, the Windows NT kernel in Windows, XNU in macOS.
- **Q5. What is a monolithic kernel?** All core services (scheduling, memory, files, drivers, networking) run together in kernel space. It is fast because the parts call each other directly, but one buggy driver can crash everything. Linux and classic Unix are monolithic; a microkernel keeps only the essentials inside.
- **Q6. What is a bootstrap program?** It is the first code that loads the OS at power on. First the firmware (BIOS/UEFI) checks the hardware with the power-on self-test (POST). Then the **bootstrap program** (boot loader) loads the kernel into memory and hands control to it.
- **Q7. What are interrupts?** An **interrupt** is a signal from hardware (keyboard, disk, timer) or software that needs the CPU now. The CPU saves its state, runs the matching interrupt service routine (ISR), then resumes. So the CPU does not have to keep checking devices (polling).
- **Q8. What is the difference between a trap and a trapdoor?** A trap is an interrupt; a trapdoor is a security hole. A **trap** comes from the running program itself (a system call, or an error like division by zero). A **trapdoor** (backdoor) is a secret way into a program that skips the login check.
- **Q9. What is a GUI?** A graphical user interface: you click windows, icons, menus and buttons instead of typing commands. It is easy, because nothing has to be remembered. The other choice is a command-line shell.
- **Q10. What does an assembler do?** It translates assembly language (short words like `MOV` and `ADD`) into machine code. The result is an object file that the linker and loader prepare for running.
- **Q11. What is the objective of multiprogramming?** To keep the CPU busy (maximum CPU utilization). Many programs stay in memory, and when one waits for I/O, the CPU runs another one.
- **Q12. What is multitasking?** Keeping several tasks active at the same time by sharing CPU time between them. The OS switches so fast that they seem to run together. On multicore CPUs, some tasks really run in parallel.
- **Q13. What is a time-sharing system?** A multiprogrammed system that gives each user a small time slice (quantum) in turn. It usually uses Round Robin. Switching is so fast that every user feels the machine is theirs.
- **Q14. What is preemptive multitasking?** The OS can stop a running process at any time and give the CPU to another. This happens on a timer interrupt, or when a more important process is ready. No program can keep the CPU forever; all modern desktop and server OSs work this way.
- **Q15. How does cooperative multitasking differ from preemptive multitasking?** In cooperative multitasking, the process gives up the CPU itself (yield or a blocking call). One program that never yields freezes everything (Windows 3.x, classic Mac OS). In preemptive multitasking, the OS takes the CPU away: fairer and more responsive (Linux, Windows NT, macOS).
- **Q16. What are the advantages of a multiprocessor system?** Higher throughput, because processes and threads truly run in parallel. Shared memory, buses, disks and power supply cost less than separate computers. Higher reliability: if one CPU fails, the others keep working.
- **Q17. What are real-time systems?** Systems where the result must be correct and also on time (before a deadline). In a **hard** real-time system, a missed deadline is a failure (airbags, pacemakers). In a **soft** real-time system, a miss only lowers quality (video streaming, online games).

## Processes ([Chapter 2](../02-Process-Management-and-CPU-Scheduling/README.md))

- **Q18. What is a process, and what is the process table?** A **process** is a program in execution. It has its code plus PC, registers, stack, data, heap and the resources the OS gave it. The **process table** lists all processes, with one entry (a PCB or a pointer to it) per process.
- **Q19. What are the different states of a process?** New, Ready, Running, Waiting (Blocked) and Terminated. Ready = waiting for the CPU; Running = on the CPU; Waiting = waiting for I/O or an event. Systems that swap add Suspended Ready and Suspended Blocked.
- **Q20. What is the difference between a program and a process?** A program is passive; a process is active. A program is a file on the disk; a process is that program running, with its own PCB, PID and state. One program can start many processes (three windows of the same editor).
- **Q21. What is a PCB?** The **process control block** is the kernel's record of one process. It stores the PID, state, program counter, registers, priority, memory info (page table or base/limit), open files and accounting data. On a context switch, the CPU state is saved into the old PCB and loaded from the new one.
- **Q22. What is context switching?** Saving the running process's state into its PCB and loading the saved state of the next process. This lets the CPU later resume each process exactly where it stopped. It is pure overhead (no useful work), so too many switches waste CPU time.
- **Q23. What is a zombie process?** A finished child that still has a process-table entry. Its parent has not yet read its exit status with `wait()`, so it holds only a table slot. The parent should call `wait()`; if the parent dies, init adopts the zombie and removes it.
- **Q24. What is an orphan process?** A child whose parent ended first. init/systemd (PID 1) becomes its new parent, so it keeps running to the end. init then collects its exit status, so it does not stay a zombie.

## CPU Scheduling ([Chapter 2](../02-Process-Management-and-CPU-Scheduling/README.md))

- **Q25. What are the goals of CPU scheduling?** Use the CPU well and treat processes fairly. That means high CPU utilization and throughput, low turnaround, waiting and response time, and no starvation. The goals conflict, so batch, interactive and real-time systems weigh them differently.
- **Q26. What are the different scheduling algorithms?** FCFS, SJF (SJN), SRTF, Priority, Round Robin, multilevel queue and multilevel feedback queue. FCFS runs in arrival order, SJF the shortest burst first, and SRTF is preemptive SJF. Priority runs the most important first; RR gives each a quantum in turn; feedback queues let processes change queues.
- **Q27. Briefly explain FCFS.** FCFS runs processes in the order they join the ready queue, like a shop queue. It is non-preemptive, simple and has no starvation. But one long job at the front makes short jobs wait (convoy effect), so the average waiting time can be large.
- **Q28. What is the Round Robin scheduling algorithm?** RR is FCFS plus a time quantum (time slice). A process runs for at most one quantum, then goes to the back of the ready queue, so nobody starves. Too small a quantum means many context switches; too large turns RR into FCFS.
- **Q29. What is the difference between preemptive and non-preemptive scheduling?** Preemptive scheduling can take the CPU away; non-preemptive cannot. Preemptive (RR, SRTF, preemptive priority) gives better response but more context switches; it suits time-sharing. Non-preemptive (FCFS, SJF, HRRN) lets a process run until it ends or blocks; it is simpler and suits batch systems.
- **Q30. What are starvation and aging?** **Starvation:** a ready process waits forever because others always go first. It can happen in priority, SJF and SRTF scheduling. **Aging** raises a process's priority the longer it waits, so it finally runs.
- **Q31. What is a dispatcher?** The OS module that gives the CPU to the process chosen by the short-term scheduler. It does the context switch, switches to user mode and jumps to the right instruction. The scheduler decides who runs; the dispatcher makes it happen.
- **Q32. Define dispatch latency.** The time the dispatcher takes to stop one process and start another (save and load context, switch mode). It is overhead, so it should be small, most of all in real-time systems.

## Threads ([Chapter 5](../05-Threads-and-Multithreading/README.md))

- **Q33. What is a thread?** The smallest unit of CPU execution inside a process (a lightweight process). It has its own ID, program counter, registers and stack, but shares code, data, heap and open files with its sister threads. Example: a word processor takes your typing in one thread while another checks spelling.
- **Q34. What are the differences between a process and a thread?** Each process has its own address space; threads of one process share it. So threads are cheap to create and switch, and they talk through shared memory instead of kernel IPC. A process crash usually stays inside it, but a faulty thread can crash its whole process.
- **Q35. What are the benefits of multithreaded programming?** Responsiveness: one thread keeps the app alive while another waits for I/O. Resource sharing and economy: threads share memory and files and are cheap to create and switch. Scalability: threads can run in parallel on several cores.
- **Q36. What is the difference between a user-level thread and a kernel-level thread?** The kernel does not see user-level threads. A library runs them: switches are very fast, but one blocking call blocks the whole process. Kernel-level threads switch more slowly, but they block independently and can run on many cores.
- **Q37. What is the difference between multithreading and multitasking?** Multithreading works inside one process; multitasking works across many processes. Threads share memory, so switching is light (a browser downloads a file while it shows a page). Processes each have their own resources, so switching is heavier (a browser, a music player and an editor together).

---

Source: [Operating System Interview Questions](https://www.geeksforgeeks.org/operating-systems/operating-systems-interview-questions/)

Previous: [10.4 Formula Sheet: Memory, Disks and Files](04-formula-sheet-memory-disks-and-files.md) | [Chapter 10 home](README.md) | Next: [10.6 Interview Questions: Synchronization and Deadlocks](06-interview-questions-synchronization-and-deadlocks.md)
