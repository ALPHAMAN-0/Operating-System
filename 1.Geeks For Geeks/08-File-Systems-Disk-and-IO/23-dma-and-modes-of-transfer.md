# 8.23 DMA and Modes of DMA Transfer

> **In one line:** **DMA** (**Direct Memory Access**) lets a device move data to or from memory without the CPU copying every byte.

## Simple idea

A manager (the CPU) does not carry every box from the van (the device) to the store room (memory). She hires a courier (the DMA controller), gives the order and goes back to her own work.

## Steps

**Working of DMA:**
1. The CPU sets up the DMA controller (address, word count, direction, mode), then does other work.
2. The device sends a **DMA request (DREQ)** to the controller.
3. The controller sends **HOLD** (a bus request) to the CPU.
4. The CPU frees the bus and answers **HLDA** (Hold Acknowledge).
5. The controller signals the device (**DACK**), and data moves straight between the device and memory.
6. The controller gives the bus back. When the count reaches 0, it interrupts the CPU.

## Types

While the controller owns the bus, the CPU can do only work that needs no bus. How long depends on the **mode of transfer**. **The three modes:**
1. **Burst mode (block transfer):** the whole block moves at once. It is the fastest, but the CPU is blocked for the whole transfer.
2. **Cycle stealing mode:** the controller takes the bus for one word, then gives it back, again and again.
3. **Transparent (interleaving) mode:** the bus is used only when the CPU does not need it. The CPU is never blocked, but this is the slowest.

```text
Tx = time to prepare the data, Ty = time to move it over the bus
Burst          : % CPU blocked = Ty / (Tx + Ty) x 100   (100% during the burst itself)
Cycle stealing : % CPU blocked = (Ty / Tx) x 100
Transparent    : % CPU blocked = 0
```

Cycle stealing assumes the next word is prepared while one is sent. If not, use Ty / (Tx + Ty).

## Example

A device makes data at 5 MB/s, a word is 8 bytes, and moving one word takes 0.2 microseconds.
- Tx = 8 / (5 x 10^6) s = 1.6 microseconds per word. Cycle stealing: (0.2 / 1.6) x 100 = **12.5%**. Transparent: **0%**.
- Burst with a 4 KB block: preparing takes 819.2 microseconds, and sending 512 words takes 102.4. Blocked: 102.4 / 921.6 = **11.1%**.

## Remember for exams

- Burst = fastest, CPU fully blocked. Transparent = slowest, CPU never blocked.

---

Source: [Modes of DMA Transfer](https://www.geeksforgeeks.org/computer-organization-architecture/modes-of-dma-transfer/)

Previous: [8.22 Buffering, and Spooling vs Buffering](22-buffering-and-spooling-vs-buffering.md) | [Chapter 8 home](README.md) | Next: [8.24 Summary and Practice](24-summary-and-practice.md)
