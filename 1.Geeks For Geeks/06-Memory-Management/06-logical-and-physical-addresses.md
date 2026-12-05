# 6.6 Logical vs Physical Address and the MMU

> **In one line:** The CPU makes **logical addresses**; the **MMU** hardware turns each one into a **physical address**, the real place in RAM.

## Simple idea

Your ticket says "seat 12 of my booking". Only the cinema staff know which real seat that is. The staff member who translates is the MMU.

## Logical address vs physical address

| Point | **Logical address** (or **virtual address**) | **Physical address** (real address) |
|---|---|---|
| Made by | the CPU, while the program runs | the MMU, by translating |
| Seen by the program? | yes (it usually starts at 0) | never directly |
| Can it change? | yes, its mapping can change | no, it is a fixed place in RAM |
| All of them form the | **logical address space** | **physical address space** |

**Similarities**: both name one location, both can be written in binary, hex or decimal, and both have a range set by their number of bits.

## The Memory Management Unit (MMU)

- The MMU is hardware inside the CPU chip. It translates every address at run time, checks access rights and holds the TLB (6.21).
- This gives **abstraction**: a program never needs to know where it really is. It is also **transparent**: the program does not notice.
- Paging translates with a **page table**, and segmentation with a **segment table**.
- The simplest MMU adds a **relocation register**: physical address = relocation register + logical address.

**Example:** relocation register = 52000. Logical address 1234 becomes 52000 + 1234 = **53234**. The program only ever sees 1234.

## Remember for exams

- With compile-time or load-time binding, logical = physical. With execution-time binding they differ, and the MMU translates (6.7).

---

Source: [Logical and Physical Address in Operating System](https://www.geeksforgeeks.org/operating-systems/logical-and-physical-address-in-operating-system/)

Previous: [6.5 What Is Memory Management?](05-memory-management-overview.md) | [Chapter 6 home](README.md) | Next: [6.7 Address Binding](07-address-binding.md)
