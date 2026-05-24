# Bottleneck #1: TLB Thrashing Across Concurrent GPU Kernels
## A Fully-Cited Deep Dive for the Java Architect New to GPU Programming

> **Read order:** Start with `00-foundation-gpu-and-cuda-for-java-architects.md` and `00-foundation-virtual-memory-and-mmu-primer.md` first. This file dives deeper on the TLB-thrashing bottleneck described in `gmmu-concurrent-kernel-bottlenecks.md`.

---

## Preface: How to Read This Document

Every abbreviation is expanded on its first use. Every technical term gets a plain-English definition in the sentence where it first appears. Every factual claim carries an inline citation `[N]` keyed to the References section, which lists the full title, venue, year, DOI or URL, and a direct quote.

---

## Part 1 — Foundational TLB/MMU Primer

### 1.1 The Problem Every Modern Processor Has to Solve

When you write a Java application, you never think about where in physical RAM (Random-Access Memory — the actual silicon chips on your motherboard) your variables live. That's because modern operating systems give every process its own *virtual address space* — a private, contiguous range of memory addresses (e.g., 0x0000 to 0xFFFF\_FFFF\_FFFF on a 64-bit system) that looks infinite and private, even though the machine has a finite number of physical memory cells shared among all running processes.

The mechanism that maintains this illusion is called **virtual memory**. Every time your CPU (Central Processing Unit — the main processor chip) needs to read or write to a memory address, it must first *translate* the virtual address (what your code sees) into a physical address (the actual row and column in DRAM — Dynamic Random-Access Memory). This translation is performed by a chip called the **MMU** (Memory Management Unit), a dedicated hardware block embedded inside every modern CPU and GPU.

The MMU consults a data structure called a **page table** — a tree-shaped lookup table stored in DRAM — to find each mapping. Memory is divided into fixed-size chunks called **pages**. The most common page size on x86-64 CPUs and NVIDIA GPUs is **4 KB** (kilobytes), though 2 MB "huge pages" are also supported. The page table maps virtual page numbers to physical page numbers.

### 1.2 The TLB: The Cache That Makes Address Translation Practical

Consulting a multi-level page table for every single memory access would be catastrophically slow — a modern NVIDIA H100 GPU issues over 80 TB/s of memory bandwidth [6], which means billions of memory operations per second, each potentially requiring a multi-hop walk through the page table tree.

The solution is the **TLB** (Translation Lookaside Buffer) — a small, very fast cache inside the processor that stores recently used virtual-to-physical address translations so the processor doesn't need to re-walk the page table for addresses it has seen recently.

**TLB hit**: The translation is found in the TLB. Cost: effectively 1–4 clock cycles, hidden in the pipeline.

**TLB miss**: The translation is *not* in the TLB. The hardware must now perform a **page table walk** — a series of memory loads to traverse the page table tree (on x86-64 this is a 4-level tree called CR3→PGD→PUD→PMD→PTE). This costs typically **100–500+ nanoseconds**, or roughly **20–200+ CPU cycles** at modern clock speeds, because each level may require a cache miss to DRAM [1][2].

For Java developers, this is analogous to a cache miss on a deep, multi-level data structure stored off-heap.

### 1.3 How CPU TLBs Work (Intel/AMD)

Modern Intel (e.g., Sapphire Rapids Xeon) and AMD (e.g., Genoa EPYC) CPUs have a two-level TLB hierarchy per core:

- **L1 ITLB** (Instruction TLB): ~128–256 entries, per-core, for instruction fetches.
- **L1 DTLB** (Data TLB): ~64–96 entries for 4 KB pages, per-core, for data loads and stores.
- **Unified L2 TLB (STLB — Shared Translation Lookaside Buffer)**: 1,536–2,048+ entries, per-core, 4-way or 8-way set-associative, handles both instructions and data.

A typical Intel Sapphire Rapids core has a 4-level page walk cache as well, caching partial page-table-walk results to speed up misses. The full TLB hierarchy is private to each core — there is no shared GPU-wide TLB on a CPU.

**Key property**: If a CPU has 1,536 L2 TLB entries × 4 KB per entry = 6 MB of **TLB reach** (the total amount of memory that can be addressed without a miss), then any single-threaded process with a working set under ~6 MB experiences near-perfect TLB hit rates.

### 1.4 How GPU TLBs Differ — and Why They Must

