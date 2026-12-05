# 9.2 Hypervisors and Hardware-Based Virtualization

> **In one line:** **The hypervisor** runs the VMs: **Type 1** sits on the bare hardware, and **Type 2** runs on top of a host OS.

## Simple idea

The hypervisor is the building manager from 9.1.
It catches the guests' privileged instructions, shares memory and CPU time, and gives each VM virtual hardware.

## Type 1 and Type 2 hypervisors

| Point | Type 1 (bare-metal, native) | Type 2 (hosted) |
|---|---|---|
| Runs on | The bare hardware, in place of an OS | A host OS, like a normal app |
| The VM is called | A **native virtual machine** | A **hosted virtual machine** |
| Talks to | The hardware's ISA directly | The host OS through its ABI (system calls) |
| Speed and safety | Near real speed; strong isolation | Slower; only as safe as the host OS |
| Used for | Data centres and cloud | Desktops, testing, learning |
| Examples | VMware ESXi, Hyper-V, Xen | VirtualBox, VMware Workstation, Parallels Desktop |

## Hardware-based virtualization

**Hardware-based (hardware-level) virtualization** uses help built into the CPU, so the guest OS runs **unchanged** and fast. Such CPUs give the VMM its own special mode, next to user mode and kernel mode ([1.12](../01-Introduction-to-Operating-Systems/12-the-kernel.md)).

- **Features**: **isolation**, security, near-real speed, flexible sharing, and many OSes **consolidated** onto fewer machines.
- A **snapshot** saves a VM's whole state. **Live migration** moves a running VM to another host.
- Problems: every driver must suit the hypervisor (Hyper-V avoids this by using normal Windows drivers). It needs Intel VT-x or AMD-V. An unmodified guest causes many **VM traps** (costly jumps to the hypervisor).
- Fix: add **paravirtualized drivers** (disk, network) to the guest. This mix is **hybrid virtualization**.

## Remember for exams

- Type 1 = bare metal (ESXi, Hyper-V, Xen). Type 2 = on a host OS (VirtualBox, VMware Workstation).

---

Source: [Hardware Based Virtualization](https://www.geeksforgeeks.org/computer-networks/hardware-based-virtualization/), [Types of Server Virtualization in Computer Network](https://www.geeksforgeeks.org/computer-networks/types-of-server-virtualization-in-computer-network/)

Previous: [9.1 What Is Virtualization?](01-what-is-virtualization.md) | [Chapter 9 home](README.md) | Next: [9.3 Types of Server Virtualization](03-types-of-server-virtualization.md)
