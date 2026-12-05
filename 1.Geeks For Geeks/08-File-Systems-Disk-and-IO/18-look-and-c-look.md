# 8.18 LOOK and C-LOOK

> **In one line:** **LOOK** and **C-LOOK** are SCAN and C-SCAN that turn at the last request, not at the disk end.

## Simple idea

A smart lift does not climb to the top floor when nobody up there has called it. It "looks" ahead and turns early. C-LOOK is a one-way bus that turns back as soon as its last passenger gets off.

## Steps

**LOOK:**
1. Serve requests one by one in the current direction.
2. When no request is left in this direction, turn at once.
3. Serve the remaining requests in the new direction.

**C-LOOK (Circular LOOK):**
1. Serve every request above the head, in increasing order.
2. After the highest request, jump straight to the lowest waiting request (not to cylinder 0).
3. Serve the remaining requests in increasing order.

## Good and bad

- **LOOK good:** less movement than SCAN; fairer than SSTF; simple. **Bad:** a request just passed may wait long; no priorities.
- **C-LOOK good:** even, predictable waits; less movement than C-SCAN. **Bad:** under light load the jump may make it move more than LOOK.

## Example

Our queue: cylinders 0-199, head at 65 moving up; requests 120, 30, 185, 90, 10, 150, 45, 170.

- **LOOK:** 65 -> 90 -> 120 -> 150 -> 170 -> 185 -> 45 -> 30 -> 10
  - Head movement = (185 - 65) + (185 - 10) = 120 + 175 = **295 cylinders**. SCAN needed 323: 28 more for 185 -> 199 -> 185.
- **C-LOOK:** 65 -> 90 -> 120 -> 150 -> 170 -> 185 -> jump to 10 -> 30 -> 45
  - Head movement = 120 + 175 (the jump) + 35 = **330 cylinders**. Without the jump it is 155. C-SCAN needed 378.

## Remember for exams

- LOOK moving up = (U - H) + (U - L). C-LOOK = (U - H) + (U - L) + (B - L), with U = highest and L = lowest request, B = largest request below the head H.
- C-LOOK's main gain over LOOK is **fairness** (more even waits), not always less movement.

---

Source: [LOOK Disk Scheduling Algorithm](https://www.geeksforgeeks.org/operating-systems/look-disk-scheduling-algorithm/), [C-LOOK Disk Scheduling Algorithm](https://www.geeksforgeeks.org/operating-systems/c-look-disk-scheduling-algorithm/), [Disk Scheduling Algorithms](https://www.geeksforgeeks.org/operating-systems/disk-scheduling-algorithms/)

Previous: [8.17 SCAN and C-SCAN](17-scan-and-c-scan.md) | [Chapter 8 home](README.md) | Next: [8.19 N-Step SCAN, F-SCAN, RSS and LIFO](19-n-step-scan-f-scan-rss-lifo.md)
