---
lecture number: "7"
Target: Virtualization
Tags:
  - Paging
---
# Memory Paging

**Concept of Paging**
- Paging splits up address space into fixed-sized unit called a page
- Physical memory is also split into some number of pages called a **page frame**
- **Page table** per process is needed
- Ultimate fine-grain segmentation

**Advantages**
- Flexibility: supporting the abstraction of address space effectively
- Simplicity: the page in address space and the page frame are same size, so easy to allocate

**Disadvantages**
- Can use more memory in physical space for storing page tables

**Address translation**
- A virtual address bits can be divided into two: Virtual Page Number and Offset
- For example, $010101_2$ into $01_2$ Page number and $0101_2$ Offset
- Each page number translated into page frame, through page tables
- Page tables are stored in physical memory

**Page Table Configuration**
- Page table is a data structure that is used to map the virtual address to physical address
- OS indexes the array by VPN, and look up the page-table entry
- **Flages of Page Table Entry**
	- **Valid Bit**: indicating the page is using or not
	- **Protection Bit**: usually 3 bits, to express for read, write, execution permission
	- **Present Bit**: indicating the page is in physical memory or on disk
	- **Dirty Bit**: indicating whether the page has been modified or not, used for swap
		- If dirty bit is 0, no disk write is needed, just eviction
	- **Reference Bit (Accessed Bit)**: indicating a page has been accessed, used for swap

**Problem of paging**
- Have to store the first address of page table
- For every memory reference, paging requires one extra memory reference



