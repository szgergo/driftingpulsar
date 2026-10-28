# How the GPU MMU (GMMU) Becomes a Bottleneck When Many Kernels Run Concurrently

> **Scope.** This report explains, in technical depth, why and how the **GPU Memory Management Unit (GMMU)** — the on‑chip virtual‑to‑physical address‑translation subsystem (TLB hierarchy + page‑table walkers + fault buffer + replay logic) — becomes the dominant performance bottleneck when **many GPU kernels execute concurrently** (CUDA streams, NVIDIA MPS, MIG, vGPU/SR‑IOV, Unified Memory, MI300X with multiple XCCs, etc.).
>
> **Sourcing rules used.** Every quantitative or architectural claim is backed by a citation that is either (a) a peer‑reviewed paper (ISCA / MICRO / HPCA / ASPLOS / SC / PPoPP), (b) an official vendor document or open‑source driver, or (c) an arxiv preprint by recognized authors. Each footnote contains the verification URL. Sources that are still relevant as of 2026 are preferred; foundational older work is included only where current architectures still inherit its assumptions.

---

## Glossary of Three‑Letter Abbreviations

For readers new to the GPU‑memory/virtualization stack, every three‑letter acronym used in this report is defined once below. Vendor‑proprietary terms are tagged with the vendor.

| Abbr. | Stands for | What it is |
|-------|------------|------------|
| **ACM** | Association for Computing Machinery | Professional society; publisher of ASPLOS, MICRO, ISCA, etc. — used here only in citation URLs (`dl.acm.org`). |
| **AMD** | Advanced Micro Devices | GPU vendor; produces the CDNA3/MI300X discussed in §1.2. |
| **ATS** | Address Translation Services | PCIe specification (since PCIe 3.0) that lets an endpoint device — e.g., a GPU — request virtual→physical translations from the host IOMMU directly, instead of faulting back to the CPU. Used by GH200/GB200 over NVLink‑C2C. |
| **BVH** | Bounding Volume Hierarchy | The tree structure ray‑tracing accelerators traverse when intersecting rays with scene geometry. *Heliostat* repurposes idle BVH walkers as extra page‑table walkers. |
| **CPU** | Central Processing Unit | The host processor; runs the NVIDIA UVM driver and services GPU page faults. |
| **DMA** | Direct Memory Access | Hardware mechanism by which a device (NIC, GPU) accesses host memory without involving the CPU. Confidential Compute mode adds encryption to GPU DMA. |
| **DOI** | Digital Object Identifier | Persistent identifier for academic papers; used in this report's footnotes. |
| **FFT** | Fast Fourier Transform | A classic compute kernel; cited as an extreme low‑MPKI workload (L2 TLB MPKI = 0.5) in STAR's contention study. |
| **GFX** | Graphics (IP block) | AMD's internal name for the graphics/compute IP version in a GPU (e.g., "GFX 9.4.3" denotes MI300X's shader engine generation). |
| **GPA** | Guest Physical Address | In virtualization, the "physical" address as seen by a guest VM. Translated to an HPA by the host IOMMU. |
| **GPC** | Graphics Processing Cluster | NVIDIA's mid‑level GPU partition: a cluster of TPCs/SMs sharing an L2 TLB slice and a pool of page‑table walkers. |
| **GPU** | Graphics Processing Unit | The massively parallel accelerator whose MMU this report is about. |
| **GVA** | Guest Virtual Address | The virtual address used inside a guest VM's GPU kernel; translated GVA→GPA by the GMMU, then GPA→HPA by the IOMMU. |
| **HMM** | Heterogeneous Memory Management | Linux kernel subsystem that lets a device share the CPU's page tables, enabling true unified virtual addressing without a separate driver‑managed memory pool. |
| **HPA** | Host Physical Address | The true DRAM address on the host. Last step of two‑level translation in SR‑IOV/vGPU. |
| **IOV** | I/O Virtualization | Used here only in **SR‑IOV** (Single‑Root I/O Virtualization), the PCIe standard that exposes a physical device as multiple Virtual Functions (VFs) to different VMs. |
| **IPC** | Inter‑Process Communication | OS mechanisms (shared memory, sockets, pipes) for processes to exchange data. CUDA MPS removes IPC overhead by merging clients into one GPU context. |
| **LLM** | Large Language Model | Transformer‑based language model (e.g., GPT, Llama); cited as the workload class exhibiting up to 78× slowdown under demand‑paged multitasking. |
| **MIG** | Multi‑Instance GPU (NVIDIA) | Hardware partitioning feature on A100/H100/B200 that splits one GPU into up to 7 isolated instances with their own SMs, L2 slice and memory channels — but, per STAR, **not** their own L3 TLB. |
| **MMU** | Memory Management Unit | The generic name for the virtual→physical translation hardware in any processor. The **GPU MMU** ("**GMMU**") is the subject of this report. |
| **MPS** | Multi‑Process Service (NVIDIA) | CUDA feature that funnels multiple client processes into one shared GPU context, eliminating per‑process scheduling overhead at the cost of a combined TLB working set. |
| **MPW** | Marching Page Walks | Name of an HPCA 2025 technique that batches and concurrently processes GPU page‑table walks; reduces walker queueing latency by 86.7 %. |
| **PTE** | Page Table Entry | A single leaf entry in a page table, holding a virtual→physical mapping plus permission bits. Hopper/Blackwell place two PTEs per leaf slot (64 KB and 4 KB). |
| **PTW** | Page Table Walker | Dedicated hardware unit that traverses page‑table levels on a TLB miss. NVIDIA Ampere has ~8 PTWs per GPC; each handles only one walk request at a time. |
| **RTX** | (NVIDIA brand, not an abbreviation in the engineering sense) | NVIDIA's consumer GPU brand for ray‑tracing‑capable parts (e.g., **RTX 5080** used in MSched's per‑fault measurements). |
| **TEE** | Trusted Execution Environment | Hardware‑isolated enclave (e.g., AMD SEV‑SNP, Intel TDX, NVIDIA CC mode) that protects code and data from the hypervisor/host. H100/B200 CC mode adds GPU TEEs. |
| **TLB** | Translation Lookaside Buffer | On‑chip cache of recent virtual→physical address translations. GPUs have a three‑level TLB hierarchy (L1 per SM/TPC, L2 per GPC, L3 GPU‑wide). |
| **TPC** | Texture Processing Cluster | NVIDIA's smallest GPC sub‑unit: a pair of SMs that share an L1 TLB. |
| **URL** | Uniform Resource Locator | Web address; used in citations. |
| **UVM** | Unified Virtual Memory (NVIDIA) | The CUDA feature/driver that makes one virtual address space span CPU + GPU memory via on‑demand paging (`cudaMallocManaged`). The Linux kernel module is literally named `nvidia-uvm`. |
| **XCC** | Accelerator Compute Complex (AMD) | The chiplet unit on MI300X holding shader engines and an associated GFXHUB; MI300X has 8 XCCs all sharing one VMID space. (AMD also uses "XCD" — Accelerator Complex Die — for the same physical block.) |

