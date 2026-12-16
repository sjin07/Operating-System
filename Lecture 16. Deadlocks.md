---
lecture number: n
Target: Introduction
Tags: []
---
There are three bugs in concurrency:
- Atomicity violation: multiple threads share a data without lock
	- Solution: lock
- Order violation: desired order between two memory access is flipped
	- Solution: conditional variables
- Deadlock bug
# Deadlock

With a chart of lock acquirement, if there a cycle, it means deadlock

![Thread 1 holds L1 and waits for L2. Thread 2 holds L2 and waits for L1.](figures/16-deadlock-cycle.svg)

There are four conditions a deadlock to occur
- **Mutual Exclusion**: threads claim exclusive control of lock
- **Hold and Wait**: threads hold lock allocated to them while waiting for additional locks
- **No preemption**: locks cannot be forcibly removed from threads
- **Circular Wait**: there exists a circular chain of threads with holding and waiting locks

## Deadlock Prevention

**Circular wait**
- provide a **total ordering** on lock acquisition
- *e.g. Lock2 must be preceeded after Lock1 acquired*
- **not realizable**
	- we have to control the order of a lot of locks
	- highly inefficient parallelism (if it already acquired lock2, but it need lock1 then it release lock2 and acquire from lock1 -> lock2 again)

**Hold and Wait**
- Acquire all locks at once, atomically
- **Not realizable**
	- needed to know what locks we need to acquire in the code section
	- decrease concurrency (even if lock2 takes a little of code, it must take lock2 both in the code section if the code section needs to acquire another lock)

**No Preemption**
- Preempt the lock from other threads
- With try lock (try to acquire another lock, if lock acquired, release the lock the thread already had)
- **Not Realizable**
	- when the lock preempted, we can't discard the shared resource change by previous lock acquisition
- **Live lock**
	- Both system give up their lock and acquire the lock again and again
	- *e.g. T1 acquired L1 and need L2, T2 acquired L2 and need L1, the preemption happens and T1 acquired L2 and need L1, T2 acquired L1 and need L2*
	- **solution**: Add a random delay before looping back

**Mutual Exclusion**
- use wait-free atomic instruction (`CompareAndSwap` or `AtomicIncrement`)
- can't apply on complex instruction

## Deadlock Avoidance

When global knowledge (we know each of every thread uses what locks), we can schedule them not to run in simultaneously

**Can't Applied**
- Concurrency is very low (if T1, T2, T3 uses lock L1 and L2, T4 uses no lock, then CPU1 has T4 but CPU2 has a workload with T1, T2, T3 -> workload imbalance)
- Global knowledge doesn't exist

---

So we use detect and recover

System periodically run deadlock detection:
- With resource graph, if there a cycle (deadlock), the system need to be restarted
- Or sometimes system kills one thread (the least ran thread) on the deadlock


