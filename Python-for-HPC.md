# **Python for Parallel Processing**
Python is one of the most popular programming languages. Followings are some reasons that make it suitable for parallel processing:
* **Syntactic sugar:**
Syntactic sugar is syntax within a programming language that is designed to make things easier to read or to express. It makes the language “sweeter” for human use: things can be expressed more clearly, more concisely, or in an alternative style based on preference. Python comes with Magic methods, which can be defined to act on objects. These Magic methods are used as syntactic sugar and bound to more easy-to-understand keywords.
* **Large Community:**
Python language has witnessed a massive adoption rate amongst data scientists and mathematicians, working in the field of AI, machine learning, deep learning and quantitative analysis.
* **Useful APIs:**
Python 2 and 3 have large number of APIs dedicated for parallel/concurrent programming. Most popular of them are `threading`, `concurrent.features`, `multiprocessing`, `asyncio`, `gevent` and `greenlets`, etc.

## Limitations of Python in implementing concurrent applications
Python comes with a limitation for concurrent applications. This limitation is called GIL (Global Interpreter Lock) is present within Python. GIL never allows us to utilize multiple cores of CPU and hence we can say that there are no true threads in Python. We can understand the concept of GIL as follows:
GIL is one of the most controversial topics in the Python world. In CPython, GIL is the mutex (the mutual exclusion lock) which makes things thread safe. In other words, we can say that GIL prevents multiple threads from executing Python code in parallel. The lock can be held by only one thread at a time and if we want to execute a thread then it must acquire the lock first. The diagram shown below will help you understand the working of GIL.
<p align="center">
<img src="https://www.tutorialspoint.com/concurrency_in_python/images/limitations.jpg">
</p>

However, there are some libraries and implementations in Python such as Numpy, Jpython and IronPytbhon. These libraries work without any interaction with GIL.