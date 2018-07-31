Both concurrency and parallelism are used in relation to multithreaded programs but there is a lot of confusion about the similarity and difference between them. The big question in this regard: is concurrency parallelism or not? Although both the terms appear quite similar but the answer to the above question is NO, concurrency and parallelism are not same. Now, if they are not same then what is the basic difference between them?

In simple terms, concurrency deals with managing the access to shared state from different threads and on the other side, parallelism deals with utilizing multiple CPUs or its cores to improve the performance of hardware.

To get more idea about the distinction between concurrency and parallelism, consider the following points:

* **Concurrent but not parallel:**
An application can be concurrent but not parallel means that it processes more than one task at the same time but the tasks are not broken down into subtasks.

* **Parallel but not concurrent:**
An application can be parallel but not concurrent means that it only works on one task at a time and the tasks broken down into subtasks can be processed in parallel.

* **Neither parallel nor concurrent:**
An application can be neither parallel nor concurrent. This means that it works on only one task at a time and the task is never broken into subtasks.

* **Both parallel and concurrent:**
An application can be both parallel and concurrent means that it both works on multiple tasks at a time and the task is broken into subtasks for executing them in parallel.