# 6.4 Cache Memory, Locality and AMAT

> **In one line:** **Cache memory** is a small, very fast memory between the CPU and RAM that keeps copies of recently used data.

## Simple idea

You keep the few books you use every day on your desk, not in the far library. The desk is small, but the book you need is usually already there.

## How it works

- Cache is made of SRAM. Its job is to cut the **average time to access memory**, because RAM is much slower than the CPU.
- The CPU looks in the cache first. **Cache hit**: the data is there, so it comes fast. **Cache miss**: it comes from RAM, and its **block** is copied into the cache.
- **Hit ratio** h = hits / total accesses, and the **miss ratio** = 1 - h. Example: 1880 hits in 2000 accesses give h = **0.94**.
- **Levels of cache**: **L1** is inside each core, smallest and fastest (2-64 KB), split into L1i (instructions) and L1d (data). **L2** is bigger and a bit slower. **L3** is the biggest, shared by all cores; not every CPU has it.
- **Locality of reference**: programs keep using the same data and the data next to it. **Temporal locality** (time): an item used now is used again soon, as in loops, so the cache keeps a copy. **Spatial locality** (space): nearby items are used soon, as in arrays, so the cache fetches a whole block (a 64-byte cache line).

## Average memory access time (AMAT)

```text
Simultaneous (parallel) access:    AMAT = h × Tc + (1 - h) × Tm
Hierarchical (sequential) access:  AMAT = Tc + (1 - h) × Tm
Two cache levels:                  AMAT = T1 + m1 × (T2 + m2 × Tm)
```

Tc, Tm = cache and memory time; h = hit ratio; T1, T2 and m1, m2 = L1 and L2 times and miss ratios. "Simultaneous" searches cache and RAM together; "hierarchical" goes to RAM only after a miss.

## Example

Tc = 4 ns, Tm = 120 ns, h = 0.90.
- Simultaneous: 0.90 × 4 + 0.10 × 120 = 3.6 + 12 = **15.6 ns**.
- Hierarchical: 4 + 0.10 × 120 = **16 ns**. Without a cache, every access would cost 120 ns.
- Two levels with T1 = 1, m1 = 0.1, T2 = 10, m2 = 0.2, Tm = 100: 1 + 0.1 × (10 + 0.2 × 100) = **4 ns**.

## Cache vs main memory

| Point | Cache | Main memory (RAM) |
|---|---|---|
| Made of, size, speed | SRAM, KB to MB, about 1-20 ns | DRAM, GB, about 50-100 ns |
| Place | inside the CPU chip | modules on the motherboard |
| Managed by | hardware, automatically | the OS decides; hardware does the access |

## Remember for exams

- No hint, or "RAM is used only on a miss": use the hierarchical formula. A higher hit ratio always means a lower AMAT.

---

Source: [Cache Memory](https://www.geeksforgeeks.org/computer-science-fundamentals/cache-memory/), [Locality of Reference](https://www.geeksforgeeks.org/computer-organization-architecture/locality-of-reference-and-cache-operation-in-cache-memory/)

Previous: [6.3 Read-Only Memory (ROM)](03-rom.md) | [Chapter 6 home](README.md) | Next: [6.5 What Is Memory Management?](05-memory-management-overview.md)