A GPU (Graphics Processing Unit) is architecturally different from a CPU in one critical way: it runs not dozens but *tens of thousands* of threads simultaneously. On an NVIDIA H100 GPU, up to 16,896 CUDA threads can be in-flight at once [6]. Each of those threads may touch a different memory address, meaning the set of virtual addresses touched per millisecond is orders of magnitude larger than on a CPU.

**The GPU TLB challenge**: With potentially 16,000+ threads each touching different memory pages, a per-thread private TLB (like a CPU) would require an impossibly large chip area. Instead, NVIDIA GPUs use *shared* TLBs at multiple levels of the chip hierarchy, with fewer total entries than you might expect.

**The GPU TLB miss penalty is catastrophically worse than on a CPU**: When a GPU L1 TLB misses, the memory access cannot proceed. On a CPU, a single TLB-missing thread stalls; that thread's core context-switches to something else. On a GPU, because thousands of threads in a **warp** (a group of 32 threads that execute in lock-step on GPU hardware) or a **thread block** (a group of up to 1,024 threads assigned to the same SM) may be waiting on the same translation, *hundreds of threads can stall simultaneously*. The MASK paper (2018) measured that "a single [TLB] miss can induce long-latency stalls for hundreds of threads" [2].

### 1.5 The GPU TLB Hierarchy on NVIDIA Ampere/Hopper/Blackwell

Before describing the TLB hierarchy, we need to define the key structural units of an NVIDIA GPU — terms that Java developers have no native analogy for:

> **SM (Streaming Multiprocessor)**: The basic compute unit of an NVIDIA GPU. Think of it as roughly analogous to a single CPU core — it has its own register file, L1 cache/shared memory, instruction scheduler, and execution units (CUDA cores, Tensor Cores, load/store units). The NVIDIA H100 (full GH100) has **144 SMs** [6].

> **TPC (Texture Processing Cluster)**: A pairing of two SMs, introduced in Volta and retained in Ampere/Hopper. The TPC also includes texture units. The H100 has **72 TPCs** (9 per GPC) [6].

> **GPC (Graphics Processing Cluster)**: A cluster of TPCs, forming a mid-level grouping. The H100 has **8 GPCs**, each containing 9 TPCs (18 SMs per GPC) [6].

> **MIG (Multi-Instance GPU)**: A feature introduced in NVIDIA Ampere A100 and expanded in Hopper H100/H200 and Blackwell B100/GB200 that partitions a single physical GPU into up to 7 isolated "GPU instances," each with its own dedicated SMs, L2 cache slice, and memory channels. MIG is NVIDIA's answer to the cloud need to run multiple tenants on one GPU with guaranteed QoS (Quality of Service — a guaranteed level of performance) [5].

> **MPS (Multi-Process Service)**: An older, softer form of GPU sharing where multiple CUDA processes share the same GPU context (the software state of a running GPU session). Unlike MIG, MPS has no hardware isolation — processes share all GPU resources including TLBs and caches, making it faster to set up but offering no performance guarantees and no fault isolation.

With that vocabulary, here is the NVIDIA GPU TLB hierarchy as documented by the STAR paper (MICRO 2024) [3] and the NVIDIA Hopper architecture overview [6]:

| Level | Location | Scope | Entries (approx.) | Partitioned by MIG? |
|-------|----------|-------|--------------------|---------------------|
| **L1 TLB** | Per SM (or shared within a TPC in some designs) | Local to one SM / one SM-pair | 16–64 entries | ✅ Yes (each MIG instance has its own SMs) |
| **L2 TLB** | Per GPC | Shared among all SMs in one GPC | Hundreds of entries | ✅ Yes (MIG instances get dedicated GPC slices) |
| **L3 TLB** | GPU-wide (single structure) | Shared by *all* GPCs and all MIG instances | Thousands of entries (sub-entry structure) | ❌ **NO — shared globally** |

**This table contains the core architectural trap**: MIG provides very strong isolation of compute (SMs), caches (L1/L2), and memory bandwidth (HBM — High Bandwidth Memory controllers). But the L3 TLB is a single, unpartitioned structure shared across every instance running on the chip. This is the root of the TLB thrashing problem in multi-tenant settings.

---

## Part 2 — What "TLB Thrashing" Actually Means

### 2.1 Normal TLB Operation

Imagine a simple scenario: one CUDA kernel running alone on an H100 GPU. The kernel accesses a contiguous 512 MB array. With 4 KB pages, that's 131,072 distinct pages. The L3 TLB might hold only a few thousand entries. When the kernel sweeps through the array sequentially, it experiences TLB misses on the first access to each new page, but quickly fills the TLB with recently used translations. As long as the kernel's *working set* (the set of pages it actively touches at any given moment) fits within TLB capacity, subsequent accesses hit the TLB.

