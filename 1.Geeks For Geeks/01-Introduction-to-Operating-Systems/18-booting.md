# 1.18 Booting: What Happens When You Turn On the Computer

> **In one line:** **Booting** is the chain of steps from pressing the power button to seeing the login screen.

## Simple idea

Think of opening a shop in the morning. The lights come on, a guard checks everything, and the manager unlocks the office.
The manager opens each department, and at last the doors open for customers.

## The boot steps

1. **Power**: the power supply gives stable power. The CPU starts at a fixed address, the **reset vector**, inside the **firmware** (a small program in ROM or flash memory).
2. **BIOS/UEFI and POST**: the firmware runs the **Power-On Self-Test (POST)** to check the CPU, RAM, video card and disks. A problem shows a message or **beep codes**.
3. **Boot loader**: the firmware picks a disk using the **boot order**.
   - **BIOS systems** read the **Master Boot Record (MBR)**, the first 512-byte sector of the disk.
   - **UEFI systems** read the **GUID Partition Table (GPT)** and run a file from the **EFI System Partition (ESP)**.
   - The **boot loader** (GRUB, Windows Boot Manager) loads the kernel into RAM. It may let you choose an OS.
4. **Kernel**: it sets up memory and drivers, mounts the root file system and starts the first process, **init** (process ID 1).
5. **Daemons**: init, today usually **systemd**, starts background services called **daemons**: network, printing, logging, display.
6. **Login**: you log in and get a desktop or a shell.

## SysV runlevels

The old init picks a **runlevel** (a working mode). systemd uses **targets** instead and starts services in parallel, so booting is faster.

| Runlevel | Meaning | systemd target |
|---|---|---|
| 0 | Shut down | `poweroff.target` |
| 1 | Single user, for repairs | `rescue.target` |
| 2, 3, 4 | Multi-user, text mode (3 = with network) | `multi-user.target` |
| 5 | Multi-user with a graphical login | `graphical.target` |
| 6 | Reboot | `reboot.target` |

## Remember for exams

- Power, BIOS/UEFI, POST, boot device, MBR or GPT/ESP, boot loader, kernel, init/systemd, daemons, login.

---

Source: [What Happens When We Turn on Computer?](https://www.geeksforgeeks.org/operating-systems/what-happens-when-we-turn-on-computer/), [Kernel in Operating System](https://www.geeksforgeeks.org/operating-systems/kernel-in-operating-system/), [Microkernel in Operating Systems](https://www.geeksforgeeks.org/operating-systems/microkernel-in-operating-systems/)

Previous: [1.17 Handling Interrupts](17-handling-interrupts.md) | [Chapter 1 home](README.md) | Next: [1.19 BIOS vs UEFI and MBR vs GPT](19-bios-uefi-mbr-and-gpt.md)
