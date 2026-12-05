# 8.2 Unix File System

> **In one line:** In Unix almost everything is a file; all files hang from one tree at `/`, and an **inode** describes each.

## Simple idea

In a library, each book has a card with its facts: owner, size and shelf numbers. That card is the inode. The book's name is written only in the catalogue (the directory).

## How it works

- **On-disk layout:** **boot block** (starts the OS), **super block** (sizes, counts, free blocks and free inodes), **inode list**, then **data blocks**.
  - Losing the super block is fatal, so ext2/3/4 keep copies. The inode list is fixed at format time, so the number of files is fixed too.
- **The inode** (index node) keeps everything about a file *except its name*:
  - type, permissions (`rw-r--r--`), owner, group, size and **link count** (how many names point to it);
  - times: `atime` (last access), `mtime` (data changed), `ctime` (inode changed), and the block pointers.
- A directory entry is just **(name, inode number)**. The kernel finds `/home/student/notes.txt` one name at a time.

## Types

**Types of Unix files** (the first letter in `ls -l`):

| Letter | Type | What it is |
|---|---|---|
| `-` | **Ordinary files** | Text, pictures, programs |
| `d` | Directory | A list of (name, inode number) pairs |
| `c` | Character **special file** | A device used one character at a time: **raw device access** (keyboard) |
| `b` | Block special file | A device used in blocks, through kernel buffers: **block device access** (disk) |
| `p` | **Named pipe** (FIFO) | A one-way channel between processes, made with `mkfifo` |
| `s` | Socket | A local channel for client-server talk between processes |
| `l` | Symbolic (soft) link | A small file that holds another file's path |

- **Special files** (device files) live in `/dev`. **Pipes** join commands: `ls /usr/bin | wc -l` counts programs.
- **Sockets** let processes talk. **Symbolic links** break ("dangle") if the target is deleted.
- **Standard directory tree:** `/bin` commands, `/boot` kernel, `/dev` devices, `/etc` settings, `/home` users, `/lib` libraries, `/tmp` temporary files, `/usr` programs, `/var` logs and spools.
- **Advantages and disadvantages:** easy to organise, stable, and permissions on every file; but mostly command line, so hard for beginners.

## Remember for exams

- The inode holds all metadata **except the file name**; the name lives in the directory entry.

---

Source: [Unix File System](https://www.geeksforgeeks.org/operating-systems/unix-file-system/)

Previous: [8.1 Files and File Systems](01-files-and-file-systems.md) | [Chapter 8 home](README.md) | Next: [8.3 Path Names and Directory Commands](03-path-names-and-directory-commands.md)
