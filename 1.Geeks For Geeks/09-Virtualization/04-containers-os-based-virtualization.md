# 9.4 Containers: OS-Based Virtualization

> **In one line:** **Operating-system-based virtualization** (**containerization**) runs many isolated **containers** on a **single OS kernel**, with no guest OS.

## Simple idea

VMs are separate houses. Containers are locked rooms inside one house.
All rooms share the same pipes and wires (the kernel), but each room has its own key.

## How it works

1. All containers share the host kernel. (Each VM has its own kernel.)
2. **Namespaces** decide what a container can **see**: its own process list, network, files and host name.
3. **Control groups (cgroups)** decide how much it can **use**: CPU, memory, disk and network.
4. Each container has its own root folder (the chroot idea). It reaches outside only through a shared folder or port.
5. **Host OS services and operations**: the host does backup, recovery and security (firewall, antivirus), and can join a directory service. Through it, containers use the network, CPU, devices (printer, webcam) and shared files.

Examples: Docker, LXC, OpenVZ, Linux-VServer, FreeVPS, Solaris Zones, FreeBSD jails.

## Pros and cons

- **Pros**: light (small overhead, fast start, low cost), portable, and easy to scale, manage and deploy.
- **Cons**: one shared kernel, so a kernel bug or break-in can hurt all containers. Isolation is weaker (they compete for resources), hardware access is poor, and they depend on the host kernel.

## Containers vs virtual machines

| Point | Containers (OS-based) | Virtual machines (hardware-based) |
|---|---|---|
| Kernel | One host kernel shared by all | Each VM has its own kernel |
| Different OSes on one host | No | Yes (Linux and Windows side by side) |
| Size and start-up | Megabytes; about a second | Gigabytes; tens of seconds or more |
| Isolation | Weaker (namespaces, cgroups) | Stronger (hardware level) |
| A kernel crash | Stops every container | Stops only that one VM |
| Best for | Microservices; hundreds of copies that start fast | Different OSes, old apps, untrusted code (or containers inside VMs) |

## Example: how many fit?

A server has 64 GB of RAM. The host keeps 4 GB, so 60 GB is free. Each app needs 1.5 GB.

| Option | RAM for one copy | Copies |
|---|---|---|
| VM | 2 GB guest OS + 1.5 GB app = 3.5 GB | 60 / 3.5 = 17.1, so **17 VMs** |
| Container | 1.5 GB app + 0.1 GB overhead = 1.6 GB | 60 / 1.6 = 37.5, so **37 containers** |

## Remember for exams

- Namespaces = what a container can see. Cgroups = how much it can use.
- Containers cannot run a different OS kernel; VMs can.
- Learning on a laptop: a Type 2 hypervisor. Building a cloud: Type 1 with hardware help.

---

Source: [Operating system  based Virtualization](https://www.geeksforgeeks.org/computer-networks/operating-system-based-virtualization/), [Hardware Based Virtualization](https://www.geeksforgeeks.org/computer-networks/hardware-based-virtualization/), [Types of Server Virtualization in Computer Network](https://www.geeksforgeeks.org/computer-networks/types-of-server-virtualization-in-computer-network/)

Previous: [9.3 Types of Server Virtualization](03-types-of-server-virtualization.md) | [Chapter 9 home](README.md) | Next: [9.5 Summary and Practice](05-summary-and-practice.md)
