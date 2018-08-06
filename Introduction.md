# **Serial Computing**
Traditionally, software has been written for serial computation:
* A problem is broken into a discrete series of instructions
* Instructions are executed sequentially one after another
* Only one instruction may execute at any moment in time
* Executed on a single processor
<p align="center">
<img src="https://computing.llnl.gov/tutorials/parallel_comp/images/serialProblem.gif">
</p>

# **Parallel Computing**
In the simplest sense, parallel computing is the simultaneous use of multiple compute resources to solve a computational problem:
* A problem is broken into discrete parts that can be solved concurrently
* Each part is further broken down to a series of instructions
* An overall control/coordination mechanism is employed
* Instructions from each part execute simultaneously on different processors
<p align="center">
<img src="https://computing.llnl.gov/tutorials/parallel_comp/images/parallelProblem.gif">
</p>

### Why Use Parallel Computing?
* Save time and/or money
* Solve larger/more complex problem
* Provide concurrency
* Take advantage of non-local resources
* Make better use of underlying parallel hardwares

### Who is Using Parallel Computing?
* Science and Engineering
* Industrial and Commercial
*  Global Applications
<p align="center">
<img src="https://computing.llnl.gov/tutorials/parallel_comp/images/top500Apps.gif">
</p>

# Terminology
* **What is computing?** Computing is any activity that uses computers. It includes developing hardware and software, and using computers to manage and process information, communicate and entertain. Computing is a critically important, integral component of modern industrial technology. Major computing disciplines include computer engineering, software engineering, computer science, information systems, and information technology.

* **What is thread?** Thread is the smallest unit of execution that can be performed in an operating system. It is not itself a program but runs within a program. In other words, threads are not independent of one other. Each thread shares code section, data section, etc. with other threads. They are also known as lightweight processes.

* **What is multithreading?** Multithreading, on the other hand, is the ability of a CPU to manage the use of operating system by executing multiple threads concurrently. The main idea of multithreading is to achieve parallelism by dividing a process into multiple threads.
<p align="center">
<img src="https://www.tutorialspoint.com/concurrency_in_python/images/multiprocessing_one.jpg">
</p>

* **What is process?** A process is defined as an entity, which represents the basic unit of work to be implemented in the system. To put it in simple terms, we write our computer programs in a text file and when we execute this program, it becomes a process that performs all the tasks mentioned in the program. During the process life cycle, it passes through different stages – Start, Ready, Running, Waiting and Terminating. A process can have only one thread, called primary thread, or multiple threads having their own set of registers, program counter and stack.
<p align="center">
<img src="https://www.tutorialspoint.com/concurrency_in_python/images/multiprocessing.jpg">
</p>

* **What is multiprocessing?** Multiprocessing is the use of two or more CPUs units within a single computer system. Our primary goal is to get the full potential from our hardware. To achieve this, we need to utilize full number of CPU cores available in our computer system. Multiprocessing is the best approach to do so.
<p align="center">
<img src="https://www.tutorialspoint.com/concurrency_in_python/images/multiprocessing_two.jpg">
</p>

* **What is parallel Processing?** Parallel Processing is the processing of two or more events at the same time. It is a challenging task for the professionals to create concurrent applications and get the most out of computer hardware.

# Parallel Algortithms
A parallel algorithm can be executed simultaneously on many different processing devices and then combined together to get the correct result. Parallel algorithms are highly useful in processing huge volumes of data in quick time. This Section provides an introduction to the design and analysis of parallel algorithms. In addition, it explains the models followed in parallel algorithms, their structures, and implementation.

# What is an Algorithm?
An algorithm is a sequence of steps that take inputs from the user and after some computation, produces an output. A parallel algorithm is an algorithm that can execute several instructions simultaneously on different processing devices and then combine all the individual outputs to produce the final result.

Depending on the architecture of computers, we have two types of algorithms:
* **Sequential Algorithm:** An algorithm in which some consecutive steps of instructions are executed in a chronological order to solve a problem.
* **Parallel Algorithm:** The problem is divided into sub-problems and are executed in parallel to get individual outputs. Later on, these individual outputs are combined together to get the final desired output.

**Note:** It is not easy to divide a large problem into sub-problems. Sub-problems may have data dependency among them. Therefore, the processors have to communicate with each other to solve the problem.

# - Model of Parallel Algorithms
The model of a parallel algorithm is developed by considering a strategy for dividing the data and processing method 
and applying a suitable strategy to reduce interactions.

## 1. Data Parallel
In data parallel model, tasks are assigned to processes and each task performs similar types of operations on different data. **Data parallelism** is a consequence of single operation that is being applied on multiple data items. Here are two famous algorithms:

## 2. Process Parallel
In process parallel model, tasks assigned to processes and each task performs different types of operations on same data. **Data parallelism** is a consequence of multiple operations that is being applied on single data item.

## **Understanding of the processors for implementation**
We know about concurrency, parallelism and the difference between them but what about the system on which it is to be implemented. It is very necessary to have the understanding of the system, on which we are going to implement, because it gives us the benefit to take informed decision while designing the software. We have the following two kinds of processors:
* **Single-core processors:**
Single-core processors are capable of executing one thread at any given time. These processors use context switching to store all the necessary information for a thread at a specific time and then restoring the information later. The context switching mechanism helps us make progress on a number of threads within a given second and it looks as if the system is working on multiple things.

Single-core processors come with many advantages. These processors require less power and there is no complex communication protocol between multiple cores. On the other hand, the speed of single-core processors is limited and it is not suitable for larger applications.
* **Multi-core processors:**
Multi-core processors have multiple independent processing units also called cores.

Such processors do not need context switching mechanism as each core contains everything it needs to execute a sequence of stored instructions.

## **Fetch-Decode-Execute Cycle**
The cores of multi-core processors follow a cycle for executing. This cycle is called the Fetch-Decode-Execute cycle. It involves the following steps:

* **Fetch:**
This is the first step of cycle, which involves the fetching of instructions from the program memory.

* **Decode:**
Recently fetched instructions would be converted to a series of signals that will trigger other parts of the CPU.

* **Execute:**
It is the final step in which the fetched and the decoded instructions would be executed. The result of execution will be stored in a CPU register.

One advantage over here is that the execution in multi-core processors are faster than that of single-core processors. It is suitable for larger applications. On the other hand, complex communication protocol between multiple cores is an issue. Multiple cores require more power than single-core processors.