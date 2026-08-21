# 1. Overview of RAID Concepts
*   **Purpose:** RAID combines multiple physical disks into a single logical unit. It presents itself to the host system as one large, high-performance, and reliable disk.
*   **Internals:** A RAID system typically includes a microcontroller running dedicated firmware, volatile memory (DRAM) for data buffering, non-volatile memory for safe write buffering, and specialized logic for parity calculations.
*   **Fault Model (Fail-Stop):** RAIDs are designed assuming disks are either fully operational ("Working") or permanently lost ("Failed"). The RAID controller is designed to immediately detect when a disk has failed.
*   **Evaluation Metrics:**
    *   **Capacity:** The amount of useful storage space available to the system.
    *   **Reliability:** The number of simultaneous disk failures the system can tolerate.
    *   **Performance:** Evaluated based on latency (single request delay) and throughput (steady-state transfer speed) under sequential ($S$) and random ($R$) workloads.
# 2. Core RAID Levels and Analysis

## RAID-0 (Striping)
*   **Mechanism:** Spreads data blocks across $N$ disks in a round-robin fashion using a defined "chunk size."
*   **Capacity:** $N$ (maximum efficiency; no space is used for redundancy).
*   **Reliability:** 0 (any single disk failure results in complete data loss).
*   **Performance:** Excellent throughput. 
	* Sequential read/write throughput is $N \cdot S$
	* Random read/write throughput is $N \cdot R$
	* Single read latency is equal to a single disk ($D$).

If the disk failure chance is $r$, one disk has $(1-r)$ chance to not fail -> whole disk has $1-(1-r)^M$ to fail, which is bigger than $r$

**Chunk size** defines the RAID-0 disk:
- **Small Chunk Size**
	- Increase the parallelism
	- Increase the positioning time to access blocks (must see several disks)
- **Big Chunk Size**
	- Reduce the parallelism
	- Reduce positioning time

> [!info] Most arrays use larger chunk size (*e.g. 64KB*)

## RAID-1 (Mirroring)
*   **Mechanism:** Maintains two identical physical copies of every block on separate disks.
*   **Capacity:** $N/2$ (half of the total physical space is lost to redundancy).
*   **Reliability:** High. It tolerates at least 1 disk failure, and up to $N/2$ failures if the failures occur on non-paired disks.
*   **Performance:** 
    *   **Write operations** require writing to two physical disks, resulting in a write throughput of $(N/2) \cdot S$ (sequential) and $(N/2) \cdot R$ (random).
    *   **Read operations** can be distributed across all disks (can utilize mirrored disks and original disks), achieving $N \cdot R$ for random reads. (sequential read remains $(N/2)\cdot S$)

**RAID-10 and -01**
- RAID-10 (1 + 0): mirrored pairs and then stripe (00 11 22 33)
- RAID-01 (0 + 1): contain two large striping arrays, and then mirrors (0123 0123)
## RAID-4 (Dedicated Parity)
*   **Mechanism:** Keeps $N-1$ disks for data blocks and reserves one dedicated disk to store parity blocks calculated via XOR.
*   **Capacity:** $N-1$.
*   **Reliability:** Tolerates exactly 1 disk failure.
*   **Performance Bottleneck:** 
    *   While sequential reads/writes achieve $(N-1) \cdot S$ throughput, small random writes require updating the parity disk every time (subtractive parity method: 2 reads and 2 writes).
    *   This creates a severe bottleneck on the single parity disk, restricting random write throughput to $R/2$ MB/s.

**Additive parity & Subtractive parity**
- **Additive**: read all of other data blocks in the stripe, and overwrite XOR block
	- the overhead is very large!
- **Subtractive**: read the target block and only flip the changes
	- $P(new) = (C_{tar}(old)\;XOR\;C_{tar}(new))\;XOR\;P(old)$
-> We use subtractive parity, and it requires 2 read and 2 writes

## RAID-5 (Distributed/Rotating Parity)
*   **Mechanism:** Addresses the small-write bottleneck of RAID-4 by rotating parity blocks across all $N$ disks.
*   **Capacity:** $N-1$.
*   **Reliability:** Tolerates exactly 1 disk failure.
*   **Performance:** 
    *   Sequential workloads and single-request latencies match those of RAID-4.
    *   Because parity is distributed, random reads are improved ($N \cdot R$). Random writes are also significantly better than RAID-4, achieving $(N/4) \cdot R$ throughput.

---

### 3. Summary Comparison of RAID Configurations

Based on the parameters presented in the slides ($N$ = number of disks, $D$ = single disk latency, $S$ = sequential transfer rate, $R$ = random transfer rate):

| Metric | RAID-0 | RAID-1 | RAID-4 | RAID-5 |
| :--- | :---: | :---: | :---: | :---: |
| **Capacity** | $N$ | $N/2$ | $N-1$ | $N-1$ |
| **Reliability** | 0 | 1 (up to $N/2$ if lucky) | 1 | 1 |
| **Seq. Read Throughput** | $N \cdot S$ | $(N/2) \cdot S$ | $(N-1) \cdot S$ | $(N-1) \cdot S$ |
| **Seq. Write Throughput** | $N \cdot S$ | $(N/2) \cdot S$ | $(N-1) \cdot S$ | $(N-1) \cdot S$ |
| **Random Read Throughput** | $N \cdot R$ | $N \cdot R$ | $(N-1) \cdot R$ | $N \cdot R$ |
| **Random Write Throughput** | $N \cdot R$ | $(N/2) \cdot R$ | $\frac{1}{2} R$ | $\frac{N}{4} R$ |
| **Read Latency** | $D$ | $D$ | $D$ | $D$ |
| **Write Latency** | $D$ | $D$ | $2D$ | $2D$ |

### 4. Design Decision Guide
*   If **performance** is the only priority and reliability is not a concern $\rightarrow$ **RAID-0**
*   If **random I/O performance** and **reliability** are both critical $\rightarrow$ **RAID-1**
*   If **capacity efficiency** and **reliability** are required $\rightarrow$ **RAID-5**
*   If **sequential I/O** is dominant and you want to **maximize capacity** $\rightarrow$ **RAID-5**