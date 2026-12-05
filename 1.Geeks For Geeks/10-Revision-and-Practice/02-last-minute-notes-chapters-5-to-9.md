# 10.2 Last-Minute Notes: Chapters 5-9

The second half of the quick notes. Read it together with [10.1](01-last-minute-notes-chapters-1-to-4.md).

## Threads and Multithreading ([Chapter 5](../05-Threads-and-Multithreading/README.md))

- **Thread:** a lightweight process and the basic unit of CPU execution (the thing the scheduler runs).
- A thread owns its thread ID, program counter, registers and stack. It shares code, data (global variables), heap, open files and signals with the other threads of its process.
- Made by a thread library call: `pthread_create()` (POSIX), `Thread.start()` (Java), `CreateThread()` (Windows). This is much cheaper than making a process with `fork()`.
- By number: a single-threaded process has one flow of control. A multi-threaded process has several flows sharing one address space.
- By level: user-level threads are run by a library, and the kernel does not see them. Switches are very fast, but one blocking system call blocks the whole process. Kernel-level threads are managed and scheduled by the kernel. Switches are slower, but one thread can block while the others run, and threads can use several cores.
- Multithreading models: many-to-one, one-to-one, many-to-many (and two-level). Examples: Java threads, POSIX threads (Pthreads), Windows threads, Solaris threads.
- Benefits: responsiveness, resource sharing, economy (cheap to create and switch), scalability on multicore CPUs.

## Memory Management ([Chapter 6](../06-Memory-Management/README.md))

- **Memory management:** dividing main memory among the processes, with little internal and external fragmentation. Its jobs: give memory and take it back, track who uses what, and protect each process's data.
- **Logical (virtual) address:** made by the CPU. The logical address space is the set of addresses a process can use (its size). It can change, for example when the process is relocated.
- **Physical (real) address:** the address the memory unit really sees (the one in the memory address register). The **MMU** translates logical to physical at run time.
- **Address binding** happens at compile time, load time or execution time. Only execution-time binding lets a process move while it runs.
- **Loading** is done by the loader. Static loading puts the whole program at a fixed address before it starts (needs more memory). Dynamic loading loads a routine only on its first call, so memory is used better. Without it, a process can never be bigger than physical memory.
- Techniques: single partition (one part for the OS, one for the user process) or multiple partitions. **Fixed partitioning:** sizes fixed in advance (internal fragmentation). **Variable partitioning:** each partition is exactly as big as its process (external fragmentation).
- Placement: **first fit** = the first hole big enough; **best fit** = the smallest leftover. **Worst fit** = the largest leftover; **next fit** = first fit that goes on from the last place.
- Example: holes of 50K, 200K, 120K, 350K and a 110K request. First fit takes 200K, best fit 120K, worst fit 350K.
- Best fit is not always best: it leaves tiny useless holes. External fragmentation comes from the rule that a process must sit in one contiguous block. **Paging** removes it; compaction does too, at a high cost.
- **Paging:** RAM is cut into fixed-size **frames** and the process into fixed-size **pages** (page size = frame size). A page table maps page number to frame number; an address = (page number p, offset d). Paging has no external fragmentation, only a little internal fragmentation in the last page. A **TLB** caches recent translations.
- **Segmentation:** the user's view of memory. Segments have different sizes (code, data, stack) and are addressed as (segment number, offset) through a segment table of (base, limit). It can be mixed with paging (segmented paging).
- **Swapping** moves whole processes between RAM and disk. **Overlays** keep only the part of a program needed now in memory.

## Virtual Memory and Page Replacement ([Chapter 7](../07-Virtual-Memory-and-Page-Replacement/README.md))

- **Virtual memory:** makes memory look large and continuous even when RAM is small. It uses the disk as an extension of RAM, lets programs bigger than RAM run, and is based on paging and demand paging.
- **Demand paging:** a page is loaded only when it is needed, so RAM is used better and programs start faster. At start only some pages are in RAM (pure demand paging: none).
- **Page fault:** a trap raised by the hardware when a program touches a page that is not in main memory now. The OS then fetches the page from disk.

| Algorithm | Throws out | Practical? | Belady's anomaly? |
|---|---|---|---|
| FIFO | The oldest page (front of a queue) | Yes, very simple | Yes |
| Optimal (OPT) | The page not needed for the longest time in the future | No, it needs the future; used as a benchmark | No |
| LRU | The page not used for the longest time in the past | Yes, but needs counters, a stack or hardware help | No |
| MRU | The most recently used page | Yes; useful only for cyclic scans bigger than memory | No |

