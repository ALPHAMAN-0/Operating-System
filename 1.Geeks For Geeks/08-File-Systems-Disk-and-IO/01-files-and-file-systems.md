# 8.1 Files and File Systems

> **In one line:** A **file** is named data on a disk; the **file system** stores, names, finds and protects all files.

## Simple idea

A disk is a huge warehouse of numbered shelves (blocks). A file is one labelled box. The file system is the catalogue: it knows every box, its shelves and the empty ones.

## Key points

- **The file concept:** for the user, a file is the smallest unit of storage. Data reaches the disk only inside a file.
- A file name has a **name** and an **extension**, like `lab3.c`. Windows uses the extension to pick a program; in Unix it is only a habit.
- **File attributes** (metadata): **name**, **identifier** (a unique number), **type**, **location** (device and blocks) and **size**.
  - Also **protection** (who may read, write or run it), the **owner**, and the times of creation, change and last use.
- **File operations:** **create**, open, read, write, reposition (seek), append, truncate, **rename**, close and **delete**.
  - Open copies the attributes into an open-file table. Seek only moves the file-position pointer.
  - Truncate erases the data but keeps the attributes. Delete removes both and frees the space.
- **Common file types:** executable (`exe`), object (`o`), source code (`c`), script (`sh`), text, library (`dll`), archive (`zip`), multimedia (`mp4`).
- **File structure:** none (a plain stream of bytes, as in Unix), simple records (lines or fixed-length records), or complex (a formatted document).

## How it works

- Programs do **CRUD** (Create, Read, Update, Delete) on files without knowing any disk details.
- **Layers of a file system**, from top to bottom:
  - applications, then the logical file system (names, directories, permissions);
  - the **Virtual File System** (VFS: one interface for every file system);
  - the physical file system (real blocks, through device drivers), on disk partitions.
- **Jobs of a file system:** name and group files, and do **file allocation** (give disk blocks to files).
  - It also tracks free space, protects files and recovers after a crash, for example with **journaling** (a log of changes).
- **Good:** organised and fast to find; safe sharing; permissions. **Bad:** metadata uses space; files fragment; one broken structure can lose many files.
- **Popular file systems:** FAT32 and exFAT (USB sticks; no permissions), NTFS (Windows; journaling), ext4 (Linux; inodes, extents), APFS (macOS, made for SSDs).

## Remember for exams

- Truncate keeps the attributes; delete removes everything.

---

Source: [File Systems in Operating System](https://www.geeksforgeeks.org/operating-systems/file-systems-in-operating-system/)

[Chapter 8 home](README.md) | Next: [8.2 Unix File System](02-unix-file-system.md)
