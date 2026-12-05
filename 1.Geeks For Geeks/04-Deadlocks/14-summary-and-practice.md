# 4.14 Summary and Practice

## Quick summary

- A **deadlock**: processes blocked forever, each holding a resource that another one in the group needs.
- Four Coffman conditions must hold together: mutual exclusion, hold and wait, no preemption, circular wait.
- RAG: no cycle means no deadlock. A cycle means deadlock only when every resource has one instance.
- Four methods: prevention, avoidance, detection and recovery, and ignorance (Ostrich). The most practical prevention rule is resource ordering.
- Safe state: a safe sequence exists. Unsafe is not deadlock, but every deadlock is unsafe.
- Banker's algorithm: grant a request only if it fits Need and Available, and the new state is safe.
- Detection: a cycle in the wait-for graph (single instances), or the Request-based algorithm (many instances).
- Recovery: kill processes, or preempt resources with rollback.
- Starvation is cured by aging, and livelock by random back-off.
- Partitioning is deadlock-free but wasteful. A pool is efficient but needs deadlock handling.

## Formulas

```text
Need[i][j]   = Max[i][j] - Allocation[i][j]
Available[j] = Total[j] - (sum of Allocation[i][j] over all processes i)
Safety:      pick Pi with Need[i] <= Work,    then Work = Work + Allocation[i]
Detection:   pick Pi with Request[i] <= Work, then the same (Finish[i] starts true if Pi holds nothing)
Request:     <= Need[i] (else error), <= Available (else wait), then the safety check
Cost:        O(m * n^2) for safety and detection; about n^2 for a wait-for-graph cycle
Deadlock-free: R >= P * (N - 1) + 1        Different needs: N1 + ... + NP < R + P
P_max = floor((R - 1) / (N - 1))           N_max = floor((R - 1) / P) + 1
n, P = processes   m = resource types   R = units   N = most units one process needs
```

## Practice questions

1. Name the four necessary conditions. Which one includes another?
   **Answer:** Mutual exclusion, hold and wait, no preemption, circular wait. Circular wait includes hold and wait.
2. 12 units. P1, P2, P3 have max needs 7, 4, 9 and hold 3, 2, 4. Is it safe? Should P3 get 2 more?
   **Answer:** Free = 3, needs 4, 2, 5. P2 -> P1 -> P3 works, so it is safe. Giving P3 2 more leaves free = 1 and needs 4, 2, 3: unsafe, so P3 waits.
3. Totals (5, 3). Allocation: P0 (1, 0), P1 (2, 1), P2 (0, 1). Max: P0 (3, 2), P1 (3, 1), P2 (2, 3). Find a safe sequence.
   **Answer:** Available = (2, 1). Need: P0 (2, 2), P1 (1, 0), P2 (2, 2). Safe sequence **P1 -> P2 -> P0**.
4. Six processes each need at most 3 tape drives. How many drives guarantee no deadlock?
   **Answer:** 6 * 2 + 1 = **13**.
5. Wait-for edges: P1 -> P2, P2 -> P4, P4 -> P1, P3 -> P2. Which processes are deadlocked?
   **Answer:** P1, P2 and P4 (the cycle). P3 is stuck behind P2 but is not on the cycle.
6. Two threads each grab one lock, let go, wait exactly 5 ms and retry, forever. What is this?
   **Answer:** Livelock. Fix it with a random back-off, or make both take the locks in the same order.

---

Source: [Operating System Tutorial](https://www.geeksforgeeks.org/operating-systems/operating-systems/)

Previous: [4.13 Deadlock-Free Condition (Minimum Resources)](13-deadlock-free-condition.md) | [Chapter 4 home](README.md) | Next chapter: [Chapter 5: Threads and Multithreading](../05-Threads-and-Multithreading/README.md)