- **Belady's anomaly:** FIFO can give more page faults with more frames. With the string `6 1 3 2 6 1 5 6 4 1 3 5 4`, FIFO gives 9 faults with 3 frames. With 4 frames it gives 10 ([Problem 15](10-solved-problems-memory-disks-files.md)).
- Stack algorithms (LRU, OPT) never show it: the pages kept with n frames are always a subset of those kept with n + 1 frames.
- MRU note: some notes say MRU can show the anomaly. It cannot: MRU always evicts the page used just before, so it keeps the subset property (it is a stack algorithm).
- **Thrashing:** the OS spends more time moving pages between RAM and disk than running processes. As processes are added, CPU utilization first rises, then drops sharply when thrashing begins.
- Thrashing causes: too many processes (degree of multiprogramming too high), not enough RAM, a very high page-fault rate.
- Thrashing cures: lower the degree of multiprogramming (suspend processes), working-set model, page-fault-frequency control, more RAM, better (local) page replacement.

## File Systems, Disk and I/O ([Chapter 8](../08-File-Systems-Disk-and-IO/README.md))

- **File system:** the method the OS uses to store, organize and manage files and directories on a storage device.
- **Directory:** a collection of files plus information about them, mostly managed by the OS. An entry holds: name, type, address, current and maximum length, dates last accessed and updated, owner ID, protection info.
- Directory operations: search, create, delete, list, rename, traverse the file system. Directory structures: single-level, two-level, tree, acyclic graph, general graph. Access methods: sequential, direct (random), indexed.

| Allocation | How it works | Directory keeps | Good | Bad |
|---|---|---|---|---|
| Contiguous | One continuous run of blocks, reserved when the file is made | Start block + length | Fast sequential and direct access (block k is at start + k) | External fragmentation; size must be known; hard to grow |
| Linked | Each block points to the next; any free block can join the chain | Start block (and end block) | No external fragmentation; easy to grow | Sequential access only; pointer space; one broken pointer loses the rest |
| Indexed | An index block lists the addresses of all data blocks | Index block address | Direct access, no external fragmentation | Index overhead; huge files need a multi-level index (UNIX inode) |

- Free-space management: bitmap (bit vector), linked free list, grouping, counting.
- **Disk access time** = seek time + rotational latency + transfer time.
- **Disk scheduling** picks which waiting request to serve next, to cut seek time:

| Algorithm | Rule | Good | Bad |
|---|---|---|---|
| FCFS | Serve in arrival order | Simple, fair, no starvation | Long head movement |
| SSTF | Serve the request closest to the head | Lower average seek time | Far requests may starve |
| SCAN (elevator) | Sweep one way to the disk end, then reverse | No starvation | Goes to the end even with no request there |
| C-SCAN | Sweep one way only; at the end jump back to the start | More even waiting time | The return trip serves nobody |
| LOOK | Like SCAN, but turn around at the last request | No useless travel | A little bookkeeping |
| C-LOOK | Go to the last request, then jump back to the lowest waiting request | Usually best of the sweep family | The jump is wasted travel |
| LIFO | Serve the newest request first | Good for bursts of nearby requests | Old requests can starve |

- N-step SCAN and FSCAN freeze the queue during a sweep, so new requests cannot keep the arm in one place.
- I/O: buffering = a temporary memory area for a transfer. Spooling = whole jobs queued on disk for a slow device, such as a printer. DMA moves data without the CPU, using cycle stealing. RAID combines disks for speed or reliability.

## Virtualization ([Chapter 9](../09-Virtualization/README.md))

- **Virtualization:** running several isolated virtual machines (VMs), each with its own OS, on one physical machine. A **hypervisor** (virtual machine monitor) shares the real CPU, memory and I/O among them.
- **Type 1 (bare-metal)** hypervisors run directly on the hardware: VMware ESXi, Xen, Microsoft Hyper-V. **Type 2 (hosted)** hypervisors run as an app on a host OS: VirtualBox, VMware Workstation.
- Full virtualization: the guest OS is not changed. Sensitive instructions are trapped and emulated (or binary-translated), which costs speed. Para-virtualization: the guest OS is changed to call the hypervisor directly (hypercalls); faster, but the OS must be modified.
- Hardware-assisted virtualization: CPU extensions (Intel VT-x, AMD-V) let the guest run directly and trap only when needed.
- Kernel-level virtualization: the host kernel itself is the hypervisor (Linux KVM). Each VM runs like a normal process.
- OS-level virtualization (containers): one shared kernel with isolated user spaces (Docker, LXC). Very light and fast to start, but every container must use the host's kernel.
- Benefits: better hardware use, isolation, easy migration and snapshots, lower cost. Costs: overhead, the host is a single point of failure, management and licensing work.

---

Source: [Last Minute Notes – Operating Systems](https://www.geeksforgeeks.org/operating-systems/last-minute-notes-operating-systems/)

Previous: [10.1 Last-Minute Notes: Chapters 1-4](01-last-minute-notes-chapters-1-to-4.md) | [Chapter 10 home](README.md) | Next: [10.3 Formula Sheet: Scheduling, Synchronization and Deadlocks](03-formula-sheet-scheduling-and-deadlocks.md)
