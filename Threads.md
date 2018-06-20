        >-------------Threads:::::
Some data's are extracted from 'THE LINUX PROGRAMMING INTERFACE...'
threads are a mechanism that permits an application to perform multiple tasks concurrently. therefore, a single process can contain multiple threads. all of these threads are independently excuting the same program, and they all share the same global memory, including the initialized data (`DATA SEGMENT`), uninitialized data (`BSS SEGEMNT`) and (`HEAP SEGMENT`).
### 

they can can execute concurrently. on a multicore CPU multiple, threads can execute in parallel. if one thread is blocked on I/O, then the other threads are remain in ready to execute.

why we must do prefer thread over process? 
there two resons: 
1 - shraing informations between threads is easy. (copying data into shared sections{global or heap}). performing a synchronization techniques to prevent the problem that occurs during updating the shred data. 
2 -threads cration is faster than process cration. they are implemented using `clone()`, even threads are shared these attributes(process attrs): 
- process ID and PID
- PGID and session ID
- ...
- CPU time
(distinct attrs) 
- thread ID
- signal mask 
- thread-specific data
- alternate signal stack
- errno var
- floating-point env
- rt-scheduling
- CPU affinity(thread will execute only on the designated CPU or CPUs rather than any CPU).
- capabilities (provide fine-grained control over superuser permissions)
- stack(stack not a sharable section).





