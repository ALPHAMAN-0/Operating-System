# 5.7 Benefits and Challenges of Multithreading

> **In one line:** Threads share their process's memory, so they are cheap to make and quick to switch. This brings big benefits, but also new problems.

## Simple idea

Friends in one room pass notes by hand, which is fast. Friends in different houses must post letters. But in one room, two friends may grab the same note at once.

## Benefits

1. **Responsiveness**: if one thread is blocked or busy, the others keep going. You can scroll while a video loads.
2. **Resource sharing**: threads share memory by default. Separate processes must first set up **message passing** or **shared memory**.
3. **Economy**: no new address space is needed. In Solaris, making a process was about **30 times slower** than making a thread. A process switch was about **5 times slower**.
4. **Scalability**: threads of one process can run on many CPUs at once. A single-threaded process uses only one CPU.
5. **More**: fast communication through shared memory, and full use of multi-core CPUs (concurrency on one core). Threads also use fewer resources, switch faster (no new memory map), and let many tasks run independently in one process.

## Challenges and disadvantages

- **Complexity and overhead**: the code is harder to write, and for tiny tasks threads can cost more than they save.
- **Race conditions and deadlocks** when shared data is not protected (Chapters 3 and 4).
- **Hard debugging and weak isolation**: timing bugs are hard to repeat, and one bad thread can crash the whole process.

## Remember for exams

- Almost every benefit comes from one fact: threads share their process's memory and resources.

---

Source: [Benefits of Multithreading in Operating System](https://www.geeksforgeeks.org/operating-systems/benefits-of-multithreading-in-operating-system/), [Multi Threading Models in Process Management](https://www.geeksforgeeks.org/operating-systems/multi-threading-models-in-process-management/), [Thread in Operating System](https://www.geeksforgeeks.org/operating-systems/thread-in-operating-system/)

Previous: [5.6 Threading Issues](06-threading-issues.md) | [Chapter 5 home](README.md) | Next: [5.8 Summary and Practice](08-summary-and-practice.md)
