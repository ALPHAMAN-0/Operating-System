# 6.27 Overlays

> **In one line:** **Overlays** run a program bigger than memory by keeping only the part needed **right now** in memory.

## Simple idea

A theatre has one small stage. Only the actors for the current scene stand on it. The others wait backstage and replace them in the next scene.

## How it works

1. Split the program into parts that are never needed at the same time.
2. Keep the common parts in memory all the time, and load only the part needed now.
3. When that part ends, load the next part into the same space.

It is the **programmer's job**: the OS does not help. A small routine, the **overlay driver**, loads and swaps the parts. Overlays were used before virtual memory, for example to run a big process in a small fixed partition.

## Example

A payroll program of 195 KB must run in a 110 KB partition. Its phases run one at a time: input 40 KB, salaries 70 KB, reports 55 KB. Always in memory: shared code and data 25 KB, plus the 5 KB overlay driver.
- Needs: 40 + 30 = 70 KB, 70 + 30 = **100 KB**, 55 + 30 = 85 KB. Minimum partition = **100 KB**, so it fits.

**Overlay tree question:** only one root-to-leaf path is in memory at a time. What is the smallest partition?

```text
            Root (4)
        A (6)         B (9)
     C (5)  D (8)  E (3)  F (4)
```

Paths: R+A+C = 15, R+A+D = **18**, R+B+E = 16, R+B+F = 17. **Answer: 18 KB**, although the whole program is 39 KB.

## Remember for exams

- Minimum memory = the largest root-to-leaf path. Overlays need no special hardware, but the design is manual and slow, and virtual memory replaced them (Chapter 7).

---

Source: [Overlays in Memory Management](https://www.geeksforgeeks.org/operating-systems/overlays-in-memory-management/)

Previous: [6.26 Kernel Memory: Slab Allocation](26-slab-allocation.md) | [Chapter 6 home](README.md) | Next: [6.28 Memory-Mapped Files](28-memory-mapped-files.md)
