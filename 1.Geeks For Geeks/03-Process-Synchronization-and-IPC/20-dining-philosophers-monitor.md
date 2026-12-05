# 3.20 Dining Philosophers Using a Monitor

> **In one line:** In the monitor solution, a philosopher takes **both chopsticks or none**: no deadlock, but one philosopher can still starve.

## Simple idea

You may start eating only when neither neighbour is eating. The monitor checks this in one step, so nobody ever sits holding just one chopstick.

## How it works

Each philosopher is THINKING, HUNGRY or EATING, and sleeps on its own condition `self[i]`.

```c
monitor DiningPhilosophers {
    enum {THINKING, HUNGRY, EATING} state[5];    condition self[5];
    void pickup(int i) {
        state[i] = HUNGRY;  test(i);              /* try to eat now      */
        if (state[i] != EATING) self[i].wait();   /* a neighbour eats    */
    }
    void putdown(int i) {                         /* can they eat now?   */
        state[i] = THINKING;  test(LEFT(i));  test(RIGHT(i));
    }
    void test(int k) {
        if (state[k] == HUNGRY && state[LEFT(k)] != EATING && state[RIGHT(k)] != EATING) {
            state[k] = EATING;  self[k].signal(); /* wake k if it sleeps */
        }
    }
}   /* LEFT(i) = (i + 4) % 5, RIGHT(i) = (i + 1) % 5; all start THINKING */
```

Philosopher i repeats: `think(); DP.pickup(i); eat(); DP.putdown(i);`

- **No two neighbours eat together:** `test` sets EATING only if both neighbours are not eating.
- **No deadlock:** nobody holds one chopstick while waiting for the other (no hold-and-wait).
- **Starvation is still possible:** the two neighbours can take turns forever.
- A variant counts `fork[i]` (chopsticks free for philosopher i, starting at 2). It is deadlock-free too, but it can also starve someone.

## Example

P1 is hungry. P0 eats, and P2 starts eating before P0 stops. Then P0 eats again before P2 stops, and so on. One neighbour of P1 is always eating, so `test(1)` always fails and **P1 never eats**.

## Remember for exams

- The monitor solution is deadlock-free but not starvation-free.

---

Source: [Dining-Philosophers Solution Using Monitors](https://www.geeksforgeeks.org/operating-systems/dining-philosophers-solution-using-monitors/), [Dining Philosophers Problem](https://www.geeksforgeeks.org/operating-systems/dining-philosophers-problem/), [Classical IPC Problems](https://www.geeksforgeeks.org/operating-systems/classical-ipc-problems/)

Previous: [3.19 Dining Philosophers Problem](19-dining-philosophers.md) | [Chapter 3 home](README.md) | Next: [3.21 Sleeping Barber Problem](21-sleeping-barber.md)
