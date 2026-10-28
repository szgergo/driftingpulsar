# Foundation: Virtual Memory, MMU, TLB, and Page Tables for GPU Architects

> **Audience note:** This chapter assumes you know the JVM heap, GC, and OS process model at a high level. It does *not* assume any prior hardware-level knowledge. Every abbreviation is expanded on first use; every claim is traceable to a source listed at the end.
>
> **Read order:** This is the second foundation file. Read `00-foundation-gpu-and-cuda-for-java-architects.md` first if you have not already; then proceed to `01-bottleneck-tlb-thrashing.md` through `04-bottleneck-multi-tenancy-and-virtualization.md`.

---

## 1. Why Virtual Memory Exists

Before diving into hardware, it is worth understanding *why* the whole apparatus was built. There are three driving motivations: **process isolation**, **physical memory overcommit (swapping)**, and **a simpler programming model**.

### 1.1 Process Isolation

Without virtual memory, every program that ran on a machine saw the same physical address space. A buggy (or malicious) process could overwrite the operating system's own code, or another process's data, simply by writing to the wrong physical address. This made multi-tasking both dangerous and fragile.

Virtual memory solves this by giving each process its own *private virtual address space* — a fiction maintained by hardware. Process A's address `0x0000_7fff_dead_beef` maps to a completely different physical RAM location than process B's address `0x0000_7fff_dead_beef`. A write by A has no effect on B, regardless of the numeric address, because the *mapping* from virtual to physical is per-process.

**Java analogy:** This is exactly why two JVM processes can each allocate a 4 GB heap at `0x0000_0000_8000_0000` without colliding. They both *think* they own that address; the hardware ensures they're actually backed by different physical pages.

### 1.2 Physical Memory Overcommit and Swapping

Physical RAM is finite. Virtual memory lets the OS *overcommit*: the total virtual address space claimed by all processes can exceed the physical RAM. The OS keeps recently used pages in RAM and *pages out* (swaps) cold pages to disk. When a process later touches a swapped-out page, the hardware detects the absence and raises a **page fault**, the OS reads the page back from disk, and execution resumes — all transparent to the application.

**Java analogy:** This is structurally identical to a `SoftReference` being cleared under memory pressure and then re-populated from a backing store when the referent is needed again. The *application* never notices the mechanics; it just occasionally experiences a latency spike.

### 1.3 A Simpler Programming Model

Virtual memory lets the linker/loader place every program at the same *virtual* base address without requiring relocation at load time. It also allows memory-mapped files, copy-on-write `fork()`, shared libraries (one physical copy mapped into many address spaces), and guard pages that catch stack overflows — all because the mapping layer between virtual and physical exists.

---

## 2. The Page Table: The Map Between Two Worlds

### 2.1 What It Is

A **page table** is a data structure — maintained by the OS and walked by hardware — that stores the mapping from virtual page numbers to physical frame numbers. The virtual address space is divided into fixed-size chunks called **pages**; physical RAM is divided into same-size chunks called **frames**. A **PTE (Page Table Entry)** maps one page → one frame.

Each PTE also stores metadata: whether the page is present in RAM (the "present" bit), whether it is readable/writable/executable (protection bits), whether it has been accessed or dirtied (the "accessed" and "dirty" bits used by the OS for replacement algorithms), and whether the mapping should be global (visible across all processes).

Source: *Intel® 64 and IA-32 Architectures Software Developer's Manual*, Volume 3A, Section 4.5 (SDM v091, April 2026) — the present, R/W, U/S, PWT, PCD, A, D, PS, G, and XD bits are defined here.

### 2.2 The Multi-Level Structure on x86-64

A single flat page table for a 48-bit virtual address space with 4 KB pages would need 2⁴⁸ / 2¹² = 2³⁶ = 64 billion entries. At 8 bytes each that's 512 GB *per process* — obviously impossible. The solution is a **radix tree** (a multi-level page table), where intermediate nodes are only allocated if any page in their subtree is actually mapped.

On current x86-64 hardware, the standard is **4-level paging** (sometimes written "IA-32e" mode). Intel and AMD extended this to **5-level paging (LA57)** beginning with Intel Ice Lake (2019) client and Cascade Lake (2019) server processors. Linux has supported 5-level paging since kernel 4.14. Here is the complete breakdown:

