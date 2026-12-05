# 3.4 Race Condition and TOCTOU

> **In one line:** A **race condition** is a bug where the result depends on which process touches shared data first.

## Simple idea

Two clerks share one ticket book. Both read "20 seats left" and both write a new number. The one who writes last wins, and the other update is lost.

## How it works

- It needs a **shared resource**, **concurrency**, at least one writer, and a **non-atomic** update. **Atomic** means done in one step that nobody can interrupt.
- `count++` is really three machine steps: `LOAD R, count`, `ADD R, 1`, `STORE count, R`. A switch can happen between any two of them.
- **Causes, effects and prevention:** shared data used without a lock causes it. It gives corrupt data, random output, security holes and crashes. Prevent it with a mutex, semaphores, monitors or atomic instructions.
- **Recognising and detecting races:** look for shared data used without a lock. Use code review, static analysis, stress testing (ThreadSanitizer) and logging.
- **Race condition vs deadlock vs blocking:** a race gives a wrong answer (a timing problem). A deadlock stops everything (circular waiting). **Thread blocking** is a short pause until a resource is free.

## Example

`seats = 20`. Process A books 2 seats and process B cancels 3. The right answer is 20 - 2 + 3 = 21.

| Step | Process A | Process B | seats |
|---|---|---|---|
| 1 | load 20, compute 18 | | 20 |
| 2 | (preempted) | load 20, compute 23, store 23 | 23 |
| 3 | store 18 | | **18** (B's update is lost) |

Depending on timing, the result is 18, 21 or 23.

## Race conditions as security vulnerabilities

- A **race condition vulnerability** (**CWE-362**) is a race that an attacker uses on purpose. It can give extra privileges, corrupt data or crash the system.
- **TOCTOU (Time-Of-Check to Time-Of-Use):** a program checks a file, then uses it. In the gap (the **TOCTOU window**) the attacker swaps the file, for example for a link to `/etc/shadow`.
- File locks do not fully stop it: most UNIX locks are only advisory. **Selective locking** with `flock()` (`LOCK_SH`, `LOCK_EX`, `LOCK_UN`) or `fcntl()` (a byte range) still helps honest programs.
- **Real fixes for TOCTOU:** open first, then check the open file with `fstat()`. Use `O_NOFOLLOW` or `O_CREAT | O_EXCL`, and drop extra privileges.

## Remember for exams

- A race is a correctness bug (wrong answer). A deadlock is a liveness bug (no answer at all).

---

Source: [Race condition](https://www.geeksforgeeks.org/operating-systems/race-condition-in-operating-systems/), [Race Condition Vulnerability](https://www.geeksforgeeks.org/operating-systems/race-condition-vulnerability/)

Previous: [3.3 Process Synchronization and Concurrency](03-synchronization-and-concurrency.md) | [Chapter 3 home](README.md) | Next: [3.5 The Critical Section Problem and Mutual Exclusion](05-critical-section-and-mutual-exclusion.md)
