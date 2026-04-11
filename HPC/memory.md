# memory
### uniprocessor
1. single processor
2. fetch and operator instructions one by one.
3. each instructions operator one data at one time.
4. basic single core Von neumann machine.

### SIMD
1. one instructions control many units to process multi data.
2. the instructions is broadcast to multi process elements (PEs).
3. each PEs performs same operations on its own data.
4. that is called data-level parallelism.

### GMSV
1. global memory shared variable.
2. all processors share the same global memory.
3. communicate by access the same shared variable in the global memory.

### GMMP
1. global memory message passing
2. memory is physically shared but the programming model is message passing.
   
### Message Passing
1. a communicated model used in parallel computing. Especially in distributed memory MIMD.
2. Processor has its own private memory, send and receive message by network 

### DMSV
1. the processor has its own distributed memory but provide a shared global memory.
2. RMA: remote memory access: allow one processor directly access the remote memory of another processor.

### DMMP
1. Distributed memory message passing.
   
### Evolution history
1. clock frequency can not increase, then turn to mutil-core.
2. but memory did not scale proportionally: bandwidth, latency,capacity.

accelerators are specialized hardware components designed to execute certain types of computations much faster and more efficiently than a general‑purpose CPU.

