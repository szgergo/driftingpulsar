# Coherence Concepts and Boundaries

## 1. The phrase has several meanings

“GPU cache coherence” is not a single feature switch. At least three questions are often collapsed into it:

1. **Within-GPU cache hierarchy:** Which cache levels serve an SM/CU, which are shared, and where requests from different compute units converge?
2. **Concurrency semantics:** Which writes are ordered and visible to which threads, at what scope, and under what synchronization?
3. **CPU–GPU or GPU–GPU sharing:** Can host and device agents access a common allocation concurrently and observe updates without explicit migration or command-boundary synchronization?

An architecture can have a shared L2 cache and still require explicit synchronization. Conversely, two processors can share a coherent addressable memory region without sharing the same physical cache or having equal latency. NVIDIA’s CUDA Guide and AMD’s HIP documentation both distinguish scopes, memory classes, and platform capabilities rather than promising one universal behavior ([NVIDIA CUDA C++ Memory Model](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/cuda-cpp-memory-model.html), [CUDA Unified and System Memory](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/understanding-memory.html), [HIP Coherence Control](https://rocm.docs.amd.com/projects/HIP/en/latest/how-to/hip_runtime_api/memory_management/coherence_control.html)).

## 2. Terms that should not be used as synonyms

| Term | What it answers | What it does not establish by itself |
|---|---|---|
| **Cache hierarchy** | Which cache levels may satisfy an access, and their physical/logical sharing topology | Whether concurrent accesses are race-free or ordered |
| **Cache coherence** | How agents’ cached copies of a memory location are made consistent, or where the architecture defines a coherence point | Ordering guarantees across different locations |
| **Memory consistency / ordering** | Which observations are permitted across operations and locations | That every allocation or interconnect supports the requested agents |
| **Atomicity** | Whether a supported operation is indivisible at a stated scope | Ordering of surrounding non-atomic accesses unless the memory order supplies it |
| **Visibility** | Whether an agent can observe a write at a synchronization point or during concurrent execution | That it will be fast, resident locally, or supported for every operation |
| **Unified virtual address space** | Pointer/address-space organization | Unified physical memory, automatic migration, or hardware coherence |
| **Unified/managed memory** | A programming and allocation model; its mechanisms vary by platform | That every access is local or that CPU and GPU can always concurrently access the same object |
| **Cache policy** | Hints or controls for placement, persistence, streaming, or bypass | A memory fence or synchronization edge |

CUDA explicitly defines a weakly ordered model and requires synchronization for communicating writes. AMD HIP documents the same central warning and exposes scope-aware atomics/fences ([CUDA memory fences](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/cpp-language-extensions.html#memory-fence-functions), [HIP C++ language extensions](https://rocm.docs.amd.com/projects/HIP/en/latest/how-to/hip_cpp_language_extensions.html)).

## 3. Scopes are part of correctness

A synchronization scope defines the set of agents that an operation is intended to coordinate. Typical GPU scopes include thread, block/workgroup, device, and system. A device-scope operation does not automatically synchronize a CPU thread or another GPU. A system-scope operation is not automatically supported for every memory target or every hardware path.

In CUDA, the device scope is tied to GPU threads on one device and a memory synchronization domain; system scope encompasses the system, subject to atomicity requirements for the address space and platform. HIP/libhipcxx defines analogous thread, block, device, and system scopes, and documents conditions for system-scope atomicity on managed, mapped, system, or peer GPU memory ([CUDA scope/atomicity rules](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/cuda-cpp-memory-model.html), [HIP C++ memory model](https://rocm.docs.amd.com/projects/libhipcxx/en/latest/libcudacxx/extended_api/memory_model.html)).

The practical reading of a synchronization claim is therefore:

> **Which operation? Which memory order? Which agents? Which allocation type? Which GPU generation and interconnect?**

If any part is unspecified, “coherent” is too broad to be a useful guarantee.

## 4. Cache topology is not a protocol diagram

Vendor documentation often gives a physical/logical hierarchy: per-compute-unit or per-SM caches, shared/intermediate caches, and external memory. That does not necessarily reveal every implementation detail of the coherence protocol. A cache’s being shared by multiple compute units can provide a common service point, but it does not remove data races or replace barriers.

Conversely, an upper-level cache can be distributed physically yet form a logical coherence point. AMD’s Instinct documentation describes L2 as the coherence point for the MI-series GCN/CDNA devices covered by Omniperf, while MI300 documentation describes an XCD with its own shared 4 MiB L2 and a package containing multiple XCDs ([AMD L2 cache reference](https://rocm.docs.amd.com/projects/omniperf/en/docs-6.2.4/conceptual/l2-cache.html), [MI300 microarchitecture](https://rocm.docs.amd.com/en/latest/reference/gpu-arch/mi300.html)). These statements are not contradictory: cache scope and physical organization must be read at the documented product/topology level.

## 5. Cache hints do not repair races

Caching modifiers, non-temporal hints, L2 persistence controls, and cache-bypass policies influence performance or placement. They do not create a happens-before relation. NVIDIA describes L2 persistence as a way to prioritize retention of data in L2, while PTX separately defines the memory-consistency model and synchronization operations ([CUDA L2 Cache Control](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/l2-cache-control.html), [PTX ISA](https://docs.nvidia.com/cuda/parallel-thread-execution/)).

Similarly, “flush the cache” is not a portable general-purpose synchronization recipe. A runtime may use cache flushes as one implementation detail at a command boundary, but application correctness should be expressed through the documented API operation, ordering, and scope.

## 6. Three recurring misconceptions

### “Unified address space means coherent shared memory.”

No. CUDA’s Unified Virtual Address Space gives allocations distinct address ranges in a common process address space; unified memory and CPU/GPU coherence are separate questions. HIP likewise describes unified memory as an architectural shared-address-space concept and managed memory as one implementation with migration behavior ([CUDA memory overview](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/understanding-memory.html), [HIP unified memory](https://rocm.docs.amd.com/projects/HIP/en/latest/how-to/hip_runtime_api/memory_management/unified_memory.html)).

### “An atomic counter makes the surrounding payload safe.”

Not automatically. The atomic must be supported for the target memory and have a scope that includes producer and consumer. Payload publication also needs a valid ordering relation (for example release/acquire), not merely an indivisible counter update. Both vendors’ C++ memory-model documentation treats scope and ordering as explicit parts of the contract.

### “All NVIDIA GPUs, or all AMD GPUs, are coherent in the same way.”

No. Consumer/discrete GPUs, APUs, multi-die accelerators, CPU–GPU superchips, PCIe systems, and NVLink/Infinity Fabric systems differ. GPU family, allocation flags, OS/driver, peer-atomic support, and interconnect can change what is supported. Use vendor capability queries and the exact platform documentation before relying on system-scope semantics.
