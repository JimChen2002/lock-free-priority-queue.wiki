# URL
[Link to this page](https://github.com/JimChen2002/lock-free-priority-queue/wiki#lock-free-priority-queue)

# Team Members
* Mingkang Li
* Yijun Chen

# Summary
We are going to implement a coarse-grained, fine-grained, and lock-free priority queue based on heaps and compare their performance. We are then going to benchmark it against real-life workloads.

# Background 
A priority queue is a specialized queue in which each element has an additional priority associated with it. It is usually implemented with a binary heap, a tree-like data structure that conforms to the heap property: if P is a parent node of C, then the priority of P is greater than or equal to the priority of C. Having a concurrent, high-performance priority queue makes it possible to parallelize algorithms such as Djikstra's or Prim’s, as well as task scheduling algorithms used by operating systems. It is relatively straightforward to implement a single-threaded priority queue with arrays, but it becomes a challenge to implement it in a multi-core environment. 

We aim to implement different versions of parallel priority queues that support insertion and deleteMin in O(logN) time. Additionally, we will benchmark our implementation against varying workloads on devices with different core counts and architectures. 

Since updates to the heap typically modify only a small fraction of the nodes, more concurrency should be achievable by allowing processes to access the heap concurrently as long as they do not interact with each other.




MINGKANG: TODO



# The Challenge
MINGKANG: TODO


# Resources


# Goals and Deliverables
## Plan to achieve:


## Hope to achieve:


## Deliverables during poster session:



# Platform choice


# Schedule
MINGKANG: TODO
