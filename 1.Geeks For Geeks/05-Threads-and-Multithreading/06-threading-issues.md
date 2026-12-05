# 5.6 Threading Issues

> **In one line:** Many threads raise five design questions: fork() and exec(), signals, cancellation, thread-local storage and scheduler activations.

## Simple idea

When many cooks share one kitchen, new questions come up. If the kitchen is copied, are the cooks copied too? Who answers the phone? How do you stop a cook safely?

## Key points

- **fork() and exec()**: if one thread calls fork(), does the child get all threads or only the caller? Some systems offer both. If the child calls exec() at once, copying all threads is wasted, because exec() replaces the whole process.
- **Signal handling**: a **synchronous** signal (bad memory access, division by zero) goes to the thread that caused it. An **asynchronous** signal (Ctrl+C, a timer) comes from outside. The OS sends it to all threads, to one thread, or to a signal-handling thread. A default kernel handler or a user handler then deals with it.
- **Thread cancellation** stops a thread early. **Asynchronous cancellation** stops it at once, which is risky in the middle of a data update. **Deferred cancellation** sets a flag, and the thread exits cleanly at a safe point. Example: pressing Stop in a browser cancels the threads loading that page.
- **Thread-local storage (TLS)**: each thread gets its own copy of a variable, like the ID of the transaction it handles.
- **Scheduler activations**: in many-to-many and two-level models (5.5), the kernel gives the library virtual processors (lightweight processes). It sends "upcalls" about events, like a thread about to block, so the library can run another thread.

## Remember for exams

- Deferred cancellation is the safe kind. Asynchronous cancellation can leave shared data half-changed.

---

Source: [Thread in Operating System](https://www.geeksforgeeks.org/operating-systems/thread-in-operating-system/)

Previous: [5.5 Multithreading Models](05-multithreading-models.md) | [Chapter 5 home](README.md) | Next: [5.7 Benefits and Challenges of Multithreading](07-benefits-of-multithreading.md)
