# 4.9 Deadlock Detection Algorithm

> **In one line:** For resources with many instances, the **detection algorithm** checks each process's **current request** to find who is deadlocked now.

## Simple idea

The teacher asks each waiting child if the toy they want is free now. If yes, that child finishes and returns all toys. The children left at the end are stuck.

## Steps

For multiple-instance resources, the detection algorithm uses Available, Allocation and Request. Request[i][j] = k means Pi waits now for k more of type j.

1. Work = Available. Finish[i] = true if Pi holds nothing (Allocation[i] is all zeros), else false.
2. Find an i with Finish[i] = false and Request[i] <= Work. If there is none, go to step 4.
3. Work = Work + Allocation[i], Finish[i] = true. Go to step 2. (This is hopeful: if Pi later asks for more, the next run catches it.)
4. Every Pi with Finish[i] = false is deadlocked. If all are true, there is no deadlock. Cost: O(m * n^2).

## Example

Totals (X, Y, Z) = (6, 4, 5). Allocated = (4, 4, 4), so Available = **(2, 0, 1)**. Everyone holds something, so Finish starts all false.

| Process | Allocation | Request | Finishes | Work after it finishes |
|---|---|---|---|---|
| P0 | 1 1 0 | 0 2 0 | 4th | 5 4 3 |
| P1 | 2 0 1 | 0 0 1 | 1st | 4 0 2 |
| P2 | 0 1 1 | 2 0 0 | 2nd | 4 1 3 |
| P3 | 1 0 2 | 0 2 0 | 5th | 6 4 5 |
| P4 | 0 2 0 | 1 0 1 | 3rd | 4 3 3 |

P0 and P3 must wait at first: they need 2 Y, but Work has fewer. After P1, P2 and P4 finish, there is enough. All finish: **no deadlock**.
Now P4 asks for 2 more Y (Request = (1, 2, 1)). Only P1 and P2 finish (Work = (4, 1, 3)), so **P0, P3 and P4 are deadlocked**. Aborting P4 frees (0, 2, 0), and then P0 and P3 can finish.

## Safety algorithm vs detection algorithm

| | Safety algorithm (Banker's) | Detection algorithm |
|---|---|---|
| Question | Could a deadlock happen later? | Is there a deadlock now? |
| Compares Work with | Need[i] (future worst case) | Request[i] (what Pi waits for now) |
| Finish[i] starts | false for every process | true if Pi holds nothing |
| Runs | At every request | Now and then |

**When to run it:** on every request that must wait, which finds deadlocks at once but costs a lot. Or at fixed times, or when CPU use drops: cheaper, but later.

## Remember for exams

- Safety algorithm versus detection algorithm: Need vs Request. In detection, Finish[i] starts true only when Pi holds nothing (Allocation[i] = 0).

---

Source: [Deadlock Detection Algorithm in Operating System](https://www.geeksforgeeks.org/operating-systems/deadlock-detection-algorithm-in-operating-system/), [Deadlock Detection And Recovery](https://www.geeksforgeeks.org/operating-systems/deadlock-detection-recovery/)

Previous: [4.8 Deadlock Detection: Wait-for Graph](08-wait-for-graph.md) | [Chapter 4 home](README.md) | Next: [4.10 Recovery from Deadlock](10-recovery-from-deadlock.md)
