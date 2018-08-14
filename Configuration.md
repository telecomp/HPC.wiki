[Home Page](https://github.com/telecomp/HPC/wiki "Home Page")  
[Previous Page](https://github.com/telecomp/HPC/wiki/Architecture "Architecture")

# **Configuration**
New computational based technologies such as **Deep Learning** algorithms are very computationally intensive, so you will need a fast CPU with many cores, right? Or is it maybe wasteful to buy a fast CPU? One of the worst things you can do when building a deep learning system is to waste money on hardware that is unnecessary. Here is a step by step guide to help you find the hardware you will need for a cheap **high performance system** with **minimum bottlenecks**.

## **Motherboard**
Your motherboard should have enough PCIe ports to support the number of GPUs you want to run (usually limited to four GPUs, even if you have more PCIe slots); remember that most GPUs have a width of two PCIe slots, so you will need 7 slots to run 4 GPUs for example. PCIe 2.0 is okay for a single GPU, but PCIe 3.0 is quite cost efficient with respect to cost-performance even for a single GPU; for multiple GPUs always buy PCIe 3.0 boards which will be a boon when you do multi-GPU computing as the PCIe connection will be the bottleneck here. The motherboard choice is straightforward. Just pick a motherboard that supports the hardware components that you want.

<p align="center">
<img src="https://cdn.mos.cms.futurecdn.net/8qadeuZSPdv7Jcc5CgcegH-970-80.jpg" width="500">
</p>

## **GPU (Graphical Processing Unit)**
The GPU is just the heart of deep learning applications. With no GPU this might look like months of waiting for an experiment to finish, or running an experiment for a day or more only to see that the chosen parameters were off. With a good, solid GPU, one can quickly iterate over deep learning networks, and run experiments in days instead of months, hours instead of days, minutes instead of hours. So making the right choice when it comes to buying a GPU is critical. So how do you select the GPU which is right for you? Here is a guide to advice you that which choice is right for you.

<p align="center">
<img src="https://images.anandtech.com/doci/10864/nvidia_geforce_gtx_1060_678_678x452.jpg" width="500">
</p>

#### Should I get multiple GPUs?
Generally, one can say that one GPU should be sufficient for almost any task but that multiple GPUs are becoming more and more important to accelerate your deep learning models. Multiple cheap GPUs are also excellent if you want to learn deep learning quickly.

#### What kind of accelerator should I get (Nvidia or AMD)?
NVIDIA’s standard libraries made it very easy to establish the first deep learning libraries in **CUDA**, while there were no such powerful standard libraries for AMD’s **OpenCL**. Right now, there are just no good deep learning libraries for AMD cards – so NVIDIA it is. Even if some OpenCL libraries would be available in the future I would stick with NVIDIA: The thing is that the GPU computing or GPGPU community is very large for CUDA and rather small for OpenCL. Thus, in the CUDA community, good open source solutions and solid advice for your programming is readily available.

#### What is the most important feature for fast GPU for deep learning?
Your first question might be what is the most important feature for fast GPU performance for deep learning. Is it cuda cores? Clock speed? RAM size? NO, it is neither of these, but the most important feature for deep learning performance is **memory bandwidth**. In short: GPUs are optimized for memory bandwidth while sacrificing for memory access time (latency). CPUs design to the the exact opposite: CPUs can do quick computations if small amounts of memory are involved for example multiplying a few numbers (3 dot 6 dot 9), but for operations on large amounts of memory like matrix multiplication (A cross B cross C) they are slow. GPUs excel at problems that involve large amounts of memory due to their memory bandwidth. So if you want to buy a fast GPU, first and foremost look at the **bandwidth** of that GPU.

**Note:** To determine the fastest GPU for a given budget you can use [this Wikipedia page](https://en.wikipedia.org/wiki/List_of_Nvidia_graphics_processing_units) and look at Bandwidth in GB/s.

<p align="center">
<img src="https://cdn-images-1.medium.com/max/2000/1*tODIBUFMBu72ak3azhsQng.png">
</p>

<p align="center">
Photo reference : <a href="https://blog.inten.to/hardware-for-deep-learning-part-3-gpu-8906c1644664"> inten.to </a>
</p>

### Which GPU for Deep Learning? (Last Update : 2018 Jul.)
* **The best GPU:** Titan V
* **Suitable for big data-sets (Machine Vision researchers):** Titan X Pascal, or NVIDIA Titan Xp
* **Cost efficient but expensive:** GTX 1080 Ti (11GB), GTX 1080 (8GB), GTX 1070 Ti (8GB)
* **Cost efficient and cheap:**  GTX 1060 (6GB), GTX 1070 (6GB)
* **Cheaper one:** GTX 1060 (3GB), GTX 1050 Ti (4GB)

## **CPU (Central Processing Unit)**
To be able to make a wise choice for the CPU we first need to understand the CPU and how it relates to deep learning. What does the CPU do for deep learning? The CPU does little computation when you run your deep nets on a GPU, but your CPU does still work on these things:
* Writing and reading variables in your code
* Executing instructions such as function calls
* Initiating function calls on your GPU
* Creating mini-batches from data
* Initiating transfers to the GPU

<p align="center">
<img src="https://www.extremetech.com/wp-content/uploads/2017/05/core-i9-640x353.jpg" width="500">
</p>

#### How many CPU cores need?
When I train deep neural nets with three different libraries I always see that one CPU thread is at 100% (and sometimes another thread will fluctuate between 0 and 100% for some time). And this immediately tells you that most deep learning libraries – and in fact most software applications in general – just use a single thread. This means that multi-core CPUs are rather useless. If you run multiple GPUs however and use parallelization frameworks like MPI, then you will run multiple programs at once and you will need multiple threads also. You should be fine with **one thread per GPU**, but **two threads per GPU** will result in better performance for most deep learning libraries; these libraries run on one core, but sometimes call functions asynchronously for which a second CPU thread will be utilized. Remember that many CPUs can run multiple threads per core (that is true especially for Intel CPUs), so that one core per GPU will often suffice.

#### How about CPU cache size?
CPU cache is often ignored when people buy a CPU, but generally it is a **very important** piece in the overall performance puzzle. The CPU cache is very small amount of on chip memory, very close to the CPU, which can be used for high speed calculations and operations. A CPU often has a hierarchy of caches, which stack from small, fast caches (L1, L2), to slow, large caches (L3, L4). As a programmer, you can think of it as a hash table, where every entry is a key-value-pair, and where you can do very fast lookups on a specific key: If the key is found, one can perform fast read and write operations on the value in the cache; if the key is not found (this is called a cache miss), the CPU will need to wait for the RAM to catch up and will then read the value from there – a very slow process. Repeated cache misses result in significant decreases in performance. Efficient CPU caching procedures and architectures are often very critical to CPU performance.

**Note:** How the CPU determines its caching procedure is a very complex topic, but generally one can assume that variables, instructions, and RAM addresses that are used repeatedly will stay in the cache, while less frequent items do not.

**Note:** Because data sets in general are too large to fit into the cache, new data need to be read from the RAM for each new mini-batch – so there will be a constant need to access the RAM either way.

#### How much CPU clock rate need (Clock frequency)?
When people think about fast CPUs they usually first think about the clock rate.  4GHz is better than 3.5GHz, or is it? This is generally true for comparing processors with the same **architecture**, e.g. “Ivy Bridge”, but it does not compare well between processors. Also it is not always the best measure of performance.

**Note:** You can see [this Wikipedia page](https://en.wikipedia.org/wiki/List_of_Intel_microprocessors) for more information.

## **RAM (Random Access Memory)**
The CPU also performs other operations, like copying data into mini-batches, and preparing data to be copied to the GPU, but these operations depend on the memory clock rate and not the CPU core clock rate. So now we look at the memory.

<p align="center">
<img src="https://www.lifewire.com/thmb/zmDzgoFMsE7KguBTqZ3B6kMbENE=/768x0/filters:no_upscale():max_bytes(150000):strip_icc()/corsair_ram-56a6f9a53df78cf77291394b.jpg" width="500">
</p>

#### How much RAM clock rate need?
CPU-RAM and other interactions with the RAM are quite complicated. The CPU memory clock and RAM are intertwined. The memory clock of your CPU determines the maximum clock rate of your RAM and both pieces are the overall memory bandwidth of your CPU, but usually the RAM itself determines the overall available bandwidth because it can be slower than the CPU memory rate.

**Note:** The memory bandwidth of your RAM determines how fast a mini-batch can be overwritten and allocated for initiating a GPU transfer, but the next step, **CPU-RAM-to-GPU-RAM** is the true bottleneck – this step makes use of direct memory access (DMA).

**Note:** The DMA bandwidth relates to the regular bandwidth, but the details are unnecessary and I will just refer you to [this Wikipedia page](https://en.wikipedia.org/wiki/DDR3_SDRAM), in which you can look up the DMA bandwidth for RAM modules (peak transfer limit). But lets have a look at how DMA works.

#### What is Direct Memory Access (DMA)?
The CPU with its RAM can only communicate with a GPU through DMA. In the first step, a specific DMA transfer buffer is reserved in both CPU RAM and GPU RAM; in the second step the CPU writes the requested data into the CPU-side DMA buffer; in the third step the reserved buffer is transferred to your GPU RAM without any help of the CPU. Your PCIe bandwidth is 8GB/s (PCIe 2.0) or 15.75GB/s (PCIe 3.0), so you should get a RAM with a good peak transfer limit as determined from above, right? Not necessarily. Software plays a big role here. If you do some transfers in a clever way, you will get away with cheaper slower memory. Here is how.

#### How about RAM size?
You should have at least the same RAM size as your GPU has. You could work with less RAM, but you might need to transfer data step by step. From my experience however, it is much more comfortable to work with more RAM. 

Psychology tells us that concentration is a resource that is depleted over time. RAM is one of the few hardware pieces that allows you to conserve your concentration resource for more difficult programming problems. Rather than spending lots of time on circumnavigating RAM bottlenecks, you can invest your concentration on more pressing matters if you have more RAM.  With a lot of RAM you can avoid those bottlenecks, save time and increase productivity on more pressing problems. Especially in Kaggle competitions I found additional RAM very useful for feature engineering. So if you have the money and do a lot of pre-processing then additional RAM might be a good choice.

## **HDD (Hard Disk Drive) / SSD (Solid State Drive)**
A hard drive can be a significant bottleneck in some cases for deep learning. If your data set is large you will typically have some of it on your SSD/hard drive, some of it in your RAM, and two mini-batches in your GPU RAM. To feed the GPU constantly, we need to provide new mini-batches with the same rate as the GPU can go through each of them.

</p>
<p align="center">
<img src="https://www.kitguru.net/wp-content/uploads/2015/03/seagate_nas_hdd_3-897x1024.jpg" width="500">
</p>

<p align="center">
<img src="https://images.samsung.com/is/image/samsung/p5/nz/ssd/PCD_Memory_SSD_01_FeatureBenefit_MO_BG222425_20160827.png?$ORIGIN_PNG$" width="500">
</p>

Many people buy a SSD for comfort: Programs start and respond more quickly, and pre-processing with large files is quite a bit faster, but for deep learning it is only required if your input dimensions are high and you cannot compress your data sufficiently.

## **PSU (Power Supply Unit)**
Generally, you want a PSU that is sufficient to accommodate all your future GPUs. GPUs typically get more energy efficient over time; so while other components will need to be replaced, a PSU should last a long while so a good PSU is a good investment.

<p align="center">
<img src="https://images.techhive.com/images/article/2013/01/standard-psu-100021930-large.jpg" width="500">
</p>

You can calculate the required watts by adding up the watt of your CPU and GPUs with an additional 100-300 watts for other components and as a buffer for power spikes.

One important part to be aware of is if the PCIe connectors of your PSU are able to support a 8pin+6pin connector with one cable.

Another important thing is to buy a PSU with high power efficiency rating – especially if you run many GPUs and will run them for a longer time.

**Note:** You can use manufacturer web-application's calculator such as [Cooler Master](http://www.coolermaster.com/power-supply-calculator/) and [this](http://powersupplycalculator.net/) and [this](https://outervision.com/power-supply-calculator) to calculate your required PSU's watt.

## **Case**
When you select a case, you should make sure that it supports full length GPUs that sit on top of your motherboard. Most cases support full length GPUs, but you should be suspicious if you buy a small case. Check its dimensions and specifications; you can also try a google image search of that model and see if you find pictures with GPUs in them.

<p align="center">
<img src="https://ae01.alicdn.com/kf/HTB1Li_1cZic_eJjSZFnxh4VwVXaW/New-Gaming-Computer-ATX-PC-Case-Full-Tower-USB-3-0-with-4-RGB-120mm-Cooling.jpeg_640x640.jpeg" width="500">
</p>

## **Cooling**
Cooling is important and it can be a significant bottleneck which reduces performance more than poor hardware choices do. You should be fine with a standard heat sink for your CPU, but what for your GPU you will need to make special considerations.

<p align="center">
<img src="https://www.ple.com.au//imagelibrary/inventoryitemimages/94206-625853-full.jpg" width="500">
</p>

## **Network**
The network bandwidth of network cards (affordable cards are at about 4GB/s) does not come even close to the speed of PCIe 3.0 bandwidth (15.75 GB/s). So GPU-to-GPU communication within a computer will be fast, but it will be slow between computers. This is the reason why many big companies like Google and Microsoft are using CPU rather than GPU clusters to train their big neural networks.

<p align="center">
<img src="https://sc02.alicdn.com/kf/HTB1b1ZBfHsTMeJjy1zeq6AOCVXat/HWIC-1FE-High-Speed-Wan-Interface-Fast.jpg_350x350.jpg" width="500">
</p>

[Next Page](https://github.com/telecomp/HPC/wiki/Concurrency-and-Parallelism "Concurrency and Parallelism")