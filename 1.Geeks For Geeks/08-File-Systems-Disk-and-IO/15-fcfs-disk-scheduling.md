# 8.15 FCFS Disk Scheduling

> **In one line:** **FCFS** (First Come First Serve) serves disk requests in the exact order they arrive.

## Simple idea

It is the queue at a ticket counter: first come, first served. It is fair, but the disk arm may run back and forth a lot.

## Steps

1. Take the requests in their arrival order.
2. Move the head to the next request and add the distance |request - head| to the total.
3. Repeat until the queue is empty.

## Good and bad

- **Good:** the simplest algorithm; fair; no starvation.
- **Bad:** it never tries to cut seek time, so the arm swings wildly (30 -> 185 -> 90 -> 10); poor under heavy load.

## Example

Our queue: cylinders 0-199, head at 65; requests 120, 30, 185, 90, 10, 150, 45, 170.

- Order: 65 -> 120 -> 30 -> 185 -> 90 -> 10 -> 150 -> 45 -> 170
- Head movement = 55 + 90 + 155 + 95 + 80 + 140 + 105 + 125 = **845 cylinders**
- If crossing one cylinder takes 0.1 ms, the seek time is 845 x 0.1 = 84.5 ms.

## Remember for exams

- FCFS never starves a request, but on our queue it moves the most (845).

---

Source: [FCFS Disk Scheduling Algorithms](https://www.geeksforgeeks.org/dsa/fcfs-disk-scheduling-algorithms/), [Disk Scheduling Algorithms](https://www.geeksforgeeks.org/operating-systems/disk-scheduling-algorithms/)

Previous: [8.14 Disk Scheduling: Goals, Terms and Our Queue](14-disk-scheduling-basics.md) | [Chapter 8 home](README.md) | Next: [8.16 SSTF Disk Scheduling](16-sstf-disk-scheduling.md)