Also referenced as four‑+ letter related terms (for completeness): **GMMU** (GPU MMU), **SIMT** (Single Instruction, Multiple Threads), **MPKI** (Misses Per Kilo Instruction), **MSHR** (Miss‑Status‑Holding Register), **IOMMU** (I/O MMU), **PASID** (Process Address Space ID), **VMID** (Virtual Machine ID), **NIC** (Network Interface Card), and **SM/CU** (Streaming Multiprocessor / Compute Unit — NVIDIA / AMD terms for the core execution block).

---

## Executive Summary

GMMU contention under concurrent kernels arises from **four structural problems** that are all simultaneously stressed when many kernels coexist:

1. **TLB thrashing across kernels.** Independent kernels evict each other's TLB entries; on A100/H100 the **L3 TLB is globally shared even under MIG**, so cross‑tenant interference cannot be eliminated by hardware partitioning alone — measured **up to 48 % performance drop** for MIG workloads dominated by high‑MPKI co‑runners.[^star]
2. **Page Table Walker (PTW) serialization.** A GPU has a small, fixed number of hardware PTWs; under SIMT, each warp can produce up to 32 simultaneous TLB misses, and walks queue behind one another. The **queueing latency dominates total translation latency** (Marching Page Walks reduces it by **86.7 %**, lifting GPU throughput by **55.6 %**).[^mpw]
3. **Fault‑buffer back‑pressure under Unified Memory / on‑demand paging.** A single GPU page fault costs **31.79 µs on RTX 5080 / PCIe 5.0**, of which **96 % is control plane** (CPU interrupt, driver, TLB shootdown, replay); many SMs share **one fault buffer**, and a single fault **locks an entire SM's TLB**, stalling thousands of threads.[^msched][^maxuvm]
4. **Multi‑tenant / virtualization translation overheads.** SR‑IOV / vGPU and Confidential Compute introduce **two‑level translation** (IOMMU + GMMU) and per‑VM page‑table bases; MPS/streams collapse processes into one address space and instead push pressure to the **shared TLB working set**.[^vgpu][^h100cc]

