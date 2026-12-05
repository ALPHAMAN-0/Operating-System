# 3.9 Bakery Algorithm

> **In one line:** Lamport's **Bakery algorithm** (1974) works for **n processes**: everyone takes a ticket, and the **smallest** ticket goes first.

## Simple idea

At a bakery you take a numbered ticket and wait. When your number is the smallest one still waiting, it is your turn.

## How it works

- Pi takes `number[i] = 1 + max(all tickets)`. A ticket of 0 means "I do not want to enter".
- Two processes can get the **same** number. Then the **smaller process ID** goes first.
- **Notation:** (t1, id1) < (t2, id2) when t1 < t2, or when t1 == t2 and id1 < id2.
- `choosing[i]` is true while Pi picks its ticket. Others wait for it; without this, two processes could both enter.

```c
do {
    choosing[i] = true;
    number[i] = 1 + max(number[0..n-1]);          /* take a ticket         */
    choosing[i] = false;
    for (j = 0; j < n; j++) {
        while (choosing[j]) ;                      /* j is still picking    */
        while (number[j] != 0 &&
               (number[j], j) < (number[i], i)) ;  /* j goes first         */
    }
    /* critical section */
    number[i] = 0;                                 /* throw the ticket away */
} while (true);
```

- **Mutual exclusion:** each process waits for every smaller (ticket, id) pair. No two pairs are equal, so two processes can never both be the smallest.
- **Progress:** the smallest pair among the waiting processes always gets in.
- **Bounded waiting:** a newcomer takes a bigger ticket than mine, so it cannot pass me. Service is **first-come, first-served (FCFS)**.

## Example

P1 takes ticket 1. While P1 is inside, P0 and P3 pick at the same moment and both get 2. Then P4 gets 3. P2 does not want to enter (ticket 0).

Pairs: P1 (1, 1), P0 (2, 0), P3 (2, 3), P4 (3, 4). P0 beats P3 because its ID is smaller.

**Answer: P1, P0, P3, P4.** If P1 comes back, it takes 1 + 3 = 4 and goes last.

## Good and bad

- **Properties, advantages and disadvantages:** it is **fair** (FCFS), has **no deadlock** and **no starvation**, and is easy to understand.
- But it is **not scalable** (each entry scans all n processes), it uses **busy waiting**, and tickets can grow without limit.

## Remember for exams

- Bakery = n processes, FCFS tickets, ties broken by the smaller process ID.

---

Source: [Bakery Algorithm in Process Synchronization](https://www.geeksforgeeks.org/dsa/bakery-algorithm-in-process-synchronization/)

Previous: [3.8 Dekker's Algorithm](08-dekkers-algorithm.md) | [Chapter 3 home](README.md) | Next: [3.10 Hardware Solutions (Test-and-Set, Swap, CAS)](10-hardware-solutions.md)
