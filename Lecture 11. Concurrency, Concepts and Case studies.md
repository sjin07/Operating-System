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

## Several Thread Syntax

**Thread Creation**: `pthread_create`
- Making a thread
- Give a function pointer and starts from there

**Thread and wait**: `pthread_join`
- wait another thread is finishing

**Example of waiting for thread completion**
```C
#include <stdio.h>
#include <pthread.h>
#include <assert.h>
#include <stdlib.h>

typedef struct __myarg_t{
	int a;
	int b;
} myarg_t;

typedef struct __myret_t{
	int x;
	int y;
} myret_t;

void* mythread(void* arg){
	myarg_t* m = (myarg_t*)arg;
	printf("%d %d\n", m->a, m->b); // Prints (a) 10, (b) 10
	myret_t* r = malloc(sizeof(myret_t));
	r->x = 1;
	r->y = 2;
	return (void*) r;
}

int main(int argc, char* argv[]){
	int rc;
	pthread_t p;
	myret_t* m;
	
	myarg_t args;
	args.a = 10;
	args.b = 20;
	pthread_create(&p, NULL, mythread, &args);
	pthread_join(p, (void**) &m);
	
	printf("returned %d %d\n", m->x, m->y); // Prints (x) 1, (y) 2
	return 0;
}
```

**Dangling pointer**
```C
void* mythread(void* arg){
	myarg_t* m = (myarg_t*) arg;
	printf("%d %d\n", m->a, m->b);
	myret_t r;
	r.x = 1;
	r.y = 2;
	return (void*) &r;
}
```
- Referring r that allocated on stack, eventually it points on r after whole stack structure destructed

**Simple argument passing** 
## Locks

Ensure that any critical section executes as if it were a single atomic instruction

**How it works**
- If A acquire a lock on the code section
- B wants to start the code section, it must re-lock on there
- Then B gets to sleep, after A unlock the code section, B wakes up and acquire a lock

Provide **mutual exclusion** to a critical section

**Interface**
```C
int pthread_mutex_lock(pthread_mutex_t* mutex);
int pthread_mutex_unlock(pthread_mutex_t* mutex);
```
- trylock: return failure if the lock is already held -> must check the return code
- timelock: return after a timeout

All locks must be **properly initialized**
```C
pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER; // One way

int rc = pthread_mutex_init(&lock, NULL); // The dynamic way
assert(rc == 0); // If rc != 0, there is something wrong
```

### Condition Variables

Useful when some kind of signaling must take place between threads

**Syntax**
```C
int pthread_cond_wait(pthread_cond_t* cond,
						pthread_mutex_t* mutex);
int pthread_cond_signal(pthread_cond_t* cond);
```

**How it works**
- A thread A has a lock for critical section -> if thread B has to be executed first, call `pthread_cond_wait`, sleep
- A has unlocked the lock, so B can execute critical section and do `pthread_cond_signal`
- Then A wakes up, acquire lock again, proceed the critical section

**Examples**
```C
pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;
pthread_cond_t init = PTHREAD_COND_INITIALIZER;

int result = 0;

void* mythread(void* arg) {
    pthread_mutex_lock(&lock); // 1. Thread p acquire lock
    while (initialized == 0){
		pthread_cond_wait(&init, &lock); // 2. Give Up a lock, turn itself into 
											// sleep state
											// 6. It wakes up and reacquire lock
	}
	result *= 2;
	pthread_mutex_unlock(&lock); // 7. Unlock and return
	return NULL; 
}

int main(){
	pthead_t p;
	int rc;
	rc = pthread_create(&p, NULL, mythread, NULL);
	
	pthread_mutex_lock(&lock); // 3. Since it gave up a lock, main process can 
								// acquire lock
	initialized = 1; // 4. Change the initialized value
	result += 1;
	pthread_cond_signal(&init);
	pthread_mutex_unlock(&lock); // 5. Main process unlock, wakes up a thread p
	
	return 0;
}
```

---

**Compile and Running**
```Bash
gcc -o main main.c -Wall -pthread
```
- `-pthread` is necessary

