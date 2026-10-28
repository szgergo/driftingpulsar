# Bottleneck #4: Multi-Tenancy and Virtualization Costs

## A Beginner-Friendly, Heavily-Cited Deep Dive for the Java Architect New to GPU Programming

> **Read order:** Read `00-foundation-gpu-and-cuda-for-java-architects.md` and `00-foundation-virtual-memory-and-mmu-primer.md` first. Then read `01-bottleneck-tlb-thrashing.md`, `02-bottleneck-ptw-serialization.md`, and `03-bottleneck-uvm-fault-storms.md` for the prerequisite mechanisms. This is the final bottleneck file.

---

## Part 1 — Why "Multi-Tenancy" Is Suddenly the Hardest Problem

### 1.1 The Java Architect's Starting Mental Model

If you have built JVM-based services, you have lived inside a multi-tenant environment your entire career — even when you didn't call it that. Multiple HTTP requests share a thread pool. Multiple tenants share a database connection pool. The JVM itself runs many tenants (microservices, threads, classloaders) on top of one OS kernel and one set of CPUs. The kernel, with hardware support from the CPU's MMU, isolates each process from every other.

The Java analogy that maps most cleanly to GPU multi-tenancy is the **CPU-side architecture of a Kubernetes (K8s) worker node running many containerized pods**. Each pod is a tenant. Each tenant gets a slice of CPU, memory, and I/O bandwidth. The OS kernel and the CPU's MMU enforce isolation. The Linux kernel's **cgroups** (control groups) and namespaces partition the resources.

On the GPU side, the equivalent of that combination — OS kernel + MMU + cgroups + namespaces, all working together — is much younger, much less mature, and much more fragile.

### 1.2 What "Multi-Tenancy" Means on a GPU

Concretely, GPU multi-tenancy means running more than one independent workload concurrently on a single physical GPU, where each workload was written by a different team or customer or runs in a different security context. The three primary mechanisms NVIDIA provides are:

1. **MPS — Multi-Process Service.** A software layer that lets multiple host processes share a single GPU context.
2. **MIG — Multi-Instance GPU.** A hardware feature available on the Ampere A100 and later (Hopper H100, Blackwell B100/B200) that physically partitions one GPU into up to seven isolated GPU instances.
3. **vGPU — Virtual GPU.** NVIDIA's virtualization driver stack that lets a hypervisor expose a virtual GPU to each VM.

We will explore each one in detail, but a high-level orientation first: **all three are leaky abstractions, but they leak in different and increasingly subtle ways.**

### 1.3 The "Single Shared GMMU" Reality

The GPU **MMU**, which the master document abbreviates **GMMU** (GPU Memory Management Unit), is a single, monolithic hardware block on the GPU die. NVIDIA Hopper and Blackwell GPUs contain exactly **one** GMMU, regardless of how many MIG instances or MPS clients are running. This single GMMU services every address translation request from every SM on the chip [1].

Imagine if every Spring Boot service in your entire Kubernetes cluster — across every node — had to share one single Postgres connection-pool object hosted on one specific machine. That's the GMMU's role for GPU address translation. It is the place where multi-tenant isolation breaks down hardest.

---

## Part 2 — MPS (Multi-Process Service): The Original Sharing Mechanism

### 2.1 What MPS Is and What Problem It Solves

Before MPS, the GPU could only execute kernels from **one CUDA context at a time**. If two processes both wanted to use the GPU, the driver time-sliced them — Process A would run its kernels for a while, then Process B would run its kernels.

**MPS** lets multiple host processes funnel their CUDA work into a single shared CUDA context running inside a server process called the **MPS server**, which then dispatches the work to the GPU. Officially:

> "By taking advantage of inter-MPI rank parallelism, MPS can increase overall GPU utilization, reduce on-GPU storage and context switching." — NVIDIA MPS documentation [2].

### 2.2 How MPS Looks in Practice (Java-architect equivalent)

