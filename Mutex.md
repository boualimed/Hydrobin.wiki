Overview: 'from Wikipedia'.
the main situation of mutual exclusion - Race condition - 
-
a typical example of a race contion may occur when a logic gate combines signals that have traveled along different paths from the same source. the inputs to the gate that can change at a slighly different times in reponse to change in the source signal. the output may, for a brief period, change to an unwanted state before settling back to the designed state.
* . ![Race Condition](https://upload.wikimedia.org/wikipedia/commons/thumb/7/78/Race_condition.svg/262px-Race_condition.svg.png)
* .    (∆t1 + ∆t2) − ∆t2 = ∆t1.

Mutual Exclusion in Software

-- from wiki ---- probelm - how can a software program control multiple processes access to a shared resources (e.g. threads)(heap, data, bss),
 the mutual exclusion solution is to makes the resources available while the process is in a specific code segment called critical section. 
* it must implement mutual exclusion: only one process can be in the critical section at a time. 
* it must be free of deadlocks: if processes are trying to enter the critical section.
 hardware-solution : 
 on uniprocessor systems, the solution is by disabling the interrupts during process's critical section. 
software -solution 
e.g. dekker's, peterson, lamport's algorith...


#  Completely Fair Scheduler (CFS) (process scheduler)

---------->when the scheduler is invoked to run a new process, the operation of the sheduler is as follows: 
 1. the left most node of the scheduling tree is chosen(as it wil have the lowest spent execution time),  and sent for execution.
 2. if the process simply complets execution, it is removed from the system and scheduling tree. 
 3. if the process reaches its maximum execution time or is otherwise stopped it is reinserted into the scheduling tree based on its new spent execution time. 
 4. the new leftmost node will then be selected from the tree, reapeating the iteration. 

_PTHREAD___
Thread creation: 
(from Linux_programming_interface),initially, in a result process, only one thread is created when a program had started, so-called initial | main thread. 
must use pthread_create() fucntion to create an additional custum thread.
-- fucntion implementation -- 
`int pthread_create(pthread_t *thread, const pthread_attr_t *attr, void*(start)(void *), void *arg);` 
> `success return 0, error for positive number`

LITERALLY COPIED FROM THE BOOK.
the new thread commences execution by calling the fucntion identified by `start` with the argument `arg` `(i.e., start(arg))`. the thread that calls `pthread_create()` continues execution with the next statement that follows the call. 
the arg argument is declared as `void *`, meaning that we can pass a pointer to any type of object to the start fucntion. typically, `arg points to a global or heap variable`, but it can be also be specified as `NULL`. if we need to **pass multiple arguments** to start
, then arg can be specified as a pointer to structure containing the arguments as separte fields. with judicious casting.
(C std don't define the result of casting int to  void *, most C compilers permit these operations,`--int j == (int)(void *)j).`

the return value of start is likewise of type void *, and it can be employed in the same way as the arg argument. 
