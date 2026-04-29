
# Proportional Share Scheduler

Provide CPU time proportionally with their priority

**Fair Share** scheduler

**Unfairness Metric** $U$
- when the two job arrive simultaneously, and require same run time,
- the time first job completes divided by the time that the second job completes
$$U = \frac{\text{time the first job finished}}{\text{time the second job finished}}$$

## Lottery Scheduling

**Tickets**: Represent the share of a resource, priority

**How it works**
1. The scheduler picks a winning ticket
2. Load the state of that winning process and runs it

**Ticket Hierarchy** (Ticket Currency)
Operating system distributes users, and each user allocates tickets among their own jobs.

**Ticket Transfer**
A process can temporarily hand its tickets to another process
- Used on if low priority process blocks high-priority process, high-priority process temporarily lends tickets to low one
- Usually solves priority inversion

> [!note] Priority Inversion
> Lets assume there are three tasks with different priorities, High(H), Medium (M), and Low (L)
> 1. Task L starts and acquires a shared resource (like a Mutex or Semaphore)
> 2. Task H wakes up and attempts to acquire the same resource. Since task L still holds it, task H is blocked
> 3. While task L is working to finish, task M wakes up
> 4. Task M preempts task L and starts running
> 
> **Result**: Task H is effectively stuck behind task M, even though task H is more important

**Implementation**
Keeping the processes in a list, usually linked list

## Stride Scheduling

**How does it work**
Each process has a **stride** -> be inversely proportional to priority
A process runs and before context switching to another process, increase a counter (pass value) for by its stride

There is a baseline: minimum pass value of processes, if a new job enters it starts from the base line
- To prevent monopolizing CPU, until catch other processes that has been already running

# Multiprocessor Scheduling

> [!note] Multiprocessor doesn't make a single application run faster without threading

**Cache Coherence**: processor 1 write on cache but not write on memory (write-back policy), processor 2 can get unchanged value from memory
**Solution** 
- **Bus Snooping**: each cache observing the bus, resolve the cache coherence

**Synchronization**: Accessing shared resource with multiple threads, we must lock that part and atomize it

## Single-Queue Multiprocessor Scheduling

**How it works**
1. Put all jobs in a single queue
2. Each CPU simply picks the next job from the queue (globally shared)

**Disadvantages**
- **Lack of Scalability**
	- Since there is only one queue, there must be a locking mechanism for accessing the queue
	- With a system with dozens or cores, the scheduler can become a major bottleneck
- **Poor Cache Affinity**
	- A task that was running on CPU 0 might be preempted and later picked up by CPU 3 -> a lot of cold misses
- **Synchronization Overhead**
	- SQMS requires constant synchronization across the system bus to solve cache coherence -> heavy bus traffic

## Multi-Queue Multiprocessor Scheduling

**How it works**
1. Uses multiple scheduling queues
2. When a job enters, it is placed on exactly one scheduling queue

It typically solves three problems of SQMS has

We solve **Load Imbalance** with **Work Stealing** algorithm

### Work Stealing

Move jobs between queues

**Implementation**
- A source queue that is low on jobs is picked
- The source queue occasionally peeks at another target queue
- If the target queue is more full than the source queue, the source **"steal"** one or more jobs from the target queue

**Disadvantages**
- High administrative overhead (lock the queue and peek)
- Poor scalability -> if the work consists of tiny fine-grained tasks, the time spent searching for, locking, and migrating a task can exceed the actual execution time
- At the work stealing moment, loss of cache affinity

Actually work stealing effectively solves **load imbalance** of MQMS, and task migration happens infrequently so it generally doesn't matter.

**Linux Multiprocessor Schedulers**
- O(1) - Linux 2.6.0 (2003)
- Completely Fair Schedulers (CFS) - Linux 2.6.23 (2007)
- EEVDF (Earliest Eligible Virtual Deadline First) - Linux 6.6 (2023)













