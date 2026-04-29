---
lecture number: "2"
Target: Introduction
Tags: []
---
# Several System Calls

## fork() system call

**How it works**
Create a new process
- The newly-created process has its own copy of the **address space**, **registers** (Including stack pointer), and **PC**

**Return**
In parent process, it returns the **PID** of newly created child process
In child process, it returns **0**
If fork failed, it returns **-1**

## wait() system call

**How it works**
1. The parent process calls `wait()`
2. If a child process is **already finished** (a zombie), `wait()` returns immediately, cleans up the zombie and provides the status
3. If all child process are **still running**, the parent process is put to sleep until one of its children terminates
4. If the parent has **no children**, `wait()` returns **-1** immediately

## exec() system call

**How it works**
1. When `exec` is called, the "container" (the Process ID or PID) stays the same
2. The old program inside the container is wiped out completely
3. The new program is loaded into that container, and starts running from the beginning

# Process

Before starting: How to operate several processes with one CPU?
- **Time Sharing**: Running one process, then stopping it and running another
	-> Need Scheduling method to share computing resource

> [!info] Process is a **program in execution**

**Process API**: Several APIs are available to manage processes
- **Create**
- **Destroy**
- **Wait**
- **Miscellaneous Control**: Kind of method to suspend a process and resume it
- **Status**: Get some status info about a process

> [!note] Difference between `fopen()`, `fclose()` and `open()`, `close()`
> - `fopen()`, `fclose()` are library call -> use buffer, output large amount at once into file descriptor
> - `open()`, `close()` are system call -> use file descriptor immediately

**Process States**
- **Running**: A process is running on a processor
- **Ready**: A process is ready to run but for some reason the OS has chosen not to run it at this give moment
	- *e.g. Pausing operating due to context switch*
- **Blocked**: A process is performing some operation, so other can use the processor
	- *e.g. I/O request, waiting for disk output, user input, ...*

> [!note] If Running state process calls system call or gets I/O interrupt, it becomes blocked state

## Virtualizing Processes

### Direct Execution

Just run the program directly on the CPU, no restriction.
-> Without limits on running programs, the OS is like **Just a library**

### Problem 1: Restricted Operation

If a process accesses into restricted operations, such as read any file on the disk and write on the file, can make memory corruption or hardware, system damage

**Solution**: Using protected control transfer between user mode, kernel mode
- **User Mode**: applications do not have full access to hardware resources
- **Kernel Mode**: The OS has access to the full resources of the machine

To implement this, Operating System provides **System Call**
- Allow the kernel mode to provide:
	- accessing the file system
	- creating and destroying processes
	- communicating with other processes
	- allocating more memory

System call is consist of:
- **Trap** instruction: jump into kernel
- **Return-from-trap** instruction: continue on the user program

**Limited Direction Execution Protocol**
1. Hardware records address of syscall handler
2. (User mode) Program executes **system call**
3. Make **Trap** into OS
4. (CPU) stores registers, PC value, Flags, ... to kernel stack, move to kernel mode. Jump into trap handler code
5. (Kernel Mode) handle syscall, executes **return-from-trap**
6. (CPU) restores registers from kernel stack, move to user mode, jump to PC we stored
7. (User Mode) Continue Program, terminates
8. (Kernel Mode) free memory of process, remove from process list

### Problem 2. Switching between processes

One program can dominate the CPU and working alone, excluding other processes. So, at the same time only one process can be operated.

#### Solution 1: Cooperative Approach

OS waits the process to call system call and hand the CPU to OS back.
- system call such as `yield`
- OS decides the process to go on or change into other process
- application also transfer control to the OS when exception raises

**Problem**: A process gets stuck in an infinite loop, we have to restart the system

#### Solution 2: Non-Cooperative Approach

We use interrupt and scheduling algorithm to regain CPU to OS by force
- usually implemented by **timer interrupt**
	- Every time interval **timer interrupt** raises
	- interrupt event happens, OS regains CPU

In here, Scheduler makes a decision whether restart the process or start another.
- If decision is made to switch, OS executes **context switch**

**Context Switch**
- Save a few register values (*e.g. registers, PC value, kernel stack pointer*)
- Select the next process with scheduler
- Restore process B context with its kernel stack and puts back them into CPU
- switch to the kernel stack that starts from program B

**Limited Direction Execution Protocol**
- Start interrupt timer
- Process A... Timer interrupt
- Save context into kernel stack of A, move to kernel mode. Jump into trap handler
- handle the trap:
	- save data into proc-struct A
	- restore data from proc-struct B
	- switch to kernel stack B
- return from trap to B
- restore context from kernel stack B, move to user mode, jump into B's PC
- Process B...

**To solve concurrency**
- OS disable interrupts during interrupt processing
- some locking schemes



