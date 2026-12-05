# 4.13 Deadlock-Free Condition (Minimum Resources)

> **In one line:** With P processes that each need at most N units, `P * (N - 1) + 1` units make a deadlock impossible.

## Simple idea

Each child needs 3 crayons to draw. In the worst case, every child holds 2 and waits for 1 more. One spare crayon lets one child finish and return 3, and then everyone can finish.

## How it works

```text
Deadlock-free  if  R >= P * (N - 1) + 1
R = units of the resource, P = processes, N = most units one process needs
```

- Worst case: every process holds N - 1 units, so P * (N - 1) units are in use.
- If R = P * (N - 1), nothing is free and all wait: a deadlock is possible. One more unit lets one process finish and free everything, and then all finish.

**Variants:**
1. **Different maximum needs** N1, ..., NP: deadlock-free if R >= (N1 - 1) + ... + (NP - 1) + 1. This is the same as N1 + ... + NP < R + P.
2. **Maximum number of processes**: P_max = floor((R - 1) / (N - 1)).
3. **Largest per-process need**: N_max = floor((R - 1) / P) + 1.

## Example

```text
P = 4 processes, each needs N = 3 units:
R = 8:  P1[x x _]  P2[x x _]  P3[x x _]  P4[x x _]   free 0 -> DEADLOCK possible
R = 9:  same, but free 1 -> P1 gets it, finishes, frees 3 -> all finish
```

So the answer is R = 4 * 2 + 1 = **9 units**. Needs 3, 4 and 6 give R >= 2 + 3 + 5 + 1 = **11**. With R = 10 and N = 4: P <= 9 / 3, so **3 processes**.

**A deadlock-free Dining Philosophers program** (5 philosophers, 5 forks, Chapter 3):
- **Resource ordering**: each philosopher picks up the **lower-numbered** fork first. Philosopher 4 (forks 4 and 0) takes fork 0 first, so the circle breaks.
- **Limit the number of competitors**: 5 philosophers need 5 * 1 + 1 = 6 forks. With at most 4 at the table, 4 * 1 + 1 = 5 forks are enough.

## Remember for exams

- `R >= P * (N - 1) + 1`. With different needs: the sum of needs < R + P.

---

Source: [Program for Deadlock Free Condition in Operating System](https://www.geeksforgeeks.org/operating-systems/program-for-deadlock-free-condition-in-operating-system/)

Previous: [4.12 Resource Allocation Techniques for Processes](12-resource-allocation-techniques.md) | [Chapter 4 home](README.md) | Next: [4.14 Summary and Practice](14-summary-and-practice.md)
