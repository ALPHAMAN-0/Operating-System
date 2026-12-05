# 1.15 System Calls

> **In one line:** A **system call** is the official way for a program to ask the kernel to do something it may not do itself.

## Simple idea

At a bank you cannot walk into the vault.
You fill in a form at the counter, and a clerk does the work inside. A system call is that form.

## API, library and system call

- It is the only way for a program to enter the kernel on purpose. Example: `printf()` ends up calling `write()`.
- Programmers call an **API** (POSIX on Unix, Linux and macOS; the Windows API) in a library such as the C library.
- These library functions are **wrappers**: they put the arguments in place and run the trap instruction.
- Every system call has a **number**. The kernel's **system-call table** maps each number to the right kernel function.

## Steps for `n = read(fd, buf, 100);`

1. The program calls the wrapper `read()`. It puts the call number and the arguments in CPU registers.
2. It runs the trap instruction (`syscall` on x86-64, `svc` on ARM).
3. The CPU switches to kernel mode, saves the user registers and jumps to the kernel entry point.
4. The kernel looks up the table, checks the arguments and does the read. If the data is not ready, the process is **blocked** and another process runs.
5. The kernel copies the data, puts the result in a register and returns to user mode. On error, the wrapper returns -1.

## Passing parameters to the kernel

**In registers**: fastest, but only a few fit. **In a block in memory**, with the block's address in a register: no size limit. **On the stack**: the program pushes them and the OS pops them.

## Types of system calls

| Type | Unix / Linux examples | Windows examples |
|---|---|---|
| Process control | `fork()`, `exec()`, `wait()`, `exit()`, `kill()` | `CreateProcess()`, `ExitProcess()` |
| File management | `open()`, `read()`, `write()`, `lseek()`, `close()` | `CreateFile()`, `ReadFile()`, `WriteFile()` |
| Device management | `ioctl()`, `read()`, `write()` | `SetConsoleMode()`, `ReadConsole()` |
| Memory management | `brk()`, `mmap()`, `munmap()`, `mlock()` | `VirtualAlloc()`, `VirtualFree()` |
| Information maintenance | `getpid()`, `time()`, `alarm()`, `sleep()` | `GetCurrentProcessId()`, `Sleep()` |
| Communication (IPC) | `pipe()`, `socket()`, `shmget()`, `msgget()` | `CreatePipe()`, `MapViewOfFile()` |
| Protection | `chmod()`, `chown()`, `umask()` | `SetFileSecurity()` |

`open()` returns a small number, the **file descriptor**. `lseek()` moves to a **byte** position, not to a line.

## Remember for exams

- A system call always causes a **mode switch**, but a context switch only if the process blocks or is preempted.

---

Source: [System Call](https://www.geeksforgeeks.org/operating-systems/introduction-of-system-call/), [Different Types of System Calls in OS](https://www.geeksforgeeks.org/operating-systems/different-types-of-system-calls-in-os/), [Kernel in Operating System](https://www.geeksforgeeks.org/operating-systems/kernel-in-operating-system/), [Microkernel in Operating Systems](https://www.geeksforgeeks.org/operating-systems/microkernel-in-operating-systems/)

Previous: [1.14 The Shell](14-the-shell.md) | [Chapter 1 home](README.md) | Next: [1.16 Interrupts and Their Types](16-interrupts.md)