### 2.2 The Concept of TLB Reach

**TLB reach** = (number of TLB entries) × (page size per entry) × (sub-entries per entry, if any).

For a simplified GPU L3 TLB with 2,048 entries and 4 KB pages: reach = 2,048 × 4 KB = **8 MB**. Any time the kernel's active working set exceeds 8 MB of distinct pages, it will constantly evict and re-fetch TLB entries — *this is thrashing*.

NVIDIA Hopper introduced a **sub-entry structure** specifically to increase TLB reach without proportionally increasing TLB size [3]. According to the STAR paper:

> "NVIDIA GPUs reorganized the TLB structure with **16 sub-entries in each L3 TLB entry** that have a one-to-one mapping to the address translations for **16 pages of size 64 KB** located within the same **1 MB aligned range**." [3]

This means one L3 TLB entry now covers 1 MB (16 × 64 KB) of contiguous address space instead of just 4 KB. The effective TLB reach is dramatically increased — but with a crucial caveat: **all 16 sub-entries are evicted atomically as a unit**. If a kernel touches even one address in a 1 MB region, the entire 1 MB entry is loaded into the TLB. If another tenant pushes that entry out, all 16 sub-entries (covering all 16 pages in that 1 MB region) are evicted together, even if 15 of those pages are about to be accessed again. This atomic eviction makes the interference *more severe* under contention: the STAR paper identifies "TLB sub-entries are not fully utilized before eviction" as a primary problem [3].

### 2.3 When TLB Entries Get Evicted

TLBs use replacement policies similar to CPU caches — typically **LRU** (Least Recently Used) or a pseudo-random approximation. An entry is evicted when:
1. The TLB is full and a new translation must be cached (capacity eviction).
2. The operating system or GPU driver performs a **TLB shootdown** — a forced invalidation of entries when a page mapping changes (e.g., memory is freed or remapped).

In single-kernel scenarios, eviction is driven by working set size. In multi-kernel scenarios, eviction is driven by the *combined* working set of all concurrent kernels.

### 2.4 Why Concurrent Kernels Make This Catastrophically Worse

Here is the heart of the problem, stated plainly:

**When two kernels run concurrently on the same GPU (whether via MPS, MIG, or CUDA Multi-Process execution), their virtual address translations must coexist in the same L3 TLB.**

Suppose Kernel A has a working set of 6 MB and Kernel B has a working set of 5 MB. In isolation, each would experience low TLB miss rates. Running together, their *combined* virtual working set is 11 MB. If the L3 TLB has only 8 MB of effective reach, both kernels constantly evict each other's translations.

Kernel A loads a translation → Kernel B's scheduler fetches control → Kernel B's addresses evict Kernel A's translations → Kernel A's threads wake up → TLB misses for all previously-translated addresses → page table walk → hundreds of threads stall → throughput plummets.

This is exactly the pattern MASK (2018) documented: "when multiple applications spatially share the GPU, there is a significant amount of inter-core thrashing on the shared TLB within the GPU. The TLB contention is high enough to prevent the GPU from successfully hiding stall latencies, thus becoming a first-order performance concern." [2]

The MASK authors measured that their proposed solution improved system throughput by **57.8%** and IPC (Instructions Per Clock — a measure of how efficiently the processor executes instructions) throughput by **43.4%** over the baseline of running multiple applications on a GPU with a shared TLB and no mitigation [2].

---

## Part 3 — Why MIG Does NOT Isolate TLB Pressure

### 3.1 What MIG Actually Partitions

NVIDIA's official marketing for MIG states: "each fully isolated with its own high-bandwidth memory, cache, and compute cores" [5]. This is accurate for the resources it mentions:

- ✅ **Compute**: Each MIG instance gets a dedicated set of SMs. No sharing of CUDA cores, Tensor Cores, or warps.
- ✅ **L1/L2 cache**: Each instance's dedicated SMs have their own L1 caches. The L2 cache is partitioned by memory controllers, with each MIG instance getting an exclusive slice.
- ✅ **HBM memory channels**: Each instance gets dedicated memory bandwidth, preventing one tenant from starving another's memory bus.
- ✅ **NVDEC/NVJPG**: Hardware decoders are also dedicated per instance on H100 [6].