The combined effect under modern multi‑tenant GPU workloads (LLM inference, cloud GPU sharing) reaches **78× slowdown** versus an ideal (no‑fault, no‑contention) baseline.[^msched]

```mermaid
flowchart TD
    A[Many concurrent kernels<br/>streams / MPS / MIG / VMs] --> B[Combined virtual working set<br/>exceeds TLB reach]
    A --> C[Bursts of warp-wide TLB misses<br/>up to 32 per warp]
    A --> D[Bursts of UVM page faults<br/>one fault buffer for all SMs]
    B --> E[L1/L2/L3 TLB thrashing<br/>sub-entry under-use]
    C --> F[PTW queue fills<br/>walker serialization]
    D --> G[Per-SM TLB lock<br/>CPU-driver service loop]
    E --> H[(GMMU bottleneck<br/>up to 78× slowdown)]
    F --> H
    G --> H
```

---

## 1. GMMU Architecture in 2024–2026 GPUs

### 1.1 NVIDIA Hopper (H100) and Blackwell (B100/B200)

NVIDIA's open kernel modules expose the GMMU "Format Version 3" used on Hopper/Blackwell: a **5‑level page table over a 57‑bit virtual address space** (PD4 → PD3 → PD2 → PD1 → PD0 → PT_BIG/PT_SMALL), with dual PTEs at the leaf permitting simultaneous **64 KB and 4 KB pages**, plus 2 MB and 512 MB huge pages.[^nvgmmu] Blackwell reuses the same GMMU format and adds extra fault types for confidential compute (`CC_VIOLATION`, `POISONED`, `ATOMIC_VIOLATION`), and a dual fault buffer split into **REPLAYABLE** and **NON‑REPLAYABLE** queues.[^nvblackwell]

The empirically reverse‑engineered Ampere/Hopper TLB hierarchy (used as the reference model in 2024–2025 architecture papers) is:[^star]

| Level | Entries | Associativity | Sub‑entries / entry | Scope                | Hit latency |
|------:|--------:|:--------------|---------------------:|----------------------|------------:|
| L1 TLB |    16  | 16‑way SA     | 1                    | shared by an SM-pair (TPC) | 1 cycle  |
| L2 TLB |   128  | 8‑way SA      | **16**               | GPC‑shared           | 10 cycles  |
| L3 TLB |  1 024 | 8‑way SA      | **16**               | GPU‑wide             | 40 cycles  |
| PTW    |    8 / GPC | —         | —                    | shared by GPC SMs    | ~100 cycles **per level** |
| Page‑walk cache | 128 | — | —                | shared across PTWs in a GPC | — |

A "sub‑entry" tracks one 64 KB page inside a 1 MB‑aligned range; **all 16 sub‑entries are evicted atomically** when their host TLB entry is replaced — a key reason stride and irregular kernels waste capacity.[^star]

### 1.2 AMD CDNA3 / MI300X

The ROCm/amdgpu driver shows MI300X (GFX IP 9.4.3) uses a **48‑bit (256 TB) virtual space, 3‑level page table with 9‑bit blocks (512 entries / level)** and **one GFXHUB per XCC chiplet** (8 hubs on MI300X), all sharing the same VMID space.[^amdgfx] The MMHUB v4.2.0 block supports **18 invalidation engines** (ENG0–ENG17), per‑VMID flush acknowledgment, and PASID‑based shootdowns that fan out across **all** hubs simultaneously (`all_hub = true`) — essential for chiplet coherency.[^amdmmhub]

### 1.3 NVIDIA Grace‑Hopper / GB200 — ATS over NVLink‑C2C

Grace‑Hopper (GH200) and GB200 superchips replace fault‑based migration with **PCIe ATS over NVLink‑C2C at ~900 GB/s**, letting the GPU walk **CPU page tables directly** and avoid per‑page migration entirely.[^msched][^maxuvm] On PCIe‑attached H100/B200 the legacy GMMU fault path is still the binding bottleneck.

---

## 2. Bottleneck #1 — TLB Thrashing Across Concurrent Kernels

**Mechanism.** Each kernel touches a virtual footprint *V_k*; with N kernels sharing the TLB hierarchy, the effective working set is the union ⋃ *V_k* and easily exceeds the **1 024‑entry L3 TLB × 16 sub‑entries × 64 KB = 1 GB reach** on Ampere.[^star]

