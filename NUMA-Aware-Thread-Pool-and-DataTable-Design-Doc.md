# NUMA-Aware Thread Pool and DataTable
## Overview:
Thread management is a serious issue when it comes to the performance and uptime of the DBMS. Therefore, managing threads intelligently is of huge importance in our goal of making Terrier self-driving. We need to have much finer-grained control over the threads that are currently running on the system. As a result, we add a thread pool to the system with the following design goals:
* **Fine-Grained Control over Transaction/Query Processing Threads:**  
The system should be aware of what threads are running, where they are located, and able to dynamically add and remove or reassign specific threads as needed by the given system state.
* **NUMA Awareness in Processing of Tasks:**  
Tasks should be processed by the “optimal” core. Ideally, reading and writing to a particular area of memory should be done by the core closest to that area of memory. Therefore, when executing a task that will access a particular NUMA region, we should execute this task on a core in that NUMA region. 
* **NUMA Awareness in Location of Tuples and Blocks:**  
For the `SQLTable`, `DataTable`, and `Execution` layer to decide which core is best for a task to be executed on, they need to be aware of which NUMA regions the storage spans.
* **Integration of Ideas from SQLos for Concurrency Control Types:**  
When a thread encounters a concurrency control type--spin latch, shared latch, conditional variable, etc.--it risks being context switched out by the OS or spinning and wasting cycles doing unproductive work. Since the system already wraps some locking mechanisms, we integrate the thread pool with these types, allowing us to “context switch” out a blocked task for another task able to make progress. 

We note that we define NUMA-awareness only for Ubuntu-supported machines as the libraries `numa.h` and `numaif.h` are unsupported on macOS machines.

## Scope:
We consider the scope of this project in terms of the different components implemented and made available to the system:
* **NUMA Tracking:**  
We need to keep track of internal metadata that will allow `DataTable` to keep track of what NUMA regions it spans. It also needs to open an API that will allow for iteration by NUMA region to a user. We will modify the following files:
```
CMakeLists.txt
Dockerfile
cmake_modules/FindLibNuma.cmake
cmake_modules/ThirdpartyToolchain.cmake
script/installation/packages.sh
src/include/common.constants.h
src/include/storage/data_table.h
src/include/storage/sql_table.h
src/include/storage/storage_defs.h
src/storage/data_table.cpp
src/storage/tuple_access_strategy.cpp
test/storage/data_table_test.cpp
```
We make available the `NUMAIterator` implemented in the `DataTable` class to allow for parallel scans by NUMA region, as well as to access the NUMA regions associated with a specific table.

* **Thread Pool:**  
We need to be able to be controlled by the thread registry to allow for fine-grained control of thread usage. This means that we have to integrate with the `DedicatedThreadRegistry`. We will modify the following files:
```
CMakeLists.txt
Dockerfile
cmake_modules/ThirdpartyToolchain.cmake
script/installation/packages.sh
src/include/common/dedicated_thread_owner.h
src/include/common/dedicated_thread_registry.h
src/include/common/execution_thread_pool.h
```
We are collaborating with the Parallel Scan Team to utilize both this thread pool as well as the `NUMAIterator` on assigning NUMA aware parallel scans in implementing the `ParallelScan` function in `table_vector_iterator.cpp`. In the future, we expect any applicable void task to also be able to utilize the thread pool through registering lambdas or coroutines rather than executing the tasks in the local thread.

* **Integration with concurrency control:**  
To integrate with the concurrency control mechanisms of the system, we define an execution context and need to replace the system latches that wrap tbb’s latches. We will modify the following files:
```
src/include/common/coroutine_defs.h
src.include/common/dedicated_thread_owner.h
src/include/common/dedicated_thread_registry.h
src/include/common/execution_thread_pool.h
src/include/common/object_pool.h
src/include/common/spin_latch.h
src/include/common/shared_latch.h
src/include/metrics/abstract_metric.h
src/include/metrics/metrics_manager.h
src/include/storage/data_table.h
src/metrics/metrics_manager.cpp
```


## Architectural Design:

The architecture of our system involves four major components:
* **NUMA-aware DataTable Blocks:**  
Each `DataTable` `RawBlock` includes a field to define the NUMA region of the block when operating with NUMA awareness. The field is set when the RawBlock is initialized, but the block itself will be allocated to the NUMA region specified when calling New (default as `UNSUPPORTED_NUMA_REGION`) or the NUMA region of the core that is calling New.

* **Execution Thread Pool:**  
The thread pool built supports the execution of void functions that do not require arguments nor return values. The functions supported by the execution thread pool are as follows:
`std::future<void> SubmitTask(std::function<void(void)> task, storage::numa_region_t numa_hint = storage::UNSUPPORTED_NUMA_REGION)`
The thread pool implements the `DedicatedThreadOwner` interface and `TerrierThread`s implements the DedicatedThreadTask interface. 
As a `DedicatedThreadOwner`, the ExecutionThreadPool can add and remove threads from the thread pool as needed, to match with the total number of workers expected in the system. When the system requests a task to be stopped, the thread will be released if it is not the only thread on its NUMA region or if no NUMA region has multiple threads.
As a `DedicatedThreadTask`, a `TerrierThread` can run a task, first preferring tasks from the queue associated with the same NUMA region as the core it is assigned to, and then in other task queues. If there are no tasks left to run, the thread will go into a `PARKED` state until the thread is called upon to run a new task. These `TerrierThread`s are kept track of in the `DedicatedThreadRegistry`, which executes full control over them, able to terminate or run tasks.

