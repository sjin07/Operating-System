# Introduction to Crash Consistency
File system data structures must persist on physical storage to survive system crashes or sudden power losses. A major challenge in operating systems is ensuring that updates to these persistent structures occur safely. 

Because storage devices generally commit only one write at a time, a crash can interrupt a multi-step update, leaving the file system in an inconsistent or "funny" state. This challenge is known as the **crash-consistency problem**.

A disk ensures atomic write unit as **a sector**
If a block is written, it can be halted in the middle of writing (**torn write**)

# The Multi-Step Write Challenge: An Example
To illustrate the problem, the slides use the example of appending a single 4KB data block ($Db$) to an existing file. This operation requires updating three distinct disk structures:
1. **The Inode ($I[v2]$):** Updated to reflect the new file size and point to the newly allocated block.
2. **The Data Bitmap ($B[v2]$):** Updated to mark the newly allocated block as used.
3. **The Data Block ($Db$):** The actual user data written to the disk.

In modern operating systems, these writes sit in volatile main memory (page/buffer cache) before being written to disk, meaning they do not necessarily write to disk simultaneously or immediately.

# Crash Scenarios
If a crash occurs before all three writes are committed, various inconsistencies can result depending on which writes succeeded:

## Case A: Only one write succeeds
* **Only Data Block ($Db$) is written:** No metadata points to it. The system behaves as if the write never occurred; this does not cause file-system corruption.
* **Only Inode ($I[v2]$) is written:** The inode points to a block address that has not been written yet, resulting in the file reading old "garbage" data, a data block can be referred by two inodes
* **Only Data Bitmap ($B[v2]$) is written:** The bitmap indicates a block is allocated, but no inode points to it. This causes a **space leak** (unusable disk space).

## Case B: Two writes succeed and one fails
* **Inode and Bitmap are written, but not Data Block:** The metadata is consistent, but the file contains garbage data because the block write was lost. -> File system is consistent
* **Inode and Data Block are written, but not Bitmap:** The inode points to valid data, but the bitmap marks the block as free, creating a direct conflict. -> A data block can be allocated by two inodes
* **Bitmap and Data Block are written, but not Inode:** The block is marked allocated and contains data, but there is no inode pointing to it, making it impossible to determine which file it belongs to. -> A data block never be used

# Solution #1: File System Checker (`fsck`)
Historically, older file systems relied on a tool called **`fsck`** (File System Checker) to resolve these issues post-crash. 

## Role of `fsck`
`fsck` is a Unix tool designed to run after a crash to find and repair metadata inconsistencies. Its main objective is to ensure that internal file system metadata is self-consistent (though it cannot recover lost user data). -> Deleting data blocks until the file system is consistent

Key checks performed by `fsck` include:
* **Superblock:** Validates the basic parameters of the file system (e.g., verifying that the file system size is greater than the allocated blocks).
* **Free Blocks:** Scans inodes and indirect blocks to ensure the allocation bitmaps match the actual blocks in use.
* **Inode State:** Checks inodes for corruption or invalid file types, clearing suspect inodes.
* **Inode Links:** Scans the directory tree to verify link counts. Orphaned inodes (allocated but unreference) are moved to a `lost+found` directory.
* **Duplicates:** Detects and resolves cases where two different inodes point to the same block.
* **Bad Blocks:** Checks block pointers to ensure they point to addresses within the valid range of the partition.
* **Directory Checks:** Validates directory structures, such as ensuring that the `.` and `..` entries are present and correct.
	* If it doesn't follow directory format, it just changes the inode into regular file or delete it

#### Limitations of `fsck`
The primary drawback of `fsck` is that it is **prohibitively slow**. It requires scanning the entire storage device, which can take hours as disk capacities grow. Because of this inefficiency, modern file systems have moved toward alternative solutions like journaling (write-ahead logging).