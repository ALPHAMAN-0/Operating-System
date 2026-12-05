# 8.14 Disk Scheduling: Goals, Terms and Our Queue

> **In one line:** **Disk scheduling** picks the order in which waiting disk requests are served, so the arm moves less and nobody waits forever.

## Simple idea

A lift chooses which floor to visit next. A good choice means less travel, and nobody waits forever.

## Key points

- Disk scheduling (also called I/O scheduling) is needed because many processes ask for the disk at once. It serves one request at a time; the others wait in the **disk queue**.
- **Head movement:** the number of cylinders the head crosses. **Total** seek time = total head movement x time per cylinder.
- **Response time:** how long a request waits. **Throughput:** requests finished per second.
- **Starvation:** a request waits forever, because others always go first.
- Goals: less seek time, more throughput, short and fair waits. Most algorithms look only at seek distance, not at rotation.

## Example

**The common example** (every algorithm file uses this one queue):

```text
Cylinders      : 0 to 199
Head starts at : 65, moving up (toward 199)
Request queue  : 120, 30, 185, 90, 10, 150, 45, 170   (arrival order)
Sorted         : 10, 30, 45, [65], 90, 120, 150, 170, 185
```

## Remember for exams

- Total seek time = total head movement x time per cylinder.

---

Source: [Disk Scheduling Algorithms](https://www.geeksforgeeks.org/operating-systems/disk-scheduling-algorithms/), [Seek Time in OS](https://www.geeksforgeeks.org/operating-systems/seek-time-in-os/)

Previous: [8.13 Disk Access Time](13-disk-access-time.md) | [Chapter 8 home](README.md) | Next: [8.15 FCFS Disk Scheduling](15-fcfs-disk-scheduling.md)
