# AMD ROCm and the Linux GPU driver

## Executive summary

The open-source Linux AMD driver exposes queue and memory-management interfaces; ROCm user space uses those interfaces and also constructs dispatch packets.[^queue][^producer] In the traced path, the queue ring and doorbell connect userspace submission to driver-configured GPU queues, while mapping memory and copying payload data are separate activities.[^mqd][^copy] The driver represents compute and SDMA queues separately and constructs scheduler runlists, but this alone does not establish actual concurrent execution on a particular GPU.[^runlist] All proposed game uses are local simulations, not a requirement to use this driver.

## Reading order

1. [From runtime to queue and doorbell](01-submission.md)
2. [Memory movement and parallelism](02-memory-and-parallelism.md)
3. [Glossary for Java architects](03-glossary.md)
4. [Related RCCL research](../rocm-rccl/00-index.md)

The [product brief](../summary.md) contains the separately labeled design inferences.

## Source tiering and pinned repositories

| Tier | Source | Scope |
|---|---|---|
| 1 | [torvalds/linux](https://github.com/torvalds/linux), Linux v6.12 commit `adc218676eef25575469234709c2d87185ca223a` | Upstream Linux `amdkfd`, `amdgpu` and UAPI source |
| 1 | [ROCm/rocm-systems](https://github.com/ROCm/rocm-systems), commit `232903f76011d661f5cf3f41135ee1d9b92172ba` | Open-source ROCr runtime and libhsakmt producer-side evidence |
| Context | [Product brief](../summary.md) and [GPU programming research index](../gpu_programming/00-index.md) | Project constraints and terminology |

ROCr and Linux are **different pinned snapshots**; their combination illustrates corresponding interfaces, not a tested compatible release pair. ROCr's bundled interface may differ from Linux v6.12. The v9 hardware-descriptor and packet examples do not describe every AMD generation.

## Confidence assessment

**High:** the quoted code paths and explicit interface fields exist at their cited commits. **Qualified:** the trace combines separate versions; configuration and hardware determine the actual paths taken. The sources inspected do not by themselves establish firmware scheduling policy, exact workgroup placement, actual compute/copy overlap, or hardware completion mechanics. No driver build or GPU runtime test was performed.

[^queue]: [Linux KFD queue ABI:56-86](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/include/uapi/linux/kfd_ioctl.h#L56-L86).
[^producer]: [ROCr amd_blit_kernel.cpp:872-934](https://github.com/ROCm/rocm-systems/blob/232903f76011d661f5cf3f41135ee1d9b92172ba/projects/rocr-runtime/runtime/hsa-runtime/core/runtime/amd_blit_kernel.cpp#L872-L934).
[^mqd]: [Linux kfd_mqd_manager_v9.c:251-261](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v9.c#L251-L261).
[^copy]: [Linux kfd_migrate.c:101-155](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdkfd/kfd_migrate.c#L101-L155).
[^runlist]: [Linux kfd_packet_manager.c:41-80](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdkfd/kfd_packet_manager.c#L41-L80); [Linux kfd_packet_manager_v9.c:224-275](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdkfd/kfd_packet_manager_v9.c#L224-L275).
