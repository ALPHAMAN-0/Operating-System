# 8.20 Comparison of Disk Scheduling Algorithms

> **In one line:** On our queue SSTF moved the least (230) and FCFS the most (845), but the best choice depends on the load.

## Simple idea

Different lifts follow different rules. A rule that is quick for some people may make others wait. You pick the rule that fits the building.

## Key points

| Algorithm | Head movement on our queue | Starvation? | Variance of waits |
|---|---|---|---|
| FCFS | **845** | No | Low, but long waits |
| SSTF | **230** | Yes | High |
| SCAN | **323** | No | Moderate |
| C-SCAN | **378** (179 without the jump) | No | Low |
| LOOK | **295** | No | Moderate |
| C-LOOK | **330** (155 without the jump) | No | Low |
| N-step SCAN / F-SCAN | **565** / **415** (see 8.19) | No | Low |
| RSS / LIFO | **560** (one run) / **895** | No guarantee / Yes | High / Very high |

- Ranking here: SSTF (230) < LOOK (295) < SCAN (323) < C-LOOK (330) < C-SCAN (378) < FCFS (845).
- Books often rank them, worst to best: FCFS, SSTF, SCAN, C-SCAN, LOOK. But real data decides: in practice question 4 of 8.24, SCAN and LOOK beat SSTF.
- SSTF and LOOK are common defaults for moderate loads. SCAN and C-SCAN (or their LOOK forms) suit heavy loads, because they cannot starve requests.
- For predictable waits use C-SCAN or C-LOOK. If one process might hog the disk, use N-step SCAN or F-SCAN.
- SSDs have no arm, so seek order helps little. Linux often uses simple schedulers ("none" or "mq-deadline") for them.

## Remember for exams

- The smallest movement is not everything: SSTF wins here, but it can starve requests.

---

Source: [Disk Scheduling Algorithms](https://www.geeksforgeeks.org/operating-systems/disk-scheduling-algorithms/), [LOOK Disk Scheduling Algorithm](https://www.geeksforgeeks.org/operating-systems/look-disk-scheduling-algorithm/), [C-LOOK Disk Scheduling Algorithm](https://www.geeksforgeeks.org/operating-systems/c-look-disk-scheduling-algorithm/)

Previous: [8.19 N-Step SCAN, F-SCAN, RSS and LIFO](19-n-step-scan-f-scan-rss-lifo.md) | [Chapter 8 home](README.md) | Next: [8.21 Spooling](21-spooling.md)
