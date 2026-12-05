# 4.7 Banker's Algorithm

> **In one line:** The **Banker's algorithm** avoids deadlock for resources with many instances. It grants a request only if the new state is still safe.

## Simple idea

A banker lends money only if, after the loan, every customer could still be paid in full in some order. Edsger Dijkstra proposed this algorithm.

## How it works

**Banker's algorithm data structures** (n processes, m resource types):
- **Available**: free instances of each type now (Total minus everything allocated).
- **Max**: the most of each type that a process may ever ask for.
- **Allocation**: what each process holds now.
- **Need** = Max - Allocation: what each process may still ask for.

## Steps

**Safety algorithm** (is the state safe?). `X <= Y` means every number in X is at most the matching number in Y.
1. Work = Available. Finish[i] = false for every process.
2. Find a process i with Finish[i] = false and Need[i] <= Work. If there is none, go to step 4.
3. Pi finishes and gives everything back: Work = Work + Allocation[i], Finish[i] = true. Go to step 2.
4. If every Finish[i] is true, the state is **safe** (the picking order is a safe sequence). If not, it is **unsafe**.

**Resource-request algorithm** (Pi asks for the vector Request[i]):
1. Request[i] <= Need[i]? If not, it is an **error**: Pi asked for more than its declared maximum.
2. Request[i] <= Available? If not, Pi must **wait**.
3. **Pretend** to grant: Available -= Request[i], Allocation[i] += Request[i], Need[i] -= Request[i].
4. Run the safety algorithm. If safe, the request is **granted**. If unsafe, undo step 3, and Pi waits.

## Example

Totals (A, B, C) = (9, 7, 9). Allocated = (6, 5, 7), so Available = **(3, 2, 2)**.

| Process | Allocation | Max | Need | Finishes | Work after it finishes |
|---|---|---|---|---|---|
| P0 | 1 1 2 | 5 4 4 | 4 3 2 | 5th | 9 7 9 |
| P1 | 2 0 1 | 3 2 2 | 1 2 1 | 1st | 5 2 3 |
| P2 | 1 2 0 | 6 2 3 | 5 0 3 | 2nd | 6 4 3 |
| P3 | 0 1 3 | 2 2 4 | 2 1 1 | 3rd | 6 5 6 |
| P4 | 2 1 1 | 4 3 3 | 2 2 2 | 4th | 8 6 7 |

Work starts at (3, 2, 2). P0 cannot go first, because its Need (4, 3, 2) is more than Work. P1 can: Work = (3, 2, 2) + (2, 0, 1) = (5, 2, 3). Then P2, P3, P4 and P0 follow. Safe sequence: **P1 -> P2 -> P3 -> P4 -> P0**.
- **P4 asks (1, 0, 1):** it fits Need (2, 2, 2) and Available. Pretend: Available = (2, 2, 1). Safety finds P1 -> P3 -> P4 -> P0 -> P2, so it is **granted**.
- **Then P0 asks (0, 2, 0):** it fits Need and Available. Pretend: Available = (2, 0, 1). No process's Need fits, so it is unsafe: P0 **waits**.
- P2 asks (3, 0, 0): only 2 A are free, so P2 waits. P1 asks (2, 0, 0): more than its Need (1, 2, 1), so **error**.

## Remember for exams

- For a request, check Need, then Available, then run safety on the pretend state.
- Good: no deadlock, nobody is killed. Bad: max needs must be known early, processes are assumed fixed, and each request costs O(m * n^2). So general OSes rarely use it.

---

Source: [Banker's Algorithm](https://www.geeksforgeeks.org/operating-systems/bankers-algorithm-in-operating-system-2/), [Handling Deadlocks](https://www.geeksforgeeks.org/operating-systems/handling-deadlocks/)

Previous: [4.6 Deadlock Avoidance: Safe State and Safe Sequence](06-deadlock-avoidance-safe-state.md) | [Chapter 4 home](README.md) | Next: [4.8 Deadlock Detection: Wait-for Graph](08-wait-for-graph.md)
