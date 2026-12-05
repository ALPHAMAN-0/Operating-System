# 6.2 Random Access Memory (RAM)

> **In one line:** **Random Access Memory (RAM)**, or **read-write memory**, is the fast main memory for running programs; it forgets everything without power.

## Simple idea

RAM is your work desk. The things you work on now lie on it, close at hand. When you go home (power off), the desk is cleared.

## Key points

- "Random access": every location is reached in about the same time. (A tape must first wind to the right place.)
- RAM is **volatile**, **temporary** and **fast**. The OS copies a program from disk into RAM, and the CPU works on it there.
- **Size matters**: with too little RAM, the OS keeps moving data to disk (6.9), and the computer slows down.
- **RAM compared with other storage**: a hard disk is slow but permanent. ROM keeps fixed start-up code (6.3). Virtual memory uses disk as extra RAM, so it is much slower ([Chapter 7](../07-Virtual-Memory-and-Page-Replacement/README.md)).
- **A short history of RAM**: Williams tube (1947), core memory (1950s), one-transistor DRAM cell (1966-68), Intel 1103 chip (1970). Then SDRAM (1993), DDR (late 1990s), DDR2 to DDR4 (2003-2014) and DDR5 (2020).

## Types of RAM: SRAM and DRAM

| Point | **SRAM** (Static RAM) | **DRAM** (Dynamic RAM) |
|---|---|---|
| One bit is kept in | a flip-flop of about 6 transistors | 1 transistor + 1 capacitor (a tiny charge) |
| Refresh needed? | no, so it is "static" | yes, the charge leaks, so it is "dynamic" |
| Speed, density, cost per bit | faster, low density, expensive | slower, high density, cheap |
| Power | low, but more at high speed | less per bit, but refresh uses some |
| Used for | CPU cache | main memory |

- SRAM kinds: asynchronous (no clock), synchronous (clocked, faster), pseudo-static PSRAM (DRAM that refreshes itself), non-volatile NVSRAM, multi-port.
- DRAM kinds: SDRAM (follows the clock), DDR SDRAM (data on both clock edges), DDR2 to DDR5, ECC DRAM (fixes bit errors, for servers), RDRAM (Rambus).

## Remember for exams

- Cache uses **SRAM**; main memory uses **DRAM**. DRAM needs refresh. Both are volatile.

---

Source: [Random Access Memory (RAM)](https://www.geeksforgeeks.org/computer-science-fundamentals/random-access-memory-ram/), [Introduction to Memory and Memory Units](https://www.geeksforgeeks.org/computer-organization-architecture/introduction-to-memory-and-memory-units/)

Previous: [6.1 Memory Units and the Memory Hierarchy](01-memory-units-and-hierarchy.md) | [Chapter 6 home](README.md) | Next: [6.3 Read-Only Memory (ROM)](03-rom.md)