* **Per-NUMA-Region Iterators:**  
The `DataTable` keeps track of what NUMA regions it spans and can yield iterators through said regions in a Snapshot Isolation compliant manner. The iterator functions supported by the `DataTable` are as follows:
Iterator functions: `++`, `==`, `!=`, `->`, `*`,` begin(numa_region_t region)`, `end(numa_region_t region)` 

* **Pool Context:**  
The tasks in the `ExecutionThreadPool` will be allocated a specific `PoolContext` on which to run the coroutine on. These `PoolContext`s are managed by the allocator for reuse, and define the executing workload to be run, and also the associated resumable behavior to begin running a different task on encountering an unproductive section of the workload.

## Design Rationale: 

The main rationale for constructing the thread pool in this manner is that the system should be much more aware of where its data is stored and how it is accessed. We believe this design to be the simplest to give the system the amount of control desired. Adding on stackful coroutines as a task scheduling mechanism allows for greater control to run tasks more effectively such that less resources are wasted on inefficient work.

Our choice to implement the thread pool with a different queue per NUMA region allows threads to prioritize tasks that will access data on their assigned NUMA region. This separation of tasks based on NUMA region allows for correct behavior while limiting the complexity of concurrent accesses from a different data structure (e.g. a global task queue). While this approach increases the engineering complexity of building and maintaining the thread pool, it is not too significant a cost when compared to the potential performance gains and increased system control that is necessary for becoming self-driving.

The choice of stackful coroutines instead of stackless coroutines arises from the ability to pause and resume functionality from any point within a coroutine call. Although this increases the memory allocation overhead, this method allows for greater flexibility in the resumable workloads able to be supported, with the ability to pause and resume from any point in the workload. 

As for testing, we verify that we track NUMA information correctly and verify that the thread pool is processing tasks in the correct order and on the correct node. For the coroutines, we run a set of tests that depend on the ordering of execution to be able to run to completion, and note that those tasks that depend on synchronization primitives are able to complete by reordering the execution process upon encountering a wait.

We considered also wrapping another thread pool implementation (TBB). However, this would not give us the control that we desire as most implementations are not NUMA aware and not flexible. As a result, we choose to design the thread pool as described.

## Testing Plan: 

To verify the correctness, we will test that we are correctly tracking NUMA information when possible on the current hardware. We will also use concurrency control methods to check that tasks are being executed in the correct order and on the correct cores. We add additional tests to check that our coroutines are appropriately rescheduling work that rely on unavailable synchronization primitives.

To measure the performance improvement that comes from our thread pool, we have written a benchmark that will compare scanning a large table sequentially to both scanning in parallel using std::thread as well as scanning in parallel across NUMA regions using our thread pool. We expect a NUMA aware scan to outperform a simple parallel scan which in turn is expected to outperform a simple sequential scan. 

The performance improvement arising from the ability to context switch running tasks is measured by a pair of benchmarks that scan a large table sequentially, as well, but with threads contending on the latches associated with blocks in the table. We expect that the benchmark where workloads are able to context switch with other running tasks will be able to outperform the benchmark where workloads must wait upon their latches.

## Trade-offs and Potential Problems: 

Our design might create some potential trade-offs. If we implement the coroutine based thread pool, we might run into issues where the cost of frequent context switches might outweigh the performance benefits that we might see from NUMA awareness.

Additionally, the additional copying and concurrency overhead increases the expense for a limited linear scan on a large dataset to ensure correctness, whereas single-threaded queries do not have to deal with parallel accumulation and consolidation.

The coroutines implementation chosen may contribute a significant cost to the memory overhead in the system. As a result of allocating multiple stack regions per the requirements of stackful coroutines, we note that we add contention on the allocator, as well as a significant sized region of memory to support execution. 

We also realize there may be accrued tech debut from the scope of the project and modifications made, which may make future modifications to the storage/common layers of the system more difficult.

## Future Work:

We would also like to add terrier versions of other concurrency control methods into the system: condition variables, promises, etc. and integrate these with the thread pool. This is also likely difficult due to the unfamiliarity of these types.

We would like to add some intelligence to block allocation policy. We expect that in GC we could potentially move blocks between NUMA regions to maintain a more balanced distribution. We do not expect this allocation policy or GC reassignment to be too difficult when using functions such as move_pages to move chunks of memory from node to node.

We would like to add swap space awareness to the `DataTable`. We believe it is possible to interface with the block compactor and mlock blocks into RAM that are not compacted and munlock blocks when they are ready to be compacted. This task is likely difficult due to the additional memory management overhead on the database. 

## Glossary: 

`ExecutionThreadPool`: thread pool type, implements `DedicatedThreadManager` interface  
`TerrierThread`: custom thread type for terrier, implements `DedicatedThreadTask` interface  
`numa_region_t`: identifier for a NUMA region, `UNSUPPORTED_NUMA_REGION` is a sentinel value for an unknown NUMA region or when running on hardware or OS that does not support NUMA  
`ThreadStatus`: a status that is associated with each TerrierThread that could be used to track statistics regarding the thread pool such as frequency at which threads are idle or active. 