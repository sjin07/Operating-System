
# Memory Management with Segmentation

## Memory Segment

To solve Base and Bound method's internal fragmentation, memory segment idea came out.

**Segment** is a contiguous portion of the address space of a particular length
- Code, stack, heap, ...

Each segment an be placed in different part of physical memory

### Segmentation

Storing each section with their base and size

**How it works**
- Each section (*e.g. Code, Data, Heap, Stack*) has their own base address mapped in physical address space
- Operating system store those and use the process's base addresses when context switch

**Address translation**
- Virtual address + base is not the correct physical address (because in base address each section exactly starts from it)
$$\text{physical address} = \text{offset} + \text{base}$$

**Segmentation fault and violation policy**
- The hardware detects that address is out of bound referring with stored size

**Implementation**
- **Expressing Virtual Address**
	- Chop up the virtual address space into segments with top 2 bits for indicating segment, other bits for indicating offset
	- *e.g. top 2 bits -> 00 for Code, 01 for Heap, 10 for stack, other 12 bits for expressing each section's offset*
- **Grow Positive bit**
	- With hardware support, indicates which section grows backward (*stack*) or forward (*code, data, heap*)
- **Code Sharing**
	- Providing data share for some shareable section such as Code or Read-Only Data section
	- implemented by protection bits - expressing Read-Execute, Read-Write, Read only, ..

**Find-Grained and Coarse-Grained**
- **Course-Grained**: make segments in large chunk (*e.g. code, heap, stack*)
	- Pros: allow fewer register to implement
	- Cons: low flexibility, huge external fragmentation
- **Fine grained**: make segments in small pieces
	- Pros: Allows more flexibility and small external fragmentation
	- Cons: To support many segments, hardware support for segment table is required

> [!important] If the size of segments are different, **External Fragmentation** always happen


**Memory Compaction**
- To solve external fragmentation, OS rearrange the existing segments in physical memory -> Make a large chunk of free space
- It is costly
	- Stop running process
	- Copy data to somewhere
	- Change segment register value

**Splitting**
- Finding a free chunk of memory that satisfy the request with splitting it into two
- For example, if there are 10 (Free) - 10 (Used) - 10 (Free) data, if a byte is allocated we now use 10 (Free) - 10 (Used) + 1(Used) - 9 (Free)

**Coalescing**
- Merge and return a large chunk with existing consequent small free chunks

## Idea of Memory Tracking

**Tracking the size of allocated regions**
- Each allocated memory block, there is a header contains size and magic number (*e.g. `0xDEADBEAF`*)

> [!note] Why is magic number required in here?
> If a programmer falsely free strange pointer, it will read garbage value and free them, so magic number check whether this memory block is valid or not

**Embedding a free list**
- the memory allocation library initializes the heap and puts the first element of the free list in the free space
- **Node of the list**
	- save the current free space size and next free space pointer

**Be aware of processing on free space and free the space**
- If there is a memory block A and free space B, and memory block A is freed, the head becomes A and it points B

**Ideas of Managing Free space**
- **Best Fit**: Find free chunks the smallest but bigger than the request
- **Worst Fit**: Finding the largest free chunk that bigger than the request -> **the best!**
- **First Fit**: Finding the first chunk that bigger than the request
- **Next Fit**: searching from where one was looking at

**Segregated List**
- Keeping free chunks in different size in a separate list for the size of popular request size
- **slab allocator**
	- allocate a number of object caches -> are likely to be requested frequently
	- Each slab (continuous chunk of memory) sliced into different object caches -> can be stored exactly same size on there

**Buddy Allocation** (Binary)
- the allocator divides free space by two until a block is big enough to accommodate the request is found
- **Advantages**
	- Make coalescing simple (8 + 8 = 16, 16 + 16 = 32, ...)
- **Disadvantages**
	- Can suffer from internal fragmentation (if it needs to store 33 KB, it must use 64 KB)