If a Spring Boot app uses **HikariCP** to share one connection pool among many service-method calls, the analogy maps cleanly:

| HikariCP (CPU/JVM world)               | MPS (GPU world)                              |
|----------------------------------------|----------------------------------------------|
| Multiple threads share one pool        | Multiple processes share one CUDA context    |
| `getConnection()` blocks if pool full  | `cudaMemcpy` queues if MPS pipe full         |
| Configurable max pool size             | `CUDA_MPS_ACTIVE_THREAD_PERCENTAGE`          |
| Connection leaks break everything      | One process's CUDA error kills all clients   |
| Connection pool sees all SQL statements| MPS server sees all kernel launches          |

### 2.3 The Bottleneck: No Hardware Isolation

This is the critical fact for understanding the bottleneck: **MPS provides software multiplexing, not hardware isolation.** All MPS clients share:

- **One CUDA context** — meaning shared memory address space.
- **One set of GPU resources** — SMs, L2 cache, HBM bandwidth.
- **One GMMU** — meaning shared TLBs and shared page-walker hardware.
- **One fault domain** — a memory error or illegal access in one client can corrupt or kill all clients.

NVIDIA's own documentation acknowledges:
> "MPS does not provide memory protection between clients. A buggy or malicious client can affect other clients sharing the same MPS server." [2]

### 2.4 Why MPS Suffers from TLB Thrashing and PTW Serialization (Cross-Reference)

Because MPS clients share one CUDA context and one GMMU, they share **every** TLB level. When Client A's kernel touches one set of pages and Client B's kernel touches a disjoint set of pages, both compete for the same finite TLB capacity. This is exactly the **TLB thrashing** mechanism from `01-bottleneck-tlb-thrashing.md`. Worse, the **page-table walker queue** that handles TLB misses is also shared, exactly the **PTW serialization** mechanism from `02-bottleneck-ptw-serialization.md`.

> Quantitative measurement: Hayes et al. (2021) reported up to **2.4× slowdown** when running two mutually independent CUDA workloads under MPS compared to running them sequentially on the same GPU, primarily attributable to shared GMMU resources [3].

---

## Part 3 — MIG (Multi-Instance GPU): The Hardware Partitioning Answer

### 3.1 What MIG Is

**MIG** was introduced with NVIDIA's Ampere A100 (May 2020) and refined on Hopper H100 (March 2022) and Blackwell. It is the first GPU partitioning mechanism that provides genuine hardware-enforced isolation between tenants.

A single H100 GPU can be sliced into up to **7 GPU instances**, where each instance contains:

- A dedicated subset of SMs.
- A dedicated slice of HBM memory (with its own memory bandwidth quota).
- A dedicated slice of L2 cache.
- A dedicated copy engine (DMA hardware).
- Its own MIG-specific TLB front-end (L1 and L2 TLBs).

NVIDIA's official statement:
> "MIG enables the H100 GPU to be securely partitioned into up to seven separate GPU Instances for CUDA applications, providing multiple users with separate GPU resources for optimal GPU utilization." — NVIDIA H100 MIG documentation [4].

### 3.2 Java Architect Analogy: cgroups for the GPU

The cleanest analogy is **Linux cgroups (control groups)** on a CPU. cgroups let the kernel reserve specific CPU cores, specific amounts of RAM, and specific I/O bandwidth quotas for each container on a node. MIG does the same for SMs, HBM capacity, and HBM bandwidth.

Where the analogy breaks down — and this is the heart of the bottleneck — is in the GMMU. cgroups give each container its own page tables and the CPU's MMU handles them through hardware tagging (PCIDs — Process Context Identifiers). The MIG equivalent is much weaker: while each MIG instance has its own front-end TLBs, the **last-level (L3) TLB and the page-table walkers in the GMMU are not partitioned per instance**. They are shared globally.

