1. Overheads: 额外开销
2. communication, idling, wasted computation, and contention： 通信，等地，浪费计算，资源竞争
3. Talking = Interprocess communication between
Processes working on any **non-trivial（非琐碎，复杂且无法独立拆分）** parallel problem
4. Waiting Idling processes: due to load imbalance（任务分配不合理）synchronization, or serial code components
并行程序中经常有“检查点”（Barriers）。 
   1.  程序规定：“所有处理器必须完成第一步，才能一起进入第二步。” 后果： 即使所有处理器分到的任务量一样，但由于系统波动（比如处理器 A 突然被后台更新卡了一下），其他先干完的处理器必须停下来等那个最慢的。这种等待就是 **Synchronization Idling**。

5. Serial Code Components（串行代码部分）
   1. 这就是著名的阿姆达尔定律 (Amdahl's Law) 讨论的核心。场景： 任何程序中总有一部分逻辑是无法并行的（比如读取配置文件、初始化参数、最后汇总结果）。
   2. 后果： 当程序运行到这些“必须由一个处理器独立完成”的部分时，其他的 $N-1$ 个处理器全部进入闲置状态。

6. Contention: multiple processes want the same thing (memory, NIC) at once


### Parallel Computing: Excess Computation
1. **Excess computation** refers to the **additional** work performed by a **parallel system** that would not exist in a standard serial (single-processor) version of the same program.
2.  While essential computation represents the core logic required to solve the problem
3.   **excess computation is the "tax" paid for running in parallel.** This typically happens for two reasons: 
     1.   First, the parallelization of the serial algorithm often requires extra management **logic to split and track tasks across multiple cores**. 
     2.   Second, developers often implement **redundant computation** across different processors. This might seem inefficient, but it is a strategic choice used to **minimize slow inter-processor communication** (it's often faster to re-calculate a value than to wait for another processor to send it) or to tolerate system failures by having multiple nodes perform the same task as a backup.

并行计算：额外计算 (Excess Computation)
额外计算（Excess Computation） 指的是并行程序中那些在单机串行版本里并不存在的额外工作量。它不属于解决问题本身的“核心逻辑（Essential Computation）”，而是为了实现并行化而不得不付出的“代价”。其产生原因主要有两点：首先是串行算法的**并行化改造**，为了让多个**处理器协同工作**，系统必须增加额外的逻辑来**拆分任务、管理进度和整合结果**。其次是**跨处理器的冗余计算**，这通常是一种权衡策略：为了减少缓慢的处理器间通信，系统宁愿让每个处理器各自重算一遍相同的数据，也不愿让它们停下来互相等待；同时，这种冗余也能起到容错机制的作用，确保即使某个处理器出现故障，其他处理器手里也有备份的计算结果。


### Summary of Sequential and Parallel Computing Concepts
1. In computer science, evaluating a program **starts with the Serial Platform**, a single-processor environment where algorithms are analyzed using the RAM (Random Access Memory) Machine Model. 
2. This model simplifies hardware complexity by assuming every basic operation and memory access takes a fixed unit of time, allowing us to focus on the Asymptotic Execution Time. Expressed through Big-O notation, this metric describes how the algorithm's runtime grows as the input size ($n$) increases, independent of specific hardware. However, when moving to Parallel Platforms to increase speed, we encounter several Overheads that do not exist in serial versions. These include Communication (processes "talking" to exchange data), Idling (waiting due to load imbalance or serial bottlenecks), Contention (competing for shared resources), and Excess Computation. Excess computation is the additional work performed specifically to manage parallel tasks or redundant work done to avoid slow communication, representing the inherent "tax" of parallelization.

并行与串行计算核心概念总结在计算机科学中，评估程序性能始于串行平台（Serial Platform），即单处理器环境。我们利用 RAM 机器模型来分析算法，该模型通过假设所有基础操作和内存访问耗时固定，剥离了硬件的复杂性，使我们能专注于渐近执行时间（Asymptotic Execution Time）。这种时间通常用大 O 表示法（Big-O）来衡量，描述了算法耗时随输入规模 ($n$) 增长的趋势，且在任何串行平台上都是一致的。然而，为了追求速度而转向并行平台时，会产生串行版本所没有的额外开销（Overheads）。这包括通信开销（进程间为了交换信息而“说话”）、闲置等待（由于负载不均或串行代码限制导致的处理器空转）、资源竞争（多个核心抢占同一资源）以及额外计算（Excess Computation）。额外计算是指为了管理并行任务或为了减少缓慢通信而故意进行的冗余操作，它是实现并行化必须付出的性能“代价”