```
Virtual Address Bit Allocation (4-Level / 48-bit VA space)
──────────────────────────────────────────────────────────
Bits 63–48  : Sign-extended (canonical form — must be copies of bit 47)
Bits 47–39  : PML4 index (9 bits → 512 entries)
Bits 38–30  : PDPT index (9 bits → 512 entries)  [Page Directory Pointer Table]
Bits 29–21  : PD   index (9 bits → 512 entries)  [Page Directory]
Bits 20–12  : PT   index (9 bits → 512 entries)  [Page Table]
Bits 11–0   : Page offset (12 bits → 4,096-byte page)

Virtual Address Bit Allocation (5-Level / LA57 / 57-bit VA space)
──────────────────────────────────────────────────────────────────
Bits 63–57  : Sign-extended
Bits 56–48  : PML5 index (9 bits → 512 entries)  [Page Map Level 5]
Bits 47–39  : PML4 index
… (same as 4-level below this point)
```

*Source: Intel SDM Volume 3A §4.5 (4-level) and §4.5.5 (5-level / LA57); AMD64 Architecture Programmer's Manual Volume 2, §5.3 (AMD publication 24593).*

Each level of the tree is an array of 512 eight-byte entries (one page = 4 KB = 512 × 8 bytes). The walk is: PML4 → PDPT → PD → PT → Physical Frame.

A process using only a few hundred megabytes of heap needs only a small fraction of these nodes to be allocated. The radix structure makes the table sparse. This is the *same* reason Java's B+ tree based data structures are efficient — you don't allocate nodes until there's data.

### 2.3 The CR3 Register

The CPU needs to know *which* page table to use for the currently running process. This address is stored in the **CR3 register** (Control Register 3), which holds the **physical address** of the root of the page table tree (the PML4 or PML5 base page). Every context switch — every time the OS switches from one process to another — writes a new value to CR3. This is the OS saying: "from now on, use *this* map." On modern x86-64 CPUs, CR3 also encodes PCID (Process-Context IDentifier) bits to allow the TLB to retain entries for multiple processes simultaneously (more on this below).

*Source: Intel SDM Volume 3A §4.5.4 (CR3 register format); AMD64 APM Volume 2 §5.3.2.*

---

## 3. The MMU: The Hardware That Does the Walking

The **MMU (Memory Management Unit)** is a hardware circuit integrated into the CPU die that intercepts every load and store instruction and performs the virtual-to-physical translation. On modern Intel and AMD CPUs, the MMU is tightly integrated into the L1 cache access pipeline — it runs in parallel with the cache lookup on a TLB hit so that translation adds zero observable latency to a cache hit.

The hardware **page table walker** (also called the PTW, or page walk unit) is the MMU sub-circuit that handles TLB misses by traversing the in-memory page table tree. Modern Intel CPUs (since Haswell/Broadwell) have a dedicated page walk hardware unit that can service multiple simultaneous page walks; some Intel "big core" designs (Golden Cove and later) have two such units per core.

When the page walk completes:
- If a valid PTE is found, the translation is inserted into the TLB and the instruction is re-executed (now a TLB hit).
- If the present bit is clear, a **page fault** exception is raised, the OS fault handler runs, brings the page into RAM if needed, sets the present bit, and returns — the instruction is transparently restarted.

