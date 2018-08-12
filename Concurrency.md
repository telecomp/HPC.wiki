[Previous Page](https://github.com/telecomp/HPC/wiki/Configuration)

In simple words, concurrency is the occurrence of two or more events at the same time. Concurrency is a natural phenomenon because many events occur simultaneously at any given time.

In terms of programming, concurrency is when two tasks overlap in execution. With concurrent programming, the performance of our applications and software systems can be improved because we can concurrently deal with the requests rather than waiting for a previous one to be completed.

Concurrency is when two tasks overlap in execution. It could be a situation where an application is progressing on more than one task at the same time. We can understand it diagrammatically; multiple tasks are making progress at the same time, as follows:
<p align="center">
<img src="https://www.tutorialspoint.com/concurrency_in_python/images/concurrency.jpg">
</p>

### Levels of concurrency
There are three important levels of concurrency in terms of programming as following:

* **Low-Level Concurrency:**
In this level of concurrency, there is explicit use of atomic operations. We cannot use such kind of concurrency for application building, as it is very error-prone and difficult to debug. Even Python does not support such kind of concurrency.

* **Mid-Level Concurrency:**
In this concurrency, there is no use of explicit atomic operations. It uses the explicit locks. Python and other programming languages support such kind of concurrency. Mostly application programmers use this concurrency.

* **High-Level Concurrency:**
In this concurrency, neither explicit atomic operations nor explicit locks are used. Python has concurrent.futures module to support such kind of concurrency.

[Next Page](https://github.com/telecomp/HPC/wiki/Parallelism)