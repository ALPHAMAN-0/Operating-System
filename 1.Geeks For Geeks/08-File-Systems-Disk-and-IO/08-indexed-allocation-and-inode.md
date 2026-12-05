# 8.8 Indexed Allocation and the Inode

> **In one line:** In **indexed allocation** each file has an **index block**: a list of the addresses of all its blocks.

## Simple idea

A group leader holds a card with every friend's seat number. To find friend 3, you read the card and walk straight there.

## How it works

- Entry i of the index block holds the address of block i of the file. The directory keeps the index block's address.
- Example: `song.mp3` -> index block 20 = [3, 27, 12, 8, -1], where -1 means unused.
- **Good:** direct access; no external fragmentation. **Bad:** a tiny file still needs a whole index block, and reading it costs one more disk read.
- One index block limits the file size. **Indexing schemes for large files:**
  1. **Linked scheme:** index blocks are chained together.
  2. **Multilevel index:** an outer index points to inner index blocks. With 4 KB blocks and 4-byte pointers, two levels reach 1,024 x 1,024 blocks = 4 GB.
  3. **Combined scheme (the Unix inode):** **direct pointers** (12 in ext2/ext3, 10 in classic Unix), then **single indirect**, **double indirect** and **triple indirect**.

```text
direct 0 ... 11  ---> data            (small files need only these)
single indirect  ---> [ptrs] ---> data
double indirect  ---> [ptrs] ---> [ptrs] ---> data
triple indirect  ---> [ptrs] ---> [ptrs] ---> [ptrs] ---> data
```

| **Comparison** | Contiguous | Linked | FAT | Indexed |
|---|---|---|---|---|
| Directory keeps | Start + length | First and last block | First cluster | Index block address |
| Direct access | Yes (b + k) | No | Yes, if FAT is in RAM | Yes |
| External fragmentation | Yes | No | No | No |

## Example

Block 2 KB, pointer 4 bytes, 10 direct + single + double + triple indirect. How big can a file be?

```text
Max file size = (D + P + P^2 + P^3) x B      D = direct pointers, B = block size, P = B / pointer size
```

1. P = 2048 / 4 = 512 pointers per block.
2. Blocks = 10 + 512 + 262,144 + 134,217,728 = 134,480,394.
3. Size = 134,480,394 x 2 KB = 268,960,788 KB, about **256.5 GB**.

Byte 5,000,000 is in block 2441 (5,000,000 / 2048, rounded down). Direct covers blocks 0-9, single 10-521, double 522-262,665. So the **double indirect** pointer is used: 3 disk reads.

## Remember for exams

- Contiguous: fragmentation. Linked: no direct access. Indexed: index-block space.

---

Source: [File Allocation Methods](https://www.geeksforgeeks.org/operating-systems/file-allocation-methods/)

Previous: [8.7 Linked Allocation and FAT](07-linked-allocation-and-fat.md) | [Chapter 8 home](README.md) | Next: [8.9 File Access Methods](09-file-access-methods.md)
