# 6.3 Read-Only Memory (ROM)

> **In one line:** **Read-Only Memory (ROM)** keeps its data without power and is mostly only read; it holds start-up code called **firmware**.

## Simple idea

ROM is like the instructions printed inside a washing machine lid. They stay there even when the machine is unplugged, and you only read them.

## Key points

- ROM is non-volatile and needs no battery. (The motherboard's coin battery runs the clock and keeps the BIOS settings.)
- It holds firmware such as BIOS/UEFI, the first code the CPU runs at boot. It is also inside calculators, microwaves, printers and cars.
- **Block diagram of a ROM**: a **2^k × n ROM** has k address lines in and n data lines out. It stores 2^k words of n bits.
- **Internal structure and working**: a **decoder** switches on exactly one line for the address. Then **n OR gates** build the n output bits. A link from that line to an OR gate stores 1, and no link stores 0.
- Examples: a 256 × 8 ROM has 8 address lines and stores 256 × 8 = **2048 bits**. In an 8 × 4 ROM, address 001 lights line m1; if m1 links to D2, D1 and D0, the output is **0111**.
- **Advantages and disadvantages of ROM**: it is safe from changes, reliable, cheap in bulk and fast to read at boot. But it is hard to change, small and slow to write, and erasable types wear out.

## Types of ROM

| Type | How it is written or erased | Rewritable? | Typical use |
|---|---|---|---|
| **MROM** (Mask ROM) | built in at the factory with a mask (costly for few chips) | no | old fixed firmware |
| **PROM** (Programmable ROM) | the user blows tiny fuses once (1956) | no, one time only | custom firmware, microcode |
| **EPROM** (Erasable PROM) | UV light erases the whole chip (1971) | yes, a limited number of times | old BIOS chips |
| **EEPROM** (Electrically Erasable PROM) | electrically, byte by byte (about 1983) | yes | BIOS settings, car key fobs |
| **Flash memory** | electrically, block by block (1984) | yes | USB drives, SSDs, phones |
| **PLD-based ROM** | configurable logic (FPGA, CPLD) | yes | custom hardware |

## RAM vs ROM vs hard drive

| Point | RAM | ROM | Hard drive |
|---|---|---|---|
| Keeps data without power? | no | yes | yes |
| Writing | free and fast | normally read only | free, but slower |
| Speed and size | fastest; GB | fast to read; MB | slow; GB to TB |
| Holds | running programs | firmware, boot code (often copied into RAM) | OS, programs, files |

## Remember for exams

- EPROM is erased by UV light, EEPROM electrically byte by byte, and flash block by block.

---

Source: [Read Only Memory (ROM)](https://www.geeksforgeeks.org/computer-organization-architecture/read-only-memory-rom/), [Introduction to Memory and Memory Units](https://www.geeksforgeeks.org/computer-organization-architecture/introduction-to-memory-and-memory-units/)

Previous: [6.2 Random Access Memory (RAM)](02-ram.md) | [Chapter 6 home](README.md) | Next: [6.4 Cache Memory, Locality and AMAT](04-cache-memory-and-locality.md)
