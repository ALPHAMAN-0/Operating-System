# 7.15 Working Set Model

> **In one line:** The **working set** is the set of different pages a process used in its last Δ references.

## Simple idea

Think of the browser tabs you used in the last ten minutes. If they stay open, you hardly ever wait.
The working set is "the pages used lately". Keep them in RAM, and the process rarely faults.

## Definitions

- **Working-set window Δ** (delta): a fixed number of the latest references (e.g. 10,000). It counts references, not seconds.
- **WS(t, Δ)**: the set of *different* pages used in the last Δ references up to time t. **WSS(i)**: its size for process i.
- Δ too small misses part of the locality. Δ too large covers several localities. Δ infinite = every page ever used.

```text
D = WSS(1) + WSS(2) + ... + WSS(n)        D > m: thrashing        D ≤ m: no thrashing
```

D = total demand for frames; m = number of free frames.

## How the OS uses it

1. **Define** each process's working set with the window Δ.
2. Give each process as many frames as its WSS. When its locality changes, give or take frames.
3. If D > m, suspend (swap out) a process and share its frames. If D is well below m, start another process.

## Example

Δ = 5. The last row is the WSS at each time t.

```text
 t   :  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20
 page:  2  6  2  6  1  2  6  2  5  7  5  7  7  5  3  8  3  4  3  8
 WSS :  1  2  2  2  3  3  3  3  4  4  4  3  2  2  3  4  4  4  3  3
```

- t = 8: the last 5 pages are 6, 1, 2, 6, 2, so WS = {1, 2, 6} and WSS = 3.
- t = 11: the last 5 are 6, 2, 5, 7, 5, so WS = {2, 5, 6, 7}. The process is moving to a new locality.
- t = 14: WS = {5, 7}. t = 20: WS = {3, 4, 8}.
- System: 4 processes with WSS 3, 4, 2 and 5 give **D = 14**. With m = 12, D > m, so **suspend one process**.

## Implementing the working set (approximation)

- Exact tracking costs too much. Example: Δ = 12,000 references, a timer interrupt every 4,000 references, and 3 history bits per page.
- At each interrupt, shift each page's history bits, copy R into the newest bit, and clear R.
- A page with R or any history bit = 1 is in the working set. We cannot tell *when* inside an interval it was used.

## Working set vs page-fault frequency

The fault rate is low inside one locality. It jumps when the process moves to a new one, then falls again.

| Point | Working-set model | Page-fault frequency (PFF) |
|---|---|---|
| Measures | Which pages were used in the last Δ references | How often the process faults |
| Decision | Frames = WSS; suspend a process if D > m | More frames above the upper limit, fewer below the lower |
| Cost | Needs a timer and reference bits | Low: just count faults |
| Style | Indirect: fits the frames to the locality | Direct: controls the fault rate itself |

## Remember for exams

- WSS = the number of *different* pages in the window. Thrashing if **D > m**.

---

Source: [Working Set in Paging](https://www.geeksforgeeks.org/operating-systems/working-set-in-paging/), [Thrashing](https://www.geeksforgeeks.org/operating-systems/techniques-to-handle-thrashing/)

Previous: [7.14 Thrashing](14-thrashing.md) | [Chapter 7 home](README.md) | Next: [7.16 Summary and Practice](16-summary-and-practice.md)
