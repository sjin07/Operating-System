# Conditional Variables

Unless we use conditional variables, we don't know the order of program works
With conditional variables, we can specify the order of program

**Example**
```C
pthread_cond_t c;
pthread_cond_wait(pthread_cond_t *c, pthread_mutex_t *m);
pthread_cond_signal(ptherad_cond_t *c);
```
In here, the `wait()` takes mutex as a parameter:
- `wait()` call release the lock and put thread to sleep
- when `signal()` is called, the slept thread wakes up and re-acquire the lock

**Some mistakes of usage**
```C
void thr_exit(){
	Pthread_mutex_lock(&m);
	Pthread_cond_signal(&c);
	Pthread_mutex_unlock(&m);
}

void thr_join(){
	Pthread_mutex_lock(&m);
	Pthread_cond_wait(&c, &m);
	Pthread_mutex_unlock(&m);
}
```
- If child is called first, it calls signal and main process calls `wait`, it sleeps forever

```C
void thr_exit(){
	done = 1;
	Pthread_cond_signal(&c);
}

void thr_join(){
	if (done == 0){
		pthread_cond_wait(&c);
	}
}
```
- If context switch occurs right after if-condition check, child calls `signal()` and parent calls `wait()`, sleeps forever

**Right to implement**
```C
void thr_exit(){
	pthread_mutex_lock(&m);
	done = 1;
	pthread_cond_signal(&m);
	pthread_mutex_unlock(&m);
}

void thr_join(){
	pthread_mutex_lock(&m);
	while (done == 0){
		pthread_cond_wait(&c, &m);
	}
	pthread_mutex_unlock(&m);
}
```

## Producer & Consumer model

**Producer**
- Place data items in buffer
**Consumer**
- Grab out data items from buffer 

**Example**: bounded buffer
```Bash
grep foo file.txt | wc -l
```
- `grep` process is producer, send lines to buffer with "foo" from file.txt
- `wc` process is consumer, consume lines from buffer

**Single Producer/Consumer statement**
- One single lock, One single conditional variable
- It doesn't work with multiple producer or consumer cause a consumer can wake up other consumer, that there isn't a data remained
```C
cond_t cond;
mutex_t mutex;

void *producer(void *arg){
	int i;
	for (i = 0; i < loops; i++){
		pthread_mutex_lock(&mutex);
		if (count == 1)
			pthread_cond_wait(&cond, &mutex);
		put(i);
		pthread_cond_signal(&cond);
		pthread_mutex_unlock(&mutex);
	}
}

void *consumer(void *arg){
	int i;
	for (i = 0; i < loops; i++){
		pthread_mutex_lock(&mutex);
		if (count == 0)
			pthread_cond_wait(&cond, &mutex);
		int tmp = get(i);
		pthread_cond_signal(&cond);
		pthread_mutex_unlock(&mutex);
		printf("%d\n", &tmp);
	}
}
```

**Mesa and Hoare**
- **Mesa Semantics**: if thread A calls `signal` to thread B, thread A runs until it releases its lock, after then choose thread A or thread B with scheduling algorithm
	- Cheap and Easy
	- almost every system built with mesa semantics
- **Hoare Semantics**: if thread A calls `signal` to thread B, thread B runs immediately and thread A put into urgent queue -> if thread B waits or exits, thread A resumes
	- expensive and hard

**Multiple Producer / Consumer statement**
```C
cond_t empty, fill;
mutex_t mutex;

void *producer(void *arg){
	int i;
	for (i = 0; i < loops; i++){
		pthread_mutex_lock(&mutex);
		while (count == MAX){
			pthread_mutex_wait(&empty);
		}
		put(i);
		pthread_mutex_signal(&fill);
		pthread_mutex_unlock(&mutex);
	}
}

void *consumer(void *arg){
	int i;
	for (i = 0; i < loops; i++){
		pthread_mutex_lock(&mutex);
		while (count == 0){
			pthread_mutex_wait(&fill);
		}
		int tmp = get();
		pthread_mutex_signal(&empty);
		pthread_mutex_unlock(&mutex);
		printf("%d\n", &tmp);
	}
}
```
- Using circular array buffer, with checking `count == MAX` or `count == 0`
- Producer only `signal` consumer, consumer only `signal` producer

---

**Covering conditions**
Assume that there are zero bytes free
- Thread $T_a$ calls `allocate(100)`, Thread $T_b$ calls `allocate(10)`, Thread $T_c$ calls `free(50)`
- If a single signal wakes up thread $T_a$, it just check no 100 bytes remained and go to sleep, Thread $T_b$ never woken up

-> We use `pthread_cond_broadcast()` instead of `pthread_cond_signal()`, waking up all threads
- a lot of context switch, sleep overhead




