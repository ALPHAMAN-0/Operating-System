# 1.16 Interrupts and Their Types

> **In one line:** An **interrupt** is a signal that needs the CPU now; the CPU pauses, runs a handler, then goes back.

## Simple idea

Checking the front door every minute is **polling**.
A doorbell is an interrupt: you keep working and go to the door only when it rings.

## Key points

- The handler is the **Interrupt Service Routine (ISR)**, a part of the kernel.
- A device asks on an **Interrupt Request line (IRQ, also called IRL)**. An **interrupt controller** finds and ranks the requests.
- The CPU normally **finishes the current instruction** first.

## Types of interrupts

- **Hardware interrupts** come from devices: the keyboard, disk, network card and timer.
  - **Maskable interrupts** can be switched off, with bits in the **interrupt mask register**.
  - **Non-maskable interrupts (NMI)** can never be switched off. They are for emergencies (memory error, power failure).
  - **Spurious interrupts** have no real source (for example electrical noise).
- **Software interrupts** come from the running program. They are also called **traps** or **exceptions**.
  - A trap asks the OS for a service: every system call uses one.
  - An exception is an error, like divide by zero or a bad memory access.
  - Kinds of exceptions: **faults** are fixed and the instruction is retried (a page fault). Traps are reported after the instruction (a breakpoint). **Aborts** cannot be fixed.

## Hardware interrupt vs trap vs exception

| Point | Hardware interrupt | Trap | Exception |
|---|---|---|---|
| Comes from | A device or the timer | An instruction that asks for a service | An error in an instruction |
| Timing | Any time (asynchronous) | A known place (synchronous) | A known place (synchronous) |
| Example | Key press, timer tick | The `read()` system call | Divide by zero, page fault |
| Afterwards | The program goes on | The next instruction runs | Retry the instruction, or end the program |

## Remember for exams

- A trap is synchronous and comes from the program. A hardware interrupt is asynchronous and comes from a device.

---

Source: [Interrupt In Operating System](https://www.geeksforgeeks.org/operating-systems/interrupts/), [Multitasking Operating System](https://www.geeksforgeeks.org/operating-systems/multitasking-operating-system/), [Time Sharing Operating System](https://www.geeksforgeeks.org/operating-systems/time-sharing-operating-system/)

Previous: [1.15 System Calls](15-system-calls.md) | [Chapter 1 home](README.md) | Next: [1.17 Handling Interrupts](17-handling-interrupts.md)
