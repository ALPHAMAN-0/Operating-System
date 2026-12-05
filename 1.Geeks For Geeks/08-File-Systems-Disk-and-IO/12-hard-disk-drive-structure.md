# 8.12 Hard Disk Drive Structure

> **In one line:** A **hard disk drive (HDD)** stores data magnetically on spinning platters, and heads on a moving arm read and write it.

## Simple idea

Picture a stack of vinyl records on one spindle. A comb of tiny needles (the heads) swings in and out together to reach any ring.

## Key points

**Parts and geometry:**
- **Platters** spin on a spindle. Each platter has two **surfaces**, and each surface has its own read/write head.
- The speed is given in **RPM** (revolutions per minute): 5,400-7,200 in PCs, up to 15,000 in servers.
- **Track:** one ring on a surface. **Sector:** a piece of a track (512 or 4,096 bytes), the smallest unit read or written.
- **Cylinder:** the same track on all surfaces. The **actuator** moves all heads together, and the **disk controller** drives it.
- Addresses: old **CHS** (cylinder, head, sector) or modern **LBA** (logical block addressing: sectors 0, 1, 2 ...).
- **Sectors per track and density:** in exams every track has the same sectors, so inner tracks are denser. Real drives put more on outer tracks.
- **Form factors and interfaces:** 3.5-inch (desktop) or 2.5-inch (laptop); SATA, SAS, older PATA (IDE) or SCSI.
- **Enterprise drives** are built for servers. **External HDDs** connect by USB or eSATA.
- **Features:** non-volatile, terabytes, cheap per GB. **History:** the IBM 305 RAMAC (1956) held about 3.75 MB.
- **Common HDD errors:** electrical, logical, firmware or disk failure; a full disk; **bad sectors**.
- **Bad:** slower than SSDs; uses more power; breaks if dropped.

## Example

**Capacity formula and worked example:** 8 surfaces, 1,024 tracks per surface, 256 sectors per track, 512 bytes per sector.

```text
Capacity = surfaces x tracks per surface x sectors per track x bytes per sector
```

- Track = 256 x 512 = 128 KB. Surface = 1,024 x 128 KB = 128 MB. Disk = 8 x 128 MB = **1 GB**.
- Sectors = 2^3 x 2^10 x 2^8 = 2^21, so a sector address needs **21 bits**.

## Remember for exams

- Cylinder = the same track on every surface.

---

Source: [Hard Disk Drive (HDD) Secondary Memory](https://www.geeksforgeeks.org/computer-organization-architecture/hard-disk-drive-hdd-secondary-memory/)

Previous: [8.11 Secondary Memory](11-secondary-memory.md) | [Chapter 8 home](README.md) | Next: [8.13 Disk Access Time](13-disk-access-time.md)
