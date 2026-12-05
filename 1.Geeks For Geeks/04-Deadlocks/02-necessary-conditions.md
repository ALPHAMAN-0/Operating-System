# 4.2 Necessary Conditions (Coffman Conditions)

> **In one line:** A deadlock can happen only if four **necessary conditions**, the **Coffman conditions**, are all true **at the same time**.

## Simple idea

A deadlock is like a cake that needs four ingredients. If even one ingredient is missing, there is no cake.

## Key points

A deadlock needs the four conditions together (named after E. G. Coffman, 1971):

| Condition | Simple meaning | Example from 4.1 |
|---|---|---|
| **Mutual exclusion** | A **non-shareable** resource: one process at a time | Only one process can use the scanner |
| **Hold and wait** | A process is **holding** a resource and waits for another | P1 holds the disk and waits for the scanner |
| **No preemption** | A resource cannot be **taken away by force**; only the holder gives it back | The OS cannot take the scanner from P2 |
| **Circular wait** | A closed circle: each process waits for the next one | P1 waits for P2, and P2 waits for P1 |

- The conditions are **necessary**: if any one is missing, a deadlock is impossible. Prevention (4.5) uses this.
- Circular wait already includes hold and wait. A shareable resource, like a read-only file, never causes a deadlock.
- One instance per resource: circular wait means a sure deadlock. Many instances: a circle may still be fine (4.3).
- Giving everything back and retrying can cause **livelock**: both processes retry at the same moment, forever.

## Remember for exams

- All four must hold at once. Break any one, and no deadlock can form.

---

Source: [Conditions for Deadlock in Operating System](https://www.geeksforgeeks.org/operating-systems/conditions-for-deadlock-in-operating-system/)

Previous: [4.1 What Is a Deadlock?](01-what-is-a-deadlock.md) | [Chapter 4 home](README.md) | Next: [4.3 Resource Allocation Graph (RAG)](03-resource-allocation-graph.md)
