# Glossary for a Java software architect

These analogies are teaching aids, not exact equivalences to Java threads, queues, or memory.

| Term | Explanation |
|---|---|
| Linux kernel vs GPU kernel | The Linux kernel is the operating system's privileged core; a GPU kernel is a function dispatched for GPU execution. They are different meanings of “kernel.” The [submission trace](01-submission.md) shows a GPU dispatch packet and Linux queue setup. |
| User space / kernel space | Application and runtime code run outside the OS kernel; a driver runs inside it. The boundary is crossed through interfaces such as an ioctl.[^ioctl] |
| Driver / firmware | A driver is OS software controlling a device; firmware is device-oriented software. The driver creates scheduler packets, but the cited driver code does not disclose all firmware decisions.[^runlist] |
| KFD / amdkfd / amdgpu | KFD is the compute-facing driver interface in the cited AMD Linux code; amdkfd and amdgpu are source components involved in queues and memory management.[^ioctl][^mapping] |
| ROCr / libhsakmt | ROCr is a userspace runtime; libhsakmt is the userspace layer that issues the traced queue ioctl. Neither is the Linux kernel driver.[^thunk] |
| ABI / UAPI | An application binary interface specifies how separately built programs exchange data; Linux UAPI headers define userspace-facing structures and ioctl constants.[^abi] |
| ioctl | A device-specific operation requested through a file descriptor. Similar in purpose to a lower-level service call, but its exact arguments and permissions are defined by the kernel ABI.[^ioctl] |
| File descriptor | A process-local handle for an open file or device; the libhsakmt example passes a device descriptor to an ioctl.[^thunk] |
| Ring buffer | A bounded circular array where positions wrap. Read and write indices distinguish consumed and submitted work; it is not automatically equivalent to a Java blocking queue.[^packet] |
| AQL / packet | AQL is the queue format used by the traced compute queue. A packet is a structured record describing work; the example fills grid, workgroup and kernel-argument fields.[^packet] |
| Doorbell | A small device-facing location used to signal queue progress. The runtime writes a value through a mapped doorbell pointer in the cited path.[^doorbell] |
| mmap / MMIO | `mmap` maps an address range into a process. Memory-mapped I/O exposes device registers through addresses; a doorbell mapping is not ordinary application heap memory.[^doorbellmap] |
| Virtual address / page table | A virtual address is an address interpreted through mappings; page-table entries describe the mappings. Updating these entries is not the same as copying application data.[^mapping] |
| DMA / SDMA | Direct memory access lets a device perform a transfer using device-addressable memory; SDMA is AMD's DMA-related engine/path in the cited code. A DMA mapping and a payload copy are different actions.[^dma] |
| VRAM / system RAM | VRAM is GPU-associated memory; system RAM is host memory. The migration code explicitly describes copying between RAM and VRAM.[^dma] |
| Fence / signal | A synchronization marker used to observe progress or completion. Similar in purpose to waiting for a task, but with device- and memory-ordering-specific semantics.[^fence] |
| Release store / memory ordering | A release store publishes preceding writes under the applicable memory model; the traced producer uses one to publish the packet header after writing packet fields.[^packet] |
| HWS / runlist / preemption | HWS is the driver's hardware-scheduler path; a runlist describes process and queue mappings. Preemption here is a request to unmap queues followed by a status/fence wait, not proof of instantaneous interruption.[^runlist] |
| Compute unit / workgroup | A workgroup is a group of GPU work items described by the dispatch dimensions; a compute unit is a GPU execution resource. The cited source sets dimensions but does not prove placement.[^packet] |
| `struct`, `uint64_t`, pointer | A C `struct` groups fields; `uint64_t` is an unsigned 64-bit integer; a pointer denotes an address. The queue ABI exposes addresses and sizes explicitly, unlike ordinary Java object references.[^abi] |
| `#if`, `#ifdef` | C/C++ preprocessor conditions select code at build time; a visible code path may therefore not be compiled in a particular build.[^config] |

[^ioctl]: [Linux kfd_chardev.c:3112-3117](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdkfd/kfd_chardev.c#L3112-L3117).
[^runlist]: [Linux kfd_packet_manager.c:123-226](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdkfd/kfd_packet_manager.c#L123-L226); [kfd_device_queue_manager.c:2229-2300](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager.c#L2229-L2300).
[^mapping]: [Linux amdgpu_vm_sdma.c:157-170](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdgpu/amdgpu_vm_sdma.c#L157-L170).
[^thunk]: [ROCr libhsakmt queues.c:793-819](https://github.com/ROCm/rocm-systems/blob/232903f76011d661f5cf3f41135ee1d9b92172ba/projects/rocr-runtime/libhsakmt/src/queues.c#L793-L819).
[^abi]: [Linux include/uapi/linux/kfd_ioctl.h:56-86](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/include/uapi/linux/kfd_ioctl.h#L56-L86).
[^packet]: [ROCr amd_blit_kernel.cpp:872-934](https://github.com/ROCm/rocm-systems/blob/232903f76011d661f5cf3f41135ee1d9b92172ba/projects/rocr-runtime/runtime/hsa-runtime/core/runtime/amd_blit_kernel.cpp#L872-L934).
[^doorbell]: [ROCr amd_aql_queue.cpp:492-503](https://github.com/ROCm/rocm-systems/blob/232903f76011d661f5cf3f41135ee1d9b92172ba/projects/rocr-runtime/runtime/hsa-runtime/core/runtime/amd_aql_queue.cpp#L492-L503).
[^doorbellmap]: [Linux kfd_doorbell.c:116-145](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdkfd/kfd_doorbell.c#L116-L145).
[^dma]: [Linux kfd_migrate.c:101-155](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdkfd/kfd_migrate.c#L101-L155).
[^fence]: [Linux kfd_device_queue_manager.c:2229-2300](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager.c#L2229-L2300).
[^config]: [Linux kfd_device_queue_manager.c:2809-2864](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager.c#L2809-L2864).
