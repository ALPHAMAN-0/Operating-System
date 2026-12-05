# Chapter 6: Memory Management

A program can run only while it sits in main memory (RAM), but RAM is small and many programs want it.
This chapter shows the memory hardware first, then how the OS shares RAM safely: addresses, partitions, fragmentation, paging and segmentation.

## Topics

1. [Memory Units and the Memory Hierarchy](01-memory-units-and-hierarchy.md)
2. [Random Access Memory (RAM)](02-ram.md)
3. [Read-Only Memory (ROM)](03-rom.md)
4. [Cache Memory, Locality and AMAT](04-cache-memory-and-locality.md)
5. [What Is Memory Management?](05-memory-management-overview.md)
6. [Logical vs Physical Address and the MMU](06-logical-and-physical-addresses.md)
7. [Address Binding](07-address-binding.md)
8. [Memory Protection](08-memory-protection.md)
9. [Swapping and Swap Space](09-swapping-and-swap-space.md)
10. [Contiguous Allocation and Fixed Partitioning](10-fixed-partitioning.md)
11. [Variable (Dynamic) Partitioning](11-variable-partitioning.md)
12. [First Fit](12-first-fit.md)
13. [Next Fit](13-next-fit.md)
14. [Best Fit](14-best-fit.md)
15. [Worst Fit and the Four Methods Compared](15-worst-fit.md)
16. [Internal and External Fragmentation](16-fragmentation.md)
17. [Compaction](17-compaction.md)
18. [Non-Contiguous Allocation and Paging](18-paging.md)
19. [Paging: Address Translation and Page Table Size](19-paging-address-translation.md)
20. [Page Table Entry (PTE)](20-page-table-entry.md)
21. [TLB and Effective Memory Access Time](21-tlb-and-effective-access-time.md)
22. [Multilevel, Hashed and Inverted Page Tables](22-page-table-structures.md)
23. [Segmentation](23-segmentation.md)
24. [Segmentation with Paging](24-segmentation-with-paging.md)
25. [Kernel Memory: The Buddy System](25-buddy-system.md)
26. [Kernel Memory: Slab Allocation](26-slab-allocation.md)
27. [Overlays](27-overlays.md)
28. [Memory-Mapped Files](28-memory-mapped-files.md)
29. [Summary and Practice](29-summary-and-practice.md)

Virtual memory, demand paging and page replacement come next, in Chapter 7.

---

[All chapters](../README.md) | Previous chapter: [Chapter 5: Threads and Multithreading](../05-Threads-and-Multithreading/README.md) | Next chapter: [Chapter 7: Virtual Memory and Page Replacement](../07-Virtual-Memory-and-Page-Replacement/README.md)
