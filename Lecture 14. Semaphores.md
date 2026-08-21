---
lecture number: n
Target: Introduction
Tags: []
---
# Semaphores

Semaphore is an object with an integer value, we manipulate them with `sem_wait()`, `sem_post()`

```C
sem_t s;
sem_init(&s, 0, 1); // 0 means shared, 1 means initializing with 1
int sem_wait(sem_t *s){
	'decrement the value of semaphore s by one'
	'wait if value of semaphore s is negative'
}
int sem_post(sem_t *s){
	'increment the value of semaphore s by one'
	'if there are one or more threads waiting, wake one from sleeping queue'
}
```

`sem_wait()`
- Decrease semaphore value by 1
- If negative, go to sleep
- If zero or positive, return immediately

`sem_post()`
- Waking up sleeping queue
- that process woken up return `sem_wait()` immediately

## Binary Semaphores acts as lock

```C
sem_t m;
sem_init(&m, 0, 1);

sem_wait(&m);
// critical section
sem_post(&m);
```
- Initial value should be 1
- 1 mean lock available, 0 mean lock unavailable

## Binary Semaphores acts as Conditional Variables

The value of semaphore should be set into 0
-> We don't need state variable, as semaphore stores it

## Producer & Consumer problem

We set two semaphores, `empty` with MAX, `full` with 0

If there isn't a lock in producer & consumer function, and there are multiple threads on producers or consumers, data may be overwritten

```C
sem_t empty; // initializing with MAX
sem_t full; // initializing with 0
sem_t mutex; // initializing with 1

void *producer(void *arg){
	int i;
	for (int i = 0; i < loops; i++){
		sem_wait(&empty);
		sem_wait(&mutex); // in here, mutex lock must be proceeded; unless
						  // it cause dead lock!
		put(i);
		sem_post(&mutex);
		sem_post(&full);
	}
}

void *consumer(void *arg){
	int i;
	for (i = 0; i < loops; i++){
		sem_wait(&full);
		sem_wait(&mutex);
		int tmp = get();
		sem_post(&mutex);
		sem_post(&empty);
		printf("%d\n", tmp);
	}
}
```
- If mutex lock not proceeded by semaphore `empty`, it acquires lock and if it's `empty` so it waits, it never release the lock

## Reader-Writer lock

**Insert and Lookups**
- **Insert**
	- change the state of data
	- only one insert thread can join
- **lookup**
	- read the data
	- several threads can join

**Naive Approach**
- Only a single writer can acquire the lock
- Once a reader has acquired a read lock,
	- More readers are allowed to acquire read lock
	- A writer have to wait until all readers are finished

To prevent the writer starvation of naive approach, if a writer sleeps (waits), it stops reader to join

---

**Dead lock**
- If thread A has lock `left` and wait for lock `right`, thread B has lock `right` and wait for lock `left`, it occurs dead lock

To prevent dead lock internally, we should release the lock before call `wait`
```C
void Zem_wait(Zem_t *s){
	Mutex_lock(&s->lock);
	while (s->value <= 0)
		Cond_wait(&s->cond, &s->lock); // here, we also release the lock
	s->value--;
	Mutex_unlock(&s->lock);
}
```




