# Memory movement and parallelism

This document describes source paths at Linux v6.12, pinned in the [index](00-index.md). It distinguishes what the driver configures from what GPU hardware actually does; see the [glossary](03-glossary.md) for terminology.

## Registration, mapping, and payload copies

**Registration:** the GPU-memory allocation path has a USERPTR branch that sets a user pointer and obtains user pages. This makes a range available for the memory-management path; the cited registration code does not itself show a payload copy.[^userptr] Do not generalize this to a guarantee of zero-copy execution.

**Mapping:** mapping a buffer into a GPU virtual address space leads to GPU page-table updates. The SDMA page-table backend can copy page-table entries; those entries are mapping metadata, not necessarily application payload.[^mapping]

**Copying:** in the buffer-move path, the driver maps buffers as needed and calls `amdgpu_copy_buffer`; the SDMA v6 implementation has a linear copy packet.[^blit] Separately, the SVM migration source labels a path as an SDMA copy between system RAM and VRAM and calls the buffer-copy routine after address mapping.[^migration] Mapping an address for DMA and actually copying bytes are distinct steps. The examined evidence does not establish that every ASIC uses the same engine, or that a page fault always causes migration.

```mermaid
flowchart LR
  A[Register or allocate memory] --> B[Map GPU virtual addresses]
  B --> C[GPU can be given addresses]
  D[Migration or buffer move, when requested] --> E[Copy payload through selected path]
  F[Page-table update] --> G[Copy or write mapping metadata]
```

The diagram separates operations; it is not a promise that every allocation follows all arrows.

## Queues, capacity, and runlists

The queue ABI distinguishes compute, compute AQL, SDMA and other queue types and carries queue priority and percentage fields.[^abi] In the non-HWS allocation path, the driver searches for a free hardware queue slot, moving across enabled pipes, and returns an error when none is available.[^slots] SDMA queues use their own allocation bitmap, and the v9 map-queue packet selects a compute or SDMA engine based on queue type.[^sdma]

For the HWS runlist path, the driver detects oversubscription using process, compute-queue and GWS counts and builds packets for active queues.[^oversub] Queue changes can lead to unmapping, a query-status/fence handshake, and mapping a new runlist; timeout handling reports a preemption failure.[^preempt] These are specific code paths, not a universal rule that every priority change stops all GPU work.

## What parallelism is and is not proven

- Separate queue types, engine selectors and resource bookkeeping are observable in source.[^abi][^sdma]
- A runlist can represent multiple active queues, and the driver detects oversubscription.[^oversub]
- The inspected code does **not** prove two kernels actually overlap, that compute and copy overlap on a given device, strict priority ordering, or a specific workgroup-to-compute-unit mapping.
- `queue_percentage` exists in the ABI, but the inspected path does not establish precisely how it limits resources.[^abi]
- Firmware policy and generation-specific differences need separate evidence and testing.

[^userptr]: [Linux amdgpu_amdkfd_gpuvm.c:1051-1110](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gpuvm.c#L1051-L1110); [amdgpu_amdkfd_gpuvm.c:1762](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gpuvm.c#L1762).
[^mapping]: [Linux amdgpu_amdkfd_gpuvm.c:1284-1293](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gpuvm.c#L1284-L1293); [amdgpu_vm_sdma.c:157-170](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdgpu/amdgpu_vm_sdma.c#L157-L170).
[^blit]: [Linux amdgpu_ttm.c:287-348](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdgpu/amdgpu_ttm.c#L287-L348); [sdma_v6_0.c:1697-1703](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdgpu/sdma_v6_0.c#L1697-L1703).
[^migration]: [Linux kfd_migrate.c:101-155](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdkfd/kfd_migrate.c#L101-L155); [kfd_migrate.c:277-308](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdkfd/kfd_migrate.c#L277-L308).
[^abi]: [Linux include/uapi/linux/kfd_ioctl.h:56-86](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/include/uapi/linux/kfd_ioctl.h#L56-L86).
[^slots]: [Linux kfd_device_queue_manager.c:705-737](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager.c#L705-L737).
[^sdma]: [Linux kfd_device_queue_manager.c:1533-1560](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager.c#L1533-L1560); [kfd_packet_manager_v9.c:224-275](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdkfd/kfd_packet_manager_v9.c#L224-L275).
[^oversub]: [Linux kfd_packet_manager.c:41-80](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdkfd/kfd_packet_manager.c#L41-L80); [kfd_packet_manager.c:123-226](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdkfd/kfd_packet_manager.c#L123-L226).
[^preempt]: [Linux kfd_device_queue_manager.c:2229-2300](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager.c#L2229-L2300); [kfd_device_queue_manager.c:2318-2332](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager.c#L2318-L2332).