### Foundational numbers (Power et al., HPCA 2014)

The first rigorous GPU‑MMU measurement showed that a 6‑CU GPU already needed **hundreds of translations per cycle**, the coalescer alone filtered them by **6.8×**, and post‑coalescing the per‑CU TLB still missed at **29 %** with bursts of ~60 concurrent misses.[^power14] Modern GPUs have 100+ SMs, so the burst size and queue depth grow proportionally — the underlying architecture has not changed.

### Multi‑application contention — MASK (ASPLOS 2018)

MASK identified that **concurrent applications sharing a TLB evict each other's entries**, causing cascading miss storms, and proposed token‑based scheduling to throttle the offending warps.[^mask]

### MIG/multi‑tenant TLB contention — STAR (MICRO 2024)

The 2024 STAR paper (Li et al., w/ Aamer Jaleel @ NVIDIA) is the authoritative recent characterization:[^star]

- **The L1 and L2 TLBs are partitioned per MIG instance, but the L3 TLB is *not* partitioned — it is shared globally across all MIG instances.** MIG therefore does **not** isolate translation.
- Workload **W1** (all‑high‑MPKI co‑runners: MT + ATAX + BICG): **48 % average performance drop** from L3 TLB contention.
- For MT under W3, **>80 % of translation reuses miss in L3 TLB** when co‑running, vs. 5.8 % when alone.
- Sub‑entry waste is severe under stride access: in W4, **69.8 % of TLB entries are evicted with just 2 of 16 sub‑entries used**; in W1, ATAX evicts **73.4 % of entries with <8 sub‑entries used** (zero eviction when run alone).
- L2 TLB MPKI varies **410×** across access patterns (FFT 0.5 vs BICG 208.9), so adversarial co‑runners can crush each other.

STAR's proposed sub‑entry sharing yields **+30.2 %** average improvement across nine multi‑tenant mixes — implying the baseline L3 thrash penalty is on that same order.[^star]

---

## 3. Bottleneck #2 — Page Table Walker (PTW) Serialization

### The structural problem

A GPU has **~8 PTWs per GPC** with ~100 cycles per page‑table level (×4 levels ≈ 400 cycles per walk) on Ampere‑class hardware.[^star] Under SIMT, **one warp may produce 32 simultaneous TLB misses** if access is uncoalesced, and each hardware walker processes **only a single walk request at a time**.[^mpw][^shin18]

### Walker queueing dominates translation latency — *Marching Page Walks*, HPCA 2025

> *"Each hardware walker handles only a single walk request at a time. GPU applications concurrently access pages in wide address ranges, so the walk queue fills deeply and queueing latency dominates total translation time. MPW reduces the queueing latency of page walks by 86.7 % and improves GPU performance by 55.6 % over the baseline."*[^mpw]

### Software‑managed walkers — *SoftWalker*, ISCA 2025

For irregular workloads (graph, sparse), Jang et al. show on real NVIDIA hardware that hardware PTWs are the binding bottleneck and offload walks to GPU cores; gains scale with the count of concurrent walks they previously had to serialize.[^softwalker]

### Speculative translation — *Park et al.*, MICRO 2024

Argues that **PTW serialization "significantly increases memory access latency"** in concurrent SIMT workloads and overlaps speculative loads with the walk.[^speculative]

### Repurposing RT cores for PTW — *Heliostat*, ISCA 2025

Observes that a BVH walk is structurally similar to a page‑table walk, repurposes idle RT accelerators as additional walkers, achieves **1.93× speedup over baseline** at **1.53 % area / 5.8 % power**.[^heliostat]

### LATPC, ISCA 2025 — the second walker‑side bottleneck

LATPC pinpoints **two** key sources of address‑translation latency under contention: (i) PTW serialization and (ii) **MSHR reservation failures** — when all Miss‑Status‑Holding‑Registers are occupied by in‑flight walks, *new* TLB misses cannot even be enqueued and the SM stalls fully.[^latpc]

---

## 4. Bottleneck #3 — Unified Memory Fault Storms

When concurrent kernels use `cudaMallocManaged` / HMM, **every TLB miss whose PTE is invalid becomes a fault** that traps to the CPU UVM driver.

### Per‑fault cost

Recent RTX 5080 / PCIe 5.0 measurements:

> *"Handling a single GPU page fault takes **31.79 µs**, of which only **1.35 µs (4 %)** is spent on data transfer, while the remaining **96 % is control plane**."*[^msched]

### Per‑SM stall amplification

