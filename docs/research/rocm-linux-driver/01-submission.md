# From runtime to queue and doorbell

This traces one concrete ROCr internal dispatch and the corresponding kinds of Linux driver interfaces, **not** a tested end-to-end installation. The two snapshots and important version limitations are in the [index](00-index.md). See the [glossary](03-glossary.md) before reading unfamiliar terms.

```mermaid
flowchart TD
  A[ROCr creates an AQL queue] --> B[libhsakmt issues create-queue ioctl]
  B --> C[Linux KFD creates queue and configures descriptor]
  C --> D[Doorbell address made available to userspace]
  E[ROCr reserves a ring slot and fills packet] --> F[Publish packet header]
  F --> G[Write doorbell]
  G --> H[GPU-side processing: not traced in driver source]
```

## 1. Create a queue

The Linux KFD queue ABI includes ring base, read and write pointers, queue type, priority, size, and a returned doorbell offset.[^abi] In the ROCr snapshot, `AqlQueue` provides the pointers and requests a compute AQL queue.[^runtimecreate] Its driver wrapper calls `hsaKmtCreateQueueV2`, and libhsakmt fills the ioctl arguments and issues `AMDKFD_IOC_CREATE_QUEUE`.[^thunk]

On the Linux side, `kfd_ioctl_create_queue` checks supplied user addresses and stores queue properties; it invokes the process queue manager, which delegates queue creation.[^kfdcreate] These are interfaces and configuration steps, not a copy of every kernel's instructions into the ioctl.

## 2. Configure queue state and expose the doorbell

The driver allocates a doorbell for the queue. Its ioctl returns an offset; the KFD mmap path maps doorbell memory for userspace.[^doorbell] In the v9 descriptor example, fields include the queue base, read-pointer report address, write-pointer poll address and doorbell offset. The code distinguishes AQL from PM4 pointer accounting.[^mqd]

The ROCr/libhsakmt snapshot maps a doorbell and computes its address; exact mapping paths vary by device.[^map] The two snapshots were not tested together.

## 3. Publish one real packet

ROCr's **internal blit-kernel** path is a concrete source example, not proof of every HIP application's submission path. It reserves a write index, waits for ring capacity, fills a packet including kernel object, argument address, grid and workgroup dimensions, and completion signal, and publishes the header with a release store.[^packet] Its release path writes a doorbell value. In one AQL queue path the runtime writes through the hardware doorbell pointer after a fence.[^ring]

For example, the producer reserves slots using:

```cpp
uint64_t write_index = queue_->AddWriteIndexAcqRel(num_packet);
```

The code then checks available ring capacity, fills the packet, and rings the doorbell.[^packet] This is upstream C++, not an implementation proposal.

## 4. Completion and limits of the trace

The example puts a completion signal into the packet, initializes it, and waits for a condition on it.[^completion] The inspected code does **not** establish the exact GPU/firmware mechanism that changes the signal. Nor does the Linux driver trace alone show the hardware fetching an AQL packet, executing its instructions, or placing workgroups on compute units. Those steps must not be inferred merely from the queue setup.

In the hardware-scheduler path, the driver separately builds scheduler control packets such as runlist and map-queue packets.[^control] These are not the user's AQL kernel-dispatch packet.

[^abi]: [Linux include/uapi/linux/kfd_ioctl.h:56-86](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/include/uapi/linux/kfd_ioctl.h#L56-L86).
[^runtimecreate]: [ROCr amd_aql_queue.cpp:137-148](https://github.com/ROCm/rocm-systems/blob/232903f76011d661f5cf3f41135ee1d9b92172ba/projects/rocr-runtime/runtime/hsa-runtime/core/runtime/amd_aql_queue.cpp#L137-L148); [amd_aql_queue.cpp:277-291](https://github.com/ROCm/rocm-systems/blob/232903f76011d661f5cf3f41135ee1d9b92172ba/projects/rocr-runtime/runtime/hsa-runtime/core/runtime/amd_aql_queue.cpp#L277-L291).
[^thunk]: [ROCr amd_kfd_driver.cpp:489-497](https://github.com/ROCm/rocm-systems/blob/232903f76011d661f5cf3f41135ee1d9b92172ba/projects/rocr-runtime/runtime/hsa-runtime/core/driver/kfd/amd_kfd_driver.cpp#L489-L497); [libhsakmt queues.c:793-819](https://github.com/ROCm/rocm-systems/blob/232903f76011d661f5cf3f41135ee1d9b92172ba/projects/rocr-runtime/libhsakmt/src/queues.c#L793-L819).
[^kfdcreate]: [Linux kfd_chardev.c:203-250](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdkfd/kfd_chardev.c#L203-L250); [kfd_chardev.c:368](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdkfd/kfd_chardev.c#L368); [kfd_process_queue_manager.c:387-403](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdkfd/kfd_process_queue_manager.c#L387-L403).
[^doorbell]: [Linux kfd_device_queue_manager.c:634](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager.c#L634); [kfd_chardev.c:377-383](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdkfd/kfd_chardev.c#L377-L383); [kfd_doorbell.c:116-145](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdkfd/kfd_doorbell.c#L116-L145).
[^mqd]: [Linux kfd_mqd_manager_v9.c:199-201](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v9.c#L199-L201); [kfd_mqd_manager_v9.c:231-261](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v9.c#L231-L261).
[^map]: [libhsakmt queues.c:280-354](https://github.com/ROCm/rocm-systems/blob/232903f76011d661f5cf3f41135ee1d9b92172ba/projects/rocr-runtime/libhsakmt/src/queues.c#L280-L354); [queues.c:855-863](https://github.com/ROCm/rocm-systems/blob/232903f76011d661f5cf3f41135ee1d9b92172ba/projects/rocr-runtime/libhsakmt/src/queues.c#L855-L863).
[^packet]: [ROCr amd_blit_kernel.cpp:872-934](https://github.com/ROCm/rocm-systems/blob/232903f76011d661f5cf3f41135ee1d9b92172ba/projects/rocr-runtime/runtime/hsa-runtime/core/runtime/amd_blit_kernel.cpp#L872-L934).
[^ring]: [ROCr amd_aql_queue.cpp:492-503](https://github.com/ROCm/rocm-systems/blob/232903f76011d661f5cf3f41135ee1d9b92172ba/projects/rocr-runtime/runtime/hsa-runtime/core/runtime/amd_aql_queue.cpp#L492-L503).
[^completion]: [ROCr amd_blit_kernel.cpp:843-858](https://github.com/ROCm/rocm-systems/blob/232903f76011d661f5cf3f41135ee1d9b92172ba/projects/rocr-runtime/runtime/hsa-runtime/core/runtime/amd_blit_kernel.cpp#L843-L858); [amd_blit_kernel.cpp:915](https://github.com/ROCm/rocm-systems/blob/232903f76011d661f5cf3f41135ee1d9b92172ba/projects/rocr-runtime/runtime/hsa-runtime/core/runtime/amd_blit_kernel.cpp#L915).
[^control]: [Linux kfd_packet_manager_v9.c:147-175](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdkfd/kfd_packet_manager_v9.c#L147-L175); [kfd_packet_manager_v9.c:224-232](https://github.com/torvalds/linux/blob/adc218676eef25575469234709c2d87185ca223a/drivers/gpu/drm/amd/amdkfd/kfd_packet_manager_v9.c#L224-L232).
