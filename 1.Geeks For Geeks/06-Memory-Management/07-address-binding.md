# 6.7 Address Binding

> **In one line:** **Address binding** means fixing the real memory addresses of a program's code and data, at compile time, load time or execution time.

## Simple idea

A concert seat can be fixed when the ticket is printed, at the door, or even changed during the show. Binding is deciding when a program's seat in memory is fixed.

## How it works

Addresses change form step by step:
1. **Symbolic addresses** in the source code, like the variable name `count`.
2. **Relocatable addresses** from the compiler, like "40 bytes from the start of this module".
3. **Absolute addresses** (physical addresses), like 74040, from the loader or the MMU.

Path: source -> compiler -> object module -> linker -> load module on disk -> loader -> program in memory. Example: a program placed at base 3000 has logical addresses 0, 12, 40 at physical 3000, 3012, 3040.

## Compile time vs load time vs execution time

| Point | Compile-time binding | Load-time binding | Execution-time (dynamic) binding |
|---|---|---|---|
| Who binds | the compiler | the **loader** (and linker) | the MMU, at every access |
| Code made | **absolute code** | **relocatable code** | relocatable (logical) code |
| Can the program move? | no, it must be **recompiled** | no, it must be **reloaded** | yes, even while running |
| Logical = physical? | yes | yes | no |
| Example | MS-DOS `.COM` programs | programs placed at load | Windows, Linux, Unix |

## Remember for exams

- Only **execution-time binding** (it needs MMU hardware) allows compaction (6.17) and swapping back into a new place (6.9).

---

Source: [Address Binding and its Types](https://www.geeksforgeeks.org/operating-systems/address-binding-and-its-types/)

Previous: [6.6 Logical vs Physical Address and the MMU](06-logical-and-physical-addresses.md) | [Chapter 6 home](README.md) | Next: [6.8 Memory Protection](08-memory-protection.md)
