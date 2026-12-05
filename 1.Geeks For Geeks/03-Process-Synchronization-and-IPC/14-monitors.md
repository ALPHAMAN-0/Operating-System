# 3.14 Monitors

> **In one line:** A **monitor** is a language construct that bundles shared data with its procedures and lets one process in at a time.

## Simple idea

A doctor's room has a receptionist who lets in one patient at a time. A patient waiting for a lab result sits on a side bench, so the next patient can go in.

## How it works

- A monitor holds shared variables, procedures, initialization code and **condition variables**.
- The compiler adds the lock, so only one process is ever inside, and nobody can forget to lock. Monitors are a **programming language** feature (Brinch Hansen 1973, Hoare 1974).
- `x.wait()`: the caller sleeps in x's queue and **releases the monitor**, so another process can enter.
- `x.signal()`: wakes one process from x's queue. If nobody waits, **nothing happens**. `x.broadcast()` (Java: `notifyAll()`) wakes all waiters.

```c
monitor ParkingGarage {
    int free = 3;                  /* free parking spaces          */
    condition spaceAvailable;      /* cars wait here when full     */
    procedure enter() {
        while (free == 0)          /* 'while', not 'if': re-check  */
            spaceAvailable.wait();
        free = free - 1;
    }
    procedure leave() {
        free = free + 1;
        spaceAvailable.signal();   /* wake one waiting car, if any */
    }
}
```

Example: cars 1 to 3 enter, so `free = 0`, and car 4 waits. Car 2 leaves and signals, so car 4 wakes and enters.

## Key points

- After `signal()`: in **signal-and-wait (Hoare)**, the woken process runs at once. In **signal-and-continue (Mesa; Java, C#, Pthreads)**, the signaller keeps running, so the woken process must re-check with `while`.
- **Monitors in Java:** `synchronized` gives mutual exclusion. `wait()`, `notify()` and `notifyAll()` act as one condition variable per object.
- Limitations: the language must support them (Java, C#, Ada, Concurrent Pascal). They also need shared memory, so they work on one machine only.
- **Monitor vs semaphore:** a semaphore is a low-level integer, and the programmer must place every `wait` and `signal`. A monitor is high-level, and its mutual exclusion is automatic.

## Remember for exams

- A monitor's `signal` with no waiter is lost. A semaphore's `signal` is remembered (the value goes up).

---

Source: [Monitors in Process Synchronization](https://www.geeksforgeeks.org/operating-systems/monitors-in-process-synchronization/), [OS Based Solutions in Process Synchronization](https://www.geeksforgeeks.org/gate/os-based-solutions/)

Previous: [3.13 Counting and Binary Semaphores, and Mutex vs Semaphore](13-semaphore-types-and-mutex.md) | [Chapter 3 home](README.md) | Next: [3.15 Priority Inversion](15-priority-inversion.md)
