# 1.8 Multiprocessing and Multiprocessors

> **In one line:** A **multiprocessing OS** uses two or more CPUs in one computer, so programs really run at the same time.

## Simple idea

A **multiprocessor** is one kitchen with four cooks who share one fridge (shared memory).
A **multicomputer** is four restaurants that phone each other to share food (message passing).

## Multiprocessing operating system

- The CPUs share memory, the bus and the devices. The OS splits the work and gives each CPU a part.
- Goals: **speed** and **reliability** through **parallel processing**. If one CPU fails, the rest go on more slowly: **graceful degradation**.
- Bad: costly hardware, a complex OS, and idle CPUs if the work is split badly. Examples: UNIX, Linux, Solaris, macOS, Windows.

## Example: Amdahl's law

```text
Speedup = 1 / ((1 - P) + P / N)
```

P = the part of the program that can run in parallel, N = number of CPUs.
P = 0.8 and N = 4: Speedup = 1 / (0.2 + 0.2) = **2.5**, not 4. Even with endless CPUs it stays below 1 / 0.2 = **5**.

## Symmetric vs asymmetric multiprocessing

| Point | **Symmetric multiprocessing (SMP)** | **Asymmetric multiprocessing (AMP)** |
|---|---|---|
| Roles | All CPUs are equal; each runs the OS | One **master** CPU runs the OS; **slave** CPUs do the work they are given |
| Memory | All share one memory (**shared-memory multiprocessing**) | Need not share memory |
| If a CPU fails | The others go on | If the master fails, everything stops |
| Design | Complex (OS data must be locked) | Simple, but the master can become a bottleneck |

## Multiprocessor hardware

- In a **shared-memory multiprocessor** all CPUs use one memory. In a **distributed-memory multiprocessor** each CPU has its own. Aims: speed, fault tolerance, **application matching** (fit the hardware to the job).
- Three ways join CPUs to memory. A **time-shared common bus** lets one CPU use it at a time (slow, cheap). **Multiport memory** gives each CPU its own port (fast, costly). A **crossbar switch** puts a switch at every crossing (fastest, most costly).
- **Flynn's classification**: **SISD** is a normal CPU. **SIMD** runs one instruction on many data (GPUs). **MISD** is rare. In **MIMD** each CPU has its own instructions and data, like all multiprocessors.

## Tightly coupled vs loosely coupled systems

| Point | **Tightly coupled** (multiprocessor) | **Loosely coupled** (multicomputer) |
|---|---|---|
| Memory | One shared memory | Private memory for each processor |
| Talk by | Shared memory (fast) | **Message passing** over an **interconnection network** (slower) |
| Growth | Limited by **memory contention** (CPUs fight for memory) | Easy: add computers (**distributed computing**, clusters) |
| Needs | **Cache coherence** (all CPU caches agree) | Care with **network latency** (network delay) |
| Cost and programming | Costly hardware; easier to program | Cheaper; harder to program |

## Remember for exams

- Multiprogramming = many programs on one CPU. Multiprocessing = many CPUs (true parallelism).

---

Source: [Multi Processing Operating System](https://www.geeksforgeeks.org/operating-systems/multi-processing-operating-system/), [Introduction of Multiprocessor and Multicomputer](https://www.geeksforgeeks.org/computer-organization-architecture/introduction-of-multiprocessor-and-multicomputer/), [Loosely Coupled vs Tightly Coupled Multiprocessor System](https://www.geeksforgeeks.org/computer-organization-architecture/difference-between-loosely-coupled-and-tightly-coupled-multiprocessor-system/), [Types of Operating Systems](https://www.geeksforgeeks.org/operating-systems/types-of-operating-systems/)

Previous: [1.7 Multitasking and Time-Sharing](07-multitasking-and-time-sharing.md) | [Chapter 1 home](README.md) | Next: [1.9 Distributed and Network Operating Systems](09-distributed-and-network-os.md)
