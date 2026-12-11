# Sources and Evidence Notes

Primary sources were preferred for programming guarantees and documented architecture. Links point to the source sections used; the guide version or product scope is noted where important. Snapshot date: 2026-11-21.

## NVIDIA

### N1 — CUDA C++ Memory Model

[CUDA C++ Memory Model](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/cuda-cpp-memory-model.html), especially **Thread Scopes**, **Atomicity**, and **Data Races**.

**Use for:** CUDA scopes, scope inclusion in data-race rules, system-scope atomic preconditions, peer native-atomic query.  
**Caveat:** These are CUDA programming-model guarantees; they do not imply all products/interconnects support all system-scope operations.

### N2 — CUDA memory hierarchy and scope/coherency mapping

[Advanced Kernel Programming](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html), sections **Hardware Implementation** and **Thread Scopes**; [CUDA Caches](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#caches).

**Use for:** SM/warp-level model, L1/shared-memory relationship, device-shared L2, thread scope visibility and point-of-coherency table.  
**Caveat:** Physical details vary by compute capability; the guide’s scope mapping is a programming-model abstraction.

### N3 — PTX ISA

[PTX ISA 9.5](https://docs.nvidia.com/cuda/parallel-thread-execution/), especially [Memory Hierarchy](https://docs.nvidia.com/cuda/parallel-thread-execution/#memory-hierarchy), [Cache Operators](https://docs.nvidia.com/cuda/parallel-thread-execution/#cache-operators), and **Memory Consistency Model**.

**Use for:** PTX memory spaces, cache operators, and specialized texture/surface cache caveat.  
**Caveat:** PTX is a virtual ISA translated to architecture-specific machine instructions; do not treat every PTX hint as a fixed physical implementation.

### N4 — CUDA cache policies

[L2 Cache Control](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/l2-cache-control.html).

**Use for:** L2 set-aside and access-policy windows for persisting/streaming data.  
**Caveat:** This is a cache-retention/performance control, not a synchronization primitive; capability support varies.

### N5 — CUDA Unified and System Memory

[Unified and System Memory](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/understanding-memory.html) and the detailed [Unified Memory chapter](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/unified-memory.html).

**Use for:** UVA vs Unified Memory, migration, HMM software coherence, ATS hardware coherence, mapped host memory, system capability attributes.  
**Caveat:** The guide emphasizes variation by OS, driver, GPU, and interconnect; query the current device attributes.

### N6 — CUDA memory synchronization domains

[Memory Synchronization Domains](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/memory-sync-domains.html).

**Use for:** Fence interference, domain-specific writes/fences, Hopper+ support, cross-domain system-scope rule.  
**Caveat:** Domains narrow synchronization/fence traffic; they do not change which memory a kernel may access.

### N7 — Grace Hopper technical explanation

[NVIDIA Grace Hopper Superchip Architecture In-Depth](https://developer.nvidia.com/blog/nvidia-grace-hopper-superchip-architecture-in-depth/).

**Use for:** NVLink-C2C hardware-coherent CPU/GPU access and system-wide atomic context.  
**Caveat:** Product/platform-specific engineering article; not representative of ordinary PCIe discrete GPUs.

### N8 — Mixed coherent/non-coherent NVIDIA system

[DGX Station Development Guide: Mixed Coherency Environment](https://docs.nvidia.com/dgx/dgx-station-development-guide/latest/coherency.html).

**Use for:** Coherent Grace–Blackwell memory versus non-coherent PCIe GPU memory in one system; ATS versus HMM distinction.  
**Caveat:** Specific to the documented DGX Station configuration and driver mode.

## AMD

### A1 — HIP coherence control

[HIP Coherence Control](https://rocm.docs.amd.com/projects/HIP/en/latest/how-to/hip_runtime_api/memory_management/coherence_control.html).

**Use for:** Coarse-/fine-grained definitions, allocation APIs/flags, synchronization visibility, and performance implications.  
**Caveat:** Flag/environment settings and supported pools can vary. The page itself notes that `HIP_HOST_COHERENT` and allocation flags affect behavior; verify actual runtime settings.

### A2 — HIP unified memory

[HIP Unified Memory Management](https://rocm.docs.amd.com/projects/HIP/en/latest/how-to/hip_runtime_api/memory_management/unified_memory.html).

**Use for:** Unified address-space concept, managed-memory migration, HMM/XNACK requirements, architecture support table.  
**Caveat:** Migration support and behavior depend on GPU, driver, kernel, and configuration.

### A3 — HIP hardware implementation

[HIP Hardware Implementation](https://rocm.docs.amd.com/projects/HIP/en/latest/understand/hardware_implementation.html).

**Use for:** Current HIP-supported AMD cache hierarchy descriptions and architecture organization.  
**Caveat:** Treat generalized descriptions as architecture-family context; consult the target-specific architecture reference where cache details matter.

### A4 — AMD device hardware glossary

[ROCm Device Hardware Glossary](https://rocm.docs.amd.com/en/develop/reference/glossary/device-hardware.html).

**Use for:** Explicit Radeon vs Instinct distinctions for L0/L1 and GCD/XCD cache boundaries, and Infinity Cache terminology.  
**Caveat:** The glossary summarizes products and should be paired with the specific GPU architecture page.

### A5 — MI300 architecture

[AMD Instinct MI300 Series Microarchitecture](https://rocm.docs.amd.com/en/latest/reference/gpu-arch/mi300.html).

**Use for:** Per-XCD CU/L1/shared-L2 layout and multi-XCD package structure.  
**Caveat:** Applies to MI300/CDNA 3, not every Instinct or Radeon product.

### A6 — Instinct L2 coherence point

[ROCm Omniperf 2.0.1: L2 Cache (TCC), documentation version 6.2.4](https://rocm.docs.amd.com/projects/omniperf/en/docs-6.2.4/conceptual/l2-cache.html).

**Use for:** L2 as the coherence point for the MI-series GCN/CDNA accelerators covered there; cache channels, clients, and probe metrics.  
**Caveat:** This is an older, product-scoped profiler reference, not a universal claim about every later multi-XCD device.

### A7 — AMD GPU atomic support

[AMD GPU Atomics Operation Support](https://rocm.docs.amd.com/en/latest/reference/gpu-atomics-operation.html).

**Use for:** Memory-granularity and scope constraints, per-architecture atomic tables, Infinity Fabric/PCIe path examples and scope downgrade notes.  
**Caveat:** Support is operation-, data-type-, target-, and GPU-generation-specific. Consult the current table and target system.

### A8 — HIP C++ memory model

[libhipcxx Memory Model](https://rocm.docs.amd.com/projects/libhipcxx/en/latest/libcudacxx/extended_api/memory_model.html).

**Use for:** Scope relationships, atomicity preconditions, and data-race semantics in HIP C++.  
**Caveat:** System-scope atomics still depend on the target allocation and reported device/peer capabilities.

### A9 — AMD PCIe atomics

[How ROCm Uses PCIe Atomics](https://instinct.docs.amd.com/projects/amdgpu-docs/en/latest/conceptual/pcie-atomics.html).

**Use for:** PCIe atomic request/routing/completion requirements across endpoints, bridges, and root ports.  
**Caveat:** PCIe atomic support is not equivalent to general CPU–GPU cache coherence.

### A10 — MI300A coherent APU

[AMD Instinct MI300A Data Sheet](https://www.amd.com/content/dam/amd/en/documents/instinct-tech-docs/data-sheets/amd-instinct-mi300a-data-sheet.pdf).

**Use for:** Product-specific CPU/GPU shared HBM and coherent-address-space description.  
**Caveat:** MI300A is an integrated APU configuration; do not generalize to discrete MI300X.

### A11 — RDNA architecture overview

[AMD GPUOpen: RDNA](https://gpuopen.com/rdna/).

**Use for:** Vendor-authored architectural overview and RDNA documentation entry points.  
**Caveat:** The page is an overview, not the complete specification of every later RDNA generation.

## Search-method note

Microsoft Research announced that Microsoft Academic Search and its related services would be retired after 2021 ([Microsoft Research: Next Steps for Microsoft Academic](https://www.microsoft.com/en-us/research/articles/microsoft-academic-to-expand-horizons-with-community-driven-approach/)). It was therefore not an available research index for this 2026 pass. Context7 was used to cross-check official CUDA and HIP documentation, and web research was used to locate the linked first-party source material. No unverified benchmark or research-paper result is used as a programming guarantee.
