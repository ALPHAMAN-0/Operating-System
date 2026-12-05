# 7.2 Demand Paging

> **In one line:** **Demand paging** loads a page into RAM only when the program first uses it, never before.

## Simple idea

A smart librarian does not carry every book to the reading room in the morning.
She fetches a book only when a reader asks for it.

## How it works

- The OS part that does this is a **lazy swapper**. It moves single pages, so it is called a **pager**.
- Each page-table entry has the **valid-invalid bit**. `v` means the page is in RAM; `i` means it is on disk or not in the process.
- Touching an `i` page causes a page fault (7.3). The OS loads the page, sets `v`, and restarts the instruction.
- The program never notices: demand paging is **transparent**. It works because of **locality**: a program uses only a few pages at a time.
- **Hardware support needed:** a **page table** with this bit, **secondary memory** (swap space), and a CPU that can **restart any instruction**.
- **Effect on performance:** less RAM per program and a faster start, but each fault makes the program wait for the disk.
- **Algorithms used with demand paging:** when RAM is full, FIFO, LRU, LFU, MRU or Random picks the victim (7.5 to 7.11).
- **Pure demand paging:** a process starts with **no** pages in RAM, so even its first instruction faults. It suits huge programs, but causes many faults at the start.

## Demand paging vs prepaging

**Prepaging** loads some pages before they are used, e.g. the whole working set of a resumed process.

| Point | Demand paging | Prepaging |
|---|---|---|
| When a page is loaded | Only after it is used | Early, in a batch |
| Faults at start-up | Many | Fewer |
| Memory and I/O | Only the pages really used | May waste frames on unused pages |
| Best for | Unknown or scattered access | Sequential access, a known set of pages |

```text
Prepaging k pages:   saved faults = α × k        wasted page loads = (1 - α) × k
```

α = the fraction of the prepaged pages that is really used. Prepaging pays off only when α is close to 1.

## Remember for exams

- Pure demand paging: even the very first instruction causes a page fault.

---

Source: [Demand Paging in Operating System](https://www.geeksforgeeks.org/operating-systems/what-is-demand-paging-in-operating-system/)

Previous: [7.1 Virtual Memory](01-virtual-memory.md) | [Chapter 7 home](README.md) | Next: [7.3 Page Faults and Effective Access Time](03-page-faults-and-eat.md)
