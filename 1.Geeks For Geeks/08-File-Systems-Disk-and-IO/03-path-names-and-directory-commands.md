# 8.3 Path Names and Directory Commands

> **In one line:** A **path name** is the address of a file, and shell commands let you move along paths and manage directories.

## Simple idea

An absolute path is a full postal address that starts with the country. A relative path is "the second door on your left": it works only from where you stand.

## Key points

- **Absolute path name** (the **full path**): starts at the root, `/` in Unix or `C:\` in Windows. It names the same file from anywhere.
- **Relative path name**: starts at the **current working directory** (cwd), so it has no leading `/`. It is shorter.
- `.` is this directory, `..` is the parent and `~` is your home. Unix separates names with `/`, Windows with `\`.
- Use absolute paths in scripts and for system files. Use relative paths for nearby files.
- **Directory management** (organising directories) needs only a few shell commands:

| Task | Command |
|---|---|
| Where am I? / Go to a folder / Go up | `pwd` / `cd path` / `cd ..` |
| List (with details, with hidden files) | `ls` (`ls -l`, `ls -a`) |
| Create (with missing parents) | `mkdir name` (`mkdir -p a/b/c`) |
| Rename or move / Copy a directory | `mv old new` / `cp -r src dest` |
| Delete an empty / a full directory | `rmdir name` / `rm -r name` (no recycle bin!) |

- **An original menu-driven script**, `dirmenu.sh`: a `while true` loop shows a menu (create, rename, copy, move, remove, change directory, list, quit).
  - `read -r -p "Choice: " choice` reads the answer, and `case` runs `mkdir`, `mv`, `cp -r`, `rmdir`, `cd` or `ls`.
  - Run it with `chmod +x dirmenu.sh`, then `./dirmenu.sh`. A `cd` inside a script does not move your terminal.

## Example

You are in `/home/student/os`, which holds `notes.txt`. A song is at `/home/student/music/song.mp3`.
- `notes.txt` (relative) is the same file as `/home/student/os/notes.txt` (absolute).
- The song's relative path is `../music/song.mp3`: `..` goes up to `/home/student`, then `music` goes down.
- `/etc/hosts` from here is `../../../etc/hosts`, so the absolute path is easier.

## Remember for exams

- A Unix path is absolute **if and only if** it begins with `/`. `rmdir` deletes only empty directories.

---

Source: [Path Name in File Directory](https://www.geeksforgeeks.org/operating-systems/path-name-in-file-directory/), [Implementing Directory Management using Shell Script](https://www.geeksforgeeks.org/linux-unix/implementing-directory-management-using-shell-script/)

Previous: [8.2 Unix File System](02-unix-file-system.md) | [Chapter 8 home](README.md) | Next: [8.4 Directories: Single-Level and Two-Level](04-single-and-two-level-directories.md)
