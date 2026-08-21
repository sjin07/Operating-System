### 1. Flash Memory Characteristics and Types
* **Physical Operations:** NAND flash requires an **erase-before-write** process. Writing (programming) changes bits from 1 to 0, while erasing resets them from 0 to 1.
* **Structural Units:** 
  * **Page:** The basic unit for read and program (write) operations (typically 4KB in size).
  * **Block:** A collection of pages. Erase operations can only be performed at the block level (bulk erase).
* **NAND Flash Types:** Classed by the number of bits stored per cell, which impacts density, cost, and endurance:
  * **SLC** (Single Level Cell): 1 bit/cell (~100K program/erase cycles)
  * **MLC** (Multi-level Cell): 2 bits/cell (~3K program/erase cycles)
  * **TLC** (Triple-level Cell): 3 bits/cell (~1K program/erase cycles)
  * **QLC** (Quad-level Cell): 4 bits/cell

Where number of bits per cell increases, it becomes unreliable (the state can be change more easily) and too slow to read (measure voltage level accurately) and write (change the bits state by stages)

### 2. SSD Architecture and Comparison with HDDs
An SSD contains a complex internal architecture, including an **SSD Controller** (featuring embedded CPUs, SRAM, and flash controllers), a **DRAM cache**, and an array of NAND flash chips operating across parallel buses.
* **Performance vs. HDDs:** SSDs offer significantly faster sequential and random read/write speeds, substantially lower latency, and better shock resistance compared to mechanical Hard Disk Drives (HDDs). However, they have a higher cost per gigabyte and require higher power during active operations.

### 3. NAND Constraints and the Flash Translation Layer (FTL)
NAND flash has physical limitations that prevent it from behaving like a traditional magnetic disk:
* **No In-Place Updates:** A page cannot be overwritten without erasing the entire block first.
* **Bad Blocks**: a block that can't hold (or wrongly hold) the data
* **Wear and Reliability Issues:** Limited program/erase (P/E) cycles, bad blocks, and bit errors during operations.

To resolve these, a software layer called the **Flash Translation Layer (FTL)** emulates a traditional block device for the operating system:
* **Address Mapping:** The FTL translates Logical Block Addresses (LBAs) from the host into Physical Page Numbers (PPNs). When data is updated, the FTL writes it to a new, empty page and marks the old page as "invalid," updating its internal mapping table.
* **Garbage Collection (GC):** When free blocks run out, the FTL selects a "victim block," copies its remaining valid pages to a spare block, and erases the victim block to reclaim space.
* **Wear-Leveling & ECC:** The FTL distributes writes evenly across physical blocks to maximize lifetime and uses Error Correction Codes (ECC) to handle bit errors.

#### Address Mapping

File system and operating system see the NAND flash as **Logical Block Address**
- the size of **Logical Block Address** is same as a page of flash memory

When changing Logical Block, it maps into the NAND flash
- If there is old data in the mapped block, it simply changes the pointer and maps into available block -> mark the old data block as unavailable

We also tracks the inverse pointer of **Physical Page Number** into **Logical Block Address**, to copy the remained pages of **victim block** into **free block**

If there is no free block (available region) or have to write on spare block, Flash Memory copies the pages of **a data block has the most remained unavailable pages** into free block, erase the data block to reclaim the space
- We say this as Garbage Collection

### 4. Operating System Implications
Because traditional operating systems were optimized for the mechanical properties of spinning disks, several adjustments are necessary to support SSDs effectively:
* **Disabling Defragmentation:** Since SSDs do not suffer from physical seek-time latency, defragmentation is unnecessary and causes harmful write wear.
* **The TRIM Command:** Allows the OS to inform the SSD when file sectors are deleted, enabling the FTL to invalidate those pages earlier and improve garbage collection efficiency. (deleted file doesn't need to copy again)
* **Simpler I/O Schedulers:** Complex disk scheduling algorithms designed to minimize head movement (like Elevator/SCAN) are replaced with simpler queueing mechanisms.
* **Flash-Aware File Systems:** Implementations like F2FS (Flash-Friendly File System) optimize write patterns specifically for NAND storage layouts. -> the file system provides full journaling; read becomes absolute random read and write becomes absolute sequential write
