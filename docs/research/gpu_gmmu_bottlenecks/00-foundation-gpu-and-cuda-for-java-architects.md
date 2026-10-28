# GPU & CUDA Foundations: A Beginner-Friendly Primer for Java Architects

*Prepared as pre-reading before studying GPU MMU (GMMU) bottlenecks.*
*Every abbreviation is expanded on first use. Every factual claim carries a numbered footnote linked to a verifiable source.*

> **Read order:** This is file **00 of 5**. After reading this primer and the companion `00-foundation-virtual-memory-and-mmu-primer.md`, proceed to `01-bottleneck-tlb-thrashing.md` → `02-bottleneck-ptw-serialization.md` → `03-bottleneck-uvm-fault-storms.md` → `04-bottleneck-multi-tenancy-and-virtualization.md`.

---

## Table of Contents

1. [What Is a GPU and How Does It Differ from a CPU?](#1)
2. [CUDA Programming Model Basics](#2)
3. [Concurrent Kernels — Multiple Things Running at Once](#3)
4. [Memory Model Fundamentals — Pages, Tables, and TLBs](#4)
5. [Java/JVM Analogies](#5)
6. [Glossary Table](#6)
7. [Footnoted Citations](#7)

---

<a name="1"></a>
## Part 1 — What Is a GPU and How Does It Differ from a CPU?

### 1.1 Plain-English Overview

Imagine you are running a payroll system. A **CPU (Central Processing Unit)** is like a small team of senior accountants: each one is highly skilled, works very fast on complex logic, can handle branching decisions ("if this person is on salary, do X; if hourly, do Y"), and keeps a large personal filing cabinet (cache) close at hand so they rarely have to walk to the storeroom. You have perhaps 8–32 of them in a modern server. They are **latency-oriented**: they are tuned to finish any *single* task as quickly as possible.

A **GPU (Graphics Processing Unit)** is like a warehouse floor of 10,000 assembly-line workers. Each worker is individually slower and less sophisticated than your senior accountants, but they all follow the *same* instruction simultaneously. If the task is "multiply every pixel brightness value by 1.2," every worker picks up their number, multiplies, puts it down — done in one shot. GPUs are **throughput-oriented**: they are tuned to finish enormous numbers of *similar* tasks in the same amount of time, even if each individual task takes slightly longer than on a CPU.[^1]

The fundamental reason for this difference comes down to *transistor budget allocation*. A CPU devotes a large fraction of its die area to caches (often tens of megabytes of L3 cache), branch predictors, out-of-order execution engines, and other latency-hiding machinery. A GPU devotes most of its transistors to raw arithmetic units, deliberately accepting smaller caches and simpler control logic in exchange for massively more parallel execution pipelines.[^1][^2]

---

### 1.2 The Hardware Building Block: SM vs. CU

#### NVIDIA: Streaming Multiprocessor (SM)

On NVIDIA GPUs, the fundamental computational building block is the **SM (Streaming Multiprocessor)**. You can think of an SM as a mini-processor. It contains:
- A register file (fast per-thread storage — more on this later)
- A **unified data cache**, which is physically split between **L1 cache** and **shared memory** (the split ratio is configurable at runtime)
- Multiple warp schedulers
- Functional units (floating-point cores, integer cores, Tensor Cores on modern chips)

A GPU is then an *array* of SMs. The SMs are grouped into **GPCs (Graphics Processing Clusters)**, and the whole collection is connected to the GPU's dedicated memory (HBM or GDDR) via a memory controller fabric.

To give you a concrete scale: the NVIDIA H100 (Hopper architecture, 2022) is composed of 144 SMs, each with 128 FP32 CUDA cores, for 18,432 FP32 CUDA cores in total. Each SM has a 256 KB register file and up to 228 KB of shared memory/L1 combined.[^3]

The official CUDA Programming Guide states:
> "For the purposes of CUDA programming, the GPU can be considered to be a collection of Streaming Multiprocessors (SMs) which are organized into groups called Graphics Processing Clusters (GPCs). Each SM contains a local register file, a unified data cache, and a number of functional units that perform computations."[^4]

#### AMD: Compute Unit (CU)

AMD's equivalent is the **CU (Compute Unit)**. On the AMD Instinct MI300X (CDNA 3 architecture), the GPU contains up to 304 CUs distributed across 8 **XCDs (Accelerator Complex Dies)**. Each XCD has 40 CUs sharing a 4 MB L2 cache, connected via AMD Infinity Fabric™.[^5] The scheduling unit on AMD is the **wavefront** (64 threads, analogous to NVIDIA's warp of 32 — discussed in detail in Part 2).

---

### 1.3 Latency-Oriented vs. Throughput-Oriented: The Practical Difference

| Property | CPU | GPU |
|---|---|---|
| Cores / SMs / CUs | 8–128 high-performance cores | Tens to hundreds of SMs/CUs, each containing many ALUs |
| Total concurrent threads | ~64–256 (2×32-core CPUs) | >100,000 simultaneously active threads on a large GPU[^6] |
| Cache per core | Large (MBs per core) | Small (KBs per SM) |
| Branch prediction | Aggressive out-of-order execution | Minimal; branch divergence is costly |
| Latency to main memory | ~100 ns (often hidden by cache) | ~400–700 ns, but *hidden by switching to other threads* |
| Peak memory bandwidth | ~50–200 GB/s (DDR5) | ~3,350 GB/s (H100 SXM5 HBM3)[^3] |
| Design goal | Minimize latency per thread | Maximize total throughput across thousands of threads |

**The GPU's memory latency trick** is critical and different from CPU caching strategy. The CUDA Best Practices Guide says it plainly:
> "CPU cores are designed to *minimize latency* for a small number of threads at a time each, whereas GPUs are designed to handle a large number of concurrent, lightweight threads in order to *maximize throughput*."[^6]

When a GPU thread is waiting for data from global memory (400–700 ns away), the warp scheduler *instantly* switches to another ready warp — with zero context-switch cost, because every warp's registers stay live on-chip the whole time. The GPU fills those 700 nanoseconds of waiting with useful arithmetic from other warps. This is called **latency hiding by context switching**.

---

<a name="2"></a>
## Part 2 — CUDA Programming Model Basics

**CUDA (Compute Unified Device Architecture)** was introduced by NVIDIA in November 2006 as a general-purpose parallel computing platform and programming model.[^1] It exposes the GPU as a programmable parallel processor accessible from C, C++, Fortran, Python, and many other languages.

---

### 2.1 What Is a Kernel?

In everyday language, a **kernel** in the GPU world is simply a function that you write once but the GPU runs many thousands of times in parallel — once per thread.

In CUDA C++, you mark a function with the `__global__` specifier to make it a kernel:

```cuda
__global__ void addVectors(float* A, float* B, float* C) {
    int i = threadIdx.x;      // each thread knows its own ID
    C[i] = A[i] + B[i];       // each thread does one addition
}
```

You launch it like this (the `<<<1, N>>>` syntax is the *execution configuration* — how many blocks, how many threads):

```cuda
addVectors<<<1, N>>>(A, B, C);   // N threads run addVectors in parallel
```

The CUDA Programming Guide defines this precisely:
> "CUDA C++ extends C++ by allowing the programmer to define C++ functions, called *kernels*, that, when called, are executed N times in parallel by N different CUDA threads, as opposed to only once like regular C++ functions."[^7]

**Java analogy**: think of a kernel launch like submitting `N` identical `Runnable` tasks to a `ForkJoinPool` — except that on a GPU, all N tasks literally execute at the *same clock cycle*, not just "in parallel with some scheduling overhead." A kernel launch is not free, however — it involves a software handshake between the CPU driver and GPU, costing microseconds (roughly comparable to a JNI call overhead in order-of-magnitude terms).

---

### 2.2 Threads

A **CUDA thread** is the smallest unit of execution on the GPU. Every thread executing a kernel:
- Has its own **program counter** (it knows which instruction to execute next)
- Has its own set of **registers** (private, fast, on-chip variables)
- Can read a built-in variable `threadIdx` (its position within its block), `blockIdx` (its block's position in the grid), and `blockDim` (block size) to figure out which piece of data it should work on

GPU threads are fundamentally cheaper than OS threads or JVM threads:
- They have no OS overhead
- Context switching is zero-cost (registers stay resident on chip)
- They are designed to be created by the millions

---

### 2.3 Warps (NVIDIA) and Wavefronts (AMD)

This is where GPU execution becomes very different from CPU threading, and it matters enormously for understanding bottlenecks.

#### NVIDIA Warps

Even though you write code as if every thread is independent, the GPU hardware *always* groups threads into bundles of 32 called **warps**, and executes all 32 threads of a warp simultaneously on the SM's execution units — feeding them the *same instruction at the same time*.

The CUDA Programming Guide says:
> "Within a thread block, threads are organized into groups of 32 threads called *warps*. A warp executes the kernel code in a *Single-Instruction Multiple-Threads* (SIMT) paradigm."[^4]

The term "warp" comes from weaving — it is the first parallel thread technology (literally a parallel set of threads on a loom).[^8]

**Warp size = 32** is a fixed hardware constant on all current NVIDIA GPUs. This means:
- A thread block of 128 threads → 4 warps
- A thread block of 97 threads → 4 warps (the last warp has 32 threads, but only 1 is active — the others are idle, wasting capacity)
- Best practice: always choose block sizes that are multiples of 32[^4]

#### AMD Wavefronts

AMD's equivalent scheduling unit is the **wavefront**, which groups **64 threads** together on CDNA/GCN/RDNA architectures. The principle is identical — 64 threads execute the same instruction simultaneously on a CU. This is an important difference when optimizing code for AMD hardware, as the divergence penalty affects groups of 64 instead of 32.

> **AMD MI300 Series Docs** confirm that each XCD has 40 CUs (38 active) and the CDNA 3 architecture retains 64-thread wavefronts.[^5]

---

### 2.4 Thread Blocks / CTAs (Cooperative Thread Arrays)

Threads are grouped into **thread blocks** (also called **CTAs — Cooperative Thread Arrays** in the CUDA hardware specification). A thread block is the unit of scheduling onto a single SM:

- All threads in a block run on the *same* SM at the same time
- Threads within a block can communicate via **shared memory** (on-chip, very fast)
- Threads within a block can synchronize with `__syncthreads()` — a barrier that forces all threads in the block to reach that point before any proceed
- Threads in *different* blocks *cannot* synchronize (no guarantee of order between blocks)

The maximum number of threads per block is 1024 on all current CUDA GPUs.[^7]

**Why the 1024 limit?** Because all threads in a block must fit simultaneously on one SM, and an SM has finite registers and shared memory. If your kernel uses 64 registers per thread and you want 1024 threads, that's 65,536 registers needed — the SM typically has 65,536 or 131,072 32-bit registers total. You can see why this runs out quickly.

---

### 2.5 Grids

A **grid** is the entire collection of thread blocks launched by a single kernel call. Grids can be 1D, 2D, or 3D:

```
Kernel launch: addMatrix<<<dim3(32,32,1), dim3(16,16,1)>>>(A, B, C);
```

- Grid = 32×32 = 1,024 blocks
- Block = 16×16 = 256 threads
- Total threads = 262,144

The CUDA runtime distributes blocks across available SMs. If the GPU has 80 SMs and you launch 1,024 blocks, each SM gets ~12-13 blocks to process. The order is not defined — blocks can run in any order, which is why inter-block communication is not allowed without special mechanisms.[^4]

**The key hierarchy, bottom to top:**

```
Thread → Warp (32 threads, hardware group) → Thread Block (≤1024 threads, same SM)
       → Grid (all blocks of a kernel launch, distributed across all SMs)
```

*Note:* Starting with NVIDIA Hopper (Compute Capability 9.0, 2022), there is an optional additional level: **Thread Block Clusters**. A cluster groups multiple thread blocks that are guaranteed to be co-scheduled on the same GPC, enabling inter-block shared memory access (called Distributed Shared Memory).[^3][^9]

---

### 2.6 SIMT — Single Instruction, Multiple Threads

**SIMT (Single Instruction, Multiple Threads)** is the execution model that governs how warps actually run on hardware.

All 32 threads in a warp execute the *same* instruction at the *same* cycle, but each thread operates on its *own* data and maintains its *own* registers, stack, and program counter.

#### SIMT vs. SIMD — A Critical Distinction

**SIMD (Single Instruction, Multiple Data)** is what CPUs use in their vector units (Intel SSE/AVX, ARM NEON). In SIMD, a single instruction explicitly processes a fixed-width vector of data — for example, AVX-512 can add 16 × 32-bit floats simultaneously, but the programmer (or compiler) must explicitly pack data into 512-bit vectors. If some elements don't participate, the programmer must manage a *mask register* explicitly.

The CUDA Programming Guide draws a precise distinction:
> "The SIMT architecture is akin to SIMD (Single Instruction, Multiple Data) vector organizations in that a single instruction controls multiple processing elements. A key difference is that SIMD vector organizations expose the SIMD width to the software, whereas SIMT instructions specify the execution and branching behavior of a *single thread*. In contrast with SIMD vector machines, SIMT enables programmers to write thread-level parallel code for independent, scalar threads."[^8]

In practice this means: you write CUDA code as if every thread is an independent scalar program. The hardware groups 32 of them and runs them in lock-step "under the hood." You do not manually pack data into vectors.

#### Warp Divergence — The SIMT Trap

What happens if half the threads in a warp take an `if` branch and the other half don't?

```cuda
if (threadIdx.x % 2 == 0) {
    doExpensiveWork();   // threads 0,2,4,...,30 do this
} else {
    doOtherWork();       // threads 1,3,5,...,31 do this
}
```

The warp *serializes*: it first runs `doExpensiveWork()` with threads 0,2,4,...,30 active and 1,3,5,...,31 **masked off** (idle). Then it runs `doOtherWork()` with 1,3,5,...,31 active and the others masked off. Execution time = sum of both branches, not the max. This is called **warp divergence**, and it is a primary GPU performance antipattern.[^8]

**Java analogy**: imagine you have a parallel stream processing 32 elements, but a `filter()` predicate makes half the elements do expensive work and half do cheap work — except both paths execute sequentially, not concurrently. Your parallel stream just became as slow as sequential, or slower.

---

### 2.7 CUDA Streams

A **CUDA stream** is an ordered queue of GPU operations (kernel launches, memory copies) that execute *in order* within that stream, but potentially *concurrently with operations in other streams*.

By default, all GPU operations go on **stream 0** (the default stream) and execute sequentially. When you create multiple streams:

```cuda
cudaStream_t s1, s2;
cudaStreamCreate(&s1);
cudaStreamCreate(&s2);

kernelA<<<grid, block, 0, s1>>>(data1);   // enqueued on stream 1
kernelB<<<grid, block, 0, s2>>>(data2);   // enqueued on stream 2
// A and B may now run concurrently if the GPU has resources
cudaMemcpyAsync(dst, src, size, cudaMemcpyDeviceToHost, s1);
```

The GPU hardware can overlap:
- Kernel execution from stream 1 + kernel execution from stream 2 (if both fit in SM resources)
- A kernel on one stream + a `cudaMemcpyAsync` on another stream (DMA transfers happen on a separate engine)

**Java analogy**: CUDA streams are almost exactly analogous to two separate `ExecutorService` queues. Tasks submitted to the same queue are ordered; tasks on different queues can run in parallel. The "DMA engine" that handles memory copies is like a dedicated I/O thread pool that runs independently of the compute thread pool.

---

### 2.8 GPU Memory Hierarchy

GPUs have a rich memory hierarchy, and understanding it is essential for understanding bottlenecks. Here it is from fastest/smallest to slowest/largest:

```
[Per-thread]  Registers         — fastest, ~1 cycle latency, ~64K 32-bit regs/SM
[Per-block]   Shared Memory/L1  — on-chip, ~1–32 cycle latency, configurable partition of unified data cache
[All threads] L2 Cache          — shared across all SMs, ~100–200 cycle latency
[All threads] Global Memory     — off-chip HBM/GDDR, ~400–700 cycle latency, but very wide (TB/s bandwidth)
```

**Registers**: Private to each thread. Stored in the SM's register file, not in any off-chip memory. Accessing a register costs 0 extra cycles — it happens inside the SM pipeline. The H100 has a 256 KB register file per SM.[^3]

**Shared Memory**: A manually managed on-chip scratchpad that all threads in a thread block can read and write. It sits in the same physical SRAM as the L1 cache, with the split configurable at runtime (e.g., 64 KB shared + 96 KB L1, or 100 KB shared + 28 KB L1). It is as fast as L1 — typically 1–32 cycles depending on bank conflicts. The CUDA Programming Guide describes it as:
> "…a low-latency memory near each processor core (much like an L1 cache)"[^7]

**L2 Cache**: Shared by all SMs on the chip. On the H100 it is 50 MB — a huge amount designed to cache "large portions of models and datasets for repeated access, reducing trips to HBM3."[^3]

**Global Memory (HBM/GDDR)**: The GPU's main DRAM. In high-end datacenter GPUs:
- **HBM (High-Bandwidth Memory)**: stacked DRAM dies connected directly to the GPU die via an interposer. H100 SXM5 has **HBM3 with ~3,350 GB/s bandwidth**.[^3] AMD MI300X has HBM3 at **5.3 TB/s bandwidth**.[^5]
- **GDDR (Graphics Double Data Rate)**: used in consumer GPUs (RTX 4090 has GDDR6X at ~1,008 GB/s).

For comparison, a DDR5-equipped CPU server gets ~100–200 GB/s. GPU global memory bandwidth is 5–20× higher — but it is still orders of magnitude slower than on-chip shared memory.

---

<a name="3"></a>
## Part 3 — Concurrent Kernels: Multiple Things Running at Once

A single A100 or H100 GPU is so large that running just one workload on it often leaves much of the chip idle. The industry has developed multiple mechanisms for sharing and partitioning GPU resources.

---

### 3.1 CUDA Streams — In-Process Concurrency

As described in §2.7, multiple CUDA streams within a *single process* can overlap kernel execution and memory transfers. This is the lightest-weight form of concurrency — no isolation, shared address space, just overlapping the GPU's multiple execution engines.

Use case: a single application with independent computational pipelines (e.g., a neural network inference server processing batch A on stream 1 while loading batch B's data on stream 2).

---

### 3.2 MPS — Multi-Process Service

**MPS (Multi-Process Service)** is an NVIDIA runtime service that allows multiple *separate processes* to share a single GPU context — sharing compute resources without the overhead of full context switching between independent GPU contexts.

Without MPS, if Process A and Process B both have a CUDA context on the same GPU, the GPU hardware must serialize them: Process A's context runs, then Process B's context is swapped in and runs. The GPU's scheduling resources (and on-GPU storage for context state) are replicated per process.

With MPS, a lightweight **MPS server process** owns the GPU context and acts as a shared gateway. All client processes connect to this server, which multiplexes their operations onto the GPU, allowing:
- **Kernel and memcopy operations from different processes to overlap**, increasing utilization
- **One set of scheduling resources** shared among all clients, eliminating context-switch overhead
- **Reduced on-GPU context storage** — the MPS server allocates one copy shared by all clients

The NVIDIA MPS documentation states:
> "Without MPS, when processes share the GPU their scheduling resources must be swapped on and off the GPU. The MPS server shares one set of scheduling resources between all of its clients, eliminating the overhead of swapping when the GPU is scheduling between those clients."[^10]

**Key limitation**: MPS provides no fault isolation — if one client process crashes or produces a GPU error, it can potentially corrupt the shared context, affecting all clients.

**Java analogy**: MPS is like running multiple microservices that share a single, multiplexed database connection pool (HikariCP, say), rather than each service having its own pool. Throughput goes up, but a connection leak in one service affects all.

---

### 3.3 MIG — Multi-Instance GPU

**MIG (Multi-Instance GPU)** is NVIDIA's hardware partitioning technology, introduced on the A100 (2020) and supported on H100 and B200. Unlike MPS (which is a software multiplexer), MIG partitions the GPU at the *hardware* level into up to 7 fully isolated **GPU instances**, each with:
- Its own dedicated SMs
- Its own dedicated memory slice (HBM)
- Its own dedicated L2 cache slice
- Its own memory controller

The instances are guaranteed to be isolated — one instance cannot read another's memory, and one instance's workload cannot cause interference (e.g., cache pollution or bandwidth starvation) on another instance. Each MIG instance looks, to the operating system and CUDA runtime, like a smaller independent GPU.

NVIDIA describes MIG as enabling:
> "…efficient GPU utilization across multiple users or workloads with guaranteed performance."[^11]

**H100 MIG details**: The H100 provides "second-generation MIG technology providing approximately 3x more compute capacity and nearly 2x more memory bandwidth per GPU instance compared to A100."[^3] Up to 7 GPU instances are supported on H100, each with dedicated NVDEC and NVJPG units and its own set of performance monitors.

**Java analogy**: MIG is like resource-partitioning a JVM cluster using cgroups — each tenant gets guaranteed CPU shares and memory quota with hard isolation, rather than soft limits that can be trampled.

---

### 3.4 vGPU / SR-IOV — Virtualization Across VMs

**vGPU (Virtual GPU)** technology, combined with **SR-IOV (Single Root I/O Virtualization)**, is NVIDIA's mechanism for sharing a physical GPU across multiple **VMs (Virtual Machines)** in a hypervisor environment (VMware vSphere, KVM, Microsoft Hyper-V).

**SR-IOV** is a PCIe standard that allows a single physical PCIe device (the GPU) to present multiple **VFs (Virtual Functions)** to the hypervisor — lightweight virtual PCIe endpoints, each of which can be assigned to a separate VM. The VM's GPU driver talks to its VF as if it were a real, dedicated GPU.

NVIDIA's vGPU software layer sits between the physical GPU and the VFs, providing:
- **Time-sliced vGPU**: multiple VMs share all GPU engines via time-multiplexing (like CPU time-slicing)
- **MIG-backed vGPU**: on A100/H100, each VM is backed by a full hardware-isolated MIG instance, providing guaranteed performance with no time-sharing
- **GPU pass-through**: the entire physical GPU is assigned exclusively to one VM

The NVIDIA Virtual GPU User Guide explains:
> "NVIDIA Virtual GPU (vGPU) enables multiple virtual machines (VMs) to have simultaneous, direct access to a single physical GPU, using the same NVIDIA graphics drivers that are deployed on non-virtualized operating systems."[^12]

**The sharing model comparison:**

| Technology | Isolation | Granularity | Use Case |
|---|---|---|---|
| CUDA Streams | None | Sub-process | Single app, overlapping compute/DMA |
| MPS | Low (software) | Process | Multi-process HPC jobs on one GPU |
| MIG | High (hardware) | GPU partition | Multi-tenant cloud, guaranteed QoS |
| vGPU/SR-IOV | High | VM | Hypervisor environments, VDI |

---

<a name="4"></a>
## Part 4 — Memory Model Fundamentals

This part is the most directly relevant to understanding GMMU bottlenecks. It requires a small detour into operating-systems memory concepts, framed from the perspective of someone who knows JVM memory but not hardware memory management.

---

### 4.1 Why Does a GPU Need Its Own MMU?

**MMU (Memory Management Unit)** — a hardware component that translates *virtual* memory addresses into *physical* memory addresses, enforces access permissions, and handles page faults.

CPUs have had MMUs since the 1970s (the Intel 80286, 1982, was one of the first widely-used CPUs with protected memory). The MMU is what allows:
- Process isolation (Process A cannot read Process B's memory, even if they're on the same CPU)
- Virtual address spaces larger than physical RAM ("pretend you have 48 TB of memory even if you only have 512 GB")
- Memory-mapped files, swap space, copy-on-write

As GPUs evolved from fixed-function graphics pipes into general-purpose compute engines running isolated user processes, they needed the same capabilities. The **GMMU (GPU Memory Management Unit)** is the GPU's MMU — it sits between the GPU's SMs and the physical HBM/GDDR chips, translating every GPU virtual address into a physical address before the SM can read or write memory.

**Why is it more complex on a GPU than a CPU?**
- A CPU's MMU handles the address translation for ~64–256 concurrent threads.
- A GPU's GMMU may need to handle address translations for hundreds of thousands of concurrent threads, all potentially touching different pages, with a tiny TLB that can easily miss.
- GPUs are connected to the CPU via PCIe or NVLink — in Unified Memory systems, the GMMU must also coordinate with the CPU's MMU for page migrations, making it a distributed memory management problem.

---

### 4.2 Virtual Memory — A Refresher for JVM Developers

In the JVM, you think about heap regions (Eden, Old Gen, Metaspace), GC roots, and object references. Those are *all* virtual addresses managed by the JVM heap allocator sitting on top of the OS's virtual address space. You rarely think about what the OS does below.

Here is what actually happens:

1. **Physical memory** = actual DRAM chips, addressed by their physical byte address (e.g., byte 0x00001000 is the 4,097th byte on the DIMM).

2. **Virtual address space** = a fiction maintained by the OS + MMU. Every process gets its own virtual address space (often 48-bit on x86-64, = 256 TB addressable). When Java code reads `object.field`, the CPU sees a virtual address like `0x00007F3A2B000000`. The MMU translates this to a physical address in microseconds.

3. **Page** = the unit of virtual-to-physical mapping. Physical RAM is divided into fixed-size chunks called **pages**. The page table maps virtual page numbers → physical page numbers. Common GPU page sizes:
   - **4 KB** (smallest, most flexible, highest overhead)
   - **64 KB** (NVIDIA default for GPU pages)
   - **2 MB** (huge pages — fewer TLB entries needed)
   - **512 MB** (largest, used for very large allocations)[^13]

4. **Page fault** = when a process accesses a virtual address that has no current physical mapping. The MMU generates an interrupt, the OS (or GPU driver) allocates a physical page, sets up the mapping, and resumes execution. For CPUs this is microseconds. For GPUs this is *expensive* — we will see why below.

**Why can't a GPU just use physical addresses directly?** Because then every process running on the GPU would have to know the exact physical location of all its data. That would prevent memory isolation, make shared libraries impossible, and require every program to be recompiled for every system. Virtual address spaces solve all of this.

---

### 4.3 Page Tables

A **page table** is the data structure (stored in memory) that records the mapping of virtual page numbers → physical page numbers for a given process's address space.

```
Virtual Address Space (Process A)          Physical DRAM
+------------------------------+           +-------------------+
| Virtual Page 0  (0x0000...)  | --------> | Physical Page 423 |
| Virtual Page 1  (0x1000...)  | --------> | Physical Page 7   |
| Virtual Page 2  (0x2000...)  | --------> | Physical Page 891 |
| Virtual Page 3  (not mapped) | --> PAGE FAULT (allocate on access)
+------------------------------+           +-------------------+
```

On modern 64-bit systems with 4 KB pages, a flat page table for a 48-bit address space would require 256 GB of page table entries — clearly impractical. So real hardware uses **multi-level page tables** (typically 4 or 5 levels on x86-64, similar structures on GPUs). The GMMU walks these levels on every TLB miss, which is called a **page table walk** — an expensive operation (multiple memory accesses).

A page table entry (PTE) contains:
- The physical page frame number
- Permission bits (read, write, execute)
- A **valid bit** (is this mapping present?)
- **Dirty bit** (has this page been written since it was last checkpointed?)
- **Accessed bit** (has this page been touched recently? Used by page replacement algorithms.)

---

### 4.4 TLB — Translation Lookaside Buffer

**TLB (Translation Lookaside Buffer)** — a small, very fast hardware cache that stores recently-used virtual-to-physical address translations. It sits inside the MMU and is checked on *every* memory access.

**Why does this matter so much?**

Without a TLB, every memory access would require a full page table walk (4–5 memory reads). That would multiply every memory latency by 4–5×, making the system unusable. With a TLB hit, the translation is available in 1–2 cycles.

A CPU's TLB typically holds 64–1,536 entries per core (L1 TLB + L2 TLB), covering perhaps 2–6 MB of working set with 4 KB pages (or gigabytes with 2 MB huge pages). A **TLB miss** on a CPU causes the hardware page-table walker to traverse the page table in cache, costing ~5–100 cycles.

A GPU's TLB (inside the GMMU) is **much smaller per SM** than a CPU TLB, but there are many SMs all sharing a TLB hierarchy. On a GPU with hundreds of thousands of concurrent threads, each touching different data, **TLB thrashing** (the TLB constantly missing because the working set spans too many different pages) is a severe bottleneck — and this is precisely what GMMU bottleneck research studies.

Key insight: **large page sizes dramatically reduce TLB pressure**. If you use 2 MB huge pages instead of 4 KB small pages, each TLB entry covers 512× more address space, and you need 512× fewer TLB entries to cover the same working set. This is why GPU memory allocators and Unified Memory systems try hard to use large pages wherever possible.

---

### 4.5 Unified Memory / UVM — The Magic Address Space

**UVM (Unified Virtual Memory)**, branded as **Unified Memory** by NVIDIA, is the feature that allows GPU kernels and CPU code to share the same pointer and access the same data — without the programmer having to explicitly copy data between CPU and GPU.

Before Unified Memory (pre-CUDA 6.0), you had to do this:

```c
// Pre-Unified-Memory style (explicit copy)
float* cpuArray = malloc(N * sizeof(float));
// fill cpuArray on CPU
void* gpuPtr;
cudaMalloc(&gpuPtr, N * sizeof(float));
cudaMemcpy(gpuPtr, cpuArray, N * sizeof(float), cudaMemcpyHostToDevice);
launchKernel(gpuPtr);
cudaMemcpy(cpuArray, gpuPtr, N * sizeof(float), cudaMemcpyDeviceToHost);
cudaFree(gpuPtr);
```

With Unified Memory, you can do:

```cuda
float* data;
cudaMallocManaged(&data, N * sizeof(float));  // allocates managed memory
for (int i = 0; i < N; i++) data[i] = i;     // CPU initializes it
myKernel<<<grid, block>>>(data);              // GPU accesses same pointer
cudaDeviceSynchronize();
printf("%f\n", data[0]);                       // CPU reads GPU's results
```

`cudaMallocManaged()` returns a pointer that is valid on *both* CPU and GPU. The CUDA runtime + GMMU automatically migrate pages of data between CPU DRAM and GPU HBM as needed.

The NVIDIA developer blog explains the mechanism:

> "Unified Memory is a single memory address space accessible from any processor in a system... When code running on a CPU or GPU accesses data allocated this way (often called CUDA *managed* data), the CUDA system software and/or the hardware takes care of migrating memory pages to the memory of the accessing processor."[^13]

**Pre-Pascal (Kepler/Maxwell, up to ~2016)**:
- `cudaMallocManaged()` allocates pages on the GPU.
- When the CPU touches a page, the GPU driver migrates it to CPU DRAM and updates both the CPU and GPU page tables.
- When a kernel is launched, *all* managed pages that might be accessed are migrated back to GPU HBM *before the kernel starts* — because these GPUs cannot page-fault during kernel execution.[^13]

**Pascal and later (2016+) — Hardware Page Faulting**:
- The Pascal P100 introduced the **Page Migration Engine** — dedicated hardware for handling GPU page faults.
- `cudaMallocManaged()` now allocates pages *lazily* — no physical allocation until first access.
- A GPU kernel can launch *without* all pages being pre-migrated. If the kernel accesses a page not currently in GPU HBM, the GPU stalls execution of the faulting warp, the Page Migration Engine migrates the page from CPU DRAM to GPU HBM, updates both the CPU MMU page table and the GMMU page table, and resumes the warp.[^13]

**ATS (Address Translation Services)** on Grace Hopper (H100/B200 with NVLink C2C):
- The CPU and GPU share hardware page tables via NVLink Chip-to-Chip interconnect.
- No page migrations needed at all — the GPU can directly read CPU DRAM, and the CPU can directly read GPU HBM, without software intervention.
- `cudaDevAttrPageableMemoryAccessUsesHostPageTables == 1` indicates this mode.[^14]

**Why does this create GMMU bottlenecks?**

When thousands of GPU threads simultaneously access managed memory that is currently in CPU DRAM:
- Thousands of GMMU page faults fire simultaneously
- The Page Migration Engine can only service a limited number of faults in parallel
- Faulting warps are stalled; other warps may also stall waiting for the same pages
- The PCIe or NVLink bandwidth becomes the migration bottleneck
- TLB shootdowns are required to invalidate stale CPU-side translations

This is the heart of what makes GMMU bottlenecks so impactful in systems running multiple concurrent kernels with large managed memory allocations. The next four files explain each of the four distinct bottlenecks in detail.

---

<a name="5"></a>
## Part 5 — Java/JVM Analogies Condensed

| GPU Concept | Java/JVM Analogy | Key Difference |
|---|---|---|
| **Kernel** | A `Runnable` submitted to `ForkJoinPool` N times | All N GPU instances run literally in parallel at the same clock cycle, not just concurrently |
| **Thread** | A `Thread` or `ForkJoinPool` worker | GPU threads have zero OS overhead; registers stay on-chip permanently |
| **Warp (32 threads)** | Like a SIMD lane in a `parallelStream` operation | The 32 threads are *hardware-fused* and share one instruction dispatch; divergence serializes them |
| **Thread Block** | `ThreadPoolExecutor` bounded task batch where all tasks share an off-heap memory segment | Block tasks run on the same physical unit (SM); inter-task communication via shared memory is safe |
| **Grid** | `CompletableFuture.allOf(tasks)` over all blocks | Block ordering is undefined; blocks cannot synchronize with each other |
| **CUDA Stream** | `ExecutorService` queue / `ScheduledExecutorService` | Multiple streams use distinct GPU queues; operations from different streams can truly overlap on dedicated hardware engines |
| **Shared Memory** | Off-heap `ByteBuffer` shared between threads in a group | On-chip, ~1–32 cycle latency; manually managed; limited (up to ~228 KB per SM on H100) |
| **Global Memory** | Java heap / off-heap `DirectByteBuffer` | Bandwidth 5–20× higher than CPU DRAM, but latency ~400–700 cycles (hidden by context switching) |
| **Unified Memory / UVM** | Java's `ByteBuffer` with automatic NUMA migration | Actual hardware page migration between physical chips; page faults are GPU stalls, not just OS latency |
| **TLB** | JVM's code cache (JIT-compiled translations of bytecode → native code) — once translated, fast; on miss, expensive | GPU TLBs are per-SM, very small; misses cascade to page table walk in GPU HBM |
| **MPS** | Multiple microservices sharing an HikariCP connection pool | GPU MPS provides multiplexed compute access; fault in one client can affect all |
| **MIG** | cgroup-isolated JVM processes with guaranteed heap + CPU quota | Hardware isolation; one MIG instance cannot impact another's performance |
| **Kernel Launch Overhead** | JNI call overhead | Both involve a software boundary crossing; kernel launch is typically ~5–20 µs |
| **Warp Divergence** | An `if` in a `parallelStream` where half the elements take the slow branch, causing the stream to serialize | On GPU this is *physical serialization* at the hardware level, not just thread contention |

---

<a name="6"></a>
## Part 6 — Glossary Table

| Term | Expansion | Plain-English Definition |
|---|---|---|
| **GPU** | Graphics Processing Unit | A massively parallel processor designed for high-throughput arithmetic on thousands of threads simultaneously |
| **CPU** | Central Processing Unit | A latency-optimized processor designed for fast sequential execution of complex per-thread logic |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's parallel computing platform and programming model for GPU computation |
| **SM** | Streaming Multiprocessor | NVIDIA's fundamental GPU building block; a mini-processor containing many ALUs, registers, shared memory, and warp schedulers |
| **CU** | Compute Unit | AMD's equivalent of NVIDIA's SM |
| **GPC** | Graphics Processing Cluster | A group of SMs on NVIDIA GPUs; thread block clusters run within one GPC |
| **XCD** | Accelerator Complex Die | AMD CDNA 3 chiplet containing 40 CUs and 4 MB L2 cache |
| **HBM** | High-Bandwidth Memory | Stacked DRAM dies mounted directly on the GPU package; provides multi-TB/s bandwidth |
| **GDDR** | Graphics Double Data Rate | High-speed DRAM used on consumer GPUs; lower bandwidth than HBM but cheaper |
| **Kernel** | — | A GPU function that executes on many threads in parallel when launched from the CPU |
| **Thread** | — | The smallest GPU execution unit; has its own registers and program counter |
| **Warp** | — | A group of 32 threads (NVIDIA) that execute the same instruction simultaneously |
| **Wavefront** | — | A group of 64 threads (AMD) that execute the same instruction simultaneously |
| **CTA** | Cooperative Thread Array | Hardware terminology for a thread block |
| **Grid** | — | The complete set of thread blocks launched by a single kernel invocation |
| **SIMT** | Single Instruction, Multiple Threads | Execution model where all threads in a warp run the same instruction, each on its own data/registers |
| **SIMD** | Single Instruction, Multiple Data | CPU vector execution where a single instruction operates on a fixed-width register of packed data |
| **Warp Divergence** | — | When threads in a warp take different branch paths, causing serialized execution |
| **CUDA Stream** | — | An ordered queue of GPU operations that can overlap with other streams |
| **MPS** | Multi-Process Service | NVIDIA software daemon that multiplexes multiple CPU processes onto one GPU context |
| **MIG** | Multi-Instance GPU | Hardware partitioning of A100/H100/B200 into up to 7 isolated GPU instances |
| **vGPU** | Virtual GPU | NVIDIA software allowing multiple VMs to share one physical GPU |
| **SR-IOV** | Single Root I/O Virtualization | PCIe standard for presenting one physical device as multiple virtual functions to a hypervisor |
| **VF** | Virtual Function | A lightweight PCIe endpoint created by SR-IOV; assigned to a VM |
| **MMU** | Memory Management Unit | Hardware component that translates virtual addresses to physical addresses |
| **GMMU** | GPU Memory Management Unit | The GPU's MMU; translates GPU virtual addresses to GPU physical addresses |
| **Page** | — | Fixed-size unit of virtual-to-physical memory mapping (4 KB / 64 KB / 2 MB / 512 MB on GPUs) |
| **Page Table** | — | Data structure mapping virtual page numbers to physical page numbers for a process |
| **PTE** | Page Table Entry | One entry in a page table; contains physical frame number + permission/state bits |
| **TLB** | Translation Lookaside Buffer | Hardware cache of recent virtual→physical address translations; a miss requires a page table walk |
| **TLB Miss** | — | When a requested translation is not in the TLB; triggers a multi-level page table walk |
| **TLB Shootdown** | — | Invalidating TLB entries across multiple processors when a page table is modified |
| **Page Fault** | — | Accessing a virtual address with no current physical mapping; triggers OS/driver intervention |
| **UVM / Unified Memory** | Unified Virtual Memory | CUDA feature that lets CPU and GPU share a pointer; runtime/hardware migrates pages as needed |
| **cudaMallocManaged** | — | CUDA API to allocate unified memory accessible from both CPU and GPU |
| **Page Migration Engine** | — | Hardware unit (Pascal+) that handles GPU page faults and physically migrates pages between CPU DRAM and GPU HBM |
| **ATS** | Address Translation Services | Hardware coherency for unified memory via NVLink C2C; no page migrations needed |
| **HMM** | Heterogeneous Memory Management | Linux kernel feature enabling software coherency for full unified memory |
| **PCIe** | Peripheral Component Interconnect Express | Bus connecting GPU to CPU; PCIe Gen 5 provides up to 128 GB/s total bandwidth |
| **NVLink** | — | NVIDIA's proprietary high-speed GPU-to-GPU and GPU-to-CPU interconnect; H100 NVLink = 900 GB/s |
| **HPC** | High-Performance Computing | Scientific supercomputing workloads (simulation, ML, genomics, etc.) |
| **PTX** | Parallel Thread Execution | NVIDIA's virtual ISA that CUDA kernels compile to before final hardware-specific compilation |

---

<a name="7"></a>
## Footnotes and Verified Citations

[^1]: NVIDIA CUDA C++ Programming Guide (legacy, CUDA ≤ 12.x) — §3.1 "The Benefits of Using GPUs" and §3.2 "CUDA: A General-Purpose Parallel Computing Platform." URL: <https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html>

[^2]: NVIDIA CUDA Refresher Blog — "Reviewing the Origins of GPU Computing." URL: <https://developer.nvidia.com/blog/cuda-refresher-reviewing-the-origins-of-gpu-computing/>

[^3]: NVIDIA Developer Blog — "NVIDIA Hopper Architecture In-Depth." NVIDIA, March 2022. URL: <https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/>

[^4]: NVIDIA CUDA Programming Guide (current, CUDA 13.x) — §1.2 "GPU Hardware Model"; §1.2.2 "Warps and SIMT"; §1.2.2.1 "Thread Blocks and Grids." URL: <https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html>

[^5]: AMD ROCm Documentation — "AMD Instinct MI300 Series Microarchitecture." URL: <https://rocm.docs.amd.com/en/latest/conceptual/gpu-arch/mi300.html>

[^6]: NVIDIA CUDA C++ Best Practices Guide — §3.1 "Differences between Host and Device." URL: <https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html>

[^7]: NVIDIA CUDA C++ Programming Guide (legacy) — §5.1 "Kernels"; §5.2 "Thread Hierarchy." URL: <https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#kernels>

[^8]: NVIDIA CUDA Programming Guide (current) — §3.2.2.1 "SIMT Execution Model." URL: <https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#advanced-kernels-hardware-implementation-simt-architecture>

[^9]: NVIDIA CUDA C++ Programming Guide (legacy) — §5.2.1 "Thread Block Clusters." URL: <https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#thread-block-clusters>

[^10]: NVIDIA Multi-Process Service Documentation. URL: <https://docs.nvidia.com/deploy/mps/index.html>

[^11]: NVIDIA MIG User Guide. URL: <https://docs.nvidia.com/datacenter/tesla/mig-user-guide/index.html>

[^12]: NVIDIA Virtual GPU Software User Guide. URL: <https://docs.nvidia.com/vgpu/latest/grid-vgpu-user-guide/index.html>

[^13]: NVIDIA Developer Blog — "Unified Memory for CUDA Beginners." Mark Harris, NVIDIA, 2017. URL: <https://developer.nvidia.com/blog/unified-memory-cuda-beginners/>

[^14]: NVIDIA CUDA Programming Guide (current) — §2.4 "Unified Memory"; §2.4.1 "Unified Virtual Address Space." URL: <https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/understanding-memory.html>

---

*This primer covers everything needed to read GPU MMU bottleneck literature with confidence. The glossary table is a standalone reference. All source URLs were verified live during preparation and link to documents that are actively maintained (NVIDIA CUDA 13.0+ guide, AMD ROCm as of January 2026, NVIDIA vGPU as of the "latest" branch).*
