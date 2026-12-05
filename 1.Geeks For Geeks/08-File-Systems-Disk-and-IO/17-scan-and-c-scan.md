# 8.17 SCAN and C-SCAN

> **In one line:** **SCAN** sweeps to the disk end and back, serving requests both ways; **C-SCAN** serves them only one way.

## Simple idea

SCAN is a lift: up to the top floor, stopping where people wait, then down again. So SCAN is also called the **elevator algorithm**. C-SCAN is a one-way bus loop: at the end it drives back empty to the start.

## Steps

**SCAN:**
1. Serve every request in the current direction, in order.
2. Keep going to the last cylinder (199 here), even if no request is there.
3. Turn back and serve the remaining requests.

**C-SCAN (Circular SCAN):**
1. Serve every request above the head, in increasing order, up to the last cylinder.
2. There the head **jumps back** to cylinder 0, serving nothing on the way.
3. Serve the remaining requests in increasing order.

## Good and bad

- **SCAN good:** no starvation (every request is served within two sweeps); much better than FCFS; high throughput.
- **SCAN bad:** it runs to the disk end for nothing; a request just behind the head waits almost two sweeps.
- **C-SCAN good:** **more uniform waiting times** than SCAN, because it always restarts at the end where the oldest requests wait.
- **C-SCAN bad:** the return trip adds movement, so under light load it moves more than SCAN.

## Example

Our queue: cylinders 0-199, head at 65 moving up; requests 120, 30, 185, 90, 10, 150, 45, 170.

- **SCAN:** 65 -> 90 -> 120 -> 150 -> 170 -> 185 -> (199) -> 45 -> 30 -> 10
  - Head movement = (199 - 65) + (199 - 10) = 134 + 189 = **323 cylinders**. Moving toward 0 first gives **250**.
- **C-SCAN:** 65 -> 90 -> 120 -> 150 -> 170 -> 185 -> (199) -> jump to (0) -> 10 -> 30 -> 45
  - Head movement = 134 + 199 (the jump) + 45 = **378 cylinders**. Without the jump it is 179.
  - Most exam answers count the jump; leave it out only if the question says so.

## Remember for exams

- SCAN moving up = (M - H) + (M - L). C-SCAN = (M - H) + M + B, with M = last cylinder, H = head, L = lowest request, B = largest request below H.

---

Source: [SCAN (Elevator) Disk Scheduling Algorithms](https://www.geeksforgeeks.org/dsa/scan-elevator-disk-scheduling-algorithms/), [Disk Scheduling Algorithms](https://www.geeksforgeeks.org/operating-systems/disk-scheduling-algorithms/)

Previous: [8.16 SSTF Disk Scheduling](16-sstf-disk-scheduling.md) | [Chapter 8 home](README.md) | Next: [8.18 LOOK and C-LOOK](18-look-and-c-look.md)
