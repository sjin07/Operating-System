# Problems with the Original Unix File System (UFS)
* **Performance Bottlenecks:** While simple and easy to use, the original Unix file system suffered from poor performance.
* **Random-Access Treatment:** It treated the physical disk as if it were random-access memory (RAM). Over time, as files were created, modified, and deleted, data blocks became highly fragmented across the disk, leading to frequent and time-consuming disk head seeks.
* **Small Block Size:** The original block size of 512 bytes was too small, increasing file system overhead.

# Introduction to the Fast File System (FFS)
* **Disk Awareness:** FFS introduced internal structures and allocation policies that are "disk aware" to optimize seek performance.
* **API Compatibility:** FFS maintained the existing standard UNIX system APIs (`open()`, `read()`, `write()`, etc.) while completely modifying the underlying layout on the disk.

# Organizing Structure: Cylinder Groups
* **Cylinder Groups (Block Groups):** FFS divides the disk space into a collection of smaller, localized groups.
* **Locality of Reference:** By placing related files within the exact same cylinder group, FFS minimizes seek times when files are accessed sequentially or concurrently
* **Internal Layout of a Cylinder Group:** Each group contains:
  * A copy of the **Superblock (S)** for reliability and redundancy
  * An **inode bitmap (ib)** and a **data bitmap (db)** to track free space within the group
  * Localized **Inodes** and **Data blocks**

An inode in specific cylinder group can access the data block in other cylinder groups
# Allocation Policies: "Keep Related Stuff Together"
* **Directory Placement:** To distribute directories evenly, FFS places a new directory in a cylinder group that has a low count of existing directories and a high count of free inodes.
* **File Placement:** FFS allocates a file's inode and its data blocks in the same cylinder group as the directory containing it.

# Large-File Exception and Amortization
* **The Problem with Large Files:** If a very large file is stored entirely in one cylinder group, it will fill the group, preventing related files from being placed nearby and breaking the locality model.
* **The Solution (Spreading Chunks):** FFS handles large files by distributing their blocks across different cylinder groups. 
* **Amortization:** While spreading blocks hurts continuous read performance, FFS mitigates this by using larger chunk sizes. 
  * Based on disk bandwidth (e.g., 40 MB/s) and positioning time (e.g., 10 ms), a chunk size of 409.6 KB is needed to achieve 50% of peak disk performance.
  * To achieve 90% of peak disk performance, a chunk size of 3.69 MB is required.
* **Implementation:** In FFS, direct blocks are placed locally, but subsequent indirect blocks (every 1024 blocks, or 4MB of data) and the blocks they point to are redirected to separate block groups.

# Additional FFS Features
* **Sub-blocks:** To prevent internal fragmentation caused by larger block sizes (such as 4 KB), FFS allows small files to occupy fractional "sub-blocks"
* **Parameterization**: Utilize disk's structure, such as rotational delay, sectors per track, etc.
* **Track Buffering**: read all from the track and store in a buffer
* **Other Enhancements:** support for longer file names, and symbolic links.