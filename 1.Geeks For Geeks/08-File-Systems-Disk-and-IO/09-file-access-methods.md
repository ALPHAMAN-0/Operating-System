# 8.9 File Access Methods

> **In one line:** An **access method** is how a program reads a file's records: in order, by record number, or through an index.

## Simple idea

A cassette tape must wind past every song (sequential). A music app jumps straight to song 7 (direct). A book's index tells you the page first (indexed).

## Types

1. **Sequential access** (the tape model): records are read in order with `read next`, `write next` and `rewind`. Editors and compilers work like this.
   - **Good:** simple; little risk of corruption. **Bad:** slow to find one record; hard to insert in the middle.
2. **Direct (relative) access** (the disk model): the file is a numbered list of fixed-length **logical records**.
   - `read n` and `write n` work in any order (**random access**). n is a **relative block number** (0, 1, 2 ...).
   - Byte offset = n x record length. Record 37 of 128 bytes starts at byte 4,736: block 4 (of 1 KB), offset 640.
   - **Good:** fast, with no scanning; databases use it. **Bad:** records must have a fixed length.
3. **Indexed and indexed-sequential access:** an **index** keeps keys and block pointers. Search the small index, then jump.
   - **Indexed-sequential access** (like ISAM): records are also sorted by key, so they can be read in order too.
   - Example: the index says Adams 0, Bose 1, Das 2, Hall 3. "Farooq" lies between Das and Hall, so only block 2 is read.
   - **Good:** fast search. **Bad:** the index needs space, and every change must update it.

**Other access methods:** relative record access jumps k records from the current one. Content-addressable access (CAA) uses a hash of the content as the key; two records with the same key cause a **collision**.

## Remember for exams

- Access method = how a file is read. Allocation method = where its blocks lie on the disk.

---

Source: [File Access Methods in Operating System](https://www.geeksforgeeks.org/operating-systems/file-access-methods-in-operating-system/)

Previous: [8.8 Indexed Allocation and the Inode](08-indexed-allocation-and-inode.md) | [Chapter 8 home](README.md) | Next: [8.10 Free-Space Management](10-free-space-management.md)
