Overview: 'from Wikipedia'.
the main situation of mutual exclusion - Race condition - 
-
a typical example of a race contion may occur when a logic gate combines signals that have traveled along different paths from the same source. the inputs to the gate that can change at a slighly different times in reponse to change in the source signal. the output may, for a brief period, change to an unwanted state before settling back to the designed state.
![Race Condition](https://upload.wikimedia.org/wikipedia/commons/thumb/7/78/Race_condition.svg/262px-Race_condition.svg.png)
   (∆t1 + ∆t2) − ∆t2 = ∆t1.

Mutual Exclusion in Software

-- from wiki ---- probelm - how can a software program control multiple processes access to a shared resources (e.g. threads)(heap, data, bss),
 the mutual exclusion solution is to makes the resources available while the process is in a specific code segment called critical section. 
* it must implement mutual exclusion: only one process can be in the critical section at a time. 
* it must be free of deadlocks: if processes are trying to enter the critical section.
 hardware-solution : 
 on uniprocessor systems, the solution is by disabling the interrupts during process's critical section. 
software -solution :
e.g. dekker's, peterson, lamport's algorith...
