# 1.1 What Is an Operating System?

> **In one line:** An **operating system (OS)** is the main program that runs the computer and lets all other programs use it safely.

## Simple idea

Think of a school.
The students are the apps: games, the browser, the music player.
The rooms, books and teachers are the hardware: CPU, memory, disk.
The **principal** decides who uses which room and when. The OS is that principal.

## Picture: layers of a computer system

```text
   Users (people, or other computers)
        |
   Application programs (browser, game, editor)
        |
   System programs (compiler, loader, shell, utilities)
        |
   Operating system (kernel)   <- the manager in the middle
        |
   Hardware (CPU, RAM, disk, keyboard)
```

## Key points

- Each layer uses the layer below it. **Application programs** do one job for you. **System programs** help build and run software.
- **Main parts: kernel and shell.** The **kernel** is the core that controls the hardware. The **shell** reads your commands.
- You talk to the OS through an **interface**: a **CLI** (you type commands, like Bash) or a **GUI** (you click windows and icons).
- At power-on, a small **boot program** loads the OS. The kernel then stays in memory until you switch off.
- **Goals of an OS**: the **primary goals** are convenience, running programs, sharing **resources** fairly and security. The **secondary goals** are efficiency and **reliability**.
- **Common operating systems**: Windows (Microsoft), macOS and iOS (Apple), Linux (Linus Torvalds, 1991), Unix (AT&T Bell Labs, 1970s), Android (Google), MS-DOS (early PCs).
- **Choosing an operating system**: look at price, ease of use, compatibility (your apps and devices) and security.

## Remember for exams

- **Three roles of an OS**: first, it is a **resource manager** that shares the CPU, memory and devices fairly.
- It is an **extended machine**: it hides messy hardware behind easy ideas like files.
- It is a **control program**: it watches programs and stops errors and misuse.

---

Source: [Operating System Tutorial](https://www.geeksforgeeks.org/operating-systems/operating-systems/), [Introduction to Operating System](https://www.geeksforgeeks.org/operating-systems/introduction-of-operating-system-set-1/), [Functions of Operating System](https://www.geeksforgeeks.org/operating-systems/functions-of-operating-system/), [Need and Functions of Operating Systems](https://www.geeksforgeeks.org/operating-systems/need-and-functions-of-operating-systems/)

[Chapter 1 home](README.md) | Next: [1.2 Need and Functions of an OS](02-need-and-functions-of-an-os.md)