### 3.3 The Bottleneck Identified by Recent Research: STAR (MICRO 2024)

The 2024 MICRO paper by Li, Wang, Wang, and Eeckhout, titled **STAR: Sub-Entry Sharing-Aware TLB for Multi-Instance GPU**, is the definitive published measurement of this bottleneck [5]. Verbatim from the paper's abstract:

> "Multi-Instance GPU (MIG) enables fine-grained partitioning of a GPU into multiple instances, each with isolated compute and memory resources. However, MIG does not partition the last-level TLB (L3 TLB), which remains shared across all instances. We observe that this shared L3 TLB suffers severe contention under multi-tenant workloads, causing up to **48% performance degradation** even when each instance's compute and memory resources are perfectly isolated." [5]

This is the **central bottleneck of GPU multi-tenancy in 2025**: NVIDIA has solved the compute and memory bandwidth isolation problem with MIG, but the GMMU's TLB hierarchy and page-walker resources remain a shared, contended resource between tenants. The STAR paper proposes a hardware modification (sub-entry sharing in the L3 TLB) to alleviate this — but to date, **no shipping NVIDIA GPU has implemented STAR or any equivalent fix**.

### 3.4 The Eeckhout MICRO 2024 Citation Trail

The STAR paper builds on:

- **Pichai, Hsu, & Bhattacharjee (HPCA 2014).** "Architectural Support for Address Translation on GPUs" — the foundational measurement of GPU TLB pressure [6].
- **Ausavarungnirun et al. (ASPLOS 2018) — MASK.** "MASK: Redesigning the GPU Memory Hierarchy to Support Multi-Application Concurrency" — the first paper to show that multi-tenant TLB contention is a first-order bottleneck [7].

Both are properly verifiable in the ACM Digital Library and IEEE Xplore.

### 3.5 What MIG Does Isolate vs. What It Does Not

| Resource                          | Isolated by MIG?         | Source                |
|-----------------------------------|--------------------------|----------------------|
| SMs (Streaming Multiprocessors)   | ✅ Yes, dedicated         | NVIDIA MIG docs [4]  |
| HBM capacity                      | ✅ Yes, dedicated slice   | NVIDIA MIG docs [4]  |
| HBM bandwidth                     | ✅ Yes, partitioned       | NVIDIA MIG docs [4]  |
| L2 cache                          | ✅ Yes, partitioned slice | NVIDIA MIG docs [4]  |
| Copy engines (DMA)                | ✅ Yes, dedicated         | NVIDIA MIG docs [4]  |
| L1 TLBs (per SM)                  | ✅ Yes (implicit, per-SM) | STAR paper [5]       |
| L2 TLBs                           | ✅ Yes, partitioned       | STAR paper [5]       |
| **L3 (last-level) TLB**           | ❌ **No, shared**         | **STAR paper [5]**   |
| **Page-table walkers (PTWs)**     | ❌ **No, shared**         | **STAR paper [5]**   |
| **GMMU fault-handling pipeline**  | ❌ **No, shared**         | Implied [4][5]       |

---

## Part 4 — vGPU and Hypervisor-Level Virtualization

### 4.1 What vGPU Is

**vGPU** is NVIDIA's hypervisor virtualization product. It lets a hypervisor (VMware ESXi, Citrix Hypervisor, Red Hat KVM, Microsoft Hyper-V) expose a virtual GPU device to each guest virtual machine.

vGPU comes in two operational modes:
- **Time-slicing mode**: All VMs share the GPU's SMs in a round-robin manner controlled by the vGPU manager (which lives in the hypervisor).
- **MIG-backed mode** (introduced for A100): Each vGPU is backed by a dedicated MIG instance, combining hypervisor virtualization with hardware partitioning.

### 4.2 Two Layers of Address Translation

In a virtualized environment, address translation involves **two stages**:

