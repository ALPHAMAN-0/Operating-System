# 4.6 Deadlock Avoidance: Safe State and Safe Sequence

> **In one line:** **Deadlock avoidance** grants a request only if the system stays in a **safe state**, where every process can still finish.

## Simple idea

A careful bank has limited cash. It lends money only if it could still pay every customer the rest of their credit limit, one after another.

## Key points

- Each process declares its **maximum need** (max claim) in advance.
- At each request the OS checks the **resource-allocation state**: what is free, what each process holds, and what each may still ask for.
- **Safe sequence**: an order of all processes where each one's remaining need fits in the free resources **plus** what the earlier processes give back.
- **Safe** state: a safe sequence exists, so no deadlock can happen. **Unsafe** state: no safe sequence exists.
- Unsafe is not deadlock, because processes may give resources back early. But the OS can no longer promise that all will finish.

## Example

One resource type, 10 units. P1 holds 4 (max 8), P2 holds 2 (max 3), P3 holds 2 (max 6). Free = 10 - 8 = 2.
- P2 needs 1: it finishes, free = 4. P3 needs 4: free = 6. P1 needs 4: free = 10. Safe sequence **P2 -> P3 -> P1**: **safe**.
- Now P3 asks for 2 more. Pretend to give them: free = 0, needs are 4, 1 and 2. Nobody can finish, so it would be **unsafe**. P3 must **wait**, even though 2 units are free.

**Single-instance resources: the resource-allocation-graph algorithm.** A dashed **claim edge** `P - - > R` means "P may ask for R later". A request is granted only if the new assignment edge makes no cycle (claim edges count too). The cycle search costs about n^2 steps.

## Remember for exams

- Safe: deadlock impossible. Unsafe: deadlock possible, not certain. Deadlock states are a small part of the unsafe states.

---

Source: [Banker's Algorithm](https://www.geeksforgeeks.org/operating-systems/bankers-algorithm-in-operating-system-2/), [Handling Deadlocks](https://www.geeksforgeeks.org/operating-systems/handling-deadlocks/)

Previous: [4.5 Deadlock Prevention](05-deadlock-prevention.md) | [Chapter 4 home](README.md) | Next: [4.7 Banker's Algorithm](07-bankers-algorithm.md)
