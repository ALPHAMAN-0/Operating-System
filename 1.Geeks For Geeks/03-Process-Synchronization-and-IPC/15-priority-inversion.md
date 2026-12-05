# 3.15 Priority Inversion

> **In one line:** In **priority inversion**, a high-priority task waits for a low-priority lock holder, while medium tasks run first.

## Simple idea

An ambulance waits behind a slow tractor on a one-lane bridge. Worse, ordinary cars keep cutting in front of the tractor, so it never gets off the bridge.

## Steps

1. Low-priority task L locks resource R.
2. High-priority task H arrives, needs R, and is **blocked**.
3. Medium task M does not need R. It arrives and **preempts L**, because M > L.
4. L cannot finish and free R, so H waits for M, a less important task.

- **Bounded and unbounded priority inversion:** bounded means H waits only for L's critical section, which is predictable. Unbounded means medium tasks also run first, so H's wait has no limit and H can miss its deadline.
- Real case: the Mars Pathfinder lander (1997) kept resetting until engineers turned on priority inheritance.

## Example

L arrives at t = 0: 1 unit of work, then a 3-unit critical section on R. H arrives at t = 2, needs R, then runs 2 units. M arrives at t = 3 and runs 6 units without R.

```text
time               0   1   2   3   4   5   6   7   8   9   10  11  12
No inheritance:    | L | L | L | M | M | M | M | M | M | L | H | H |   H ends at 12
With inheritance:  | L | L | L | L | H | H | M | M | M | M | M | M |   H ends at 6
```

**Answer: H finishes at t = 12 without inheritance, and at t = 6 with it.**

## Key points

- **Priority inheritance:** while H waits, L gets H's priority, so M cannot preempt it. Mutexes can do this because they know their owner. It shortens the problem but cannot remove it completely.
- **Priority ceiling protocol:** each resource gets a **ceiling**: the highest priority of any task that may use it. The holder runs at the ceiling. It also prevents deadlock and limits blocking to one critical section.
- **Avoid blocking:** use lock-free algorithms or share fewer resources. (Turning off preemption in short critical sections also works.)

## Remember for exams

- H waits for L while M runs. Fix it with priority inheritance or a priority ceiling.

---

Source: [Priority Inversion in Operating Systems](https://www.geeksforgeeks.org/operating-systems/priority-inversion/)

Previous: [3.14 Monitors](14-monitors.md) | [Chapter 3 home](README.md) | Next: [3.16 Classical Problems and Producer-Consumer](16-producer-consumer.md)
