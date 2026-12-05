# 1.19 BIOS vs UEFI and MBR vs GPT

> **In one line:** **BIOS** is the old start-up firmware (it boots MBR disks); **UEFI** is the modern one (it boots GPT disks).

## Simple idea

BIOS is like an old paper map, and UEFI is like a map app on a phone.
Both get you home, but the new one is faster, safer and knows bigger places.

## Functions of BIOS/UEFI during boot

- **POST**: test the hardware. **MBR/GPT handling**: find and load the boot loader.
- **System configuration**: a setup screen for the time, date, boot order, CPU and memory.
- **Security**: passwords and **Secure Boot**, which starts only signed, trusted boot loaders. The **TPM (Trusted Platform Module)** is a chip that keeps keys safe and records the boot steps.

## BIOS vs UEFI

| Point | BIOS (Basic Input/Output System) | UEFI (Unified Extensible Firmware Interface) |
|---|---|---|
| Age | Old | Modern |
| CPU mode at boot | 16-bit real mode | 32-bit or 64-bit mode |
| Disk scheme | MBR | GPT (it can also boot MBR in legacy mode) |
| Boot loader | Code inside the MBR | A `.efi` file in the ESP |
| Security and speed | Basic passwords; slower | Secure Boot and TPM; faster |

## MBR vs GPT

| Point | MBR | GPT |
|---|---|---|
| Where | Sector 0: 446 bytes of boot code + 64-byte table + 2-byte signature | At the start, plus a backup copy at the end |
| Partitions | 4 primary (or 3 primary + 1 extended) | 128 by default (on Windows) |
| Largest disk | 2 TB | About 9.4 ZB |
| Safety | One copy: if damaged, no boot | Backup copy and checksums (CRC) |

## Example: why MBR stops at 2 TB

```text
Largest MBR disk = 2^32 sectors x 512 bytes = 2^32 x 2^9 = 2^41 bytes = 2 TB
```

MBR stores sector numbers in 32 bits, and a sector is 512 bytes. So a 4 TB disk needs GPT, which uses 64-bit sector numbers.

## Remember for exams

- **Cold boot** = start from power-off. **Warm boot** = restart without cutting the power (it may skip some POST checks).

---

Source: [What Happens When We Turn on Computer?](https://www.geeksforgeeks.org/operating-systems/what-happens-when-we-turn-on-computer/)

Previous: [1.18 Booting: What Happens When You Turn On the Computer](18-booting.md) | [Chapter 1 home](README.md) | Next: [1.20 Summary and Practice](20-summary-and-practice.md)
