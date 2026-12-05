# 1.14 The Shell

> **In one line:** The **shell** is the program that takes your commands and asks the kernel to carry them out.

## Simple idea

The shell is like a waiter in a restaurant.
You give your order in your own words. The waiter takes it to the kitchen (the kernel) and brings back the food.

## Types of shells

- **Command-line shells (CLI)**: you type. They are light and fast, and developers love them. Text shells can also run **scripts**.
- CLI examples: **sh** (the first Unix shell), **Bash** (default on most Linux), **csh** (C-like syntax) and **zsh** (default on macOS). Also **fish** (easy for beginners), and **cmd** and **PowerShell** on Windows.
- **Graphical shells (GUI)**: you click windows and icons. Examples: GNOME Shell, Windows Explorer, macOS Finder.

## Components and functions

- Parts: the **prompt** (a sign like `$`) and the **command parser** (works out what you typed). Then the **execution environment** (asks the kernel to run it) and **scripting support**.
- Jobs: read commands, start programs, keep settings (aliases, `PATH`), redirect input and output, and join commands with pipes.
- `>` saves the output in a file (`ls > files.txt`), `>>` adds to a file and `<` reads input from a file. A pipe passes one command's output to the next (`ps aux | grep firefox`).

## How a shell runs a command

It loops: show the prompt and read a line. Then `fork()` makes a child, the child calls `exec()` to become the program, and the shell calls `wait()`.
A **shell script** is a text file of commands that run in order. **Shell scripting** automates routine jobs with variables, conditions and loops.

## Shell vs kernel

| Point | Shell | Kernel |
|---|---|---|
| What it is | A command interpreter | The core of the OS |
| Runs in | User mode | Kernel mode |
| Can you swap it? | Yes: one kernel can have many shells | No: one kernel runs the system |

## Remember for exams

- Good: light, fast, great for automation. Bad: hard for beginners, and one wrong command can delete files.

---

Source: [Shell in Operating System](https://www.geeksforgeeks.org/operating-systems/shell-in-operating-system/), [Introduction to Operating System](https://www.geeksforgeeks.org/operating-systems/introduction-of-operating-system-set-1/)

Previous: [1.13 Types of Kernels](13-types-of-kernels.md) | [Chapter 1 home](README.md) | Next: [1.15 System Calls](15-system-calls.md)
