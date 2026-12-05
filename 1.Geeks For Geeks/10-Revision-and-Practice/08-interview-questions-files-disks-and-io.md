# 10.8 Interview Questions: Files, Disks and I/O

Questions Q90-Q103, the last part. Say each answer aloud in under a minute, then check it here.

## Files, Disks and I/O ([Chapter 8](../08-File-Systems-Disk-and-IO/README.md))

- **Q90. What is the basic concept of a file system?** The part of the OS that keeps data on storage as named files inside directories. It stores file metadata (name, size, location, owner, permissions, times), gives and frees disk space, and controls access. It supports operations such as create, read, write and delete.
- **Q91. What operations can be performed on a file?** Create, open, read, write, append, reposition (seek), rename, truncate, delete and close. Truncate empties the contents but keeps the attributes.
- **Q92. What is the direct access method?** The file is seen as numbered fixed-size blocks or records. A program can read or write record n at once, so it suits disks and databases that need fast random lookups. The other method is sequential access: one record after another, like a tape.
- **Q93. What is a File Allocation Table (FAT)?** A table at the start of the disk with one entry per cluster. A file's directory entry gives its first cluster; each FAT entry gives the next cluster, an end mark or a "free" mark. So it is linked allocation with all the links kept in one table (FAT12, FAT16, FAT32).
- **Q94. Define the term bit vector.** A **bit vector** (bitmap) tracks free space with one bit per disk block. Usually 1 = free and 0 = allocated; finding free blocks or runs of free blocks is easy. But on huge disks the bitmap itself is large (see [Problem 20](10-solved-problems-memory-disks-files.md)).
- **Q95. What is seek time?** The time the disk arm needs to move the head to the track (cylinder) that holds the data. It grows with the distance moved and is usually the biggest part of disk access time. That is why disk scheduling tries to cut head movement.
- **Q96. What is rotational latency?** After the head reaches the track, the time spent waiting for the wanted sector to spin under the head. It depends on the rotation speed (RPM) and the sector's position. On average it is half a rotation, so faster disks have lower latency.
- **Q97. Enumerate the different RAID levels.** **RAID** (Redundant Array of Independent Disks) makes several disks act as one, for speed, reliability or both. Levels 0-3: 0 = striping, no redundancy; 1 = mirroring; 2 = bit striping with Hamming code; 3 = byte striping with a parity disk. Levels 4-6: 4 = block striping with a parity disk; 5 = parity spread over all disks; 6 = double parity (survives two failures).
- **Q98. What is a buffer?** A temporary memory area that holds data while it moves between two devices, or between a device and a program. It hides differences in speed and transfer size. It also lets I/O overlap with computation (double buffering).
- **Q99. What is spooling?** Simultaneous Peripheral Operations On-Line: jobs for a slow device are first written to a queue (usually on disk). The device then takes them one by one while the CPU does other work; print spooling is the usual example. Unlike a simple buffer, a spool can hold many complete jobs.
- **Q100. What is cycle stealing?** A DMA method: the DMA controller takes the system bus for one memory cycle at a time. In that cycle it moves a word between a device and memory, with no CPU instructions. The CPU pauses only for the stolen cycles, not for the whole transfer.
- **Q101. How do block and character devices differ, and how does the OS manage I/O for each?** They move data in different units. Block devices (HDDs, SSDs) move fixed-size blocks with random access; the OS adds buffering, caching and I/O scheduling. Character devices (keyboards, mice, serial ports) move a byte stream; the OS uses interrupt-driven I/O with little buffering.
- **Q102. How does the OS ensure atomicity when several processes request the same I/O device?** Only one process may use it at a time. Requests wait in a per-device queue, and the driver guards the device with locks or semaphores. An interrupt marks each request as done before the next starts, so two print jobs never mix.
- **Q103. How does the OS keep data consistent when many users make simultaneous I/O requests?** It uses locks, logs and careful ordering. File locks (shared for readers, exclusive for writers), atomic writes and serialized conflicting writes stop updates from mixing. A shared page cache shows everyone the latest data, and journaling repairs data after a crash.

---

Source: [Operating System Interview Questions](https://www.geeksforgeeks.org/operating-systems/operating-systems-interview-questions/)

Previous: [10.7 Interview Questions: Memory and Virtual Memory](07-interview-questions-memory-and-virtual-memory.md) | [Chapter 10 home](README.md) | Next: [10.9 Solved Problems: Scheduling, Synchronization and Deadlocks](09-solved-problems-scheduling-sync-deadlocks.md)