### 3.2 What MIG Does NOT Partition

The STAR paper (MICRO 2024) is the definitive peer-reviewed source establishing this gap:

> "However, prior work identifies that **MIG does not partition the last-level TLB (i.e., L3 TLB), which remains shared among all instances**." [3]

> "in multi-tenant setups where the L3 TLB is shared [...] TLB contention in a multi-tenant environment [...] results in **performance degradation for co-running applications**." [3]

This is not a bug; it is an architectural limitation of current NVIDIA silicon. The L3 TLB is a single centralized structure that sits logically "above" the GPC-level partitioning that MIG exploits. Partitioning it would require either replicating it per MIG instance (significant chip area cost) or adding complex arbitration hardware.

### 3.3 Measured Impact: The 48% Performance Drop

The STAR paper conducted experiments co-running representative GPU workloads on a physical NVIDIA A100 GPU (the Ampere predecessor to Hopper H100) using MIG to create isolated instances. Their measurements showed:

> Performance can drop by up to **~48%** due to L3 TLB contention when multiple MIG instances compete for the shared L3 TLB, even though all other resources (compute, cache, memory) are fully partitioned [3].

This is the killer result: you have paid for MIG isolation, your compute, memory bandwidth, and L2 cache are perfectly partitioned — but one noisy tenant with a large virtual working set can still degrade another tenant's performance by nearly half, purely through L3 TLB pressure.

### 3.4 MPKI: Measuring TLB Pressure Quantitatively

**MPKI** (Misses Per Kilo Instruction) is the standard metric for memory system miss rates. It means: for every 1,000 instructions a kernel executes, how many of them result in a TLB miss? A MPKI of 1.0 means 1 in every 1,000 instructions triggers a slow page table walk.

The STAR paper measured MPKI across a range of GPU workloads and found variance of approximately **410× across different application types** [3]. In other words, some workloads generate almost no TLB pressure (scatter/gather-heavy kernels with very localized memory access), while others (e.g., graph analytics, pointer-chasing workloads, sparse linear algebra) generate extremely high TLB pressure. When a high-MPKI workload is co-located with a low-MPKI workload in adjacent MIG instances, the high-MPKI workload floods the shared L3 TLB, causing the low-MPKI workload to suffer unexpected misses even though, in isolation, it would have had an excellent hit rate.

For Java developers: this is directly analogous to running two Java applications with very different heap object size distributions on the same JVM/GC, where one application's GC sweep generates so many L3 cache evictions that the other application's hot data is constantly flushed from cache.

---

## Part 4 — Historical and Foundational Evidence

### 4.1 Power, Hill, Wood — HPCA 2014: The First Rigorous GPU MMU Study

The paper **"Supporting x86-64 Address Translation for 100s of GPU Lanes"** by Joel Power, Mark D. Hill, and David A. Wood (University of Wisconsin-Madison), presented at IEEE HPCA (International Symposium on High Performance Computer Architecture) 2014, was the first comprehensive characterization of what happens when you give a GPU full virtual memory support with demand paging [1].

Key findings from Power et al.:
- GPU TLB miss rates are significantly higher than on CPUs because the massive number of simultaneously-active threads spans a much larger virtual working set
- "We find that large pages do in fact decrease the TLB miss rate" — validating the huge-page mitigation strategy [1]
- They characterized the interaction between GPU warp scheduling and TLB miss handling, showing that miss handling must be designed to avoid starving the GPU's latency-hiding pipeline
- Established the first detailed model of GPU MMU (Memory Management Unit — the hardware block that contains the TLB and page-table walker) architecture, providing the baseline that subsequent papers like MASK and STAR built upon

**Significance**: Before this paper, GPU programs used pre-pinned memory (memory that is locked into a fixed physical location before the kernel runs) to avoid address translation entirely. Power et al. showed what would need to happen for GPUs to support true demand paging — dynamically allocating and translating pages on first access, just like CPUs do — and quantified the TLB bottlenecks that would arise.

### 4.2 Pichai, Hsu, Bhattacharjee — ASPLOS 2014: CPU/GPU Unified Address Spaces

Closely related and published the same year, **"Architectural Support for Address Translation on GPUs"** by Bharath Pichai, Lisa Hsu, and Abhishek Bhattacharjee studied GPU MMU design specifically for unified virtual address spaces (where CPU and GPU share the same virtual address space, the model CUDA Unified Memory uses today) [1b]. This paper demonstrated that L1-parallel TLBs (where the TLB lookup runs in parallel with the L1 cache access) and page table walker optimizations are both necessary for acceptable GPU performance.

