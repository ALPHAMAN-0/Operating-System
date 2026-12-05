# 3.21 Sleeping Barber Problem

> **In one line:** One barber, one barber chair and **N waiting chairs**: the barber sleeps when idle, and customers wake him, wait or leave.

## Simple idea

With no customers, the barber naps in his chair. A new customer wakes him, sits down to wait, or walks out if all chairs are taken.

## How it works

```c
semaphore customers = 0;  /* waiting customers; the barber sleeps on it */
semaphore barber = 0;     /* barber ready; customers wait on it         */
semaphore mutex = 1;      /* protects 'waiting'                          */
int waiting = 0;          /* occupied waiting chairs                     */

barber:   while (true) { wait(customers); wait(mutex); waiting--;
                         signal(barber); signal(mutex); cut_hair(); }

customer: wait(mutex);
          if (waiting < CHAIRS) {               /* a free chair?     */
              waiting++;  signal(customers);  signal(mutex);
              wait(barber);  get_haircut();
          } else
              signal(mutex);                    /* shop full: leave  */
```

- `customers` counts waiting customers, so no wakeup is lost (unlike plain sleep/wakeup).
- `barber` makes a customer wait until the barber calls them.
- `mutex` makes "check for a free chair and sit down" one atomic step, so two customers cannot take the last chair.
- A FIFO queue on `barber` serves customers in arrival order. The idea extends to many barbers.
- With condition variables: the barber waits on `customerArrived` while the queue is empty, and a customer waits on `called`. Cutting hair happens outside the lock.

## Example

CHAIRS = 2, and each haircut takes 4 time units. C1 to C5 arrive at t = 1, 2, 3, 4 and 6.

| t | Event | waiting |
|---|---|---|
| 1 | C1 wakes the barber; haircut from 1 to 5 | 0 |
| 2, 3 | C2 and C3 sit down | 2 |
| 4 | no free chair: **C4 leaves** | 2 |
| 5 | C2's haircut from 5 to 9 | 1 |
| 6 | C5 sits down | 2 |
| 9, 13 | C3's haircut 9-13, then C5's 13-17 | 1, 0 |
| 17 | the barber sleeps again | 0 |

**Answer: C1, C2, C3 and C5 get haircuts; C4 leaves.**

## Remember for exams

- A customer checks `waiting < CHAIRS` while holding `mutex`; the barber sleeps on `customers`.

---

Source: [Sleeping Barber problem in Process Synchronization](https://www.geeksforgeeks.org/operating-systems/sleeping-barber-problem-in-process-synchronization/), [Classical IPC Problems](https://www.geeksforgeeks.org/operating-systems/classical-ipc-problems/)

Previous: [3.20 Dining Philosophers Using a Monitor](20-dining-philosophers-monitor.md) | [Chapter 3 home](README.md) | Next: [3.22 Summary and Practice](22-summary-and-practice.md)
