# NVIDIA: CUDA Cache and Coherence Model

## 1. Cache topology inside a CUDA GPU

CUDA’s current programming guide describes an L1 cache local to each SM and an L2 cache shared across the SMs on a device. L1 and shared memory can use the same physical on-SM storage, with the balance configurable on supported architectures. L2 is the on-device shared cache before device memory ([CUDA Caches](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#caches), [L1/shared-memory configuration](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html)).

CUDA thread scopes are associated with points of coherency in the hierarchy. The guide maps block scope to L1; cluster scope (where supported) and device scope to L2; and system scope to L2 plus connected caches. This is a programming-model description of visibility/synchronization scope, not a license to use unsynchronized conflicting accesses ([Thread Scopes](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#thread-scopes)).

PTX exposes cache operators and the programming guide provides L2 access/persistence controls. These are performance controls: for example, L2 “persisting” properties make accesses more likely to remain in a reserved L2 portion; they do not establish atomicity or memory ordering ([PTX cache operators](https://docs.nvidia.com/cuda/parallel-thread-execution/#cache-operators), [CUDA L2 Cache Control](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/l2-cache-control.html)).

There are also specialized read-only paths. PTX documents that texture and surface caches are not coherent with respect to global/surface writes during the same kernel call; reading an address through these paths after a same-kernel write can return undefined data. This is a concrete reminder that “the GPU has a shared L2” does not mean every cache view is automatically coherent with every other access path ([PTX Memory Hierarchy](https://docs.nvidia.com/cuda/parallel-thread-execution/#memory-hierarchy)).

## 2. CUDA memory model: visibility is scoped

CUDA C++ assumes weak ordering. A thread’s writes are not necessarily observed by another CUDA or host thread in program order without appropriate synchronization; unsynchronized conflicting accesses constitute a data race. A fence orders memory operations at a scope; an atomic provides indivisibility and synchronization semantics according to its scope and memory order ([CUDA memory fences](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/cpp-language-extensions.html#memory-fence-functions)).

The current scope relationships are:

| Scope | Intended participants |
|---|---|
| `thread` | The current thread |
| `block` | Threads in one thread block |
| `device` | GPU threads on the same CUDA device and within the same memory synchronization domain |
| `system` | Threads in the system, when the target allocation and hardware path support it |

The memory-model documentation specifies conditions for system-scope atomicity. Examples include managed memory on devices with concurrent managed access, system-allocated memory when pageable memory access is supported, mapped memory with the required host-native atomic support, and peer GPU memory when native peer atomics are reported as supported. Therefore, a system-scope spelling alone is not proof that a particular CPU/GPU or GPU/GPU atomic is natively supported ([CUDA C++ Memory Model, Atomicity](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/cuda-cpp-memory-model.html#atomicity)).

### Memory synchronization domains

Since compute capability 9.0 (Hopper) and CUDA 12, launches can be assigned to memory synchronization domains to reduce unnecessary fence interference. The feature narrows which writes a fence must order; it does not grant new access rights. Distinct domains on the same GPU require system-scope ordering for cross-domain synchronization, while device-scope synchronization is sufficient within one domain. Pre-Hopper devices expose a single domain ([Memory Synchronization Domains](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/memory-sync-domains.html)).

This is an important nuance: “device scope” is not always synonymous with “all GPU activity regardless of domain.” The documented domain is part of the relevant synchronization boundary.

## 3. CPU–GPU memory: multiple CUDA regimes

CUDA’s single virtual address space is not the same thing as coherent physical memory. CUDA explicitly distinguishes:

- **Unified virtual address space:** host and GPU allocations have addresses in one process address space.
- **Managed memory:** allocations can be accessed by CPU and GPU, with migration/placement behavior determined by the system.
- **Software-coherent Unified Memory:** HMM enables system allocations to be accessed under a unified model using software/page-fault mechanisms.
- **Hardware-coherent Unified Memory:** ATS on supported NVLink-C2C platforms enables hardware coherence and host page-table use.
- **Mapped pinned host memory:** the GPU accesses host memory over the CPU–GPU connection; it is not equivalent to GPU-local memory, and not every access type (notably atomics) is supported on all systems.

CUDA’s device attributes identify the available mode, including `cudaDevAttrConcurrentManagedAccess`, `cudaDevAttrPageableMemoryAccess`, and `cudaDevAttrPageableMemoryAccessUsesHostPageTables`. Managed data may migrate or be accessed remotely, and migration is generally page-granular for software coherence versus cache-line-granular for hardware coherence ([CUDA Unified and System Memory](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/understanding-memory.html), [Unified Memory details](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/unified-memory.html)).

Ordinary discrete PCIe GPUs do not thereby acquire cache snooping with the host CPU. NVIDIA documents hardware-coherent CPU/GPU memory for specific NVLink-C2C systems such as Grace Hopper/Grace Blackwell; on these supported paths, CPU and GPU can access supported mappings coherently without explicit cache management. This is a system-specific capability, not a property of all NVIDIA GPUs or all Unified Memory allocations ([NVIDIA Grace Hopper architecture](https://developer.nvidia.com/blog/nvidia-grace-hopper-superchip-architecture-in-depth/), [DGX Station coherence guide](https://docs.nvidia.com/dgx/dgx-station-development-guide/latest/coherency.html)).

The DGX mixed-coherency documentation is explicit that hardware-coherent GB300/Grace memory and traditional PCIe GPU memory can coexist in one system. The PCIe GPU remains non-hardware-coherent with CPU memory and with the Grace–Blackwell coherent region. HMM can provide a software-coherent view in some cases, but that is not hardware cache coherence.

## 4. Multi-GPU boundaries

CUDA defines peer access, peer-memory atomics, and system scope separately. Cross-device atomic support depends on `cudaDevP2PAttrNativeAtomicSupported`; it should not be inferred simply from a peer-access link or from GPUs being visible in one process. The CUDA memory-model rules also distinguish managed/system/mapped memory from GPU-local memory ([CUDA C++ Memory Model](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/cuda-cpp-memory-model.html#atomicity)).

Memory synchronization domains and L2 control are not the same as distributed coherence. In particular, the fact that kernels can address peer memory does not imply a globally uniform cache topology, latency, or cache-coherence protocol across arbitrary GPU nodes.

## 5. What can safely be concluded

- On a CUDA device, L2 is shared across SMs, and CUDA scopes define visibility/ordering relations at different extents.
- Correct concurrent communication still requires the correct atomic/fence/barrier, order, scope, and supported target memory.
- Cache placement/persistence hints affect performance, not race-freedom.
- Unified addressing and managed-memory APIs do not imply hardware CPU–GPU coherence.
- Hardware CPU–GPU coherence is available on specific NVIDIA NVLink-C2C systems; query the runtime/system and do not generalize it to discrete PCIe boards.