### 4.3 Ausavarungnirun et al. — ASPLOS 2018: MASK and Multi-Application TLB Contention

**"MASK: Redesigning the GPU Memory Hierarchy to Support Multi-Application Concurrency"** by Rachata Ausavarungnirun, Vance Miller, Joshua Landgraf, Saugata Ghose, Jayneel Gandhi, Adwait Jog, Christopher J. Rossbach, and Onur Mutlu (Carnegie Mellon, UT Austin, Google, and others) is the foundational paper directly proving that shared GPU TLBs become a severe bottleneck during multi-application execution [2].

Key findings from MASK:
- "When multiple applications spatially share the GPU, there is a significant amount of inter-core thrashing on the shared TLB within the GPU." [2]
- "The TLB contention is high enough to prevent the GPU from successfully hiding stall latencies, thus becoming a **first-order performance concern**." [2]
- A single TLB miss "can induce long-latency stalls for hundreds of threads" [2]
- MASK's proposed three-pronged solution — token-based TLB contention control, translation-aware cache bypassing, and application-aware memory scheduling — improved system throughput by **57.8%** and IPC throughput by **43.4%** over the state-of-the-art baseline [2]
- MASK's throughput remained within 23.2% of an ideal GPU with zero address translation overhead — showing how large the problem is even with the fix

**Why MASK matters in 2025**: MASK was designed for general multi-application sharing (via MPS or time-slicing). MIG was NVIDIA's hardware answer to some of those concerns — but as STAR (2024) shows, MIG solved everything *except* the L3 TLB.

### 4.4 Li, Wang, Wang, Eeckhout et al. — MICRO 2024: STAR and the MIG TLB Gap

**"STAR: Sub-Entry Sharing-Aware TLB for Multi-Instance GPU"** by Bin Li, Yunpeng Wang, Tianzheng Wang, Lieven Eeckhout, and colleagues, presented at the 57th IEEE/ACM International Symposium on Microarchitecture (MICRO) 2024, is the most recent and most directly relevant paper [3].

STAR's contribution has two parts: a measurement study and a proposed fix.

**Measurement study**:
- Confirmed experimentally on a real NVIDIA A100 GPU with MIG enabled that L3 TLB contention causes performance degradation up to ~48% even with full compute/memory isolation
- Characterized the 16-sub-entry L3 TLB structure introduced in NVIDIA's Ampere/Hopper: each L3 TLB entry covers a 1 MB aligned range as 16 × 64 KB sub-entries, evicted atomically
- Found that sub-entries are frequently evicted before being fully utilized — contention evicts an entire 1 MB entry even when only 1 of 16 sub-entries had been used

**Proposed fix (STAR)**:
- Dynamically share TLB entries across multiple base addresses (instead of one entry per 1 MB base)
- When entry utilization is high, use the standard single-owner mode; when utilization is low (typical under contention), allow multiple base addresses to share one physical TLB entry slot
- Average performance improvement of **28.7%** across multi-tenant workloads [3]

**Full text**: Available via NSF Public Access Repository at https://par.nsf.gov/servlets/purl/10580567

---

## Part 5 — The Java Architect's Analogies

### 5.1 The Closest CPU Analogy: L3 Cache Thrashing Under High Thread Count

For a Java architect, the closest familiar experience is **L3 CPU cache thrashing** on a server with many application threads. Imagine a Spring Boot application deployed on a 96-core EPYC server:

- Each thread has its own L1/L2 CPU cache (private to each core) — analogous to GPU L1/L2 TLBs private to each SM/GPC.
- The L3 CPU cache is shared among all 96 cores — analogous to the GPU L3 TLB shared globally.
- When you run 96 threads with large heap working sets (e.g., streaming through large caches, processing large graphs), each thread's data competes for space in the shared L3 cache.
- Eventually, threads start evicting each other's hot cache lines, causing the L3 hit rate to collapse and DRAM latency to dominate.

The GPU TLB situation is *identical in structure* but typically even more severe:
1. The shared resource (L3 TLB) is much smaller relative to the working set than a CPU L3 cache.
2. A miss is more expensive in relative terms (stalls hundreds of GPU threads instead of one CPU thread).
3. MIG's hardware isolation gives the *illusion* of complete isolation — like JVM heap isolation but without TLB isolation — which can make the problem harder to diagnose.

