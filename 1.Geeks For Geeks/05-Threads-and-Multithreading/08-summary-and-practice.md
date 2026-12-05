# 5.8 Summary and Practice

## Quick summary

- A **thread** is the smallest unit of execution in a process: a "lightweight process".
- Each thread has its own TID, PC, registers, stack and state, kept in its TCB. Threads share code, data, heap, files and the address space.
- One core gives concurrency (taking turns). Many cores give true parallelism.
- Processes are heavy and isolated, and talk through IPC. Threads are light, share memory and switch faster.
- Multitasking uses time slicing and context switching. Processes give isolation, and threads give speed.
- ULT: fast and portable, but a blocking call blocks the whole process, and there is no parallelism.
- KLT: parallel, and one blocked thread does not stop the others, but slower to make and switch. Both share their process's address space.
- Models: many-to-one, one-to-one (Linux, Windows), many-to-many (flexible but complex) and two-level (adds bound threads).
- Thread libraries: Pthreads, Windows threads, Java threads. A user-level library gives threads even without OS support.
- Threading issues: fork() and exec(), signals, cancellation, thread-local storage and scheduler activations.
- Benefits: responsiveness, resource sharing, economy and scalability. Challenges: complexity, races, deadlocks and hard debugging.
- In Solaris, making a process was about 30 times slower than making a thread, and a process switch about 5 times slower.

## Practice questions

1. A process has a main thread and makes 3 more threads. How many stacks, program counters and code sections does it have?
   **Answer:** 4 stacks and 4 program counters (one per thread), but only **1** code section, shared by all.
2. Why is a thread switch faster than a process switch?
   **Answer:** Threads share the address space, so only the registers, PC and stack pointer change. A process switch also changes the page tables and usually flushes the TLB.
3. In the many-to-one model, one thread calls a blocking read(). What happens to the others? Can the process use 4 cores?
   **Answer:** The whole process blocks, because the kernel sees only one kernel thread. Only one thread runs at a time, so the 4 cores cannot run the threads in parallel.
4. True or false: each kernel-level thread of a process has its own address space.
   **Answer:** **False.** All threads of a process share its address space. Only separate processes have separate ones.
5. Which model do Linux and Windows use? Give two reasons.
   **Answer:** **One-to-one.** It gives true parallelism on many cores, and a blocking call stops only that thread.
6. A crash in one website must not close the other open sites. Should each site get a thread or a process?
   **Answer:** **A process**, because processes are isolated. One bad thread can crash all threads of its process.
7. Creating a thread takes 20 microseconds. Using the Solaris figure, about how long does creating a process take?
   **Answer:** About 30 * 20 = **600 microseconds**.
8. Two threads each add 1 to a shared count 1000 times, with no lock. Is the result always 2000?
   **Answer:** No. Updates can be lost, so the result can be smaller. This is a **race condition**, and a mutex fixes it.

---

Source: [Operating System Tutorial](https://www.geeksforgeeks.org/operating-systems/operating-systems/)

Previous: [5.7 Benefits and Challenges of Multithreading](07-benefits-of-multithreading.md) | [Chapter 5 home](README.md) | Next chapter: [Chapter 6: Memory Management](../06-Memory-Management/README.md)
