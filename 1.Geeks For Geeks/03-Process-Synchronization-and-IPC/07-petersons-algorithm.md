# 3.7 Peterson's Algorithm

> **In one line:** **Peterson's algorithm** (1981) is a software lock for **two processes**, built from a `flag` array and a `turn` variable.

## Simple idea

Two polite people reach a narrow door together. Each says "I want to go" and then "but you go first". The one who said "you go first" last is the one who waits.

## How it works

The algorithm, for process Pi (j = 1 - i is the other process):

```c
bool flag[2] = {false, false};   /* flag[k]: process k wants to enter */
int turn;                        /* who gives way in a tie            */
do {
    flag[i] = true;                  /* I want to enter          */
    turn = j;                        /* but you may go first     */
    while (flag[j] && turn == j) ;   /* wait: you want in AND it is your turn */
    /* critical section */
    flag[i] = false;                 /* I am done                */
    /* remainder section */
} while (true);
```

- `flag` shows **willingness** ("I want in"), and `turn` says who gives way in a tie.
- **Mutual exclusion:** if both were inside, `turn` would have to be 0 and 1 at once. That is impossible.
- **Progress:** if the other does not want in, its flag is false, so I enter at once. In a tie, `turn` picks one.
- **Bounded waiting:** if the other leaves and comes back, it sets `turn` to me and waits. I wait for at most **one** entry of the other.
- Order matters: writing `turn = j` before `flag[i] = true` breaks mutual exclusion.

## Example

| Step | P0 | P1 | turn |
|---|---|---|---|
| 1 | `flag[0] = true`, `turn = 1` | `flag[1] = true` | 1 |
| 2 | | `turn = 0` (P1 writes last) | 0 |
| 3 | `flag[1] && turn == 1` is false: **enters CS** | `flag[0] && turn == 0` is true: waits | 0 |
| 4 | leaves, `flag[0] = false` | now enters | 0 |

## Good and bad

- **Busy waiting** wastes CPU. Better: test once, then **yield** the CPU (`sched_yield()`). With a 200-cycle time slice and a 40-cycle test:

```text
saving = (time slice - cost of one test) / time slice = (200 - 40) / 200 = 80%
```

- **Memory reordering:** **the CPU** (its store buffer) and **the compiler** may reorder reads and writes, so both enter. Fix: a **memory fence** (memory barrier), such as `atomic_thread_fence()`.
- A short correct implementation in C uses `atomic_int` flags (no reordering) and `sched_yield()`. It works for two processes only.

## Remember for exams

- Peterson = flag ("I want in") + turn ("you go first"). It meets all three requirements.

---

Source: [Peterson's Algorithm in Process Synchronization](https://www.geeksforgeeks.org/dsa/petersons-algorithm-in-process-synchronization/), [Peterson's Algorithm for Mutual Exclusion | Set 1 (Basic C implementation)](https://www.geeksforgeeks.org/c/petersons-algorithm-for-mutual-exclusion-set-1/), [Peterson's Algorithm for Mutual Exclusion | Set 2 (CPU Cycles and Memory Fence)](https://www.geeksforgeeks.org/dsa/petersons-algorithm-for-mutual-exclusion-set-2-cpu-cycles-and-memory-fence/), [Software Based Solutions in Process Synchronization](https://www.geeksforgeeks.org/gate/software-based-solutions/)

Previous: [3.6 Solutions Overview, Lock Variable and Strict Alternation](06-solutions-and-simple-locks.md) | [Chapter 3 home](README.md) | Next: [3.8 Dekker's Algorithm](08-dekkers-algorithm.md)