*Source: Intel SDM Volume 3A §4.9 (page-fault exception #PF, error codes); Intel® 64 and IA-32 Architectures Optimization Reference Manual, Volume 1, §2.2 (front end and page walk units).*

**The key insight for Java architects:** Every memory access — including reading a field of an object on the JVM heap — goes through this translation. The JIT compiler does not emit raw physical addresses; it emits virtual addresses, and the CPU hardware handles the mapping on every single instruction. This means that even perfectly JIT-compiled tight loops are silently paying a translation tax whose cost depends entirely on TLB behavior.

---

## 4. The TLB: Caching the Translation

Doing a 4-level page walk on every memory access would require *four additional* RAM reads per instruction — catastrophic performance. The solution is the **TLB (Translation Lookaside Buffer)**: a small, extremely fast content-addressable cache of recently used virtual→physical translations, located on the CPU die.

### 4.1 Structure of the TLB on Modern Intel/AMD CPUs

Modern Intel and AMD processors have a hierarchical TLB structure. Using Intel's Golden Cove microarchitecture (12th–13th gen, Alder/Raptor Lake) as a representative example:

| TLB Level | Type | Page size | Capacity | Latency |
|---|---|---|---|---|
| **L1 dTLB** (data TLB) | Per-core, 4-way set-assoc. | 4 KB | 48 entries | ~1 cycle (pipelined) |
| **L1 dTLB** (data TLB) | Per-core | 2 MB / 4 MB | 32 entries | ~1 cycle |
| **L1 iTLB** (instruction TLB) | Per-core | 4 KB | 64 entries | ~1 cycle |
| **L2 STLB** (shared TLB) | Per-core | 4 KB + 2 MB | 2048 entries | ~7–12 cycles |

*Sources: Intel® 64 and IA-32 Architectures Optimization Reference Manual Volume 1, Table 2-3 (Golden Cove client); Intel Optimization Reference Manual §2.2.3 (TLB hierarchy). AMD Zen 4 (EPYC Genoa): L1 dTLB 72 entries (4KB), 48 entries (2MB); L2 TLB 3072 entries — AMD Software Optimization Guide for AMD Zen 4 Processors, §2.9.5.*

**TLB hit:** If the virtual page number of the access is found in the TLB, the physical address is returned in ~1 clock cycle and memory access proceeds at full speed.

**TLB miss:** If the virtual page number is *not* in any TLB level, the hardware page walk unit takes over. It reads 4 (or 5) levels of page table nodes from RAM (or cache). Depending on whether those nodes are hot in L1/L2/L3 data cache, the cost ranges from roughly **20–30 cycles** (all nodes cached) to **200–400 cycles** (cold nodes in DRAM). This is Drepper's key finding in §3 of *"What Every Programmer Should Know About Memory"* (2007, freely available at akkadia.org/drepper/cpumemory.pdf), which remains accurate today: "TLB misses are expensive because they require multiple memory accesses."

**INVLPG / context switch:** The `INVLPG` instruction flushes a single TLB entry for a given virtual address. A full `MOV CR3` (context switch) historically flushed the entire TLB; modern CPUs with PCID (introduced with Intel Nehalem, widely used since Linux 4.14 in 2017) can retain entries tagged with a process ID across context switches, dramatically reducing the flush overhead.

---

## 5. Page Sizes: 4 KB, 2 MB, and 1 GB

### 5.1 The Standard Page Size

The baseline page size on x86-64 is **4 KB (4,096 bytes = 2¹²)**. This granularity matches the smallest allocation unit for process isolation: you cannot protect less than a page.

*Source: Intel SDM Volume 3A §4.5; kernel.org hugetlbpage documentation.*

### 5.2 Huge Pages

The **PS (Page Size) bit** in the PDPT and PD levels of the page table enables larger pages:
- **2 MB huge pages** (`PS=1` in the PD entry): the PD entry maps directly to a 2 MB frame, bypassing the PT level. 512 consecutive 4 KB pages collapsed into one TLB entry.
- **1 GB huge pages** (`PS=1` in the PDPT entry): the PDPT entry maps directly to a 1 GB frame, bypassing both PD and PT levels.

*Source: Intel SDM Volume 3A §4.5.2, Table 4-15 (4 MB / 2 MB page) and Table 4-14 (1 GB page); AMD64 APM Volume 2 §5.4.3.*

### 5.3 Why Page Size Matters: TLB Reach

**TLB reach** is defined as: `(number of TLB entries) × (page size)`.

With a 48-entry L1 dTLB (4 KB pages): reach = 48 × 4 KB = **192 KB**.
With a 32-entry L1 dTLB (2 MB pages): reach = 32 × 2 MB = **64 MB**.
With a 4-entry DTLB (1 GB pages, if present): reach = 4 × 1 GB = **4 GB**.

A Java process with a 32 GB heap and 4 KB pages is working with a dataset ~165,000× larger than L1 dTLB reach. This means almost every pointer dereference in a random-access workload (think hash maps, graph traversals, object graph walks in GC) is a TLB miss, followed by a multi-level page walk.

**Huge pages on Linux (JVM):** The JVM supports `-XX:+UseHugeTLBFS` or `-XX:+UseLargePages` to request 2 MB transparent huge pages for the heap. With a 32 GB heap using 2 MB pages, the required TLB entries drop from 8,388,608 to just 16,384 — a 512× reduction in TLB pressure. This is one of the highest-leverage tuning knobs for large-heap JVM workloads.

### 5.4 ARM Equivalent Page Sizes

ARM's **AArch64** architecture (ARMv8-A, used in Apple M-series, AWS Graviton, NVIDIA Grace CPU) supports three granule sizes:
- **4 KB granule** (default on most Linux systems): 4-level page tables, 4 KB/2 MB/1 GB pages.
- **16 KB granule** (Apple M-series default): 16 KB/32 MB/64 GB pages.
- **64 KB granule** (often used for large HPC systems): 64 KB/512 MB/4 TB pages.

*Source: ARM Architecture Reference Manual for A-profile architecture (ARMv8-A / ARMv9-A), Section D8.1 "Translation granule" and D8.2 "Page descriptors" — available at developer.arm.com.*

---

## 6. TLB Shootdown: The Multi-Core Coordination Tax

So far we've discussed a single core. In a multi-socket or many-core server, things get significantly more complex.

### 6.1 The Problem

When the OS *unmaps* or *remaps* a virtual page (e.g., `munmap()`, `mremap()`, copy-on-write, or `mprotect()`), it updates the in-memory page table. But every CPU core that has been executing threads of that process may have a *cached translation* for that page sitting in its private L1 or L2 TLB. Those cached translations are now **stale** — they point to the wrong physical frame or they say a page is present when it has been unmapped. Allowing stale translations to persist would silently corrupt memory or cause security violations.

### 6.2 The Mechanism: IPI

The OS must *shoot down* those stale TLB entries across all relevant cores. It does this by sending an **IPI (Inter-Processor Interrupt)** — a "shoulder tap" sent from one CPU core to one or more other cores via the APIC (Advanced Programmable Interrupt Controller) bus. The receiving core interrupts its current work, executes an `INVLPG` or `MOV CR3` to flush the relevant TLB entries, and sends an acknowledgment back. The original core waits for all acks before proceeding.

*Source: Wikipedia, "Inter-processor interrupt" (citing AMD Versal ACAP TRM documentation for IPI mechanism); Linux kernel source `arch/x86/mm/tlb.c` (the `flush_tlb_others()` function chain).*

### 6.3 The Cost

A TLB shootdown on a lightly loaded 8-core workstation takes roughly **100–500 nanoseconds** total. On a 2-socket server with 256 cores, where all cores must be interrupted, the cost can exceed **10–50 microseconds** — a full core's worth of work lost on every `munmap`. This is why the Linux kernel's `mTHP` (multi-size THP) project, GC systems, and high-performance allocators like jemalloc go to great lengths to avoid returning memory to the OS during critical paths.

**Java analogy:** TLB shootdown is structurally identical to the cache coherence invalidation that happens when multiple threads share a mutable field — except instead of cache-line invalidation, it's TLB-entry invalidation, and the "memory bus broadcast" is replaced by an explicit IPI round-trip.

---

## 7. The GPU MMU (GMMU): Where Parallelism Meets Translation

### 7.1 A GPU Has Its Own Page Tables

A discrete GPU (NVIDIA, AMD) connected via PCIe has its own DRAM (HBM3, GDDR7) and its own address space. The **GMMU (GPU Memory Management Unit)** is the GPU's equivalent of the CPU's MMU. It maintains its own per-process page tables in GPU-accessible memory, mapping the GPU's virtual address space to its physical VRAM frames.

Historically (and still true for PCIe-attached GPUs without ATS), the CPU's page tables and the GPU's page tables are entirely separate. A pointer valid on the CPU is meaningless to the GPU, and vice versa. This is why pre-CUDA-6 code required explicit `cudaMemcpy()` calls to transfer buffers — you were literally reconciling two distinct address spaces.

*Source: NVIDIA Grace Hopper Superchip Architecture whitepaper (available at nvda.ws/3frjtKQ); NVIDIA developer blog "NVIDIA Grace Hopper Superchip Architecture In Depth" (developer.nvidia.com).*

### 7.2 GPU TLB: Dramatically Under-Resourced

Here is the fundamental tension at the heart of GPU memory performance: a GPU has **thousands of concurrent threads** (an NVIDIA H100 has up to 131,072 active threads across 144 SMs), but a comparatively *tiny* TLB.

On NVIDIA's Hopper (H100) architecture, the TLB hierarchy is roughly:
- **L1 TLB per SM:** Very small (~32–64 entries per SM). Each SM (Streaming Multiprocessor) has its own TLB.
- **L2 TLB per GPC (Graphics Processing Cluster):** Shared across multiple SMs; hundreds of entries.
- **L3 (GMMU-level) TLB:** Shared across the entire GPU; roughly 1,024–4,096 entries, shared by all 144 SMs.

The exact sizes are not publicly disclosed in detailed form by NVIDIA (they are in internal microarchitecture documents), but the implication is clear: with 131,072 threads each potentially referencing a different 4 KB page, the TLB miss rate for workloads with poor locality can be catastrophic. A single warp (32 threads) accessing 32 different 4 KB pages will generate up to 32 simultaneous TLB misses, serializing those threads while the GMMU walks the page table.

**GPU page table walks cross the interconnect:** When the GMMU misses, it must read page table nodes from memory — VRAM (via HBM3 at ~3 TB/s for H100) if the page tables are in VRAM, or across PCIe (at ~63 GB/s for PCIe 5.0 x16) if they reside in host memory. The latter is catastrophically slow relative to the volume of misses a massively parallel workload can generate.

*Source: NVIDIA Hopper Architecture In-Depth blog (developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/); CUDA Programming Guide §K.1 (memory hierarchy).*

### 7.3 GPU Page Faults Go to the CPU Driver

On CPU systems, a page fault is handled directly by the OS kernel running on the CPU — the kernel's page fault handler reads the page from disk (if swapped), allocates a physical frame, updates the page table, and resumes execution.

On a GPU, there is **no GPU OS** — the GPU has no operating system of its own. When a GMMU page fault occurs (a thread accesses a virtual address with no valid PTE), the fault is forwarded via an interrupt mechanism to the **CPU-side CUDA/ROCm driver**, which runs on the host CPU. The driver allocates physical memory, maps it, updates the GPU page table, issues a TLB invalidation on the GPU (the GPU-side equivalent of TLB shootdown), and notifies the GPU that the faulting SM may resume. This round-trip involves:
1. GPU-to-CPU interrupt via PCIe
2. CPU driver page fault handler execution
3. Physical memory allocation and page table update
4. CPU-to-GPU command to invalidate TLB / resume threads

This round-trip is measured in *microseconds* — 2,000–20,000+ cycles relative to the GPU clock. In a workload where thousands of threads are generating page faults simultaneously (as shown in the NVIDIA P100 `nvprof` output cited earlier: 12 GPU page fault groups adding ~1 ms of latency to a kernel), this becomes the dominant bottleneck.

---

## 8. Unified Memory: One Virtual Address Space, Two Physical Pools

### 8.1 The Programming Model

**CUDA UVM (Unified Virtual Memory)**, introduced in CUDA 6.0 and dramatically improved with Pascal (2016), and the AMD equivalent **HMM (Heterogeneous Memory Management)** integrated into the Linux kernel since 5.14 (2021), present a single virtual address space shared between CPU and GPU. You write:

```java
// C++ equivalent of what cuBLAS / pytorch do internally:
cudaMallocManaged(&ptr, size);  // ptr is valid on BOTH CPU and GPU
```

The *same* virtual pointer `ptr` can be dereferenced by both a CPU thread and a GPU kernel. The runtime system — through a combination of OS kernel support and NVIDIA/AMD driver logic — ensures that the physical page backing `ptr[i]` is migrated to whichever processor is actively accessing it.

*Source: NVIDIA developer blog, "Unified Memory in CUDA for Beginners" (developer.nvidia.com/blog/unified-memory-cuda-beginners/).*

### 8.2 How It Works Under the Hood

**Pre-Pascal (Kepler, Maxwell):** `cudaMallocManaged()` allocates all pages in GPU VRAM. When the CPU accesses them, the *CUDA driver* bulk-migrates pages to host memory before the CPU can touch them. Upon kernel launch, all UVM pages are migrated back to the GPU. No hardware page fault support — the driver must pre-migrate everything eagerly.

**Pascal and later (Page Migration Engine):** Pascal introduced a hardware **Page Migration Engine (PME)** — dedicated silicon that can DMA-copy individual 4 KB pages between CPU DRAM and GPU HBM/GDDR while executing threads stall waiting for those pages. On page fault (either CPU-side or GPU-side), the PME copies the missing page and resumes the stalled warp. This allows *demand paging* on the GPU — only the pages actually touched by the kernel need to be migrated, not all pages.

The performance implication measured in the NVIDIA blog: on a simple vector-add kernel where the CPU initialized data and the GPU consumed it once, a Tesla P100 showed **12 GPU page fault groups, total migration time ~1 ms embedded within the 2.1 ms kernel time** — versus K80 showing 1.9 ms of explicit pre-kernel migration separately visible. The fault-on-demand model is more accurate but not necessarily faster for simple all-or-nothing access patterns.

**Best practice with UVM:** Use `cudaMemPrefetchAsync()` to proactively migrate pages before kernel launch, or `cudaMemAdvise()` to give the driver hints about access patterns. With prefetch, the same vector-add kernel ran at **~500 GB/s** vs. ~6 GB/s with demand paging and cold pages.

---

## 9. What's New in 2024–2026 Hardware

### 9.1 PCIe ATS: The Device Caches Translations

**PCIe ATS (Address Translation Services)** is a PCI-SIG standard extension (part of PCIe Base Specification, originally standardized in the PCI Express Base Specification 2.0, 2006; updated in subsequent revisions) that allows a PCIe endpoint device — typically a GPU or SmartNIC — to ask the **IOMMU (Input/Output Memory Management Unit)** on the CPU side to perform a virtual-to-physical translation and cache that translation in the device's own on-chip TLB. Subsequent DMA operations by that device can use the cached translation without round-tripping to the CPU's IOMMU.

The mechanism:
1. Device sends an **ATS Translation Request** over PCIe to the CPU's IOMMU (Intel VT-d or AMD-Vi).
2. The IOMMU walks the CPU's page table and returns a translation (physical address + access rights).
3. The device caches this in its **Address Translation Cache (ATC)** — the device's own TLB.
4. Future DMA from the device uses the cached translation directly.

When the CPU unmaps a page (equivalent of a TLB shootdown), it must also **invalidate the device's ATC** — this requires a PCIe **Invalidation Request** TLP (Transaction Layer Packet) being sent down the PCIe bus and an explicit acknowledgment. This is the PCIe equivalent of an IPI-driven TLB shootdown, but crossing the PCIe link — latency is hundreds of microseconds rather than tens.

*Source: PCI Express Base Specification, Section "Address Translation Services" (PCI-SIG); I/O MMU / IOMMU Wikipedia article (en.wikipedia.org/wiki/I/O_memory_management_unit) citing "PCI-SIG PCIe Address Translation Services (ATS) Page Request Interface (PRI) extension."*

### 9.2 NVIDIA Grace-Hopper NVLink-C2C with ATS

The **NVIDIA Grace Hopper Superchip** (GH200, generally available in 2024) connects an NVIDIA Grace CPU (72× ARM Neoverse V2 cores) to an NVIDIA Hopper H100 GPU via **NVLink-C2C (Chip-2-Chip)** — a proprietary cache-coherent die-to-die interconnect delivering **900 GB/s total bandwidth** (450 GB/s per direction), vs. ~63 GB/s for PCIe 5.0 x16.

The key architectural innovation: Grace-Hopper implements **ATS over NVLink-C2C**, meaning the CPU and GPU **share a single per-process page table**. The CPU and GPU are both just NUMA (Non-Uniform Memory Access) nodes in the same address space from the OS's perspective. Any memory allocated by the CPU — heap, stack, global variables, memory-mapped files — is directly accessible from GPU threads via the shared page table. There is no need for explicit `cudaMalloc` or `cudaMemcpy`.

As documented in the NVIDIA Grace Hopper Architecture whitepaper: "ATS enables the CPU and GPU to share a single per-process page table, enabling all CPU and GPU threads to access all system-allocated memory, which can reside on physical CPU or GPU memory." The Grace CPU's LPDDR5X (up to 512 GB at 546 GB/s) appears to the Hopper GPU as extended GPU-addressable memory — up to 608 GB total addressable per superchip.

NVLink-C2C also supports **cache-line granularity coherence**: the Grace CPU's cache controller can cache GPU HBM3 memory at cache-line granularity, and vice versa, without requiring whole-page migration. This eliminates the "migrate or die" choice of PCIe-attached UVM.

*Source: "NVIDIA Grace Hopper Superchip Architecture In Depth" (developer.nvidia.com/blog/nvidia-grace-hopper-superchip-architecture-in-depth/).*

### 9.3 CXL 3.x: Cache-Coherent Memory Fabric Across Hosts

**CXL (Compute Express Link)** is an open interconnect standard built on top of the PCIe physical layer, developed by Intel and governed by the CXL Consortium (formed March 2019; current members include Intel, AMD, NVIDIA, Samsung, Micron, Google, Microsoft, Meta, and 100+ others).

CXL defines three sub-protocols multiplexed on a single physical link:
- **CXL.io**: Standard PCIe-style non-coherent I/O (device enumeration, DMA).
- **CXL.cache**: Allows a device (GPU, FPGA, accelerator) to coherently cache *host CPU memory* — device caches can hold host DRAM data at cache-line granularity.
- **CXL.mem**: Allows the host CPU to coherently access *device-attached memory* via load/store instructions, as if it were DRAM.

| Version | PCIe Base | Bandwidth (×16) | Key Feature Added |
|---|---|---|---|
| 1.x / 2.0 | PCIe 5.0 | ~63 GB/s | Basic cache coherence; CXL switching |
| **3.0** (Aug 2022) | PCIe 6.0 (PAM-4) | **~121 GB/s** | Multi-level fabric; peer-to-peer DMA; back-invalidation; memory *sharing* (vs. pooling) |
| **3.1** (Nov 2023) | PCIe 6.0 | 121 GB/s | Refinements to 3.0; enhanced security |
| **3.2** (Dec 2024) | PCIe 6.0 | 121 GB/s | Additional device types; fabric management |
| **4.0** (Nov 2025) | PCIe 7.0 | ~242 GB/s | Next-gen bandwidth doubling |

*Sources: Wikipedia "Compute Express Link" (en.wikipedia.org/wiki/Compute_Express_Link); CXL Consortium (computeexpresslink.org).*

**CXL 3.0's key TLB/memory implication:** CXL 3.0 introduces **back-invalidation** — a device can proactively send an invalidation message to the host CPU's cache when the device modifies memory the CPU may have cached. This is essential for true multi-host coherence (multiple server nodes sharing the same CXL-attached memory pool via a CXL fabric switch). For GPU architects: CXL Type 2 devices (GPU class) can participate in a coherent domain where the GPU's local HBM is visible to the host CPU at cache-line granularity — the same value proposition as NVLink-C2C, but over a standardized, cross-vendor fabric rather than NVIDIA's proprietary interconnect.

---

## 10. Java/JVM Intuition Pumps

These analogies are deliberately imperfect; they are *structural* maps, not exact equivalents. Use them to build intuition, then discard them when the nuances matter.

### 10.1 Page Table Walk ≈ B+ Tree Traversal on Every Field Access

Imagine that every time you wrote `customer.getOrders().get(0).getLineItems()`, before the JVM could execute `GETFIELD`, it had to traverse a 4-level B+ tree — the page table — to convert the object's virtual address into its physical RAM address. Most of the time this traversal is skipped because the TLB caches recent translations (like an inline cache). But when the cache misses, all 4 levels must be read from RAM, each a potential cache miss in its own right.

In a Java application with a 100 GB heap, random pointer-chasing (deserialization, graph traversals, cache misses in hash maps) generates huge volumes of TLB misses because the working set of *translations* is far larger than the TLB can hold. The page table itself is a data structure that lives in memory and is subject to cache pressure.

### 10.2 TLB ≈ JIT Inline Cache for Virtual Dispatch

The JVM's JIT compiles virtual dispatch by maintaining an **inline cache** — a per-call-site cache of the most recently seen target class and compiled method address. If the receiver type matches, dispatch is a single direct jump (analogous to a TLB hit: ~1 cycle). If it misses (megamorphic call site), the JIT must go through the full vtable / itable lookup (analogous to a TLB miss + page walk: tens to hundreds of cycles).

Both are associative caches of recent address translations. Both degrade badly under high polymorphism (many different virtual addresses mapping to many different physical targets). Both have a finite capacity that, once exceeded, means every "access" is a miss.

### 10.3 TLB Shootdown ≈ JVM SafePoint for Global State Change

When a JVM needs to change a global invariant — like GC safe-point, code deoptimization, or biased lock revocation — it must stop all threads, perform the change, and release them. TLB shootdown is structurally identical: one CPU needs to change a mapping (unmap a page), must stop all other CPUs via IPI, wait for their TLB flush acknowledgment, then proceed.

Both have an O(N) scaling problem as N (cores/threads) grows. A 256-core machine doing frequent TLB shootdowns (from intensive mmap/munmap activity — e.g., a GC that returns pages to the OS) can spend surprising fractions of time in cross-core coordination. The JVM's `ZGC` and `Shenandoah` are designed partly to avoid this by never holding global safepoints during concurrent phases — the analog in the OS world is avoiding `munmap` during latency-sensitive paths.

### 10.4 GPU Page Fault ≈ Network I/O in NIO, but Worse

In Java NIO, a blocking network read parks the current thread while an async I/O completes, then resumes when data arrives. The thread is not consuming CPU; other threads run.

A GPU page fault is more disruptive: the *warp* (32 hardware threads executing in lockstep) is stalled. All 32 threads wait, consuming SM resources (register file, shared memory allocation) without making progress. While one warp stalls, other warps on the same SM *can* run — this is CUDA's **latency hiding** mechanism. But if *many* warps are faulting simultaneously (as happens with freshly allocated UVM memory accessed randomly), the SM's warp scheduler runs out of ready warps, and the SM goes idle. This is why UVM page faults are an order of magnitude more damaging to GPU throughput than equivalent operations on a CPU: the GPU has far less per-thread buffering to hide latency.

---

## Summary: The Dependency Map

```
Physical RAM
    ↕ addressed by
Physical Frame Numbers (PFNs)
    ↕ mapped by
Page Tables (radix tree, 4–5 levels, per-process, in RAM)
    ↕ base address held in
CR3 register (per hardware thread, updated on context switch)
    ↕ walked by
MMU hardware (on TLB miss)
    ↕ cached in
TLB (L1 dTLB / L1 iTLB / L2 STLB — per core, ~1–12 cycle hit)
    ↕ invalidated across cores by
TLB Shootdown via IPI (100 ns–50 µs depending on core count)
    ↕ extended to GPU by
GMMU (GPU's own page tables + tiny TLB, page faults → CPU driver)
    ↕ unified by
CUDA UVM / ROCm HMM (single VA space, demand migration via PME)
    ↕ hardware-coherent on
Grace-Hopper (NVLink-C2C + ATS, shared page table, cache-line coherence)
    ↕ cross-host coherence via
CXL 3.x (CXL.mem + CXL.cache, coherent memory fabric at PCIe 6.0 speed)
```

---

## Verified Source Bibliography

1. **Intel® 64 and IA-32 Architectures Software Developer's Manual (SDM)**, Combined Volumes 1–4, Version 091, April 2026.
   - Volume 3A, Chapter 4: "Paging" (page tables, CR3, PML4/5, PTEs, page faults).
   - Verification URL: https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html

2. **Intel® 64 and IA-32 Architectures Optimization Reference Manual**, Volume 1, Version 050.
   - Section 2.2: Front End; Table 2-3: TLB characteristics for Golden Cove microarchitecture.
   - Verification URL: (same as above, linked from SDM page)

3. **AMD64 Architecture Programmer's Manual**, Volume 2: System Programming, Publication 24593.
   - Section 5.3: "Page Translation and Protection"; §5.4.3: Huge pages.
   - Verification URL: developer.amd.com (search "AMD64 Architecture Programmer's Manual Vol 2 24593")
   - Also: AMD Software Optimization Guide for AMD EPYC 7003 Series Processors (Zen 3) and Zen 4 equivalent.

4. **"What Every Programmer Should Know About Memory"**, Ulrich Drepper, Red Hat, 2007.
   - Section 3 ("CPU Caches") and Section 3.4 ("TLB"), quantifying page walk costs and TLB reach.
   - Verification URL: https://www.akkadia.org/drepper/cpumemory.pdf

5. **ARM Architecture Reference Manual for A-profile architecture (ARMv8-A/ARMv9-A)**.
   - Section D8: "The AArch64 Virtual Memory System Architecture"; D8.1 "Translation granule."
   - Verification URL: developer.arm.com (search "ARM Architecture Reference Manual ARMv9-A")

6. **CXL Consortium Specification History**.
   - CXL 3.0 released August 2022; CXL 3.1 released November 2023; CXL 3.2 released December 2024; CXL 4.0 released November 2025.
   - Verification URL: https://www.computeexpresslink.org/download-the-specification
   - Secondary verification: Wikipedia "Compute Express Link" (en.wikipedia.org/wiki/Compute_Express_Link).

7. **PCI Express Base Specification / PCIe ATS**.
   - Address Translation Services (ATS) defined in PCIe Base Specification (PCI-SIG); IOMMU ATS/ATC/PRI described in I/O MMU Wikipedia article (en.wikipedia.org/wiki/I/O_memory_management_unit).
   - Verification URL: pcisig.com.

8. **NVIDIA CUDA Programming Guide — Unified Memory**.
   - Page Migration Engine, `cudaMallocManaged`, Pascal vs. Kepler behavior.
   - Verification URL: https://docs.nvidia.com/cuda/cuda-c-programming-guide/
   - Blog companion: https://developer.nvidia.com/blog/unified-memory-cuda-beginners/

9. **NVIDIA Grace Hopper Superchip Architecture Whitepaper / Developer Blog**.
   - NVLink-C2C bandwidth (900 GB/s), ATS shared page table, LPDDR5X memory, 608 GB addressable per superchip.
   - Verification URL: https://developer.nvidia.com/blog/nvidia-grace-hopper-superchip-architecture-in-depth/

10. **NVIDIA Hopper Architecture In-Depth**.
    - H100 SM count (144 SMs), HBM3 bandwidth (3 TB/s), NVLink 4.
    - Verification URL: https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/

---

## What This Chapter Does Not Cover (Intentional Scope Bounds)

- **IOMMU (Input/Output MMU)** in depth — the system-level MMU that protects against DMA attacks from peripheral devices; relevant when GPUs do direct PCIe DMA.
- **NUMA (Non-Uniform Memory Access)** effects on page placement — important for multi-socket servers and for Grace-Hopper's two NUMA nodes.
- **Copy-on-Write (CoW) and `fork()`** — how the OS shares pages between parent/child processes until a write forces duplication.
- **Transparent Huge Pages (THP)** tuning on Linux — `khugepaged`, `defer+madvise` vs. `always` modes.
- **GPU-specific GMMU details** for NVIDIA Blackwell (B100/B200) and AMD CDNA3 (MI300X with unified HBM) — these architectures iterate on the Grace-Hopper model and are covered in the bottleneck-specific chapters that follow.

Each of these topics is referenced in subsequent chapters of this guide; the foundation laid here — virtual addresses, page tables, TLB, GMMU, shootdown, and unified memory — is the prerequisite vocabulary for all of them.
