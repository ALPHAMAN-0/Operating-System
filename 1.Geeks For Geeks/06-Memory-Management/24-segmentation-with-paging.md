# 6.24 Segmentation with Paging

> **In one line:** **Segmentation with paging** (**segmented paging**) splits a program into segments, then cuts each segment into pages.

## Simple idea

A book has chapters of different lengths, but every chapter is printed on standard pages. You keep the chapters, and the printer only deals with equal pages.

## How it works

- Usually there are four segments: code, data, stack and heap. **Each segment has its own page table.**
- A segment table entry holds the base of that segment's page table and the segment length (in pages).
- The logical address has three parts: (s, p, d). The MMU finds the page table with s and checks p < length (else a trap).
- Then p gives the frame f, and f is joined with d. Multics and Intel IA-32 (x86) worked like this; 64-bit systems now rely almost only on paging.

## Example

1 KB pages. Segment 2 has length 3, and its page table maps page 0 -> frame 7, 1 -> 12, 2 -> 3.
- (2, 1, 300): frame 12, so 12 × 1024 + 300 = **12588**.
- (2, 2, 1000): frame 3, so 3 × 1024 + 1000 = **4072**.
- (2, 3, 50): p = 3 is not below the length 3, so **trap**.

**Address split example:** 32-bit addresses, at most 16 segments, 4 KB pages. So s = 4 bits, d = 12 bits and p = 32 - 4 - 12 = **16 bits**. One segment can hold 2^16 × 4 KB = 256 MB.

## Paging vs segmentation

| Point | Paging | Segmentation |
|---|---|---|
| Unit | page, fixed size set by hardware | segment, variable size set by the program |
| Seen by the programmer? | no | yes (code, data, stack) |
| Address | one number, split into (p, d) | a pair (s, d) |
| Fragmentation | internal only | external only |
| Table | big: one entry per page | small: one entry per segment |
| Protection and sharing | per page | per logical unit, more natural |

## Remember for exams

- Segmented paging uses (s, p, d) and one page table per segment. It has smaller tables and little external fragmentation, but internal fragmentation in each segment's last page and slower translation without a TLB.

---

Source: [Segmentation with Paging](https://www.geeksforgeeks.org/operating-systems/segmentation-with-paging/), [Segmentation in Operating System](https://www.geeksforgeeks.org/operating-systems/segmentation-in-operating-system/), [Paging](https://www.geeksforgeeks.org/operating-systems/paging-in-operating-system/)

Previous: [6.23 Segmentation](23-segmentation.md) | [Chapter 6 home](README.md) | Next: [6.25 Kernel Memory: The Buddy System](25-buddy-system.md)
