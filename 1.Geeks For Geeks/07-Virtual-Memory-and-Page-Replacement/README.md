# Chapter 7: Virtual Memory and Page Replacement

Virtual memory lets a program use more memory than the computer really has.
Only the pages in use stay in RAM; the rest wait on the disk.
This chapter shows how pages come in when needed, how the OS chooses a page to throw out, and how to stop thrashing.

## Topics

1. [Virtual Memory](01-virtual-memory.md)
2. [Demand Paging](02-demand-paging.md)
3. [Page Faults and Effective Access Time](03-page-faults-and-eat.md)
4. [Page Replacement Basics](04-page-replacement-basics.md)
5. [FIFO Page Replacement](05-fifo-page-replacement.md)
6. [Optimal Page Replacement (OPT)](06-optimal-page-replacement.md)
7. [Least Recently Used (LRU)](07-lru-page-replacement.md)
8. [Belady's Anomaly and Stack Algorithms](08-beladys-anomaly.md)
9. [Second Chance (Clock) Algorithm](09-second-chance-clock.md)
10. [Aging, Enhanced Second Chance and NRU](10-aging-enhanced-second-chance-and-nru.md)
11. [MRU, LFU, MFU and Random](11-mru-lfu-mfu-and-random.md)
12. [Comparing Page Replacement Algorithms](12-comparing-page-replacement-algorithms.md)
13. [Frame Allocation](13-frame-allocation.md)
14. [Thrashing](14-thrashing.md)
15. [Working Set Model](15-working-set-model.md)
16. [Summary and Practice](16-summary-and-practice.md)

---

[All chapters](../README.md) | Previous chapter: [Chapter 6: Memory Management](../06-Memory-Management/README.md) | Next chapter: [Chapter 8: File Systems, Disk and I/O](../08-File-Systems-Disk-and-IO/README.md)
