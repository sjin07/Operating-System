---
lecture number: "10"
Target: Virtualization
Tags:
  - Paging
  - Memory
  - TLB
---
# Memory Management

Registers, Cache are expensive and fast, small //  Main memory (DRAM), Mass Storage (SSD, HDD) are cheap and slow, large

Use swap space additionally to handle memory exhaustion

**Swap Space**
- reserve some space on the disk, in page-sized unit

**Present bit**
- If 1, the page is in physical memory. If 0 (and valid bit is 1), the page is in disk

**Page replacement policy**
- if memory is full, we have to kick the page out, with page replacement policy

**Page Fault**
- If a CPU access the page that is not in physical memory, it raises Page Fault -> OS can swap out and in the page
- **Walkthrough**
	1. CPU refer the page table
	2. If there isn't, make a fault (exception)
	3. In OS, check the storage whether page exists
	4. Get the page -> If physical memory is full, do page replacement policy
	5. Reset the page Table

**Swap Daemon** (Page Daemon)
- Every time process have (every 5 seconds or 10 seconds), it evicts memories to Disk
- There is **HW** (High Watermark) and **LW** (Low Watermark) -> Once remained memory is lower than Low Watermark, Swap Daemon wakes up and swaps out Memories into Disk until remained memory fills up to High Watermark

**Page Replacement Policy Metric**
- We use average memory access time
$$AMAT = (P_{\text{hit}}\cdot T_M) + (P_{\text{Miss}}\cdot T_D)$$

**The optimal Replacement Policy** (Oracle)
- If we know future memory access data, we can choose which memory should be evicted in optimal

## Several Page Replacement Policy

### First-In, First-Out

It is simple to implement, but can't determine the importance

**Belady's Anomaly**
- We expect the ache hit rate to increase when the cache gets larger.
- But with FIFO, sometimes it gets worse
- very rare case

### Random

Sometimes random is as good as optimal.
Random depends entirely upon how lucky random gets in its choice

### History using - Least Recently Used

We can observe the performance of page replacement policy with three workload examples:

**1. No Locality Workload** (random)
- If each reference is random page accessed, LRU, FIFO, RAND policies are same

**2. 80-20 Workload** (80% of reference are made to 20% of the page, remaining 20% of the reference are made to the remaining 80% of the page)
- LRU refers to the history, close to Oracle

**3. The looping sequential**
- LRU hits bottom

> [!example] The examples of looping sequential
> - Video Encoding
> - Machine learning

**Implementation** is hard
- **Time stamp** for each page is needed
	- a lot of bits
	- every eviction, we have to find O(n)

#### Approximating LRU - Clock Algorithm

When a page is referenced, the reference bit is set by hardware to 1
Hardware never clears the bit, so OS checks it and choose the eviction

When a page fault occurs, a pointer (clock hand) rounds on circular list and inspect reference bit of the page pointed
- If it is 1, make it 0 and go on
- If it is 0, evict that page

---

**Considering Dirty Pages**
- If page has been modified and so it is dirty, it must be written back to disk to evict it
- page has not been modified, the eviction is free (because it is remaining on the disk clearly)
- **Order to evict**
	- 1. Clean file mapped -> 2. dirty file mapped -> 3. clean annonymous
	- Since clean annonymous must be to go swap file -> require 2 disk addressing

**Prefetching**
- OS brings into physical memory from secondary storage several pages simultaneously

**Clustering, Grouping**
- Pending writes together in memory and write them in disk at one write

**Thrasing**
- Memory is oversubscribed and processes cause consequent page fault
- *e.g. A cause page fault, evict B's page -> B cause page fault, evict A's page, ...*
- **Thrasing condition**
	- $RSS > MEM$
	- $RSS$ is sum of working set must be in memory, Resident Set Size
	- $MEM$ is physical memory size
- **Solution**: kill some processes




