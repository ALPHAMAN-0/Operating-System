# 6.22 Multilevel, Hashed and Inverted Page Tables

> **In one line:** A flat page table is huge, so systems use **multi-level paging**, **hashed page tables** or an **inverted page table**.

## Simple idea

A phone book with a line for every possible number is mostly empty. You can split it into volumes (multilevel), find lines through an index (hashed), or list only the houses that really exist (inverted).

## Hierarchical (multi-level) paging

- Idea: **page the page table itself**. The page number is split into p1 and p2.
- p1 indexes the **outer page table**. Its entry points to one page of the **inner page table**, and p2 picks the frame there.
- Inner pages exist only for used regions. It is also called a **forward-mapped** page table. x86-64 uses 4 levels (9 + 9 + 9 + 9 + 12 bits).
- Each extra level adds one memory access on a TLB miss.

**Example:** 32-bit addresses, 8 KB pages, 4-byte PTEs. d = 13 bits. One page holds 8 KB / 4 B = 2^11 PTEs, so p2 = 11 bits and p1 = 32 - 13 - 11 = **8 bits**. A process using 3 regions of 16 MB needs 1 KB + 3 × 8 KB = **25 KB** of tables, not 2 MB.

## Hashed page tables

- They are used for address spaces bigger than 32 bits. The **virtual page number** (VPN) is hashed to pick a slot.
- Two VPNs may land in one slot (a **collision**), so each slot holds a **linked list**. Each element has the VPN, the frame number and a next pointer.
- It stays small even for huge, **sparse** spaces, but it is harder to build. **Clustered page tables** map a group of pages (say 16) per element.

**Example:** 8 slots, hash = VPN mod 8, 1 KB pages. Slot 3 holds (VPN 11, frame 17) -> (VPN 19, frame 52). For VPN 19 and offset 100: 19 mod 8 = 3; VPN 11 does not match, VPN 19 does. Physical = 52 × 1024 + 100 = **53348**.

## Inverted page tables

- **One entry per physical frame**, and **one table for the whole system**. Entry i says which (process id, page) is in frame i.
- The table is searched for (pid, p), and the index found is the frame number. A hash table and the TLB speed this up.
- Drawbacks: a slow search, and sharing a frame is hard. Used on IBM PowerPC, Intel IA-64 and UltraSPARC.

**Example:** 8 GB RAM and 4 KB frames give 2^21 entries × 8 B = **16 MB in total**. If (P2, page 5) is at entry 2, offset 100 maps to 2 × 4096 + 100 = **8292**.

## Remember for exams

- Multilevel: PTEs per page = page size / PTE size. An inverted table grows with RAM, not with the number of processes.

---

Source: [Hashed Page Tables in Operating System](https://www.geeksforgeeks.org/operating-systems/hashed-page-tables-in-operating-system/), [Page Table Entries in Page Table](https://www.geeksforgeeks.org/operating-systems/page-table-entries-in-page-table/)

Previous: [6.21 TLB and Effective Memory Access Time](21-tlb-and-effective-access-time.md) | [Chapter 6 home](README.md) | Next: [6.23 Segmentation](23-segmentation.md)
