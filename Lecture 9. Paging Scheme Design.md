---
lecture number: "9"
Target: Virtualization
Tags:
  - Paging
  - Multilevel_Paging
  - Tree
---
# Several Paging Scheme

**Page Table bits calculation**
## Linear Table

To have one page table for every process in the system, one virtual page number is mapped into physical page frame one-to-one

**Problems**
- Page table is too large
- Make internal fragmentation (mapping unused area, such as the space between heap and stack)

## Hybrid Approach

To not map the space between Stack and Heap, we use segmentation on each section: unused segment, code, heap, stack

**How it works**
- Base address to hold the physical address of the page table of the segment, bound register to indicate the end of the page table
- The hardware uses the segment bits to determine which base and bound pair to use
- Hardware take physical address, with page table, translating into Page Frame Number

**Problems**
- Heap only increases and not decreases, once the deep stack made, most of the time it won't be used that depth stack -> Still suffering from internal fragmentation
- External fragmentation where page tables are stored

## Multi-Level Page Table

Make a multiple hierarchy page table, to manage lower rank page table sections to be allocated or not

For example,
Let there are **Linear Page Table**, with 16 entries
Then we divide them into 4: PFN201, PFN202, PFN203, PFN204.
Make a higher rank page table: PFN200 save those 4 page table sections whether they are allocated or not
Let's say PFN200 has: {valid: 1, PFN: 201}, {valid: 0, PFN: 202}, {valid: 0, PFN: 203}, {valid: 1, PFN: 204}
Then we can just not allocate for PFN 202, PFN 203 sections

In here, we say PFN200, such as higher rank page table as **Page Directory Entries** (PDE)
- PDE has a valid bit and Page Frame Number of a page tables

**Advantage**
- Reducing memory 

**Disadvantage**
- one page access requires several memory accesses
- complexity



**Inverted Page Table** 
...




