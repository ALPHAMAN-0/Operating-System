# 9.5 Summary and Practice

## Quick summary

- **Virtualization** runs many isolated virtual computers on one physical host.
- Key words: host, host OS, guest OS, virtual machine (VM), hypervisor (VMM), ISA, ABI.
- **Type 1** hypervisor: on bare metal, uses the ISA (native VM). **Type 2**: an app on a host OS, uses its ABI (hosted VM).
- Hardware-based virtualization uses CPU help (VT-x, AMD-V). Hybrid virtualization adds paravirtualized drivers.
- Server virtualization types: hypervisor-based, full, para, hardware-assisted, kernel-level (KVM), OS-level.
- **Containers** share the host kernel. Namespaces limit what they see; cgroups limit what they use.
- Containers are light and fast; VMs are safer and can run different OSes.
- A kernel crash stops every container, but only one VM.

## Formulas

```text
Number of instances = floor(free RAM / RAM per instance)
```

RAM per VM = guest OS + app. RAM per container = app + a small overhead. floor = round down.

## Practice questions

1. What is a hypervisor? Name two Type 1 and two Type 2 hypervisors.
   **Answer:** The software that makes and runs VMs. Type 1: VMware ESXi, Xen. Type 2: VirtualBox, VMware Workstation.
2. Why is software-only full virtualization slow, and how does the CPU help?
   **Answer:** Every privileged instruction is trapped and emulated in software. With VT-x or AMD-V, the CPU itself catches it and switches to the hypervisor.
3. What does para-virtualization need, and why can it not run every OS?
   **Answer:** The guest kernel must be changed to make hypercalls. Closed-source OSes cannot be changed.
4. A company needs a Windows program and a Linux web server on one server. Containers or VMs?
   **Answer:** VMs. Containers share the host kernel, so a Linux host cannot run a Windows container.
5. A host has 128 GB of RAM and keeps 8 GB. Each app needs 2 GB. A VM needs 3 GB more for its OS; a container needs 0.25 GB more. How many of each fit?
   **Answer:** Free RAM = 120 GB. VMs: 120 / 5 = **24**. Containers: 120 / 2.25 = 53.3, so **53**.

---

Source: [Operating System Tutorial](https://www.geeksforgeeks.org/operating-systems/operating-systems/)

Previous: [9.4 Containers: OS-Based Virtualization](04-containers-os-based-virtualization.md) | [Chapter 9 home](README.md) | Next chapter: [Chapter 10: Revision and Practice](../10-Revision-and-Practice/README.md)