> *"When Pascal and Volta GPUs access a page not resident in local GPU memory the translation for this page generates a fault message and **locks the TLBs for the corresponding SM** … any new translations will be stalled until all faults are resolved."*[^maxuvm]

> *"A page fault triggered by a single GPU thread locks the TLB of the entire CU and prevents further address translations until the fault is resolved, stalling thousands of concurrent GPU threads on that CU."*[^msched]

### One fault buffer, many SMs

NVIDIA's open UVM driver (`uvm_gpu_replayable_faults.h`) implements **four replay policies** (`BLOCK`, `BATCH`, `BATCH_FLUSH`, `ONCE`) over a single ring buffer in system memory.[^uvmrepl] Under concurrent kernels:

- All SMs deposit faults into the same buffer; bursts cause **back‑pressure** that stalls additional fault writes.
- The driver coalesces duplicates (`num_cached_faults` vs `num_coalesced_faults`) — on pathological patterns NVIDIA documents **up to 114 fault messages for a single page** prior to deduplication.[^maxuvm]
- More SMs ⇒ **more concurrent faults**: *"The primary factor for higher bandwidth is that the A100 GPU with 108 SMs can generate more page faults due to a higher number of active thread blocks on the GPU."*[^oversub]

### Fine‑grained vs bulk migration

> *"Fine‑grained migration via page faults yields a meager effective throughput of **0.12 GB/s**, batched transfer saturates the interconnect at **41.7 GB/s — a 347× improvement**."*[^msched]

### Worst‑case slowdowns

| Configuration                                  | Slowdown / speedup vs baseline | Source |
|------------------------------------------------|:-----------------------------|:------:|
| Demand‑paged UVM with random access, oversubscribed | **Up to 100× slowdown** vs pinned | [^oversub] |
| LLM multitasking under demand paging           | **Up to 78× slowdown** vs ideal | [^msched] |
| MSched prefetch vs demand paging (LLM)         | **57.88× faster**             | [^msched] |
| Mosaic multi‑page‑size (multi‑tenant)          | **+55.5 % homogeneous, +29.7 % heterogeneous** | [^mosaic] |
| Marching Page Walks (HPCA 2025)                | **+55.6 %**                   | [^mpw] |
| Heliostat (ISCA 2025)                          | **1.93×**                     | [^heliostat] |
| STAR sub‑entry sharing (MICRO 2024)            | **+30.2 %**                   | [^star] |
| Coalescer filtering (HPCA 2014, foundational)  | **6.8× TLB‑bandwidth reduction** | [^power14] |

---

## 5. Bottleneck #4 — Multi‑Tenancy, MPS, MIG, vGPU, Confidential Compute

### 5.1 NVIDIA MPS (Multi‑Process Service)

MPS funnels all client processes into **one shared GPU context**, eliminating cross‑process TLB shootdowns at the cost of **TLB working‑set inflation** equal to the union of all clients' footprints.[^mpsdocs] Quoted from NVIDIA:

> *"Without MPS, when processes share the GPU their scheduling resources must be swapped on and off the GPU. The MPS server shares one set of scheduling resources between all of its clients, eliminating the overhead of swapping when the GPU is scheduling between those clients."*[^mpsdocs]

This is precisely the scenario MASK targets: shared TLB, no isolation, contention scales with client count.[^mask]

### 5.2 MIG (A100 / H100 / B200)

MIG partitions L2 cache, memory controllers, and DRAM channels — **but the L3 TLB is shared globally**, so co‑tenants thrash translation even though compute and bandwidth are isolated.[^star][^ampereblog] H100 adds per‑instance perf counters and MIG‑level TEE for Confidential Compute.[^hopperblog]

### 5.3 SR‑IOV / vGPU — IOMMU + GMMU double translation

In SR‑IOV / passthrough mode, every GPU access to system memory traverses **both** the host IOMMU (GPA → HPA) **and** the GMMU (GVA → GPA). On time‑sliced (pre‑Ampere) vGPU, scheduling quanta force **full TLB shootdowns across all SMs** at each VM switch.[^vgpu] Ampere/Hopper SR‑IOV moves to per‑VF hardware‑isolated GMMU contexts.[^ampereblog][^hopperblog]

### 5.4 Confidential Computing (H100/B200 CC mode)

CC mode adds encrypted DMA and per‑VM TEE: GMMU enforces additional permission checks and **new fault types** (`CC_VIOLATION`, etc.), increasing per‑fault work in the driver.[^nvblackwell][^h100cc]

### 5.5 CUDA streams within one process

