---
lecture number: n
Target: Introduction
Tags: []
---
# Conceptual Framework and Overall Organization

Implementing a file system involves two primary components:
*   **Data Structures:** On-disk structures that organize data and metadata.
*   **Access Methods:** The mapping of process system calls (such as `open()`, `read()`, and `write()`) to those structures.

To organize the storage, the disk is divided into fixed-size **blocks** (typically 4 KB each) numbered from $0$ to $N-1$. The layout of these blocks generally includes:
*   **Superblock (S):** Typically the first block (block 0). It contains metadata about the overall file system (e.g., total number of inodes, start locations of tables) and is read first when mounting the file system.
*   **Bitmaps:** Used to track free and allocated resources.
    *   *Inode bitmap (i):* Tracks which inodes are free (0) or in use (1).
    *   *Data bitmap (d):* Tracks which data blocks are free (0) or in use (1).
*   **Inode Table:** Reserved space containing an array of on-disk inodes.
*   **Data Region:** The block region reserved for storing actual user data.
# File Organization and Inodes

An **inode** (index node) contains all metadata associated with a file (e.g., file type, size, permissions, ownership, and creation/modification times) but does not contain the file name.
*   **Addressing:** Each inode has a unique inode number. The operating system calculates its exact disk block and sector address using the inode size (often 256 bytes) and the block size.
*   **Multi-Level Index Structure:** To support larger files, file systems employ multiple types of pointers:
    *   *Direct Pointers:* Point directly to data blocks.
    *   *Indirect Pointer:* Points to a block filled with additional pointers to data blocks.
    *   *Double/Triple Indirect Pointers:* Point to blocks containing indirect/double-indirect blocks to facilitate significantly larger file sizes.

# Directory Organization and Free Space Management
*   **Directory Structure:** A directory is organized as a list of `(entry name, inode number)` pairs. Each directory contains special entries for the current directory (`.`) and the parent directory (`..`).
*   **Free Space Management:** Allocation is managed via the inode and data bitmaps. When a file is created, the system searches the inode bitmap to allocate a free inode, updating the on-disk bitmap. Pre-allocation policies are frequently utilized to assign contiguous data blocks.

If memory is more than half full, it can't reserve continuously -> **file system fragmentation**

# Access Paths (Read and Write Timelines)
## Reading a File (`open()` and `read()`)
To read a file like `/foo/bar`, the system must traverse the directory tree starting from the root:
1.  Read the root directory inode (usually inode 2 in UNIX-like systems).
2.  Locate and read the root directory's data blocks to find the inode number of directory `foo`.
3.  Read the `foo` inode and its corresponding data blocks to find the inode of file `bar`.
4.  Read the `bar` inode, update its last-accessed time, and then read the target data blocks.

## Writing to Disk (`write()`)
Writing to disk or creating a file incurs high I/O traffic because multiple structures must be updated. For instance, writing a new data block typically requires five I/O operations:
1.  Read the data bitmap.
2.  Write the updated data bitmap (marking the allocated block).
3.  Read the file's inode.
4.  Write the updated inode (updating the file size and block pointers).
5.  Write the actual data block itself.

To create file, it requires one more inode bitmap read, inode bitmap write

For example, let's think about creating `bar` file on `/foo/bar`
1. read `root` inode
2. read `root` data
3. read `foo` inode
4. read `foo` data
5. read inode bitmap
6. write inode bitmap
7. write data `foo` block
8. read inode `bar` 
9. write inode `bar`
10. write inode `foo` (to modify m_time)

Write a data in `bar` also takes I/O
1. read `bar` inode
2. read data bitmap
3. write data bitmap
4. write data `bar` block
5. write `bar` inode
# Caching and Buffering
Because physical disk I/O is slow, file systems employ caching strategies to improve performance:
*   **Unified Page Cache:** Modern systems dynamically partition DRAM to cache frequently accessed blocks in memory, reducing read I/O traffic.
*   **Write Buffering:** Rather than immediately writing to disk, write operations are buffered in memory. This allows the system to:
    *   Delay and batch updates to minimize physical disk operations.
    *   Schedule and optimize the order of subsequent disk writes.
    *   Avoid unnecessary writes entirely if data is deleted shortly after creation.
*   **Forced Synchronization:** Applications requiring high reliability can bypass buffering and force immediate disk writes using system calls like `fsync()` or direct I/O.