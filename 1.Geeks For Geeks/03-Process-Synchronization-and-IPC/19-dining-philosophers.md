# 3.19 Dining Philosophers Problem

> **In one line:** Five philosophers share five chopsticks; each needs **both** neighbouring chopsticks to eat, so **deadlock** and **starvation** can happen.

## Simple idea

Five friends sit at a round table with one chopstick between each pair. You need two chopsticks to eat. If everyone grabs the left one at the same moment, nobody can ever eat.

## How it works

- Posed by **Dijkstra in 1965**. Philosopher i uses chopstick i (left) and chopstick (i + 1) mod 5 (right).
- Each philosopher is **thinking** or **eating**, and picks up **one chopstick at a time**.
- A solution needs **mutual exclusion** (no chopstick in two hands), **freedom from deadlock** and **freedom from starvation**. It also needs **no strict alternation** (no fixed eating order) and **good use of time**.

Attempt 1: one semaphore per chopstick (can deadlock).

```c
semaphore stick[5] = {1, 1, 1, 1, 1};     /* one per chopstick */
philosopher i, forever:
    think();
    wait(stick[i]);              /* left  */
    wait(stick[(i + 1) % 5]);    /* right */
    eat();
    signal(stick[i]);  signal(stick[(i + 1) % 5]);
```

If all five take their left chopstick together, each waits forever for its right one. P0 waits for P1, P1 for P2, and so on, and P4 waits for P0. This circular wait is a **deadlock**.

## Key points

- **Attempt 2: at most n - 1 at the table.** Add `semaphore room = 4`. With 4 people and 5 chopsticks, someone always gets two (pigeonhole principle), so there is no deadlock. It limits concurrency a little.
- **Attempt 3: asymmetric order (resource ordering).** Everyone picks up the **lower-numbered** chopstick first, so P4 takes c0 before c4. A waiting cycle cannot form. This is the **resource hierarchy** solution.
- **Other remedies:** a **waiter** (arbitrator) lets a philosopher take both chopsticks or none. In **Chandy-Misra**, chopsticks are **clean** or **dirty**. A philosopher must hand over a dirty chopstick when asked, but keeps a clean one; after eating, its chopsticks become dirty. It uses messages and works for any number of processes.

| Solution | Deadlock-free | Starvation-free |
|---|---|---|
| Naive (left, then right) | no | no |
| n - 1 at the table | yes | yes, with FIFO semaphores |
| Resource ordering | yes | yes, with FIFO semaphores |
| Waiter | yes | depends on the waiter's queue |
| Monitor (topic 3.20) | yes | no |
| Chandy-Misra | yes | yes |

## Example

With n philosophers, at most floor(n / 2) can eat at once. For 7 philosophers: floor(7 / 2) = **3** eat together, and `room` starts at **6**.

## Remember for exams

- The naive solution deadlocks. Fix it with `room = n - 1`, resource ordering, a waiter or a monitor.

---

Source: [Dining Philosophers Problem](https://www.geeksforgeeks.org/operating-systems/dining-philosophers-problem/), [Dining Philosopher Solution using Semaphores](https://www.geeksforgeeks.org/operating-systems/dining-philosopher-problem-using-semaphores/), [Classical IPC Problems](https://www.geeksforgeeks.org/operating-systems/classical-ipc-problems/)

Previous: [3.18 Readers-Writers: Writers Preference](18-readers-writers-writers-preference.md) | [Chapter 3 home](README.md) | Next: [3.20 Dining Philosophers Using a Monitor](20-dining-philosophers-monitor.md)