Even within a single process, concurrent kernels in different streams share **one** page table tree and **one** fault buffer. Their combined virtual footprint stresses the L2/L3 TLB exactly as MPS does, only without IPC. Each new SM enabled for concurrency proportionally increases fault‑buffer load.[^oversub]

---

## 6. Putting It All Together — A Causal Chain

```mermaid
flowchart LR
    K1[Kernel A] -->|warp 32 misses| TLB[L1/L2/L3 TLB]
    K2[Kernel B] -->|warp 32 misses| TLB
    K3[Kernel C] -->|warp 32 misses| TLB
    TLB -->|misses| PTW[PTWs<br/>8/GPC, 1 request each]
    PTW -->|in-flight walks| MSHR[MSHR full]
    MSHR -->|reservation fail| SM_STALL[SM stalls]
    PTW -->|PTE invalid| FB[(Fault buffer)]
    FB --> CPU[CPU UVM driver]
    CPU -->|31.79 µs/fault| MIG[Migrate + update PTE]
    MIG -->|replay| TLB
    CPU -->|TLB shootdown| TLB
```

Every box on the right of the diagram is a **serialization point** that a single‑kernel benchmark rarely exercises but that lights up the moment many kernels run in parallel.

---

## 7. Mitigations Supported by Evidence

| Mitigation                                | Effect                                  | Source |
|-------------------------------------------|-----------------------------------------|:------:|
| Use **2 MB pages** ("the largest page size at which GPU MMU can operate") for managed memory | 512× fewer L3 TLB entries needed | [^oversub] |
| **`cudaMemPrefetchAsync`** before kernel launch | Removes fault‑time stalls; 81× speedup on simple kernels | [^uvmbeginners] |
| **`cudaMemAdvise(SetReadMostly / SetAccessedBy)`** | Read‑sharing without per‑fault migration | [^maxuvm] |
| **Pinned `cudaMalloc`** instead of managed | Eliminates fault path entirely | [^oversub] |
| **Mosaic** multi‑page‑size manager | +29.7–55.5 % | [^mosaic] |
| **MASK** epoch+token TLB scheduling | Multi‑app TLB contention | [^mask] |
| **STAR** sub‑entry sharing                | +30.2 % MIG multi‑tenant | [^star] |
| **Marching Page Walks** (HPCA 2025)       | +55.6 %, –86.7 % walk queueing | [^mpw] |
| **Heliostat** (RT‑core PTWs, ISCA 2025)   | 1.93× speedup, 1.53 % area | [^heliostat] |
| **SoftWalker** (ISCA 2025)                | Software PTW for irregular workloads | [^softwalker] |
| **NVLink‑C2C + ATS** (GH200/GB200)        | Eliminates fault‑driven migration | [^msched] |
| MIG + MPS within instance                  | Hardware isolation + intra‑instance concurrency | [^miguide] |
| Density prefetch in UVM driver             | Reduces fault count for streaming workloads | [^maxuvm] |

---

## 8. Confidence Assessment

| Claim category | Confidence | Notes |
|---|---|---|
| GMMU architecture of Hopper/Blackwell (5‑level PT, 57‑bit VA, dual leaf PTE, 4 KB/64 KB/2 MB/512 MB pages) | **High** | NVIDIA open kernel‑module source verified.[^nvgmmu][^nvblackwell] |
| GMMU architecture of MI300X (48‑bit VA, 3‑level PT, 8 GFXHUBs, MMHUB v4.2.0) | **High** | ROCm/amdgpu driver source verified.[^amdgfx][^amdmmhub] |
| Specific A100 TLB sizes (16/128/1024 entries, 16 sub‑entries) | **High** | STAR (MICRO 2024, NVIDIA co‑author) Table I, consistent with prior microbenchmarking.[^star] |
| MIG L3 TLB is globally shared (not partitioned) | **High** | STAR Section IV‑A.[^star] |
| Per‑fault 31.79 µs / 96 % control‑plane on PCIe 5.0 | **Medium‑high** | MSched arxiv:2512.24637 (Dec 2025) — single source but methodologically explicit.[^msched] |
| 78× slowdown for LLM multitasking under demand paging | **Medium** | MSched arxiv preprint, not yet peer‑reviewed at time of writing.[^msched] |
| Marching Page Walks 86.7 %/55.6 % numbers | **High** | HPCA 2025, DOI verified.[^mpw] |
| Walker count "8 per GPC, 100 cycles/level" on A100 | **Medium** | Stated in STAR Table I citing prior reverse‑engineering; NVIDIA does not publish it directly.[^star] |
| MIG TLB partitioning details (L1/L2 partitioned, L3 not) | **High** | STAR Section IV‑A, with quantitative co‑run data.[^star] |
| AMD MI300X TLB entry counts (per‑level sizes) | **Low** | Not exposed by ROCm sources; secondary‑source figures (L1=64/CU, L2=2048/chiplet, L3=16 384) **not used** as quantitative claims in this report. |
| Mitigations effectiveness numbers | **High** for cited works; **Medium** when extrapolating | All numbers are from cited primary sources. |

