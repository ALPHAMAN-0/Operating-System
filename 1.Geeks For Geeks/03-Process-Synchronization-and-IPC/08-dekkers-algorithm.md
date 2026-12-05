# 3.8 Dekker's Algorithm

> **In one line:** **Dekker's algorithm** was the **first correct software solution** for two processes: two flags plus a `favoured` turn.

## Simple idea

It was built by fixing four wrong tries, one bug at a time. The tries show why a correct lock needs both "I want in" flags and a "who wins a tie" rule.

## Steps

| Try (code for P0) | What goes wrong |
|---|---|
| Attempt 1: a shared turn number: `while (turn != 0);` ... `turn = 1;` | **lockstep**; if P1 stops, P0 waits forever: **progress fails** |
| Attempt 2: check, then set: `while (inside[1]); inside[0] = true;` | both see false and both enter: **mutual exclusion fails** |
| Attempt 3: set, then check: `wants[0] = true; while (wants[1]);` | both set flags and wait forever: **deadlock, so progress fails** |
| Attempt 4: back off and retry: step back, wait, try again | both retry in step forever: **livelock** (**indefinite postponement**), so a process can **starve** |

## How it works

The final version, code of Pi (Pj is the other process):

```c
bool wants[2] = {false, false};   int favoured = 0;   /* wins a tie */
do {
    wants[i] = true;
    while (wants[j]) {               /* the other also wants in     */
        if (favoured == j) {         /* the other is favoured:      */
            wants[i] = false;        /*   I step back               */
            while (favoured == j) ;  /*   wait until I am favoured  */
            wants[i] = true;         /*   then try again            */
        }
    }
    /* critical section */
    favoured = j;                    /* exit: favour the other one  */
    wants[i] = false;
} while (true);
```

- **Mutual exclusion:** Pi enters only when its own flag is up and `wants[j]` is false.
- **Progress (no deadlock):** in a tie, the non-favoured process lowers its flag, so the favoured one enters.
- **Bounded waiting:** on exit, a process favours the other. So a waiting process enters before the other can enter twice.

## Example

Both want in and `favoured = 0`. P1 lowers its flag and waits, so P0 sees `wants[1] == false` and enters. On exit P0 sets `favoured = 1`, so P1 goes next.

## Dekker vs Peterson

| Point | Dekker | Peterson |
|---|---|---|
| Who waits in a tie | the non-favoured process | the one that wrote `turn` last |
| `turn` changes | in the exit section | in the entry section |
| Code | nested loops, harder to prove | three lines, easy to prove |

## Remember for exams

- Both use two flags + a turn for two processes. Dekker came first (1960s); Peterson (1981) is shorter.

---

Source: [Dekker's algorithm in Process Synchronization](https://www.geeksforgeeks.org/dsa/dekkers-algorithm-in-process-synchronization/), [Software Based Solutions in Process Synchronization](https://www.geeksforgeeks.org/gate/software-based-solutions/)

Previous: [3.7 Peterson's Algorithm](07-petersons-algorithm.md) | [Chapter 3 home](README.md) | Next: [3.9 Bakery Algorithm](09-bakery-algorithm.md)
