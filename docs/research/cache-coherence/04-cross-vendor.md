# NVIDIA and AMD: Comparison and Practical Interpretation

## 1. Compare like with like

| Question | NVIDIA / CUDA | AMD / HIP/ROCm | Interpretation |
|---|---|---|---|
| **On-device cache topology** | L1 is local to each SM; L2 is shared across SMs on the device. Thread scopes are associated with points of coherency in this hierarchy. | Radeon and Instinct cache layouts differ; names/sharing boundaries vary. Instinct L2 is documented as a coherence point for specified MI GCN/CDNA products; Radeon has WGP/shader-array levels. | Do not compare “L1” or “L2” by name alone. Establish product generation and topology first. |
| **Thread synchronization model** | Scoped C++ atomics, fences, and barriers; thread/block/device/system scopes. Device scope is domain-aware on systems with memory synchronization domains. | Scoped C++ atomics/fences with thread/block/device/system scopes. The scope must include the agents, and target support matters. | Scope and order are correctness semantics, not just performance hints. |
| **Host/device sharing** | Unified VA, managed memory, software coherence (HMM), and hardware coherence (ATS/NVLink-C2C) are distinct modes. | Unified address space, migration/managed memory, and coarse/fine-grained coherence are distinct. Some AMD platforms integrate coherent CPU/GPU access. | A common pointer or address space does not establish coherence. |
| **Allocation dependence** | System scope for managed, mapped, system, and peer GPU memory has capability conditions. | Coarse/fine memory modes alter visibility and supported synchronization; actual allocation flags/environment/platform matter. | Identify the target allocation before asserting that an atomic or write is system-visible. |
| **Interconnect dependence** | PCIe discrete GPU versus NVLink-C2C CPU/GPU and peer GPU paths differ. | PCIe, Infinity Fabric, APU/integrated paths, and peer memory differ. | Connectivity and addressability do not imply identical atomic support or coherent caching. |
| **Cache controls** | PTX load/store cache operators and CUDA L2 persistence/access-policy controls. | HIP/ISA and memory-type caching behaviors are architecture-specific; ROCm exposes profiling counters and memory coherence controls. | Cache hints influence traffic/retention; synchronization still needs a memory-model operation. |

Sources: [CUDA memory hierarchy and scopes](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#thread-scopes), [CUDA memory model](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/cuda-cpp-memory-model.html), [CUDA Unified Memory](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/understanding-memory.html), [AMD hardware glossary](https://rocm.docs.amd.com/en/develop/reference/glossary/device-hardware.html), [AMD HIP coherence](https://rocm.docs.amd.com/projects/HIP/en/latest/how-to/hip_runtime_api/memory_management/coherence_control.html), [AMD atomics](https://rocm.docs.amd.com/en/latest/reference/gpu-atomics-operation.html).

## 2. Portable reasoning checklist

For any producer/consumer relationship involving GPU caches, answer these questions in order:

1. **What is the actual memory object?** GPU-local, mapped host, managed, fine-grained, coarse-grained, peer GPU, or a supported coherent CPU/GPU mapping?
2. **Which agents communicate?** Threads in one block, different blocks, a single GPU, CPU and GPU, or multiple GPUs?
3. **What orders publication and observation?** Identify the atomic/fence/barrier and its memory order; do not infer an ordering edge from cache sharing.
4. **Does its scope contain both participants?** Include synchronization-domain boundaries where applicable.
5. **Is that scope supported for this allocation and path?** Query documented device and peer capabilities; consult operation-specific atomic support for AMD.
6. **What is the cost path?** Local cache hit, shared cache, HBM/DRAM, migration, PCIe, NVLink-C2C, or Infinity Fabric may change latency/bandwidth, but cost is distinct from correctness.
7. **Are cache modifiers being mistaken for synchronization?** If the reasoning depends on a cache policy alone, the correctness argument is incomplete.

## 3. Common claims to correct

### “The GPU L2 is shared, so writes are automatically synchronized.”

Shared L2 describes a cache topology. It does not supply release/acquire ordering, eliminate data races, or make a CPU operation participate in a GPU-only synchronization scope.

### “Managed/unified memory is always hardware coherent.”

Both platforms use “unified” for multiple ideas. NVIDIA’s CUDA guide distinguishes hardware-coherent ATS from software-coherent HMM and managed-memory migration. HIP distinguishes the unified-address-space concept, managed migration, and coarse-/fine-grained coherence. The actual device mode and allocation matter.

### “A system-scope atomic always works everywhere.”

Both APIs condition system-scope atomicity on the allocation and platform. AMD additionally documents target/path-specific atomics and explicit scope downgrades; CUDA provides peer/native-atomic capability queries and allocation preconditions.

### “Cache invalidation is the same as a fence.”

A fence defines ordering/visibility at a scope. A cache-maintenance action may be used by a platform/runtime to implement visibility, but portable code should follow the documented synchronization contract rather than invent cache-flush sequences.

### “NVIDIA and AMD use the same L1/L2 hierarchy.”

The conceptual ladder looks similar, but cache levels may be separate, merged, write-through, shared at different cluster boundaries, or distributed across dies. AMD’s Radeon and Instinct nomenclature differs; NVIDIA scope-to-coherence mappings likewise belong to the CUDA architecture model, not to AMD hardware.

## 4. Relevance to Drifting Pulsar’s research themes

The evidence supports treating **coherence scope**, **observation freshness**, and **synchronization cost** as separate real-world concepts if they are used as analogies elsewhere in the project. This is a vocabulary note, not a proposed mechanic: the GPU documents do not justify equating “more observers” with a literal hardware coherence failure, nor do they imply that a shared world should use real cache protocols. The product’s local-only MVP constraints remain unchanged.

The project’s canonical brief is [docs/research/summary.md](../summary.md). The existing GPU/CUDA foundation research is in [docs/research/gpu_programming/03-gpu-cuda-foundations.md](../gpu_programming/03-gpu-cuda-foundations.md). This dossier adds coherence-specific grounding without proposing implementation.
