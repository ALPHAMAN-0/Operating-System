# 2.9 Zombie and Orphan Processes

> **In one line:** A **zombie** is a dead child its parent has not collected; an **orphan** is a living child whose parent died.

## Simple idea

A zombie is like a student who left school, but whose name stays on the list until the teacher signs a form. An orphan is a child whose parent has gone, and a foster parent (`init`) adopts it.

## Zombie (defunct) process

- It has **finished**, but it still has an **entry in the process table**: the parent has not called `wait()`.
- It uses no CPU or memory; only its PID and exit status remain. `ps` shows state `Z` and `<defunct>`.
- Every child is a zombie for a moment. Many unreaped zombies fill the finite table, and then `fork()` fails.
- `kill -9` cannot remove a zombie. Make the parent call `wait()`, or end the parent so that `init` reaps it.

## Ways to prevent zombies

1. The parent calls **`wait()`** (it blocks until a child ends) or **`waitpid()`** (with `WNOHANG` it does not block).
2. `signal(SIGCHLD, SIG_IGN)`: Linux then discards the exit status, so no zombie forms. (The default setting does not.)
3. A `SIGCHLD` handler that loops on `waitpid(-1, NULL, WNOHANG)`.
4. **Double fork**: the child makes a grandchild and exits at once; `init` adopts and reaps the grandchild.

## Orphan process

- Its parent ended (finished, crashed or was killed) while the child kept running.
- The kernel **re-parents** it to `init` (PID 1) or a "subreaper" such as `systemd`. When it ends, `init` reaps it.
- Some orphans are made **on purpose**: daemons detach from the shell (double fork, `nohup`).
- Usually harmless, but a stuck orphan wastes CPU and memory. Parents should wait for their children.

## Zombie vs orphan

| Point | Zombie | Orphan |
|---|---|---|
| Running? | No, it has finished | Yes |
| Cause | Parent is alive but has not called `wait()` | Parent ended first |
| Uses | Only a table entry and a PID | Normal CPU and memory |
| Cleaned up by | Its parent, or `init` if the parent dies | `init` (its parent PID becomes 1) |

## Remember for exams

- Zombie = dead child + living parent that has not waited. Orphan = living child + dead parent.

---

Source: [Zombie Processes and their Prevention](https://www.geeksforgeeks.org/operating-systems/zombie-processes-prevention/), [What is an Orphan Processes?](https://www.geeksforgeeks.org/operating-systems/orphan-processes/)

Previous: [2.8 Suspended States: the Seven-State Model](08-seven-state-model.md) | [Chapter 2 home](README.md) | Next: [2.10 Context Switching](10-context-switching.md)
