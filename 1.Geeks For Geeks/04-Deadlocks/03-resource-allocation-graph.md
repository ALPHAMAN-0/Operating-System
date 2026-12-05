# 4.3 Resource Allocation Graph (RAG)

> **In one line:** A **resource allocation graph (RAG)** shows who holds which resource and who waits for which. A deadlock shows up as a loop.

## Simple idea

The teacher draws arrows on the board: who has which toy, and who wants which toy. If the arrows make a closed loop, those children may be stuck.

## How it works

- **Vertices and edges:** a circle `(P1)` is a process. A box `[R1 o o]` is a resource type, with one dot `o` per instance.
- A **request edge** `(P1) -> [R1]` means P1 waits for R1. An **assignment edge** `[R1] -> (P1)` means P1 holds one instance of R1.
- When a request is granted, its edge turns around into an assignment edge. A release deletes the edge.
- A **single-instance** resource has one dot. A **multi-instance** resource has several dots.

```text
  [R1 o] --assigned--> (P1)      P1 holds R1 and wants R2.
     ^                   |       P2 holds R2 and wants R1.
     | request           | request
     |                   v       Cycle P1 -> R2 -> P2 -> R1 -> P1,
   (P2) <--assigned-- [R2 o]     single instances: DEADLOCK
```

## Example

A and B have **multiple instances** (2 each). P1 holds an A and wants a B. P2 holds a B and wants an A. P3 holds the other A, P4 holds the other B, and they want nothing.
- There is a cycle P1 -> B -> P2 -> A -> P1, and nothing is free. But P3 and P4 finish and free one A and one B. Then P1 and P2 finish: **no deadlock**.
- If P3 also wanted a B and P4 an A, nobody could finish: all four would be deadlocked. Big graphs are checked with matrices instead (4.9).

## Remember for exams

- **Reading a RAG:** no cycle means no deadlock. A cycle is a sure deadlock only if every resource has one instance. With many instances, a cycle is necessary but not sufficient.
- Only assignment edges (no request edges) means nobody waits, so there is no deadlock.

---

Source: [Resource Allocation Graph (RAG)](https://www.geeksforgeeks.org/operating-systems/resource-allocation-graph-rag-in-operating-system/)

Previous: [4.2 Necessary Conditions (Coffman Conditions)](02-necessary-conditions.md) | [Chapter 4 home](README.md) | Next: [4.4 Methods for Handling Deadlocks and the Ostrich Algorithm](04-methods-for-handling-deadlocks.md)
