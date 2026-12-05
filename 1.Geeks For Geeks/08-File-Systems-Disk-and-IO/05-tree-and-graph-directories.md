# 8.5 Tree and Graph Directories

> **In one line:** A **tree** lets folders hold folders, an **acyclic graph** also shares files through links, and a **general graph** allows loops.

## Simple idea

In a family tree every child has one parent. A notice board shared by two classrooms belongs to both rooms. Two signs saying "go to room B" and "go to room A" make you walk in circles.

## Types

**3. Tree-structured directory** (hierarchical; used by Windows, Linux and macOS): folders hold files and folders, to any depth.
- Each file has exactly one path from the root. `rmdir` refuses a full folder, while `rm -r` deletes everything below it.
- **Good:** grouping; fast search; scales well. **Bad:** no sharing (one parent per file); long paths.

**4. Acyclic-graph directory:** a file or folder can sit in several directories through **links**, but there is never a cycle.
- There is only one copy, so a change by one user is seen by all.
- Problems: **aliasing** (one file has many names, so a backup may copy it twice) and dangling links after a delete.
- A hard link adds 1 to the inode's reference count. The file is freed only when the count reaches 0.

**5. General-graph directory:** links may point anywhere, so **cycles** are allowed.
- A search can loop forever, so the system remembers visited folders or limits the depth.
- A loop nobody can reach keeps its counts above 0. So the system needs **garbage collection**: mark everything reachable from the root, then free the rest (slow on a disk).

## Hard link vs soft link

| Point | Hard link | Symbolic (soft) link |
|---|---|---|
| What it is | Another name for the same inode | A small file (own inode) holding the target's path |
| Original name deleted | Data stays; the link still works | The link breaks (dangling) |
| Across file systems? To a directory? | No / normally no | Yes / yes |
| Command | `ln target newname` | `ln -s target newname` |

**Comparison:** single-level has name clashes, two-level has no grouping, and a tree has no sharing. An acyclic graph shares safely, but a general graph needs garbage collection.

## Remember for exams

- Reference counts are enough for an acyclic graph; only a general graph needs garbage collection.

---

Source: [Structures of Directory in Operating System](https://www.geeksforgeeks.org/operating-systems/structures-of-directory-in-operating-system/), [File Systems in Operating System](https://www.geeksforgeeks.org/operating-systems/file-systems-in-operating-system/)

Previous: [8.4 Directories: Single-Level and Two-Level](04-single-and-two-level-directories.md) | [Chapter 8 home](README.md) | Next: [8.6 Contiguous Allocation](06-contiguous-allocation.md)
