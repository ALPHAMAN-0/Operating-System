# 2.2 Stack vs Heap Memory

> **In one line:** The **stack** holds function-call data and frees itself; the **heap** holds memory asked for at run time.

## Simple idea

The stack is a pile of plates: you add and take plates only at the top. The heap is a storeroom: you ask for a box of any size, and you must give it back.

## Stack vs heap

| Point | Stack | Heap |
|---|---|---|
| Given and freed | Automatically, on function call and return | On request (`malloc`, `new`); freed with `free`, `delete` or a garbage collector |
| Order and speed | LIFO (last in, first out); very fast | Any order; slower (find a block, go through pointers) |
| Size | Small fixed limit (a few MB) | Large (as much as the OS gives) |
| Who can use it | Only that function, until it returns | Any code with a **pointer**, until it is freed |
| Typical error | Stack overflow (deep recursion) | Memory leak, fragmentation, dangling pointer |

## Heap memory in detail

- Also called **dynamic memory**: block sizes are chosen at run time. Like the stack, it is in RAM.
- **Memory leak**: a block is never freed, so nobody can use it. **Fragmentation**: free space breaks into small pieces.
- **Garbage collection (GC)**: in Java, C# and Python, a **garbage collector** frees objects no code can reach. Java may call `finalize()` first (now deprecated). GC pauses are hard to predict.
- **Advantages of the heap**: very large; data outlives the function; any code can reach it.
- **Disadvantages of the heap**: slower; must be freed by hand in C/C++; can run out and fragment.
- The heap **memory area** is not the heap **data structure** (the binary heap). They only share a name.

## Remember for exams

- Size unknown until run time, or very big data: use the heap.

---

Source: [What is a Memory Heap?](https://www.geeksforgeeks.org/operating-systems/what-is-a-memory-heap/), [Process in Operating System](https://www.geeksforgeeks.org/operating-systems/process-in-operating-system/)

Previous: [2.1 What Is a Process?](01-what-is-a-process.md) | [Chapter 2 home](README.md) | Next: [2.3 Program Counter (PC)](03-program-counter.md)