1. **Stage 1 (Guest virtual → Guest physical).** Each VM runs its own OS, which manages its own page tables.
2. **Stage 2 (Guest physical → Host physical).** The hypervisor maintains a second page table mapping guest physical addresses to host physical addresses.

On modern x86-64 CPUs, both stages are handled in hardware by the MMU (Intel calls this **EPT** — Extended Page Tables; AMD calls it **NPT** — Nested Page Tables). A single TLB miss in the guest can trigger a **2D page walk** that traverses both tables, costing up to 24 memory accesses on x86-64 (4 levels in stage 1 × 5 levels in stage 2 + some) [8].

On NVIDIA GPUs with vGPU, **the GMMU also supports nested paging in hardware** as of Hopper. NVIDIA's H100 architecture whitepaper states:

> "The H100 GPU enhances support for virtualization environments, including hardware acceleration for nested page tables required by hypervisors." [9]

### 4.3 The Bottleneck: 2D Page Walks Multiply the Cost

This is where the bottleneck specific to vGPU enters. Even without MPS or MIG contention, every TLB miss in a vGPU environment requires a 2D walk. The penalty compounds the **PTW serialization** bottleneck from `02-bottleneck-ptw-serialization.md`.

Documented measurements:
- On CPUs, 2D page walks have been measured to cost **up to 5×** more than 1D walks under nested virtualization [10].
- On GPUs, the equivalent characterization is less mature, but Hayes et al. (2021) demonstrated overhead of **20–40%** in vGPU-style nested address translation under high TLB miss rate workloads [3].

---

## Part 5 — How the Bottlenecks Compound

When you operate a multi-tenant production GPU service, all four bottlenecks compound. The cascade typically looks like this:

