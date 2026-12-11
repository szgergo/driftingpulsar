# AMD: HIP/ROCm Cache and Coherence Model

## 1. There is no single AMD cache diagram

AMD’s Radeon graphics GPUs and Instinct accelerators use different cache organizations, and the labels change across generations. ROCm’s hardware glossary distinguishes Radeon’s WGP-local L0 caches and shader-array L1 from Instinct’s per-CU L1 caches. It describes L2 as shared by CUs on the same GCD or XCD for most GPUs, while MI100 is listed as having an L2 shared across the chip ([ROCm device-hardware glossary](https://rocm.docs.amd.com/en/develop/reference/glossary/device-hardware.html)).

### Radeon / RDNA

ROCm describes Radeon L0 instruction, scalar, and vector caches as local to a Workgroup Processor (WGP), shared by its compute units. The graphics L1 cache is read-only and local to groups of WGPs called shader arrays; the glossary says AMD Instinct GPUs do not have this graphics L1 cache. Radeon L2 is shared across the CUs on a GCD/XCD, and Radeon GPUs use a separate L0/L1/L2 naming scheme from Instinct ([ROCm device-hardware glossary](https://rocm.docs.amd.com/en/develop/reference/glossary/device-hardware.html), [AMD RDNA overview](https://gpuopen.com/rdna/)).

### Instinct / CDNA

ROCm describes Instinct L1 instruction/scalar/vector caches as local to each CU and L2 as a shared coherence point for the MI-series GCN/CDNA accelerators covered by its Omniperf reference. That reference also describes L2 as a set of independently operating channels and places Infinity Fabric beyond L2 for routing misses and selected write/atomic traffic ([ROCm Omniperf L2 cache](https://rocm.docs.amd.com/projects/omniperf/en/docs-6.2.4/conceptual/l2-cache.html)).

MI300 shows why the product label matters: each Accelerator Complex Die (XCD) contains 40 CUs and a shared 4 MiB L2; an MI300 package can contain multiple XCDs connected with Infinity Fabric. The XCD is a building block, not a synonym for the entire package ([AMD MI300 microarchitecture](https://rocm.docs.amd.com/en/latest/reference/gpu-arch/mi300.html)). Do not flatten “shared cache” into “one physically monolithic cache across every die.”

The HIP hardware-implementation material describes write-through behavior for relevant L1 caches: writes update L1 and L2, keeping L2 current and simplifying inter-L1 coherence at the cost of write traffic. Treat this as an architecture-specific implementation description, not a promise about every Radeon/Instinct generation ([HIP hardware implementation](https://rocm.docs.amd.com/projects/HIP/en/latest/understand/hardware_implementation.html)).

## 2. HIP coarse-grained and fine-grained coherence

HIP uses **coarse-grained** and **fine-grained** coherence to describe host/device memory visibility:

- **Coarse-grained:** the memory is treated as up to date at synchronization boundaries such as stream/device synchronization or blocking copies; caches are flushed to make it visible. The model supports high-throughput bulk access but not concurrent fine-grained CPU/GPU synchronization to that allocation.
- **Fine-grained:** updates can be visible across agents while work is in flight, including across kernel boundaries, when the allocation and system support the needed synchronization. It is suited to small shared signals/atomics, not necessarily bulk streaming.

HIP’s documentation warns that many AMD GPUs achieve fine-grained behavior with more limited caching (for example, uncached or read-only mappings). Its performance guidance says coarse-grained memory can use the full L2 for high-bandwidth access, whereas fine-grained memory may bypass L2 or incur heavier coherence handling. These are useful tendencies, not an invariant cache implementation for every product ([HIP Coherence Control](https://rocm.docs.amd.com/projects/HIP/en/latest/how-to/hip_runtime_api/memory_management/coherence_control.html)).

The API documentation maps allocation calls/flags to coherence modes, including `hipHostMalloc`, `hipHostRegister`, `hipExtMallocWithFlags`, and `hipMallocManaged`, with `hipMemAdviseSetCoarseGrain` able to change managed/system allocations. The same page notes that `HIP_HOST_COHERENT` and allocation flags affect host allocation behavior; therefore, do not assume one default across versions and configurations. Check the installed ROCm version and the allocation’s actual mode.

Synchronization calls have different documented visibility effects. For example, stream/device synchronization perform system-scope releases; events may default to device-scope release/acquire unless configured with `hipEventReleaseToSystem`; a stream wait-event does not itself make coarse-grained host memory visible in the same way. Read the operation-specific table rather than treating all “synchronization” APIs as equivalent ([HIP synchronization visibility](https://rocm.docs.amd.com/projects/HIP/en/latest/how-to/hip_runtime_api/memory_management/coherence_control.html#visibility-of-synchronization-functions)).

## 3. Atomics: scope, target, and generation all matter

HIP C++/libhipcxx has thread, block, device, and system scopes, with memory orders analogous to CUDA’s scoped C++ model. The scope must include the participating threads, and system-scope atomics have allocation- and capability-dependent requirements ([HIP C++ memory model](https://rocm.docs.amd.com/projects/libhipcxx/en/latest/libcudacxx/extended_api/memory_model.html)).

AMD’s atomics reference adds an important distinction: coarse-grained allocations are for device-scope synchronization; system-scope atomics on them are downgraded and do not provide system-scope coherence. Fine-grained allocations can support device/system scope, subject to the target and hardware. Atomic operation support also varies by architecture, memory type, operation, and path (L2, Infinity Fabric, PCIe, or peer memory) ([AMD GPU atomics reference](https://rocm.docs.amd.com/en/latest/reference/gpu-atomics-operation.html)).

Examples from that support matrix illustrate why “supports system atomics” needs qualification:

- On MI200, the documentation describes coarse-grained memory as cacheable with atomics processed in L2, while fine-grained memory is marked write-uncacheable and atomics are forwarded toward Infinity Fabric. Some floating-point operations cannot be forwarded on some paths.
- MI300/MI350 atomics are documented as forwarded to Infinity Fabric; whether an operation remains atomic at system scope still depends on the interconnect/target (including PCIe support).
- For generic gfx targets, the documented handling changes between generations; gfx12, for example, has distinctions between fine-grained device and fine-grained system memory.

These are not universal programming shortcuts. Consult the current atomics support table for the exact target and operation, and query peer-atomic capability when GPU peers are involved.

## 4. CPU–GPU and multi-GPU arrangements

### Discrete GPU

A unified address space or ability to map pinned/system memory does not mean the host and discrete GPU have equal-cost access or hardware cache snooping. HIP describes different access and migration mechanisms, and fine-grained host allocations can have different caching and atomic behavior from device-local coarse-grained allocations ([HIP unified memory](https://rocm.docs.amd.com/projects/HIP/en/latest/how-to/hip_runtime_api/memory_management/unified_memory.html), [HIP Coherence Control](https://rocm.docs.amd.com/projects/HIP/en/latest/how-to/hip_runtime_api/memory_management/coherence_control.html)).

Managed memory is a migration model on supported systems. HIP documents page-fault-driven migration where available, with requirements such as HMM/XNACK depending on architecture/configuration; some supported GPUs fall back to less dynamic behavior. “Managed” should not be treated as synonymous with “hardware-coherent” ([HIP Unified Memory, managed memory and requirements](https://rocm.docs.amd.com/projects/HIP/en/latest/how-to/hip_runtime_api/memory_management/unified_memory.html#managed-memory)).

### Integrated/shared-memory systems

An APU may share physical system memory between CPU and GPU yet still need synchronization and allocation-specific coherence semantics. MI300A is a special accelerator APU: AMD’s product material describes its CPU cores and GPU compute units sharing 128 GB HBM3 in a coherent address space. This should not be generalized to discrete MI300X, Radeon, or any device just because the memory is addressable by both processors ([AMD MI300A data sheet](https://www.amd.com/content/dam/amd/en/documents/instinct-tech-docs/data-sheets/amd-instinct-mi300a-data-sheet.pdf), [HIP coherence model](https://rocm.docs.amd.com/projects/HIP/en/latest/how-to/hip_runtime_api/memory_management/coherence_control.html)).

### GPU peers

Infinity Fabric and PCIe peer access can enable data transfers, addressability, and some atomics, but they do not create a universal cache-coherent multi-GPU machine. AMD’s atomic support reference identifies different paths and possible scope downgrades; its PCIe atomics guide details the need for endpoint, bridge, and root-port support/routing ([AMD atomics support](https://rocm.docs.amd.com/en/latest/reference/gpu-atomics-operation.html), [ROCm PCIe atomics](https://instinct.docs.amd.com/projects/amdgpu-docs/en/latest/conceptual/pcie-atomics.html)).

## 5. What can safely be concluded

- AMD’s hierarchy and scope vary by Radeon/Instinct family and generation; use the relevant hardware guide, not a generic L0/L1/L2 sketch.
- L2 can be a coherence point for a documented GPU family while the underlying cache is banked or distributed.
- HIP coarse/fine-grained modes are allocation-level visibility contracts with performance implications, not simple synonyms for “uncached” and “cached.”
- The requested atomic scope must match memory granularity, target location, interconnect, and hardware support. A system-scope API call can be downgraded or unsupported on a particular path.
- MI300A is a documented coherent CPU/GPU shared-HBM design; this is a specific integrated platform, not the general behavior of AMD discrete GPUs.