Assumptions made:
- "Concurrent kernels" in this report means any of: CUDA streams in one process, MPS clients, MIG co‑tenants, separate VMs via vGPU/SR‑IOV. The mechanisms differ but all funnel into the same GMMU structures.
- 2026 relevance: every cited architecture (Hopper, Blackwell, MI300X, GH200) is in active production and the cited 2024–2025 papers target precisely these parts; no superseded architectures were used to anchor quantitative claims.
- Where vendor whitepapers were inaccessible (Hopper / Blackwell architecture PDFs sometimes return 404), the open driver source was used as the primary verification.

---

## Footnotes (verification links)

[^nvgmmu]: NVIDIA open GPU kernel modules — Hopper GMMU format (Version 3, 5‑level page tables): [`src/nvidia/src/kernel/gpu/mmu/arch/hopper/kern_gmmu_fmt_gh10x.c`](https://github.com/NVIDIA/open-gpu-kernel-modules/tree/main/src/nvidia/src/kernel/gpu/mmu/arch/hopper).
[^nvblackwell]: NVIDIA open GPU kernel modules — Blackwell GMMU (reuses Format Version 3, dual fault buffer, CC fault types): [`src/nvidia/src/kernel/gpu/mmu/arch/blackwell/kern_gmmu_gb100.c`](https://github.com/NVIDIA/open-gpu-kernel-modules/tree/main/src/nvidia/src/kernel/gpu/mmu/arch/blackwell).
[^amdgfx]: ROCm/amdgpu, `drivers/gpu/drm/amd/amdgpu/gmc_v9_0.c` — MI300X (GFX 9.4.3) VM config: `amdgpu_vm_adjust_size(adev, 256*1024, 9, 3, 48)` and per‑XCC GFXHUB. Source: [ROCm/ROCK-Kernel-Driver](https://github.com/ROCm/ROCK-Kernel-Driver).
[^amdmmhub]: ROCm/amdgpu, `drivers/gpu/drm/amd/amdgpu/mmhub_v4_2_0.c` — 18 invalidation engines, `MMVM_CONTEXT1_CNTL`, `MMMC_VM_MX_L1_TLB_CNTL`, PASID flush across all hubs. Source: [ROCm/ROCK-Kernel-Driver](https://github.com/ROCm/ROCK-Kernel-Driver).
[^star]: Li, Jaleel, et al., *"Improving Multi‑Instance GPU Efficiency via Sub‑Entry Sharing TLB Design"*, MICRO 2024. arXiv: <https://arxiv.org/abs/2404.18361> (HTML: <https://arxiv.org/html/2404.18361v1>). See Section IV‑A, Table I (TLB hierarchy), Table II (MPKI), Table III (workload mixes).
[^mpw]: Lee, Ko, Yoon, Jeong, Oh, *"Marching Page Walks: Batching and Concurrent Page Table Walks for Enhancing GPU Throughput"*, **HPCA 2025**, DOI 10.1109/HPCA63875.2025.10946291. IEEE: <https://ieeexplore.ieee.org/abstract/document/10946291/>.
[^msched]: Shen et al., *"MSched: GPU Multitasking via Proactive Memory Scheduling"*, arXiv:2512.24637, Dec 2025: <https://arxiv.org/abs/2512.24637>. Provides the RTX 5080 / PCIe 5.0 per‑fault breakdown (31.79 µs, 96 % control plane), 0.12 GB/s vs 41.7 GB/s comparison, and 78×/57.88× LLM numbers.
[^maxuvm]: N. Sakharnykh, *"Maximizing Unified Memory Performance in CUDA"*, NVIDIA Developer Blog: <https://developer.nvidia.com/blog/maximizing-unified-memory-performance-cuda/>. Source of the "TLBs locked per SM on fault" quote and warp‑per‑page optimization.
[^power14]: J. Power et al., *"Supporting x86‑64 Address Translation for 100s of GPU Lanes"*, **HPCA 2014**, DOI 10.1109/HPCA.2014.6835960. IEEE: <https://ieeexplore.ieee.org/abstract/document/6835965>. Foundational TLB pressure / coalescer / 29 % miss data.
[^mask]: R. Ausavarungnirun et al., *"MASK: Redesigning the GPU Memory Hierarchy to Support Multi‑Application Concurrency"*, **ASPLOS 2018**, DOI 10.1145/3296957.3173169. ACM: <https://dl.acm.org/doi/10.1145/3296957.3173169>.
[^shin18]: S. Shin et al., *"Scheduling Page Table Walks for Irregular GPU Applications"*, **ISCA 2018**, DOI 10.1109/ISCA.2018.00025. IEEE: <https://ieeexplore.ieee.org/document/8416834>.
[^softwalker]: Jang et al., *"SoftWalker: Supporting Software Page Table Walk for Irregular GPU Applications"*, **ISCA 2025**, DOI 10.1145/3725843.3756056. ACM: <https://dl.acm.org/doi/abs/10.1145/3725843.3756056>.
[^speculative]: Park et al., *"A Case for Speculative Address Translation with Rapid Validation for GPUs"*, **MICRO 2024**, DOI 10.1109/MICRO61859.2024.00029. IEEE: <https://ieeexplore.ieee.org/document/10764541>.
[^heliostat]: Feng et al., *"Heliostat: Harnessing Ray Tracing Accelerators for Page Table Walks"*, **ISCA 2025**, DOI 10.1145/3695053.3731011. ACM: <https://dl.acm.org/doi/10.1145/3695053.3731011>.
[^latpc]: Ha et al., *"LATPC: Latency‑Aware Translation Path Coordination"*, **ISCA 2025**, DOI 10.1145/3725843.3756069. ACM: <https://dl.acm.org/doi/abs/10.1145/3725843.3756069>.
[^mosaic]: R. Ausavarungnirun et al., *"Mosaic: A GPU Memory Manager with Application‑Transparent Support for Multiple Page Sizes"*, **MICRO 2017**, DOI 10.1145/3123939.3123975. arXiv: <https://arxiv.org/abs/1804.11265>.
[^uvmrepl]: NVIDIA open kernel modules — `kernel-open/nvidia-uvm/uvm_gpu_replayable_faults.h` (defines `uvm_perf_fault_replay_policy_t` with `BLOCK / BATCH / BATCH_FLUSH / ONCE`): <https://github.com/NVIDIA/open-gpu-kernel-modules/blob/main/kernel-open/nvidia-uvm/uvm_gpu_replayable_faults.h>.
[^oversub]: C. Pearson, *"Improving GPU Memory Oversubscription Performance"*, NVIDIA Developer Blog: <https://developer.nvidia.com/blog/improving-gpu-memory-oversubscription-performance/>. Source of "2 MB pages is largest GMMU page size", "108 SMs generate more faults" quote, and >100× variance figure.
[^uvmbeginners]: M. Harris, *"Unified Memory for CUDA Beginners"*, NVIDIA Developer Blog: <https://developer.nvidia.com/blog/unified-memory-cuda-beginners/>. P100 nvprof example: 2.12 ms with faults vs 26.1 µs prefetched (≈ 81×).
[^mpsdocs]: NVIDIA MPS official documentation: <https://docs.nvidia.com/deploy/mps/index.html>.
[^vgpu]: NVIDIA vGPU User Guide (latest): <https://docs.nvidia.com/grid/latest/grid-vgpu-user-guide/index.html>.
[^h100cc]: NVIDIA, *"Confidential Computing on H100 GPUs for Secure and Trustworthy AI"*, Developer Blog: <https://developer.nvidia.com/blog/confidential-computing-on-h100-gpus-for-secure-and-trustworthy-ai/>.
[^ampereblog]: NVIDIA, *"NVIDIA Ampere Architecture In‑Depth"*: <https://developer.nvidia.com/blog/nvidia-ampere-architecture-in-depth/>. Source of "each MIG instance has separate and isolated paths through the entire memory system" quote.
[^hopperblog]: NVIDIA, *"NVIDIA Hopper Architecture In‑Depth"*: <https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/>. Source of 2nd‑gen MIG / per‑instance perf counters / SR‑IOV claims.
[^miguide]: NVIDIA, *"Getting the Most Out of the A100 GPU with Multi‑Instance GPU"*: <https://developer.nvidia.com/blog/getting-the-most-out-of-the-a100-gpu-with-multi-instance-gpu/>.
