# 4.8 Deadlock Detection: Wait-for Graph

> **In one line:** With single-instance resources, a deadlock is a cycle in the **wait-for graph (WFG)**, a graph of processes only.

## Simple idea

Draw an arrow from each child to the child who has the toy they want. If the arrows go round in a circle, those children are stuck.

## How it works

- **Detection** lets deadlocks happen, then finds them and recovers (4.10). It puts no rules on requests.
- Build the WFG from the RAG: remove the resource boxes, so `Pi -> R -> Pj` becomes `Pi -> Pj` ("Pi waits for Pj").
- There is a deadlock **if and only if** the WFG has a cycle. The processes on the cycle are deadlocked. The search costs about n^2 steps.
- **Other detection approaches:** a RAG cycle check and the matrix check (4.9). **System modelling** searches a model of all states for a stuck one. **Timestamping** uses process ages to decide who waits or rolls back.

## Example

P1 waits for R1 (held by P2), and P2 for R2 (held by P3). P3 waits for R3 (held by P1), and P4 for R4 (held by P5).
```text
  (P1) ----> (P2) ----> (P3)        (P4) ----> (P5)
    ^                     |
    +---------------------+
```

- P1 -> P2 -> P3 -> P1 is a cycle, so **P1, P2 and P3 are deadlocked**. P5 waits for nobody, so P4 will go on.
- The edges P1 -> P2, P1 -> P3 and P2 -> P3 look like a triangle, but never return to the start: **no cycle and no deadlock**.

## Key points

**Detection in distributed systems** (processes and resources on many machines, called sites):
- Each site has a **local** WFG. A deadlock may show only in the **global** WFG: all local graphs plus the edges between sites.
- Example: site S1 sees only P1 -> P2, and site S2 sees only P3 -> P4. With the edges P2 -> P3 and P4 -> P1 between sites, a global cycle appears.
- A **central coordinator** can join the local graphs. Or the search is **distributed**: a blocked process sends a "probe" message along the edges. If the probe comes back, there is a deadlock.
- Problems: high CPU cost (so it runs at intervals), graphs that change all the time, late detection, and false "phantom" deadlocks from delayed messages.

## Remember for exams

- A wait-for graph works only for single instances. With many instances, use the detection algorithm (4.9).

---

Source: [Wait For Graph Deadlock Detection](https://www.geeksforgeeks.org/computer-networks/wait-for-graph-deadlock-detection-in-distributed-system/), [Deadlock Detection And Recovery](https://www.geeksforgeeks.org/operating-systems/deadlock-detection-recovery/), [Resource Allocation Graph (RAG)](https://www.geeksforgeeks.org/operating-systems/resource-allocation-graph-rag-in-operating-system/)

Previous: [4.7 Banker's Algorithm](07-bankers-algorithm.md) | [Chapter 4 home](README.md) | Next: [4.9 Deadlock Detection Algorithm](09-deadlock-detection-algorithm.md)
