# 8.16 SSTF Disk Scheduling

> **In one line:** **SSTF** (Shortest Seek Time First) always serves the waiting request that is closest to the head.

## Simple idea

A delivery driver always drives to the nearest address left on the list. It saves fuel, but a far-away house may wait a very long time.

## Steps

1. Find the distance from the head to every waiting request.
2. Serve the nearest one (break ties by a fixed rule) and add its distance.
3. Repeat from the new head position until all are served.

## Good and bad

- **Good:** far less movement than FCFS; high throughput. SSTF is the disk version of SJF.
- **Bad:** **starvation** (a far request may wait forever if near ones keep coming); high variance of response time.
- **SSTF is not always optimal**, because it is greedy. Head 50, requests 47, 56, 100, 10: SSTF moves 146, but 47, 10, 56, 100 moves only 130.

## Example

Our queue: cylinders 0-199, head at 65; requests 120, 30, 185, 90, 10, 150, 45, 170.

| Head at | 65 | 45 | 30 | 10 | 90 | 120 | 150 | 170 |
|---|---|---|---|---|---|---|---|---|
| Nearest request | 45 | 30 | 10 | 90 | 120 | 150 | 170 | 185 |
| Distance | 20 | 15 | 20 | 80 | 30 | 30 | 20 | 15 |

- Order: 65 -> 45 -> 30 -> 10 -> 90 -> 120 -> 150 -> 170 -> 185
- Head movement = 20 + 15 + 20 + 80 + 30 + 30 + 20 + 15 = **230 cylinders** = (65 - 10) + (185 - 10).

## Remember for exams

- SSTF gives little head movement, but it can starve far requests.

---

Source: [Program for SSTF Disk Scheduling Algorithm](https://www.geeksforgeeks.org/operating-systems/program-for-sstf-disk-scheduling-algorithm/), [Disk Scheduling Algorithms](https://www.geeksforgeeks.org/operating-systems/disk-scheduling-algorithms/)

Previous: [8.15 FCFS Disk Scheduling](15-fcfs-disk-scheduling.md) | [Chapter 8 home](README.md) | Next: [8.17 SCAN and C-SCAN](17-scan-and-c-scan.md)
