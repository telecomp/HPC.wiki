# Parallelism
Parallelism may be defined as the art of splitting the tasks into subtasks that can be processed simultaneously. It is opposite to the concurrency, as discussed above, in which two or more events are happening at the same time. We can understand it diagrammatically; a task is broken into a number of subtasks that can be processed in parallel, as follows:
<p align="center">
<img src="https://www.tutorialspoint.com/concurrency_in_python/images/parallelism.jpg">
</p>

### Necessity of Parallelism
We can achieve parallelism by distributing the subtasks among different cores of single CPU or among multiple computers connected within a network. Consider the following important points to understand why it is necessary to achieve parallelism:
* **Efficient code execution:**
With the help of parallelism, we can run our code efficiently. It will save our time because the same code in parts is running in parallel.
* **Faster than sequential computing:**
Sequential computing is constrained by physical and practical factors due to which it is not possible to get faster computing results. On the other hand, this issue is solved by parallel computing and gives us faster computing results than sequential computing.
* **Less execution time:**
Parallel processing reduces the execution time of program code.

If we talk about real life example of parallelism, the graphics card of our computer is the example that highlights the true power of parallel processing because it has hundreds of individual processing cores that work independently and can do the execution at the same time. Due to this reason, we are able to run high-end applications and games as well.

# What is MPI?
The Message Passing Interface Standard (MPI) is a message passing library standard based on the consensus of the MPI Forum, which has over 40 participating organizations, including vendors, researchers, software library developers, and users. The goal of the Message Passing Interface is to establish a portable, efficient, and flexible standard for message passing that will be widely used for writing message passing programs. As such, MPI is the first standardized, vendor independent, message passing library. The advantages of developing message passing software using MPI closely match the design goals of portability, efficiency, and flexibility. MPI is not an IEEE or ISO standard, but has in fact, become the "industry standard" for writing message passing programs on HPC platforms.

### Reasons for Using MPI

* **Standardization:** MPI is the only message passing library that can be considered a standard. It is supported on virtually all HPC platforms. Practically, it has replaced all previous message passing libraries.

* **Portability:** There is little or no need to modify your source code when you port your application to a different platform that supports (and is compliant with) the MPI standard.

* **Performance Opportunities:** Vendor implementations should be able to exploit native hardware features to optimize performance. Any implementation is free to develop optimized algorithms.

* **Functionality:** There are over 430 routines defined in MPI-3, which includes the majority of those in MPI-2 and MPI-1.

* **Availability:** A variety of implementations are available, both vendor and public domain.