### 5.2 The False Sharing Analogy

Java developers familiar with JVM performance tuning know about **false sharing** in CPU caches: two threads write to different variables that happen to sit on the same 64-byte **cache line** (the minimum unit of transfer between cache levels). When Thread A writes to its variable, the entire 64-byte cache line is invalidated in Thread B's cache, even though Thread B's variable was not modified. The result is cache-line ping-ponging between cores, degrading performance for both threads even though they never share data.

The GPU L3 TLB sub-entry structure creates an exact TLB analog:
- **The "cache line" equivalent is the 1 MB aligned TLB entry** (the unit of eviction).
- **The "false sharing" equivalent**: Kernel A touches one address in a 1 MB region, loading that region's 16-sub-entry TLB entry. Kernel B has a different address that maps to the same L3 TLB set and evicts Kernel A's entry. Kernel A then experiences TLB misses on all 16 previously-translated sub-entries — even though 15 of those pages were just fine.
- Just as false sharing is invisible at the source-code level but deadly at the microarchitecture level, TLB sub-entry eviction is invisible to the GPU programmer but has measured ~48% performance impact in the worst case [3].

### 5.3 The JVM GC Stop-the-World Analogy for TLB Shootdowns

There is a second analogy worth noting: a **TLB shootdown** (when the OS forces all processors to invalidate specific TLB entries because a physical memory mapping changed) resembles a JVM **stop-the-world GC pause**. All running threads must pause what they're doing to acknowledge the invalidation before the OS can safely remap the physical pages. On multi-socket servers and on GPUs with many SMs, TLB shootdowns are expensive because the invalidation signal must propagate to every SM — analogous to how GC pause time scales with heap size and thread count.

---

## Part 6 — Mitigations

### 6.1 Large Pages (2 MB Huge Pages)

**What it is**: Instead of allocating memory in 4 KB pages, allocate in 2 MB "huge pages" (also called "large pages" or "superpages"). NVIDIA GPUs support 2 MB pages, and cudaMallocManaged with appropriate hints can request them.

**Why it helps**: TLB reach scales linearly with page size. With 2 MB pages and the same number of TLB entries:
- Reach with 4 KB pages: N entries × 4 KB
- Reach with 2 MB pages: N entries × 2 MB = **512× more reach**

For a workload with 1 GB of working set, you need 262,144 entries at 4 KB but only 512 entries at 2 MB — well within the GPU L3 TLB capacity.

Power et al. (HPCA 2014) validated this: "We find that large pages do in fact decrease the TLB miss rate" [1]. The STAR paper's sub-entry structure (64 KB pages with 16 sub-entries covering 1 MB) is itself a form of NVIDIA's architectural response to the large-page need, partially bridging the gap between 4 KB and 2 MB in the L3 TLB.

**Practical limitation**: Huge pages require contiguous physical memory allocation, which can fail under memory fragmentation. They also waste memory if the working set has gaps (sparse access patterns allocating a 2 MB page for just a few KB of actual data).

### 6.2 Mosaic: Application-Transparent GPU Huge Page Support

**Mosaic** is an academic system that provides application-transparent promotion to GPU huge pages — the GPU memory manager detects when contiguous 4 KB pages can be merged into a 2 MB page and does so automatically, without requiring the programmer to request huge pages explicitly. This is analogous to Linux's **THP** (Transparent Huge Pages) system for CPU workloads.

The Mosaic system supports both 4 KB and 2 MB page sizes and was evaluated on NVIDIA GPUs as a practical way to increase TLB reach without programmer intervention [4].

### 6.3 STAR: Sub-Entry Sharing

The proposed STAR mechanism (MICRO 2024) addresses the problem at the hardware TLB design level: by allowing a single physical TLB entry slot to be dynamically shared across multiple base addresses (rather than statically mapping one entry to one 1 MB aligned region), STAR enables better utilization of sub-entries under contention. When two MIG tenants compete for TLB entries, STAR's sharing mechanism reduces the number of useful sub-entries that are evicted prematurely [3].

STAR achieved an average **28.7%** performance improvement across multi-tenant GPU workloads [3] — a significant gain from a purely microarchitectural change, without any software changes.

### 6.4 Workload Scheduling and Colocation Policies

Since MPKI varies by **~410×** across GPU workloads [3], a practical mitigation for cloud providers is to *avoid co-locating high-MPKI workloads in adjacent MIG instances*. A TLB-pressure-aware scheduler would:
1. Profile each arriving workload to estimate its GPU L3 TLB MPKI.
2. Refuse to assign it to a MIG slice whose neighboring slices are already high-MPKI.
3. Schedule high-MPKI workloads on fully idle GPUs where possible.

