---
lecture number: "12"
Target: Concurrency
Tags:
  - Locks
  - Mutual_Execlusion
---
# Lock

Ensure that any **critical section** executes as if it were a single atomic instruction

**Lock** can be seen two states:
- **available**: no thread holds the lock
- **acquired**: exactly one thread holds the lock and doing the critical section

**Building a lock**
- Need both hardware and OS support

**Evaluating Locks**
- **Mutual Exclusion**: Only one thread can enter the critical section
- **Fairness**: each thread get a lock fairly
- **Performance**: the time overheads added by using the lock

## Naive Approach: Controlling Interrupts

**Disable interrupts** for critical section -> a process can proceed until the critical section ends

**Problems**
- If there is a infinite loop inside the critical section, we must shut down the whole system
- Does not work on multiprocessors

## Wrong Approach

```C
typedef struct __lock_t {int flag;} lock_t;

void init(lock_t* mutex){
	mutex->flag = 0;
}

void lock(lock_t* mutex){
	while (mutex->flag == 1){
		;
	}
	// Here, if context switch happen two thread can enter a critical section simultaneously
	mutex->flag = 1;
}

void unlock(lock_t* mutex){
	mutex->flag = 0;
}
```

Therefore, an atomic instruction supported by **hardware** is needed!

## Test and Set

**Instruction**
```C
int TestAndSet(int* ptr, int new){
	int old = *ptr;
	*ptr = new;
	return old;
}
```

**Lock Implementation**
```C
typedef struct __lock_t{
	int flag;
} lock_t;

void init(lock_t* lock){
	lock->flag = 0;
}

void lock(lock_t* lock){
	while (TestAndSet(&lock->flag, 1) == 1){
		;
	}
}

void unlock(lock_t* lock){
	TestAndSet(lock->flag, 0);
}
```

**Three criteria to assess this lock**
1. Mutually Exclusive? **Yes**
2. Fair? **No** (since randomly unlocked, in order to get context switched)
3. Performance? **Not Good** (while spinning -> delaying the lock holder too)
	- If the number of threads are equal to the number of CPUs, spin locks work well
	- Otherwise, it will delay the lock holder and it eventually delay itself too (to gain a lock, it has to wait the lock holder end)

## Compare and Swap

Identical with test and set, but it is useful on one-line atomic instruction

**Instruction**
```C
int CompareAndSwap(int* ptr, int expected, int new){
	int actual = *ptr;
	if (actual == expected){
		*ptr = new;
	}
	return actual;
}
```

**Lock Implementation**
```C
typedef struct __lock_t{
	int flag;
} lock_t;

void init(lock_t* lock){
	lock->flag = 0;
}

void lock(lock_t* lock){
	while (CompareAndSwap(&lock->flag, 0, 1) == 1){
		;
	}
}

void unlock(lock_t* lock){
	lock->flag = 0;
}
```

## Load-Linked and Store-Conditional

**Instruction** (each is atomic)
```C
int LoadLinked(int* ptr){
	MarkTheAddress(void* ptr); // Mark that address load-linked
	return *ptr;
}

int StoreConditional(int* ptr, int value){
	if (IsMarked(void* ptr)){
		*ptr = value;
		EraseTheMark(void* ptr);
		return 1;
	} else{
		return 0;
	}
}
```

**Lock Implementation**
```C
typedef struct __lock_t{
	int flag;
} lock_t;

void init(lock_t* lock){
	lock->flag = 0;
}

void lock(lock_t* lock){
	while(LoadLinked(&lock->flag) || !StoreConditional(&lock->flag, 1)){
		;
	}
}

void unlock(lock_t* lock){
	lock->flag = 0;
}
```

## Fetch and add for Ticket Lock Implementing

**Instruction**
- Atomically increment
```C
int FetchAndAdd(int* ptr){
	int old = *ptr;
	*ptr = old + 1;
	return old;
}
```

**Lock Implementation** (Ticket)
```C
typedef struct __lock_t{
	int ticket;
	int turn;
} lock_t;

void lock_init(lock_t* lock){
	lock->ticket = 0;
	lock->turn = 0;
}

void lock(lock_t* lock){
	int myturn = FetchAndAdd(&lock->ticket);
	while (lock->turn != myturn){
		;
	}
}

void unlock(lock_t* lock){
	FetchAndAdd(&lock->turn);
}
```

---

**In here, we can use `yield` to give up CPU**
```C
void lock(){
	while (TestAndSet(&lock->flag, 1) == 1){
		yield();
	}
}
```
- In EEVDF, the thread is likely to be chosen the thread again and again (*since virtual deadline is short*)
- the cost of context switch can be large

---
## Sleeping Instead of Spinning

```C
typedef struct __lock_t {
	int flag;
	int guard;
	queue_t* q;
} lock_t;

void lock_init(lock_t* m){
	m->flag = 0;
	m->guard = 0;
	queue_init(m->q);
}

void lock(lock_t* m){
	while (TestAndSet(&m->guard, 1) == 1){
		;
	}
	if (m->flag == 0){
		m->flag = 1;
		m->guard = 0;
	} else{
		queue_add(m->q, gettid());
		setpark(); // here
		m->guard = 0;
		park();
	}
}

void unlock(lock_t* m){
	while (TestAndSet(&m->guard, 1) == 1){
		;
	}
	if (queue_empty(m->q)){
		m->flag = 0;
	}
	else{
		unpark(queue_remove(m->q));
	}
	m->guard = 0;
}
```

**In here, why `setpark()` is needed?**
- If lock holder A release the lock right before the call to park B -> thread B is lock holder and sleep forever

`setpark()` function
- It has two section on permit: `park_intended`, `unpark_received` per thread
- If `setpark()` called, `park_intended` becomes True
- If `unpark()` called by lock holder unlock, `unpark_recieved` becomes True
- If `park_intended` and `unpark_recieved` both true and `park` is called on process B, it returns immediately so it can get a lock 

## Futex

Linux provides a system call futex
- `futex_wait(address, expected)`
	- Put the calling thread to sleep
	- If the value at `addresses` is not equal to `expected`, the call returns immediately
- `futex_wake(address)`
	- Wake one thread that is waiting on the queue

```C
void mutex_lock(int* mutex){
	int v;
	if (atomic_bit_test_set(mutex, 31) == 0){
		return;
	}
	atomic_increment(mutex);
	while (1){
		if (atomic_bit_test_set(mutex, 31) == 0){
			atomic_decrement(mutex);
			return;
		}
		v = *mutex;
		if (v >= 0){
			continue;
		}
		futex_wait(mutex, v); // sleep
	}
}

void mutex_unlock(int* mutex){
	if (atomic_add_zero(mutex, 0x80000000)){
		return;
	}
	futex_wake(mutex);
}
```

---

**Two Phase Locks**
- **First Phase**: lock spines for a while
- **Second Phase**: caller is put to sleep
- Why? critical section is relatively small, so it is okay to cover with spin, sleeping overhead is large








