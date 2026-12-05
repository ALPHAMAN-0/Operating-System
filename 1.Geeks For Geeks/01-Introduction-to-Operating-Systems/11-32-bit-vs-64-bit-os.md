# 1.11 32-bit vs 64-bit Operating Systems

> **In one line:** A **32-bit OS** can use at most 4 GB of memory; a **64-bit OS** can use far more.

## Simple idea

Every byte of memory has a house number.
A 32-bit CPU writes house numbers with 32 binary digits. A 64-bit CPU uses 64 digits, so it can name many more houses.

## Example: how much memory can n bits reach?

```text
Addressable memory = 2^n bytes      (n = number of address bits)
(2^30 = 1 G, 2^40 = 1 T, 2^60 = 1 E)
```

| Bits | Calculation | Memory |
|---|---|---|
| 32 | 2^2 x 2^30 | **4 GB** |
| 36 | 2^6 x 2^30 | 64 GB (32-bit CPUs with PAE) |
| 48 | 2^8 x 2^40 | 256 TB (virtual addresses on today's x86-64) |
| 64 | 2^4 x 2^60 | **16 EB** (about 18 quintillion bytes) |

## Key points

- **32-bit operating systems** can use only about 3 to 3.5 GB of RAM. Part of the 4 GB goes to devices (memory-mapped I/O).
- **Physical Address Extension (PAE)** lets a 32-bit machine hold more RAM, but each process still sees only 4 GB.
- **64-bit operating systems** can use much more than 4 GB. They also have more and wider registers (8 to 16 on x86-64).
- The number of **cores** (dual-core, quad-core) is a different thing: more cores do more work at once.
- A 64-bit CPU can run a 32-bit OS, but then RAM above 4 GB is wasted.

## 32-bit vs 64-bit OS

| Point | 32-bit OS | 64-bit OS |
|---|---|---|
| Address space | 2^32 bytes = 4 GB | 2^64 bytes = 16 EB (in theory) |
| CPU needed | A 32-bit or 64-bit CPU | A 64-bit CPU only |
| Programs it runs | 32-bit (on some systems also 16-bit) | 64-bit and 32-bit (WoW64 on Windows), not 16-bit |
| Drivers | 32-bit drivers | 64-bit drivers |
| Heavy work and security | Held back by the memory limit | Faster; more protections |

## Remember for exams

- Big RAM needs a 64-bit CPU AND a 64-bit OS.

---

Source: [Difference Between 32-bit and 64-bit Operating Systems](https://www.geeksforgeeks.org/operating-systems/32-bit-vs-64-bit-operating-systems/)

Previous: [1.10 Real-Time Systems and RTOS](10-real-time-systems-and-rtos.md) | [Chapter 1 home](README.md) | Next: [1.12 The Kernel: User Mode and Kernel Mode](12-the-kernel.md)