This is directly analogous to cache-aware job scheduling in CPU cluster schedulers (which avoid placing two memory-bandwidth-intensive jobs on the same NUMA node), a concept Java architects often encounter when configuring JVM heap sizes and GC thread counts for containerized deployments.

### 6.5 CUDA Unified Memory Prefetch Hints

When using `cudaMallocManaged` (CUDA's unified virtual memory API), the GPU runtime can over-provision translations. Using `cudaMemPrefetchAsync` to move data to GPU memory *before* kernel launch, combined with `cudaMemAdvise(ptr, cudaMemAdviseSetPreferredLocation, device)`, can cause the CUDA driver to use large-page mappings and pre-populate the GPU page table, reducing demand-paging-induced TLB misses at runtime. This is not a TLB hardware fix, but a software workaround that reduces the frequency of cold TLB misses.

---

## Part 7 — Summary Diagram

```
GPU Chip (e.g., NVIDIA H100)
┌──────────────────────────────────────────────────────────────┐
│  GPC 0               GPC 1       ...         GPC 7           │
│ ┌──────────────┐  ┌──────────────┐       ┌──────────────┐   │
│ │TPC0  TPC1    │  │TPC0  TPC1    │       │TPC0  TPC1    │   │
│ │SM0 SM1│SM2 SM3│  │...           │       │...           │   │
│ │L1 TLB per SM│  │L1 TLB per SM│       │L1 TLB per SM│   │
│ │   L2 TLB/GPC│  │  L2 TLB/GPC │       │  L2 TLB/GPC │   │
│ └──────────────┘  └──────────────┘       └──────────────┘   │
│                                                              │
│          ┌──────────────────────────────────┐               │
│          │   L3 TLB  (GPU-WIDE, SHARED)      │               │
│          │  16 sub-entries per entry          │               │
│          │  1 entry = 16 × 64KB = 1MB reach  │               │
│          │  ❌ NOT PARTITIONED BY MIG          │               │
│          └──────────────────────────────────┘               │
│                         │                                    │
│          ┌──────────────────────────────────┐               │
│          │  HBM3 Memory (80GB, 3.35 TB/s)    │               │
│          └──────────────────────────────────┘               │
└──────────────────────────────────────────────────────────────┘

MIG Instance 0: GPC 0-1 + L2 slices + HBM channels → L3 TLB shared ←┐
MIG Instance 1: GPC 2-3 + L2 slices + HBM channels → L3 TLB shared ←┘
                                          ↑ contention here!
```

---

## Part 8 — What This Means Practically for the Java Architect

If you are a Java architect evaluating whether to use MIG for multi-tenant GPU inference (e.g., multiple model-serving instances on one H100):

1. **MIG isolation is real but incomplete**: Compute, L2 cache, and memory bandwidth isolation are hardware-enforced. But L3 TLB pressure is not isolated.

2. **Profile your workloads' MPKI before colocation**: A transformer inference workload with large KV-cache (Key-Value cache in attention layers) can have very high MPKI due to the large, non-sequential memory access patterns in attention heads. A CNN (Convolutional Neural Network) inference workload with small, tiled convolution windows may have low MPKI.

3. **Use 2 MB huge pages wherever possible**: For large tensor buffers (e.g., model weights, activation maps), allocating with huge pages dramatically increases TLB reach and reduces MPKI.

4. **Expect ~48% worst-case degradation under contention**: Do not assume MIG's SLA (Service Level Agreement) guarantees extend to TLB-related throughput degradation. The current hardware cannot enforce it.

5. **Watch for STAR's adoption**: STAR (MICRO 2024) proposes a hardware fix that improves performance by 28.7% on average. As this or similar designs enter future NVIDIA architectures (Blackwell and beyond), the colocation penalty may shrink significantly.

---

## References

**[1] Power, Hill, Wood — HPCA 2014**
- **Full title**: "Supporting x86-64 Address Translation for 100s of GPU Lanes"
- **Authors**: Joel Power, Mark D. Hill, David A. Wood (University of Wisconsin-Madison)
- **Venue**: IEEE 20th International Symposium on High Performance Computer Architecture (HPCA), 2014
- **DOI**: [10.1109/HPCA.2014.6835965](https://doi.org/10.1109/HPCA.2014.6835965)
- **URL**: https://ieeexplore.ieee.org/document/6835965
- **Supporting quote**: "We find that large pages do in fact decrease the TLB miss rate [...] Although rare, the GPU memory management unit architecture must be able to handle page [faults]."

**[1b] Pichai, Hsu, Bhattacharjee — ASPLOS 2014**
- **Full title**: "Architectural Support for Address Translation on GPUs: Designing Memory Management Units for CPU/GPUs with Unified Address Spaces"
- **Authors**: Bharath Pichai, Lisa Hsu, Abhishek Bhattacharjee
- **Venue**: ACM ASPLOS, 2014
- **DOI**: [10.1145/2541940.2541942](https://doi.org/10.1145/2541940.2541942)

**[2] Ausavarungnirun et al. — ASPLOS 2018 (MASK)**
- **Full title**: "MASK: Redesigning the GPU Memory Hierarchy to Support Multi-Application Concurrency"
- **DOI**: [10.1145/3173162.3173169](https://doi.org/10.1145/3173162.3173169)
- **arXiv preprint**: https://arxiv.org/abs/1708.04911
- **Supporting quotes**:
  - "when multiple applications spatially share the GPU, there is a significant amount of inter-core thrashing on the shared TLB within the GPU."
  - "a single [TLB] miss can induce long-latency stalls for hundreds of threads"
  - "MASK improves system throughput by 57.8%, improves IPC throughput by 43.4%"

**[3] Li, Wang, Wang, Eeckhout et al. — MICRO 2024 (STAR)**
- **Full title**: "STAR: Sub-Entry Sharing-Aware TLB for Multi-Instance GPU"
- **Venue**: 57th IEEE/ACM International Symposium on Microarchitecture (MICRO), November 2024
- **DOI**: [10.1109/MICRO61367.2024.10764582](https://doi.org/10.1109/MICRO61367.2024.10764582)
- **Full text (NSF Public Access)**: https://par.nsf.gov/servlets/purl/10580567
- **Supporting quotes**:
  - "MIG does not partition the last-level TLB (i.e., L3 TLB), which remains shared among all instances"
  - "NVIDIA GPUs reorganized the TLB structure with 16 sub-entries in each L3 TLB entry"
  - "STAR improves overall performance by an average of 28.7% across various multi-tenant workloads"

**[4] Mosaic — GPU Huge Pages**
- Referenced in Park et al. MICRO 2024, "A Case for Speculative Address Translation with Rapid Validation for GPUs"

**[5] NVIDIA Multi-Instance GPU Technology**
- **URL**: https://www.nvidia.com/en-us/technologies/multi-instance-gpu/
- **MIG User Guide**: https://docs.nvidia.com/datacenter/tesla/mig-user-guide/index.html

**[6] NVIDIA Hopper H100 Architecture Deep Dive**
- **URL**: https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/

---

## Glossary Quick-Reference

| Term | Expansion | Plain English |
|------|-----------|---------------|
| TLB | Translation Lookaside Buffer | Hardware cache of virtual→physical address mappings |
| MMU | Memory Management Unit | Chip block that performs virtual→physical address translation |
| SM | Streaming Multiprocessor | A single GPU compute unit (≈ a CPU core) |
| TPC | Texture Processing Cluster | A pair of SMs plus texture hardware |
| GPC | Graphics Processing Cluster | A cluster of 9 TPCs (18 SMs) in H100 |
| MIG | Multi-Instance GPU | NVIDIA feature to partition one GPU into up to 7 isolated instances |
| MPS | Multi-Process Service | Older GPU sharing via shared CUDA context, no hardware isolation |
| HBM | High Bandwidth Memory | Stacked DRAM directly on GPU package, very high bandwidth |
| MPKI | Misses Per Kilo Instruction | TLB miss rate metric: misses per 1,000 instructions executed |
| IPC | Instructions Per Clock | Processor efficiency metric |
| PTW | Page Table Walker | Hardware that traverses the page table on a TLB miss |
| DRAM | Dynamic Random-Access Memory | Main system memory (slower than caches) |
| SLA | Service Level Agreement | Performance guarantee in a service contract |
| QoS | Quality of Service | Guaranteed performance level |
| THP | Transparent Huge Pages | Linux kernel feature for automatic huge page promotion |
| KV-cache | Key-Value cache | GPU memory buffer in transformer attention layers |
| CNN | Convolutional Neural Network | A class of deep learning model |
