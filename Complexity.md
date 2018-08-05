# - Complexity Analysis
Analysis of an algorithm helps us determine whether the algorithm is useful or not. Generally, an algorithm is analyzed based on its execution time (**Time Complexity**) and the amount of space (**Space Complexity**) it requires.

**Note:** Since we have sophisticated memory devices available at reasonable cost, storage space is no longer an issue. Hence, space complexity is not given so much of importance.

Parallel algorithms are designed to improve the computation speed of a computer. For analyzing a Parallel Algorithm, we normally consider the following parameters:

## 1. Time Complexity (Execution Time)
The main reason behind developing parallel algorithms was to reduce the computation time of an algorithm. Thus, evaluating the execution time of an algorithm is extremely important in analyzing its efficiency.

Execution time is measured on the basis of the time taken by the algorithm to solve a problem. The total execution time is calculated from the moment when the algorithm starts executing to the moment it stops. If all the processors do not start or end execution at the same time, then the total execution time of the algorithm is the moment when the first processor started its execution to the moment when the last processor stops its execution.

**Asymptotic Time Complexity Analysis:**
The complexity or efficiency of an algorithm is the number of steps executed by the algorithm to get the desired output. Asymptotic analysis is done to calculate the complexity of an algorithm in its theoretical analysis. In asymptotic analysis, a large length of input is used to calculate the complexity function of the algorithm.
* **O notation:** It represents the longest amount of time that the algorithm could take to complete its execution - **f(n) = O(g(n))**
* **Omega notation:** A method of representing the lower bound of an algorithm’s execution time - **f(n) = Ω (g(n))**
* **Theta Notation:** A method of representing both lower and upper bounds of an algorithm’s execution time - **f(n) = θ(g(n))**

## 2. Number of Processors
The number of processors used is an important factor in analyzing the efficiency of a parallel algorithm. The cost to buy, maintain, and run the computers are calculated. Larger the number of processors used by an algorithm to solve a problem, more costly becomes the obtained result.

## 3. Total Cost
Total cost of a parallel algorithm is the product of time complexity and the number of processors used in that particular algorithm.
<p align="center">
Total Cost = Time complexity × Number of processors used
</p>

**Note:** The **efficiency** of a parallel algorithm is _Worst case execution time of sequential algorithm_ divided by _Worst case execution time of the parallel algorithm_.