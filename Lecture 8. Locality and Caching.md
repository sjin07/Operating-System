---
lecture number: "8"
Target: Virtualization
Tags:
  - Cache
  - TLB
  - Paging
---
# Translation Look-aside Buffer

TLB is part of the chip's memory-management unit (MMU)

A hardware cache to implement virtual-to-physical address translation

> [!note] TLB is **fully associative cache**

**TLB** increases both **temporal locality** and **spatial locality**
- **temporal locality**: an instruction or data that has been recently accessed will likely be re-accessed soon in the future
- **spatial locality**: if a program accesses memory at address x, it will likely soon access memory near x

**CISC handles TLB miss on Hardware**
- the hardware knows exactly where the page tables are located in the memory
- the hardware walk the page table, find the correct page-table entry and **extract** the desired translation, **update** and **retry** instruction

**RISC handles TLB miss on Software**
- On TLB miss, the hardware raises exception -> OS handles TLB with trap handler code

**TLB is fully associative cache**
- Make a form of: VPN + PFN + other bits (*e.g. valid, protection, address-space identifier, ...*)

**TLB with context switch**
- TLB stores ASID (act like PID) to identify which TLB table entry is assigned on Page Frame
- Even on the context switch, the other TLB memories are remained
- When sharing page, mark ASID different but point at same Page Frame Number

**TLB** replacement is implemented with **LRU** (Least Recently Used)








