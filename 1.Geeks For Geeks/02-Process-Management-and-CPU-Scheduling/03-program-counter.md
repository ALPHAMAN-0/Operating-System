# 2.3 Program Counter (PC)

> **In one line:** The **program counter (PC)** is a CPU register that holds the **memory address of the next instruction** to run.

## Simple idea

The PC is a bookmark in a library book. It points at the next line to read, not the line you are reading now.

## Key points

- Words: the **CPU (Central Processing Unit)** runs instructions. An **instruction** is one machine command, like "add two numbers". **Memory** holds data and instructions, and every byte has an **address**.
- Other names: **instruction pointer** (IP; EIP or RIP on x86), **instruction counter**, **instruction address register (IAR)**.
- Size: 16 bits on the Intel 8085 (64 KB of addresses); 32 or 64 bits on modern CPUs.
- Each cycle: fetch the instruction at the PC, move the PC on, then execute. Jumps, calls, returns and interrupts load a new PC.
- On reset the PC gets a fixed start address (0000H on the 8085). So the CPU always starts at the boot code in ROM.
- Example: the PC holds 2050H, where `LDA 3000H` (3 bytes) sits. After fetching it, the PC is **2053H**.
- On a context switch the OS saves the PC in the PCB, so the process later continues where it stopped.

## Remember for exams

- The PC holds the address of the *next* instruction, not the current one.

---

Source: [What is Program Counter?](https://www.geeksforgeeks.org/operating-systems/what-is-program-counter/)

Previous: [2.2 Stack vs Heap Memory](02-stack-vs-heap.md) | [Chapter 2 home](README.md) | Next: [2.4 Process Control Block (PCB) and Process Table](04-pcb-and-process-table.md)
