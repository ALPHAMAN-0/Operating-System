# 2.6 Process Creation and Termination

> **In one line:** A **parent** process creates a **child** process; when a process ends, the OS takes back everything it used.

## Simple idea

Processes form a family tree. Every process has a parent, except the first one: `init` or `systemd` (PID 1) on Linux.

## Steps to create a process

1. Give it a unique PID and a process-table entry.
2. Give it memory: code, data, heap, stack and a PCB.
3. Fill the PCB: PIDs, registers, PC at the program's start, state New then Ready, a default priority.
4. Make accounting records. (Parent and child may share all, some or none of their resources.)

## UNIX/Linux: fork(), exec(), wait(), exit()

- **`fork()`** copies the calling process. It **returns twice**: `0` in the child, the child's PID in the parent (`-1` on failure).
- **`exec()`** loads a new program into the process. The PID stays. It returns only if it fails.
- **`wait()` / `waitpid()`**: the parent sleeps until a child ends, then reads its exit status.
- **`exit()`** ends the process and passes its exit status to the parent.
- n `fork()` calls in a row give `2^n` processes (`2^n - 1` children).

## Windows: CreateProcess()

**`CreateProcess()`** does `fork()` + `exec()` in one call, so the child gets a fresh address space. It takes about ten parameters (program, security, environment). The parent waits with `WaitForSingleObject()`.

## Process termination

| Way | Example |
|---|---|
| Normal: the process calls `exit()` | A compiler finishes |
| Abnormal: a fatal error, or `abort()` | Division by zero |
| By the parent, with `kill()` | The child is not needed, or uses too much |
| By a signal: `SIGKILL` (at once), `SIGTERM` (politely), `SIGSTOP` (only pauses) | `kill -9 2315` |

- The OS takes back memory, files and devices. The PCB goes once the parent reads the exit status.
- **Cascading termination**: when a process ends, all its descendants are ended too. UNIX/Linux do not do this; the children live on as **orphans** (2.9).

## Remember for exams

- `fork()` returns 0 to the child and the child's PID to the parent.

---

Source: [Process Creation and Deletions in Operating Systems](https://www.geeksforgeeks.org/operating-systems/process-creation-and-deletions-in-operating-systems/)

Previous: [2.5 Process Management Overview](05-process-management.md) | [Chapter 2 home](README.md) | Next: [2.7 Process States](07-process-states.md)
