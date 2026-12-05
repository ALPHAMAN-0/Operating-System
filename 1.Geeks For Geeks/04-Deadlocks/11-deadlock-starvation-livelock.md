# 4.11 Deadlock vs Starvation vs Livelock

> **In one line:** In a deadlock, processes wait for each other forever. In **starvation**, one process is always passed over. In a **livelock**, processes stay busy without progress.

## Simple idea

Deadlock: two trucks meet in a one-lane tunnel, and neither can move. Starvation: a small child never gets a turn on the slide, because bigger kids keep going first. Livelock: two people in a corridor both step left, then both step right, again and again.

## Key points

**Starvation** (also called **indefinite blocking**): a process waits a very long, maybe endless, time because others always go first.
- Causes: priority scheduling, non-stop high-priority work, unfair resource sharing, random selection.
- Example: an exam website always serves staff before students. In a busy period, a student's download never runs.
- **Fix: aging.** The longer a process waits, the higher its priority gets (for example, +1 every 10 minutes).

**Livelock**: the processes are not blocked. They keep running and changing state, but no real work gets done.
- Causes: too much preemption, over-politeness, bad scheduling, recovery code that retries forever, busy-waiting loops. Two processes calling fork() again and again on a full process table are in a livelock.
- Example: two threads each take one lock, see the other lock busy, let go, wait the same time and collide again. Fix: wait a **random** time (random back-off), as Ethernet does.
- A livelock is like a deadlock whose states keep changing. It is a special case of starvation.

## Deadlock vs starvation vs livelock

| Feature | Deadlock | Starvation | Livelock |
|---|---|---|---|
| State of the stuck process | Blocked | Ready or waiting, never chosen | Running |
| CPU use | None | Others use it well | Busy with useless work |
| Who keeps the resource | The waiting processes themselves | Other, higher-priority processes | Nobody keeps it long enough |
| Cause | All four Coffman conditions | Unfair scheduling or allocation | Same reaction to each other, again and again |
| Ends by itself? | Never | Maybe, if the load drops | Rarely |
| Fix | Prevention, avoidance, detection | Aging | Random back-off |

## Remember for exams

- Deadlock versus starvation: every deadlocked process is starving, but a starving process is not always deadlocked.
- Deadlock is also called "circular wait". Starvation is also called "indefinite blocking".

---

Source: [Starvation and Livelock](https://www.geeksforgeeks.org/operating-systems/deadlock-starvation-and-livelock/), [Deadlock vs Starvation in OS](https://www.geeksforgeeks.org/operating-systems/difference-between-deadlock-and-starvation-in-os/), [Conditions for Deadlock in Operating System](https://www.geeksforgeeks.org/operating-systems/conditions-for-deadlock-in-operating-system/)

Previous: [4.10 Recovery from Deadlock](10-recovery-from-deadlock.md) | [Chapter 4 home](README.md) | Next: [4.12 Resource Allocation Techniques for Processes](12-resource-allocation-techniques.md)
