# Hard Disk Drive (HDD) Geometry and Physical Structure

The hard disk's accessible unit is **sector**, which handles 512 bytes blocks
A single 512-byte write is **atomic**

The disk’s address space is represented to the operating system as a one-dimensional array of sectors from $0$ to $n-1$.

Since many file systems read or write with 4KB at a time, so there will be **torn write** (only a portion of a larget write completed) can happens


**Geometrics**
*   **Platter:** Circular plates where data is stored. Each platter has two sides, known as **surfaces**.
*   **Spindle:** A central spindle rotates the platters. Rotational speed is measured in **RPM** (Rotations Per Minute), typically ranging from 7,200 to 15,000 RPM in modern drives.
*   **Tracks and Sectors:** Each surface is divided into concentric circles called **tracks**. Each track is further partitioned into **sectors** (typically 512-byte blocks). 
*   **Disk Head:** A read-write head is positioned over each active surface, attached to a single moving arm assembly.

# 2. Disk Interface and I/O Performance
*   **Access Speed:** Sequential (contiguous) block access is significantly faster than random access because it minimizes physical head movement.
*   **I/O Time Components ($T_{I/O}$):** Complete I/O time is computed as:
    $$T_{I/O} = T_{seek} + T_{rotation} + T_{transfer}$$
    $$R_{I/O}=Size_{transfer}/T_{I/O}$$
    *   **Seek Time ($T_{seek}$):** The time required to move the disk arm to the correct track. This is one of the most expensive operations and consists of four phases: *Acceleration* $\rightarrow$ *Coasting* $\rightarrow$ *Deceleration* $\rightarrow$ *Settling* (positioning precisely over the track, taking 0.5 to 2 ms).
    *   **Rotational Delay ($T_{rotation}$):** The time spent waiting for the target sector to rotate under the head. On average, this delay is half of a full rotation ($R/2$).
    *   **Transfer Time ($T_{transfer}$):** The time to physically read or write the data to the disk surface.
*   **Track Skew:** Physical sector numbering is offset across adjacent tracks. This offset ensures that when sequential reads cross track boundaries, the target sector on the next track has not already rotated past the head during the physical track-to-track movement.

# 3. Disk Caching and Write Policies
Disks utilize a small internal memory buffer (typically 8 to 16 MB) called a **track buffer** to hold read/write data to accelerate operations.
*   **Writeback (Immediate Reporting):** The drive acknowledges write completion as soon as the data is placed in its cache memory. This is faster but carries the risk of data loss on power failure.
*   **Write-through:** The drive only acknowledges completion after the data has been safely written to the physical platter.

---

# 4. Disk Scheduling Algorithms
Because the performance gap between random and sequential workloads is substantial, the operating system's **Disk Scheduler** decides the order in which pending I/O requests are serviced to minimize overhead.

*   **SSTF (Shortest Seek Time First):** 
    *   Schedules the request closest to the current head position.
    *   *Limitations:* 
	    * The OS may not know physical disk geometry (mitigated by using **Nearest-Block-First (NBF)**).
		-  SSTF can cause **starvation** for requests on distant tracks if there is a steady stream of requests nearby.
*   **SCAN (Elevator Algorithm):** 
    *   The head sweeps back and forth across the disk, servicing requests in track order. 
    *   **F-SCAN:** Freezes the active queue when a sweep starts, processing subsequent incoming requests in the next sweep to prevent starvation.
    *   **C-SCAN (Circular SCAN):** Sweeps in one direction (e.g., outer to inner track), then returns directly to the beginning without servicing requests on the return pass, providing more uniform wait times.
*   **SPTF (Shortest Positioning Time First):** 
    *   On modern drives where seek times and rotational delays are comparable, SPTF evaluates both factors together to choose the request that requires the absolute shortest total positioning time.
*   **I/O Merging:** 
    *   The scheduler combines contiguous pending requests (such as separate requests for block 33 and block 34) into a single, larger multi-block request to minimize command overhead.