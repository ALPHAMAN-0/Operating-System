# 8.13 Disk Access Time

> **In one line:** **Disk access time** = **seek time** + **rotational latency** + **transfer time** (+ a small controller time).

## Simple idea

Think of a record player. You move the arm to the right ring (seek), wait for the song to spin round (latency), then listen (transfer).

## Key points

- **Seek time:** moving the head to the right track. It is usually the biggest part, and disk scheduling tries to cut it.
- **Rotational latency:** waiting for the sector to spin under the head. It is 0 at best and one turn at worst, so **half a turn** on average.
- **Transfer time:** reading or writing the data itself. **Controller time:** work inside the controller; often ignored.
- **Disk response time:** how long a request waits for its I/O. We want a low **average response time** and a low **variance of response time**.

```text
One rotation          = 60 / RPM seconds   (= 60,000 / RPM ms)
Average latency       = one rotation / 2
Latency for an angle  = (angle / 360) x one rotation
Transfer rate         = bytes per track x rotations per second
Transfer time         = bytes / transfer rate = (sectors / sectors per track) x one rotation
Access time           = seek + rotational latency + transfer (+ controller)
```

- Careful: "angle / speed" works only with a speed in degrees per second.
- **Rules for solving numericals:** a missing seek or controller time is 0, and a missing data size means no transfer time.
- Head position unknown: use the average latency. Position given: use the exact angle.

## Example

7,200 RPM, average seek 5 ms, controller 0.2 ms, 256 sectors of 512 bytes per track. Read one 4 KB block (8 sectors in a row).

| Step | Work | Result |
|---|---|---|
| One rotation | 60 / 7,200 s | 8.33 ms |
| Average latency | 8.33 / 2 | 4.17 ms |
| Transfer rate | 128 KB per turn x 120 turns per second | 15 MB/s |
| Transfer time | (8 / 256) x 8.33 ms | 0.26 ms |
| Access time | 5 + 4.17 + 0.26 + 0.2 | **9.63 ms** |

Seek and latency cost far more than the transfer. If the sector is 135 degrees ahead, latency = (135 / 360) x 8.33 = **3.125 ms**.

## Remember for exams

- One rotation = 60 / RPM seconds; average rotational latency = half a rotation.

---

Source: [Seek Time in OS](https://www.geeksforgeeks.org/operating-systems/seek-time-in-os/), [Rotational Latency](https://www.geeksforgeeks.org/operating-systems/rotational-latency/), [Hard Disk Drive (HDD) Secondary Memory](https://www.geeksforgeeks.org/computer-organization-architecture/hard-disk-drive-hdd-secondary-memory/), [Disk Scheduling Algorithms](https://www.geeksforgeeks.org/operating-systems/disk-scheduling-algorithms/)

Previous: [8.12 Hard Disk Drive Structure](12-hard-disk-drive-structure.md) | [Chapter 8 home](README.md) | Next: [8.14 Disk Scheduling: Goals, Terms and Our Queue](14-disk-scheduling-basics.md)
