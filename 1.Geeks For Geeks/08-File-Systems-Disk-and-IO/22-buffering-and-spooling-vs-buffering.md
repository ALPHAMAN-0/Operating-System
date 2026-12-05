# 8.22 Buffering, and Spooling vs Buffering

> **In one line:** A **buffer** is a small memory area that holds data on its way; **buffering** smooths flow between fast and slow devices.

## Simple idea

A water tank on the roof fills slowly from the street pipe, yet the taps still get smooth water. A video player does the same: it downloads a few seconds ahead.

## Key points

- Why: **speed mismatch** (a slow network card feeds a fast disk) and **different transfer sizes** (small packets join into one message).
- Functions: **synchronisation** of devices with different speeds, **smoothing** of speed differences, and **efficient usage** of the system.
- The device fills a buffer while the CPU takes the data **asynchronously**. Then the buffer is **flushed** (emptied) and used again.
- A buffer may hold the *only* copy of data on its way. A cache holds an extra *copy* for reuse.
- **Good:** less waiting; smoother I/O. **Bad:** uses memory; too much data causes a **buffer overflow**.
- **Types of buffering:** **single** (one buffer), **double** (two used in turn, "ping-pong"), **circular** (a ring of buffers, the bounded buffer of Chapter 3).

## Spooling vs buffering

| Basis | Spooling | Buffering |
|---|---|---|
| Basic idea | I/O of one job overlaps the work of *another* job | I/O of a job overlaps the work of the *same* job |
| Data kept in | The disk (large) | A small part of main memory |
| Used for | Sharing a device among many jobs, even remote ones | Smoothing one transfer |
| After a crash | Jobs on disk survive | Data is lost |
| Complexity | More complex (needs a spooler) | Simpler |

## Example

T = time to input one block, C = time to compute on it, M = time to copy it to the process.

```text
No buffering     : time per block = T + C
Single buffering : time per block = max(T, C) + M
Double buffering : time per block = max(T, C)        (the copy is hidden)
```

With T = 8 ms, C = 5 ms and M = 1 ms, one block takes **13 ms**, **9 ms** and **8 ms**. For 100 blocks: 1,300, 900 and 800 ms.

## Remember for exams

- *Another* job = spooling. The *same* job = buffering.

---

Source: [Buffering in OS](https://www.geeksforgeeks.org/operating-systems/buffering-in-os/), [Spooling vs Buffering](https://www.geeksforgeeks.org/operating-systems/difference-between-spooling-and-buffering/), [Spooling in Operating System](https://www.geeksforgeeks.org/operating-systems/spooling-in-operating-system/)

Previous: [8.21 Spooling](21-spooling.md) | [Chapter 8 home](README.md) | Next: [8.23 DMA and Modes of DMA Transfer](23-dma-and-modes-of-transfer.md)
