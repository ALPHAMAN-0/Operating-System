# 6.26 Kernel Memory: Slab Allocation

> **In one line:** **Slab allocation** keeps ready-made, reusable slots for each kind of kernel object, so there is almost **no fragmentation**.

## Simple idea

An egg carton holds only eggs, and every egg fits its slot exactly. Taking an egg out or putting one back is instant.

## How it works

- **Slab**: one or more physically contiguous pages that hold objects of one kind.
- **Cache**: a store of ready-made **objects** of one kernel type, made of one or more slabs. There is one cache per type: process descriptors, file objects, semaphores.
- A new cache gets slabs whose objects are all marked **free**. A request gets a free object from the right cache, now marked **used**.
- On release, the object is marked free and stays in its cache for the next request.
- In Linux a slab is **full** (all used), **empty** (all free) or **partial**. A request uses a partial slab first, then an empty one, else a new slab (often from the buddy system).

## Example

An 8 KB slab (two 4 KB pages) with 640-byte objects holds floor(8192 / 640) = **12 objects** (7,680 B). The last 512 B are unused.

## Buddy system vs slab allocation

| Point | Buddy system | Slab allocation |
|---|---|---|
| Unit | power-of-two blocks of pages | fixed-size objects of one type |
| Main waste | internal (rounding up) | almost none |
| Speed | fast split and merge | very fast reuse |
| Used for | contiguous pages | frequently used kernel objects |

## Remember for exams

- Slab allocation is fast, **efficient** and avoids fragmentation. It came from Solaris, and Linux uses it (its newer default is SLUB).

---

Source: [Allocating kernel memory (buddy system and slab system)](https://www.geeksforgeeks.org/operating-systems/operating-system-allocating-kernel-memory-buddy-system-slab-system/)

Previous: [6.25 Kernel Memory: The Buddy System](25-buddy-system.md) | [Chapter 6 home](README.md) | Next: [6.27 Overlays](27-overlays.md)
