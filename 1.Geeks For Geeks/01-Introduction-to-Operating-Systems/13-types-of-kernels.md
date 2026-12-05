# 1.13 Types of Kernels

> **In one line:** Kernels differ in how much runs inside them: almost everything (**monolithic kernel**), very little (**microkernel**) or a mix (hybrid).

## Simple idea

A monolithic kernel is a shop where all workers sit in one room: fast, but one fire burns everything.
A microkernel is a tiny office; the other workers sit in separate rooms and pass notes.

## Types of kernels

| Type | What runs inside the kernel | Examples |
|---|---|---|
| Monolithic | All services (files, drivers, network) in one kernel space | Linux, Unix, BSD, MS-DOS |
| Microkernel | Only **IPC**, **basic scheduling** and **minimal memory management**. The rest run as **user-space server processes** | MINIX 3, QNX, L4, Mach 3.0 |
| Hybrid | Some services inside for speed, some outside for safety | Windows NT family, macOS and iOS (XNU) |
| Exokernel | It only protects and shares the hardware; apps manage it with **library operating systems** | MIT Aegis, XOK |
| Nanokernel | A tiny privileged part with only the most basic hardware help | KeyKOS, Adeos |

## Monolithic kernel vs microkernel

| Point | Monolithic kernel | Microkernel |
|---|---|---|
| Size | Large | Small |
| Speed | Faster (direct function calls) | Slower (messages, more mode switches) |
| If a service crashes | The whole system may crash | Only that server fails; it can be restarted |
| Security | Weaker: lots of code has full power | Better: little code runs in kernel mode |
| Adding a service | Harder: change the kernel | Easy: add a new server |

- Linux softens its weak point with **loadable kernel modules** (they still run in kernel space).
- Why a microkernel is slower: to read a file, a monolithic kernel needs about 2 user/kernel crossings. A microkernel sends 4 messages through the kernel: about 8 crossings.

## Remember for exams

- Linux = monolithic (with modules). Windows NT and macOS = hybrid. MINIX 3 and QNX = microkernel.

---

Source: [Kernel in Operating System](https://www.geeksforgeeks.org/operating-systems/kernel-in-operating-system/), [Monolithic Kernel and Key Differences From Microkernel](https://www.geeksforgeeks.org/operating-systems/monolithic-kernel-and-key-differences-from-microkernel/), [Microkernel in Operating Systems](https://www.geeksforgeeks.org/operating-systems/microkernel-in-operating-systems/)

Previous: [1.12 The Kernel: User Mode and Kernel Mode](12-the-kernel.md) | [Chapter 1 home](README.md) | Next: [1.14 The Shell](14-the-shell.md)
