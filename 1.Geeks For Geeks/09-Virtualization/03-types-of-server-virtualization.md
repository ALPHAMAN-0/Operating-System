# 9.3 Types of Server Virtualization

> **In one line:** **Server virtualization** splits one physical server into many virtual servers, and there are six main ways to do it.

## Simple idea

You can split one big classroom with real walls, with curtains, or just with separate tables.
Walls give the most privacy, but they cost the most.

## Types

| Type | How it works | Example |
|---|---|---|
| 1. **Hypervisor-based virtualization** | A hypervisor between the hardware and the OSes runs many VMs; good isolation, many OSes | VMware ESXi, Hyper-V, VirtualBox |
| 2. **Full virtualization** | **Complete emulation of the hardware**. The **unmodified** guest's privileged instructions are **trapped** and copied in software (**trap-and-emulate**) | VMware ESX Server, with its **Service Console** |
| 3. **Para-virtualization** | The guest OS is **modified and recompiled**, so it **knows** it is a VM and calls the hypervisor with **hypercalls** | Xen, with **Domain 0 (Dom0)** as the admin OS |
| 4. **Hardware-assisted virtualization** | **Processor extensions** in the CPU catch privileged instructions | Intel VT (Vanderpool), AMD-V (Pacifica) |
| 5. **Kernel-level virtualization** | The Linux kernel itself is the hypervisor. Each VM is a **user-space process**, linked by a **kernel device driver** (`/dev/kvm`) | KVM, User-Mode Linux (UML) |
| 6. **System-level (OS-level) virtualization** | Containers on **one OS kernel**, built on the Unix **chroot** idea (each gets its own root folder) | OpenVZ, Linux-VServer, FreeVPS |

## Virtualization techniques at a glance

| Technique | Guest changed? | Speed | Weak point |
|---|---|---|---|
| Full | No: any OS runs | Slow (emulation) | Complex setup; drivers are hard to install |
| Para | Yes | Fast | Closed-source OSes cannot be changed |
| Hardware-assisted | No | Fast | Needs VT-x or AMD-V, switched on in BIOS/UEFI |
| Hybrid | Only drivers added | Fast (fewer VM traps) | Needs CPU support |
| Kernel-level | No | Fast (reuses Linux scheduling, drivers) | Linux hosts only; KVM needs CPU support |
| OS-level | No guest OS at all | Fastest; live migration; **file-level copy-on-write (CoW)** | One kernel: no other OSes, a crash stops all |

## Remember for exams

- Full = unmodified guest + trap-and-emulate. Para = modified guest + hypercalls. Hardware-assisted = the CPU helps.

---

Source: [Types of Server Virtualization in Computer Network](https://www.geeksforgeeks.org/computer-networks/types-of-server-virtualization-in-computer-network/), [Hardware Based Virtualization](https://www.geeksforgeeks.org/computer-networks/hardware-based-virtualization/)

Previous: [9.2 Hypervisors and Hardware-Based Virtualization](02-hypervisors-and-hardware-based-virtualization.md) | [Chapter 9 home](README.md) | Next: [9.4 Containers: OS-Based Virtualization](04-containers-os-based-virtualization.md)
