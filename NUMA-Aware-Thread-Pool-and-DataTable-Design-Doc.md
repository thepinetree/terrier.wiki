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


## Scope
>Which parts of the system will this feature rely on or modify? Write down specifics so people involved can review the design doc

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
