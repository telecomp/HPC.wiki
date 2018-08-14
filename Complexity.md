[Home Page](https://github.com/telecomp/HPC/wiki "Home Page")  
[Previous Page](https://github.com/telecomp/HPC/wiki/Concurrency-and-Parallelism "Concurrency and Parallelism")

# Complexity
Analysis of an algorithm helps us determine whether the algorithm is useful or not. Generally, an algorithm is analyzed based on its execution time (**Time Complexity**) and the amount of space (**Space Complexity**) it requires.

**Note:** Since we have sophisticated memory devices available at reasonable cost, storage space is no longer an issue. Hence, space complexity is not given so much of importance.

Parallel algorithms are designed to improve the computation speed of a computer. For analyzing a Parallel Algorithm, we normally consider the following parameters:

### 1. Time Complexity (Execution Time)
The main reason behind developing parallel algorithms was to reduce the computation time of an algorithm. Thus, evaluating the execution time of an algorithm is extremely important in analyzing its efficiency.

Execution time is measured on the basis of the time taken by the algorithm to solve a problem. The total execution time is calculated from the moment when the algorithm starts executing to the moment it stops. If all the processors do not start or end execution at the same time, then the total execution time of the algorithm is the moment when the first processor started its execution to the moment when the last processor stops its execution.

**Asymptotic Time Complexity Analysis:**
The complexity or efficiency of an algorithm is the number of steps executed by the algorithm to get the desired output. Asymptotic analysis is done to calculate the complexity of an algorithm in its theoretical analysis. In asymptotic analysis, a large length of input is used to calculate the complexity function of the algorithm.
* **O notation:** It represents the longest amount of time that the algorithm could take to complete its execution - **f(n) = O(g(n))**
* **Omega notation:** A method of representing the lower bound of an algorithm’s execution time - **f(n) = Ω (g(n))**
* **Theta Notation:** A method of representing both lower and upper bounds of an algorithm’s execution time - **f(n) = θ(g(n))**

### 2. Number of Processors
The number of processors used is an important factor in analyzing the efficiency of a parallel algorithm. The cost to buy, maintain, and run the computers are calculated. Larger the number of processors used by an algorithm to solve a problem, more costly becomes the obtained result.

### 3. Total Cost
Total cost of a parallel algorithm is the product of time complexity and the number of processors used in that particular algorithm.
<p align="center">
Total Cost = Time complexity × Number of processors used
</p>

**Note:** The **efficiency** of a parallel algorithm is _Worst case execution time of sequential algorithm_ divided by _Worst case execution time of the parallel algorithm_.

## **Python for Parallel Processing**
Python is one of the most popular programming languages. Followings are some reasons that make it suitable for parallel processing:

* **Syntactic sugar:** Syntactic sugar is syntax within a programming language that is designed to make things easier to read or to express. It makes the language “sweeter” for human use: things can be expressed more clearly, more concisely, or in an alternative style based on preference. Python comes with Magic methods, which can be defined to act on objects. These Magic methods are used as syntactic sugar and bound to more easy-to-understand keywords.

* **Large Community:** Python language has witnessed a massive adoption rate amongst data scientists and mathematicians, working in the field of AI, machine learning, deep learning and quantitative analysis.

* **Useful APIs:** Python 2 and 3 have large number of APIs dedicated for parallel/concurrent programming. Most popular of them are `threading`, `concurrent.features`, `multiprocessing`, `asyncio`, `gevent` and `greenlets`, etc.

#### Limitations of Python in implementing concurrent applications
Python comes with a limitation for concurrent applications. This limitation is called GIL (Global Interpreter Lock) is present within Python. GIL never allows us to utilize multiple cores of CPU and hence we can say that there are no true threads in Python. We can understand the concept of GIL as follows:
GIL is one of the most controversial topics in the Python world. In CPython, GIL is the mutex (the mutual exclusion lock) which makes things thread safe. In other words, we can say that GIL prevents multiple threads from executing Python code in parallel. The lock can be held by only one thread at a time and if we want to execute a thread then it must acquire the lock first. However, there are some libraries and implementations in Python such as `Numpy`, `Jpython` and `IronPytbhon`. These libraries work without any interaction with GIL.

[Next Page](https://github.com/telecomp/HPC/wiki/Threading "Thread")