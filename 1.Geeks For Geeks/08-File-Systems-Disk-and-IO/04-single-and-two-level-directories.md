# 8.4 Directories: Single-Level and Two-Level

> **In one line:** A **directory** maps names to files: **single-level** keeps one list for everyone, and **two-level** gives each user a list.

## Simple idea

A directory is like a phone book: look up a name and it tells you where the file is. Single-level is one phone book for the whole town. Two-level gives every family its own small book.

## Key points

- A **directory** (folder) holds one entry per file: the name plus the attributes and location, or a pointer to them. A directory is itself a file.
- **Directories** give **efficiency** (find files fast), **naming** (two users can use the same name) and **grouping** (related files together).
- Directory operations: **search**, **create**, **delete**, **list**, **rename** and **traverse** (visit every file, for example for a backup).

## Types

**1. Single-level directory:** all files of all users sit in one directory: `[ cv.doc | a.c | test | song ]`.
- **Good:** very simple; fast with few files. **Bad:** every name must be unique; no grouping; users are not separated.

**2. Two-level directory:** each user has a **User File Directory (UFD)**. A **Master File Directory (MFD)**, indexed by user name, points to every UFD.

```text
             MFD:  [ asha | bilal ]
                       |      |
   UFD of asha:  [test | a.c]  [test | cv]  :UFD of bilal
```

- A full name is user + file, like `/bilal/test`. So both users may have a file called `test`.
- **Good:** same names for different users; users are isolated; fast search. **Bad:** sharing is hard; no subdirectories.

## Remember for exams

- Two-level = one MFD + one UFD per user.

---

Source: [Structures of Directory in Operating System](https://www.geeksforgeeks.org/operating-systems/structures-of-directory-in-operating-system/), [File Systems in Operating System](https://www.geeksforgeeks.org/operating-systems/file-systems-in-operating-system/)

Previous: [8.3 Path Names and Directory Commands](03-path-names-and-directory-commands.md) | [Chapter 8 home](README.md) | Next: [8.5 Tree and Graph Directories](05-tree-and-graph-directories.md)
