# GPU Cache Coherence: NVIDIA and AMD

**Research snapshot:** 2026-11-21  
**Scope:** NVIDIA CUDA-capable GPUs and AMD Radeon/Instinct GPUs, including GPU-internal cache hierarchies, synchronization semantics, CPU–GPU sharing, and relevant multi-GPU boundaries.

This directory separates **where data is cached** from **which agents are guaranteed to observe one another’s writes, and when**. These are related, but they are not interchangeable. In particular, a unified address space, a shared cache, or an atomic instruction does not by itself establish system-wide coherent access.

## Reading order

1. [01-concepts.md](./01-concepts.md) — terminology and the distinctions needed to read the vendor material.
2. [02-nvidia.md](./02-nvidia.md) — NVIDIA cache topology, CUDA scopes, memory synchronization, and CPU/GPU coherence modes.
3. [03-amd.md](./03-amd.md) — AMD Radeon and Instinct cache topologies, HIP coherence modes, and atomics.
4. [04-cross-vendor.md](./04-cross-vendor.md) — comparison, portability limits, and carefully bounded conclusions.
5. [99-sources.md](./99-sources.md) — source register with authority, scope, and caveats.

## Findings at a glance

- “Cache coherence” is overloaded. It can describe a GPU’s internal cache point of coherence, host/device visibility, or hardware-coherent CPU–GPU memory. Keep the scope explicit.
- NVIDIA CUDA and AMD HIP both expose scoped synchronization and atomic operations. Correctness depends on **both** the operation’s order/scope and whether the target allocation, interconnect, and device support that scope.
- NVIDIA’s ordinary discrete-GPU path is not automatically hardware-coherent with CPU caches. Current CUDA supports a range of Unified Memory behaviors, from migration and software coherence to hardware coherence on supported NVLink-C2C systems.
- AMD HIP makes coarse- versus fine-grained allocation coherence explicit. Fine-grained access is useful for concurrent synchronization, but can reduce caching/performance; exact allocation behavior is platform- and flag-dependent.
- Cache hierarchy names and sharing boundaries vary by vendor, product family, and generation. AMD Radeon and Instinct layouts are not interchangeable; MI300’s XCD-level organization is an example of a multi-die cache topology.
- Cache policies (such as L2 persistence or streaming hints) influence performance. They are not substitutes for atomics, fences, or synchronization.
- A “single shared address space” does not guarantee shared physical backing, cache coherence, support for system-scope atomics, or equal access cost.

## Source tiering

- **Tier 1 — official programming and architecture documentation:** CUDA C++ Programming Guide, PTX ISA, HIP/ROCm documentation, AMD architecture pages. Primary authority for programming guarantees and documented topology.
- **Tier 4 — vendor engineering material:** NVIDIA technical blogs and AMD GPUOpen material. Useful for architecture context, but narrower or more product-specific than the programming contract.
- **Version-sensitive reference:** the AMD Omniperf 6.2.4 page is retained as a precise explanation of the L2 coherence point for the Instinct GCN/CDNA devices it covers. It is not a claim that every AMD GPU, including every later multi-XCD design, has one physically monolithic L2.

The source register identifies exact scope and caveats. When a performance detail or behavior is architecture-dependent, the vendor’s runtime/device capability query and version-matched documentation take precedence over a cross-vendor summary.

## Research boundaries

This is a hardware and programming-model survey, not an implementation design. It does not claim that cache coherence is identical to memory consistency, prescribe cache-flush recipes, or infer hidden cache protocols from cache names. It does not cover CPU-only cache coherence, graphics API synchronization in depth, cache side channels, or performance measurements.

The cited specifications and guides were checked for this research snapshot. Vendor documentation evolves; version labels and capability queries matter. The Microsoft Academic Search service was retired after 2021, so it was not available as a literature-search source; Microsoft Research’s retirement notice is recorded in [99-sources.md](./99-sources.md). The findings rely primarily on current vendor documentation, with sources explicitly labeled where an older version is used.
