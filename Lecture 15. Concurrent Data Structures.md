---
lecture number: n
Target: Introduction
Tags: []
---
# Multithread Counter

Simple lock-based concurrent data structures has huge overhead as it acquires lock when it access on counter variable
- synchronized counter **Scales Poorly** (if resource increases, performance doesn't increase well)

**Perfect Scaling**: performance proportionally increases when the resources increases

So, we use **sloppy counter** that each thread has **local counter**, it updates **global counter** with lock when they hit specific counts $S$

**The effect of** $S$
- smaller $S$
	- counter behaves more like non-scalable (synchronized) counter
- bigger $S$
	- global value might be far from the actual count

To find the value $S$, we draw sloppiness - time graph, we find the 'knee' area of the graph


# Concurrent Linked Lists

> [!note] We must reduce the critical sections!

Concurrent Linked Lists implementation (with big lock)
```C
void List_Insert(list_t *L, int key){
	node_t *new = malloc(sizeof(node_t)); // make this (non-critical section) 
										  // part into outside of lock 
	if (new == NULL){
		perror("malloc");
		return;
	}
	new->key = key;
	
	pthread_mutex_lock(&L->lock);
	new->next = L->head;
	L->head = new;
	pthread_mutex_unlock(&L->lock);
}
```

**Hand-over-hand** locking (lock coupling)
- Add a lock per node of the list
- When traversing the list,
	- grab the next node's lock
	- release the current node's lock
- Enable a high degree of concurrency in list operations
- High overhead

## Concurrent Queues

There are only two locks for tail and head
A dummy node that separate tail and head

# Concurrent Hash Table

Utilizes the lock per hash bucket, each is represented a list

Concurrent hash table scales very well than simple concurrent list


