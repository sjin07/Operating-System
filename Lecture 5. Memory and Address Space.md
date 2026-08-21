
# Memory Virtualization

**What is memory virtualization?**
- OS provides an illusion memory space (full memory space of $2^{64}$) per each process
- **Why do we use?**
	- Ease of use in programming
	- Memory efficiency (distribute a physical memory into various processes)
	- memory protection from other processes

**OS in the early system**: Only one process in memory

**Multiprogramming and Time Sharing**
- Load Multiple Processes in memory
- Use and address physical memory
- **Problems**
	- Cause an important **protection issue** -> can access other process's memory
	- Hard to calculate memory address

## Several Memory APIs

**malloc()**
```C
#include <stdlib.h>
void* malloc(size_t size)
```
- allocate a memory region on the heap
- Argument: size of the memory block
- Return:
	- Success: a void type pointer to the allocated memory block
	- Fail: a null pointer

**sizeof()**
- if variable `x` is known, it returns the actual size at compile-time
- if variable `x` is dynamic, it returns the actual size at run-time
```C
int* x = malloc(10 * sizeof(int)); // sizeof(x) = 8
int x[10]; // sizeof(x) = 40
```

**free()**
```C
#include <stdlib.h>
void free(void* ptr)
```
- Argument: a pointer to a memory block allocated by `malloc`
- Return: None

**strcpy requires allocation**
- incorrect
```C
char* src = "hello";
char* dst;
strcpy(dst, src); // segmentation fault
```
- correct
```C
char* src = "hello";
char* dst = (char*)malloc(strlen(src) + 1); // + 1 for reserve terminate character
strcpy(dst, src);
```

**calloc()**
```C
#include <stdlib.h>
void* calloc(size_t num, size_t size)
```
- It effectively allocates the memory with zero
- Argument
	- `size_t num`: number of blocks to allocate
	- `size_t` size: size of each block
- Return
	- success: a void pointer
	- fail: a null pointer

> [!info] Double free makes **undefined error**

**realloc()**
- if space is available, just increases the allocation
- if space isn't available, copies data and malloc again

### System Calls for Allocation

**brk, sbrk**
- expand the program's break (the end of heap)
- malloc library call use `brk` system call
- since malloc makes its own data structure to track current break, we shouldn't directly call `brk` or `sbrk` directly

**mmap**
- copy file into memory space on annonymous

> [!note]
> **File mapped memory**: code, data, ...
>  - Backing store: file itself in Disk
> 
> **Anonymous memory**: stack, heap, ...
> - Backing store: Swap space,

> [!note] Memory virtualizing takes a similar strategy known as **limited direct execution (LDE)**

> [!note] Physical Address Space starts with Operating System code section

## Several Address translation Ideas

### Base and Bounds Register

**How it works**
- A process starts to run, OS insert a whole process memory inside the physical memory
- Each process has **bounds register** and **base register**
- Address translation: base register + virtual memory
- When context switch occurs, save and store the base-and-bounds pair
$$\text{physical address} = \text{virtual address} + \text{base}$$
$$0\le \text{virtual address}< \text{bounds}$$

**OS controls free spaces with Linked List**

**Problem**
- Every virtual space has big chunk of "free" space
