# 6.8 Memory Protection

> **In one line:** **Memory protection** stops a process from touching memory that is not its own, so the OS and the other processes stay safe.

## Simple idea

A building guard checks every visitor's key. Each tenant may enter only their own flat. Nobody may enter the manager's office.

## How it works: relocation and limit registers

- The **relocation register** holds where the process starts in RAM. The **limit register** holds the size of its logical addresses.
- Each logical address must be **less than the limit**. Then the MMU adds the relocation register.
- If not, the hardware raises a **trap** (an addressing error). The OS takes over and usually ends the process.
- The **dispatcher** loads both registers at each context switch. Only the kernel may do this (a privileged instruction).
- A variant uses a **base register** B and a limit L: an address a is legal only if B <= a < B + L.
- Why: a buggy or harmful program could overwrite the OS or other programs, crash the system or grab extra memory.

## Example

Relocation register = 40000, limit register = 12000.
- Logical 5000: 5000 < 12000, so physical = 40000 + 5000 = **45000**.
- Logical 12500: not below 12000, so the hardware **traps**. The access never reaches memory.

## Other protection methods

- **Protection keys**: blocks and programs carry keys, and access needs matching keys. **Protection rings**: ring 0 = kernel, ring 3 = user (x86), with gates for safe calls.
- **Capability-based addressing**: pointers become protected **capabilities** (address + rights) that only the kernel makes. **Masks**: an n-bit mask says which pages a program may use.
- **Segmentation**: each segment has a base, a limit and rights (x86 GDT and LDT). **Simulated segmentation**: a simulator checks each target address in software.
- **Dynamic tainting**: memory and its pointers get matching labels, and a mismatch is illegal. **Page protection bits** (read/write/execute and valid bits in each PTE, 6.20) are the main method today.

## Remember for exams

- The address must be below the limit register, or the hardware traps.

---

Source: [Memory Protection in Operating Systems](https://www.geeksforgeeks.org/operating-systems/memory-protection-in-operating-systems/)

Previous: [6.7 Address Binding](07-address-binding.md) | [Chapter 6 home](README.md) | Next: [6.9 Swapping and Swap Space](09-swapping-and-swap-space.md)
