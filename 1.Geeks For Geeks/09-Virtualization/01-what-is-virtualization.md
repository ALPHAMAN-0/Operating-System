# 9.1 What Is Virtualization?

> **In one line:** **Virtualization** makes software copies of real things (a computer, a disk, a network), so one machine can run many virtual computers.

## Simple idea

One building has many flats. Each family (a virtual machine) has its own door and lock.
A building manager (the **hypervisor**) shares the water, power and space fairly.

## Key terms

| Word | Simple meaning |
|---|---|
| **Host** and **host OS** | The real machine, and an OS installed directly on it |
| **Virtual machine (VM)** | A software copy of a whole computer |
| **Guest OS** | The OS that runs inside a VM |
| **Hypervisor** (VMM) | The **Virtual Machine Monitor** (or Manager): it makes, runs and separates the VMs |
| **ISA** (Instruction Set Architecture) | The instructions a CPU understands |
| **ABI** (Application Binary Interface) | What an OS offers to programs: its system calls |
| **Container** | A closed space for apps that shares the host's kernel (see 9.4) |

## Traditional virtualization architecture (using VMs)

From the bottom: hardware (the host), a host OS (only in hosted setups), the hypervisor, and then the VMs.
Each VM carries its **own OS**. The **VM management layer** makes the VMs, shares out resources and keeps them apart.

## Why virtualize?

- **Hardware utilisation** and lower cost: most servers sit idle, so one machine can do the work of many.
- **Flexibility** (make or move a VM in minutes) and **isolation** (a crash stays inside one VM).

## Remember for exams

- A VM has its own OS, so VMs use more memory and disk than containers.

---

Source: [Operating system  based Virtualization](https://www.geeksforgeeks.org/computer-networks/operating-system-based-virtualization/), [Hardware Based Virtualization](https://www.geeksforgeeks.org/computer-networks/hardware-based-virtualization/), [Types of Server Virtualization in Computer Network](https://www.geeksforgeeks.org/computer-networks/types-of-server-virtualization-in-computer-network/)

[Chapter 9 home](README.md) | Next: [9.2 Hypervisors and Hardware-Based Virtualization](02-hypervisors-and-hardware-based-virtualization.md)
