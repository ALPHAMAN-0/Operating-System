# 1.12 The Kernel: User Mode and Kernel Mode

> **In one line:** The **kernel** is the core of the OS; it runs in powerful **kernel mode**, and apps run in limited **user mode**.

## Simple idea

On a plane, passengers (the apps) may not touch the controls in the cockpit.
They must ask the crew (the kernel) for everything.

## User mode and kernel mode (dual-mode operation)

- The kernel is the bridge between apps and hardware. It is loaded first at boot and stays in memory.
- The CPU has a **mode bit**: 0 means **kernel mode**, 1 means **user mode**.
- **Privileged instructions** (direct I/O, set the timer, turn off interrupts, change the mode bit, halt) work only in kernel mode.
- A program enters kernel mode only through a system call (trap), an interrupt or an exception.
- If a user program tries a privileged instruction, the hardware traps to the OS. The OS may end it ("segmentation fault").
- Memory is split too: **kernel space** (only for the kernel) and **user space** (for apps).
- CPUs with virtualization support add a mode for the **Virtual Machine Manager (VMM)** (see [9.2](../09-Virtualization/02-hypervisors-and-hardware-based-virtualization.md)).

| Point | Kernel mode | User mode |
|---|---|---|
| Used by | The OS kernel | Apps |
| Rights | Full: all instructions, all memory, all hardware | Limited: must ask the kernel |
| A crash | Can stop the whole system | Kills only that program |

## Functions of the kernel

Process management, memory management, device management (drivers), file system management, resource management, security and access control, and **IPC** (inter-process communication).
A full OS = the kernel + a shell or GUI + file tools + network services + utilities.

## Remember for exams

- Mode bit 0 = kernel mode, 1 = user mode. Only system calls, interrupts and exceptions enter kernel mode.

---

Source: [Kernel in Operating System](https://www.geeksforgeeks.org/operating-systems/kernel-in-operating-system/), [Introduction to Operating System](https://www.geeksforgeeks.org/operating-systems/introduction-of-operating-system-set-1/)

Previous: [1.11 32-bit vs 64-bit Operating Systems](11-32-bit-vs-64-bit-os.md) | [Chapter 1 home](README.md) | Next: [1.13 Types of Kernels](13-types-of-kernels.md)
