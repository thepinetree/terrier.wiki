NUMA-Aware Thread Pool and DataTable

## Overview
Thread management is a serious issue when it comes to the performance and uptime of the DBMS. Therefore, managing threads intelligently is of huge importance in our goal of making Terrier self-driving. We need to have much finer-grained control over the threads that are currently running on the system. As a result, we add a thread pool to the system with the following design goals:

* **Fine-Grained Control over Transaction/Query Processing Threads:**  
The system should be aware of what threads are running, where they are located, and able to dynamically add and remove or reassign specific threads as needed by the given system state.

* **NUMA Awareness in Processing of Tasks:**  
Tasks should be processed by the “optimal” core. Ideally, reading and writing to a particular area of memory should be done by the core closest to that area of memory. Therefore, when executing a task that will access a particular NUMA region, we should execute this task on a core in that NUMA region. 

* **NUMA Awareness in Location of Tuples and Blocks:**  
For the SQLTable, DataTable, and Execution layer to decide which core is best for a task to be executed on, they need to be aware of which NUMA regions the storage spans.

* **Integration of Ideas from SQLos for Concurrency Control Types:**  
When a thread encounters a concurrency control type--spin latch, shared latch, conditional variable, etc.--it risks being context switched out by the OS or spinning and wasting cycles doing unproductive work. Since the system already wraps some locking mechanisms, it might be possible to integrate the thread pool with these types, allowing us to “context switch” out a blocked task for another task able to make progress. 

We note that we define NUMA-awareness only for Ubuntu-supported machines as the libraries “numa.h” and “numaif.h” are unsupported on Apple machines.

## Scope
We consider the scope of this project in terms of the different components implemented and made available to the system:

* **NUMA Tracking:**  
We need to keep track of internal metadata that will allow DataTable to keep track of what NUMA regions it spans. It also needs to open an API that will allow for iteration by NUMA region to a user. We will modify the following files:  
    CMakeLists.txt  
    Dockerfile  
    cmake_modules/FindLibNuma.cmake  
    cmake_modules/ThirdpartyToolchain.cmake  
    script/installation/packages.sh  
    src/include/storage/data_table.h  
    src/include/storage/sql_table.h  
    src/include/storage/storage_defs.h  
    src/storage/data_table.cpp  
    src/storage/tuple_access_strategy.cpp  
    test/storage/data_table_test.cpp  
We make available the NUMAIterator implemented in the DataTable class to allow for parallel scans by NUMA region, as well as to access the NUMA regions associated with a specific table.

* **Thread Pool:**  
We need to be able to be controlled by the thread registry to allow for fine-grained control of thread usage. This means that we have to integrate with the DedicatedThreadRegistry. We will modify the following files:  
    src/include/common/dedicated_thread_owner.h  
    src/include/common/dedicated_thread_registry.h  
    src/include/common/execution_thread_pool.h  
We are collaborating with the Parallel Scan Team to utilize both this thread pool as well as the NUMAIterator on assigning NUMA aware parallel scans in implementing the ParallelScan function in table_vector_iterator.cpp. In the future, we expect any applicable void task to also be able to utilize the thread pool through registering lambdas or coroutines rather than executing the tasks in the local thread.

* **Integration with concurrency control:**  
To integrate with the concurrency control mechanisms of the system, we need to interface with the latches that wrap tbb’s latches. We will modify the following files:
    src/include/common/spin_latch.h  
    src/include/common/shared_latch.h



## Glossary (Optional)

>If you are introducing new concepts or giving unintuitive names to components, write them down here.

## Architectural Design
>Explain the input and output of the component, describe interactions and breakdown the smaller components if any. Include diagrams if appropriate.

## Design Rationale
>Explain the goals of this design and how the design achieves these goals. Present alternatives considered and document why they are not chosen.

## Testing Plan
>How should the component be tested?

## Trade-offs and Potential Problems
>Write down any conscious trade-off you made that can be problematic in the future, or any problems discovered during the design process that remain unaddressed (technical debts).

## Future Work
>Write down future work to fix known problems or otherwise improve the component.
