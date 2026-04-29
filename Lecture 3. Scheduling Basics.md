---
lecture number: "3"
Target: Introduction
Tags:
  - "#scheduler"
---
# Scheduling

## Scheduler Metrics

We use **turnaround time** and **Fairness**, **response time**

**Turnaround time** (How much of time does it take between job arrived and finished)
$$T_{\text{turn around}}=T_{\text{completion}}-T_{\text{arrival}}$$

**Fairness**: How fair the processes get CPU

**Response time** (the time from when the job arrives to the first time it's scheduled)
$$T_{\text{response}} = T_{\text{firstrun}} - T_{\text{arrival}}$$

## Several Schedulers For Turnaround Time

### First In, First Out

Often referred as First come, first served

Very simple and easy to implement

**Problem**: Convoy effect
Let's say A, B, C are scheduled sequentially, by a tiny fraction of time.

Then A operates 100 seconds, B 10 seconds, C 10 seconds.
Average turnaround time: $T=(100+110+120)/3 = 110$

If we violate FIFO and let's execute B, C first and C.
Average turnaround time: $T = (10 + 20 + 120)/3 = 50$

### Shortest Job First (SJF)

Run shortest job first, next shortest, and so on.
- Non-preemptive scheduling (not gain the CPU while a process is running)

**Optimal solution for non-preemptive approach**

If A operates 100 seconds, B 10 seconds, C 10 seconds and A, B, C are scheduled sequentially.

By SJF, we operate B and C first, next A.
Average turnaround time: $T = (10 + 20 + 120)/3 = 50$

**Problem**: Late arrival of shortest process
Let's say A arrived first, B, C arrived 5 seconds later. Since we can't gain CPU by force during the process, So B and C must wait for A ends
Average turnaround time: $T = (100 + 110 + 120) / 3 = 110$, same as FIFO

**Solution**: Preemptive scheduling
- **Preemptive**: potentially schedule different job at any point by taking CPU away from running job

### Shortest Time-To Completion first

Add preemption to SJF

**Optimal solution for preemptive approach**

If A operates 100 seconds, B 10 seconds, C 10 seconds, and A arrives at $T = 0$, B and C arrives at $T = 10$

By STCF, at time $T = 10$, we operates $B$ or $C$ first since they finish early
Average turnaround time: $T = \{(120 - 0)+(20-10)+(30-10)\}/3 = 50$

## Several Schedulers for Response time

### Round Robin scheduling

**Time slicing scheduling**
- Set a periodical time slice, after that duration switch to the next job in the **run queue**
- the length of a time slice must be a multiple of the timer-interrupt period

> [!note] Round Robin is fair but poor for turnaround time

**Length of time slice**
- Shorter time slice
	- better response time
	- cost of context switching (cold cache miss, switching protocol) increases
- Longer time slice
	- worse response time
	- amortize the cost of switching

## Optimal scheduler for overall factors

We can utilize CPU if a process is handling **I/O** operation.

### Multi-Level Feedback Queue (MLFQ) (Probably IN EXAM)

A scheduler based on priority -> achieving optimizing **turnaround time** and minimizing **response time**

**Rules of MLFQ**
- **Rule 1**: if $\text{priority}(A)>\text{priority}(B)$, A runs
- **Rule 2**: if $\text{priority}(A) = \text{priority}(B)$, A and B run in round robin
- **Rule 3**: When a job enters the system, it is placed at the highest priority
- **Rule 4**: Once a job uses up its time allotment at a given level (accumulating previous execution), its priority is reduced
- **Rule 5**: After some time period S, move all jobs in the system to the topmost queue
- **Rule 6**: High-priority level uses short time slices, Low-priority level uses longer time slices

**Problem occurs Absent of Rule 4**
- A process can game the scheduler, runs 99 % of a time slice and issue an I/O operation -> a job can get a high priority every time.
- So we put accumulation of previous usage of CPU

**Problem occurs Absent of Rule 5**
- Long-Running job will never receive any CPU time
- this is called **Starvation**: No promise, infinite ready state
- Also a program may change its behavior over time, like CPU bound (long running, low priority)   -> I/O bound process (short running, high priority)

**Reason for Rule 6**
- In high-priority level, processes are I/O bound -> need responsiveness, lower time slices
- In low-priority level, processes are CPU bound -> need efficiency, longer time slices for minimizing context switching costs

> [!info] Rule 5 is also called as **Priority Boost**

**Solaris MLFQ implementation**
- with time-sharing scheduling class,
	- 60 queues (60 priority level)
	- slowly increasing time-slice length (the highest priority)
		- The highest priority: 20m sec
		- The lowest priority: A few hundred milliseconds
	- priorities boosted around every 1 second