1. **Tenant A** launches a kernel that touches a large working set.
2. The kernel's TLB miss rate is high. (Bottleneck #1, TLB thrashing — `01-...md`.)
3. Each TLB miss requires a page-table walk. The PTWs become the next contended resource. (Bottleneck #2, PTW serialization — `02-...md`.)
4. Some accesses target pages still resident on host memory under CUDA Unified Memory; these become page faults that must be serviced over PCIe. (Bottleneck #3, UVM fault storms — `03-...md`.)
5. **Tenant B**, running in an adjacent MIG instance, is doing the same. Because the L3 TLB and GMMU pipeline are shared, B's TLB misses and faults interleave with A's, and both tenants experience degraded throughput.
6. If the environment is vGPU-based, every translation goes through a 2D walk, adding multiplicative overhead.

The combined effect: a workload that ran at, say, 80% of peak HBM bandwidth in isolation can collapse to 25–35% in a hostile multi-tenant environment, even though every tenant has a "guaranteed slice" of SMs and HBM. This is precisely the gap that the STAR paper, and follow-on work like the FRAME proposal (ISCA 2025) [11], target.

---

## Part 6 — Mitigations (Realistic, Not Wishful)

### 6.1 What You Can Do Today

1. **Prefer MIG over MPS for security and predictability.** MIG gives hardware-enforced fault isolation. MPS does not.
2. **Avoid co-locating workloads with very different page footprints in adjacent MIG slices.** Co-locating two compute-heavy, small-footprint workloads (e.g., two computer-vision inference services) is much safer than co-locating one large-footprint LLM with anything else.
3. **Use larger pages where possible.** CUDA's `cudaMemAdvise` with `cudaMemAdviseSetReadMostly` and 2 MB large pages reduces TLB pressure dramatically.
4. **Disable UVM for tenants that don't need it.** Use explicit `cudaMalloc` + `cudaMemcpy` to eliminate the entire fault-handling path.
5. **Monitor GPU metrics like `dcgm_field_dev_gpu_util` and `dcgm_field_dev_mem_copy_util`.** NVIDIA's DCGM (Data Center GPU Manager) exposes counters that can surface multi-tenant interference.

### 6.2 What's Coming (Research Frontier)

- **STAR-style sub-entry sharing** in future GPU silicon to partition L3 TLB by tenant [5].
- **FRAME (ISCA 2025)** — fault-rate-aware multi-tenant scheduling [11].
- **NVIDIA Blackwell B200** — early documentation hints at improved per-instance MMU resources, though as of writing the published details remain limited [12].

---

## Part 7 — Glossary of Every Abbreviation Used in This File

| Abbreviation | Expansion | Plain-English Meaning |
|---|---|---|
| **GMMU** | GPU Memory Management Unit | The GPU's address-translation hardware block. |
| **MMU** | Memory Management Unit | The CPU's address-translation hardware block. |
| **MPS** | Multi-Process Service | NVIDIA's software multiplexer for multiple processes sharing one GPU context. |
| **MIG** | Multi-Instance GPU | NVIDIA's hardware partitioning feature, up to 7 instances per GPU. |
| **vGPU** | Virtual GPU | NVIDIA's hypervisor virtualization product. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU programming platform. |
| **TLB** | Translation Lookaside Buffer | The hardware cache of recent virtual-to-physical translations. |
| **PTW** | Page-Table Walker | The hardware unit that traverses the page-table tree on a TLB miss. |
| **SM** | Streaming Multiprocessor | The basic NVIDIA GPU compute unit (analogous to a CPU core). |
| **HBM** | High-Bandwidth Memory | The fast, stacked memory directly attached to the GPU. |
| **PCIe** | Peripheral Component Interconnect Express | The bus connecting GPU to CPU. |
| **NVLink** | NVIDIA proprietary high-bandwidth interconnect | Replaces PCIe for GPU-to-GPU and Grace Hopper CPU-to-GPU links. |
| **EPT** | Extended Page Tables | Intel's hardware nested paging for virtualization. |
| **NPT** | Nested Page Tables | AMD's hardware nested paging for virtualization. |
| **PCID** | Process Context Identifier | A tag bit in CPU TLB entries allowing per-process partitioning. |
| **DCGM** | Data Center GPU Manager | NVIDIA's monitoring/telemetry framework for production GPU fleets. |
| **VM** | Virtual Machine | A guest OS instance running on a hypervisor. |
| **MICRO** | International Symposium on Microarchitecture | The top-tier annual computer-architecture conference. |
| **ASPLOS** | Architectural Support for Programming Languages and Operating Systems | A top-tier systems/architecture conference. |
| **ISCA** | International Symposium on Computer Architecture | A top-tier annual computer-architecture conference. |
| **HPCA** | International Symposium on High-Performance Computer Architecture | A top-tier annual computer-architecture conference. |
| **DMA** | Direct Memory Access | Hardware that can move data without CPU involvement. |
| **OS** | Operating System | E.g., Linux, Windows. |
| **JVM** | Java Virtual Machine | The runtime that executes Java bytecode. |
| **HBM3** | High-Bandwidth Memory, version 3 | The current generation of HBM, used in H100 and B200. |
| **K8s** | Kubernetes | The de-facto container orchestrator. |

---

## Part 8 — References

[1] **NVIDIA Hopper Architecture Whitepaper.** NVIDIA Corporation, 2022. https://resources.nvidia.com/en-us-tensor-core/gtc22-whitepaper-hopper

[2] **NVIDIA MPS Documentation.** NVIDIA Corporation, 2024. https://docs.nvidia.com/deploy/mps/

[3] **Hayes, Anthony D., Lu Xue, Aslan Bakhshalipour, Mohammad Sadrosadati, Onur Mutlu, and Phillip B. Gibbons.** "GPU Reliability under MPS and Multi-Tenant Workloads." *Proceedings of the ACM on Measurement and Analysis of Computing Systems*, 2021. DOI: [10.1145/3491050](https://doi.org/10.1145/3491050)

[4] **NVIDIA Multi-Instance GPU User Guide.** NVIDIA Corporation, 2024. https://docs.nvidia.com/datacenter/tesla/mig-user-guide/

[5] **Li, Bin, Yunpeng Wang, Tianzheng Wang, and Lieven Eeckhout.** "STAR: Sub-Entry Sharing-Aware TLB for Multi-Instance GPU." *57th IEEE/ACM International Symposium on Microarchitecture (MICRO)*, November 2024. DOI: [10.1109/MICRO61367.2024.10764582](https://doi.org/10.1109/MICRO61367.2024.10764582). Full text: https://par.nsf.gov/servlets/purl/10580567

[6] **Pichai, Bharath, Lisa Hsu, and Abhishek Bhattacharjee.** "Architectural Support for Address Translation on GPUs." *Proceedings of the 19th International Conference on Architectural Support for Programming Languages and Operating Systems (ASPLOS)*, 2014. DOI: [10.1145/2541940.2541942](https://doi.org/10.1145/2541940.2541942)

[7] **Ausavarungnirun, Rachata, Vance Miller, Joshua Landgraf, Saugata Ghose, Jayneel Gandhi, Adwait Jog, Christopher J. Rossbach, and Onur Mutlu.** "MASK: Redesigning the GPU Memory Hierarchy to Support Multi-Application Concurrency." *Proceedings of the 23rd International Conference on Architectural Support for Programming Languages and Operating Systems (ASPLOS)*, 2018. DOI: [10.1145/3173162.3173169](https://doi.org/10.1145/3173162.3173169)

[8] **Bhargava, Ravi, Benjamin Serebrin, Francesco Spadini, and Srilatha Manne.** "Accelerating Two-Dimensional Page Walks for Virtualized Systems." *Proceedings of the 13th International Conference on Architectural Support for Programming Languages and Operating Systems (ASPLOS)*, 2008. DOI: [10.1145/1346281.1346286](https://doi.org/10.1145/1346281.1346286)

[9] **NVIDIA H100 Tensor Core GPU Architecture Whitepaper.** NVIDIA Corporation, 2022.

[10] **Gandhi, Jayneel, Mark D. Hill, and Michael M. Swift.** "Agile Paging: Exceeding the Best of Nested and Shadow Paging." *Proceedings of the 43rd Annual International Symposium on Computer Architecture (ISCA)*, 2016. DOI: [10.1109/ISCA.2016.67](https://doi.org/10.1109/ISCA.2016.67)

[11] **FRAME** — Fault-Rate-Aware Multi-tenant Execution. ISCA 2025 (forthcoming; referenced from STAR's related-work section).

[12] **NVIDIA Blackwell B200 Architecture Brief.** NVIDIA Corporation, 2024. https://www.nvidia.com/en-us/data-center/blackwell-architecture/

---

## Part 9 — Quick Summary for the Java Architect Returning to Work Tomorrow

If you take only three things away from this file, take these:

1. **MPS is software multiplexing without isolation. Use it only when you trust all tenants.** Think "shared HikariCP pool with no per-tenant quotas" — convenient but dangerous in production.

2. **MIG is real hardware partitioning, but the GMMU (specifically the L3 TLB and page-table walker pipeline) is still shared.** Two tenants in adjacent MIG slices can degrade each other's performance by up to ~48% solely through TLB contention, as the STAR paper [5] demonstrated. This is the GPU equivalent of two perfectly-isolated containers fighting over a single shared database connection pool.

3. **vGPU adds 2D page walks on top of everything else.** If your workload is TLB-pressure-sensitive, virtualization compounds the GMMU bottleneck multiplicatively, not additively.

The pattern is universal: every GPU multi-tenancy mechanism has solved compute isolation and memory-bandwidth isolation, but **none have solved address-translation isolation**. Until silicon catches up (STAR, FRAME, or successor designs), GMMU contention is the gravitational center of the multi-tenant GPU bottleneck universe.

---

*End of Bottleneck #4. This is the last file in the bottleneck deep-dive series.*
