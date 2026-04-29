---
lecture number: "11"
Target: Concurrency
Tags:
  - Thread
  - Mutual_Execlusion
  - Locks
  - Condition_Variables
---
# Concurrency

## Thread

To implement responsiveness and parallelism, we use multiple threads on a program

**Multi-Threaded program**
- More than one point of execution
- **Each thread** has **Thread ID, Program Counter, Register Set, Stack structure**, ...
- They share same address space pointed on: Code Segment, Data Segment, Heap, Files and Resources, Environment Variables, ...

Usually each thread is controlled by **Thread Control Blocks** (TCB)

**Context Switch between Threads**
- if switching R1 to R2,
- The register state of T1 is saved
- The register state of T2 restored
- The address space remains the same

---

**Race Condition**
- If two or more threads modify same data, it can cause unexpected result
- **Conditions**
	- Several threads
	- Onto Same memory
	- At the same time

**Critical Section**
- A piece of code that accesses a shared variable and must not be concurrently executed by more than one thread
- Cause a race condition
- Need to support atomicity for critical sections (mutual exclusion)

> [!note] What is atomicity?
> Some section is atomic:
> - Can not be stopped in the middle
> - If start, doing until the end
> - Only be observed start and end

## Locks

Ensure that any critical section executes as if it were a single atomic instruction

**How it works**
- If A acquire a lock on the code section
- B wants to start the code section, it must re-lock on there
- Then B gets to sleep, after A unlock the code section, B wakes up and acquire a lock

## Several Thread Syntax

**Thread Creation**
- Making a thread
- Give a function pointer and starts from there

**Thread and wait**


