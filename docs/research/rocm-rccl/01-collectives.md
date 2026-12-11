# Collectives, communicators, and completion

All source citations in this file refer to the retired RCCL snapshot identified in the [index](00-index.md). Terms such as *rank*, *stream*, and *collective* are explained in the [glossary](03-glossary.md).

## Participants and lifecycle

A **communicator** groups participants; each participating HIP device is assigned a unique rank from 0 to N-1. The header says using the same device for multiple ranks in one communicator is unsupported. `ncclGetUniqueId` creates an identifier that must be distributed to ranks; rank initialization implicitly synchronizes participants and must use different threads/processes or a group.[^init] The source's real initialization requirements must not be confused with the game's local simulation.

`ncclCommInitAll` is a single-process setup path; the order of its device list defines user order.[^initall] `ncclCommSplit` can create subcommunicators, while `ncclCommFinalize` flushes issued communications and reports in-progress until globally quiescent; destroy and abort have distinct roles.[^life] This is a lifecycle contract, not evidence that every operation finishes synchronously.

## What the operations mean

| Operation | Source-backed contract |
|---|---|
| AllReduce | Reduces the inputs and leaves identical results on participants; supports in-place use when the buffers are identical.[^allreduce] |
| Reduce | Reduces to a designated root.[^reduce] |
| Broadcast | Sends the root's data to participants; non-root send buffers may be null.[^broadcast] |
| ReduceScatter / AllGather | Reduce and distribute result portions / collect portions across ranks.[^scattergather] |
| All-to-all | Rank `i` sends its `j`th block to rank `j`, where it is placed as block `i`; the documented operation does not support in-place use.[^alltoall] |
| Send / receive | A peer must post a matching receive with the same count and datatype. Operations requiring concurrent progress must be grouped.[^p2p] |

For example, summing integer vectors `[1, 2]` and `[3, 4]` with AllReduce gives both participants `[4, 6]`: this is an illustration of the documented reduction contract, not an additional library feature. The header includes sum, product, minimum, maximum, and average reduction operators.[^operators]

## Grouping and asynchronous state

Grouping serves more than one purpose: it can allow a single thread to manage multiple devices, fuse operations, or allow send/receive operations to progress together. The header explicitly says that group end guarantees **enqueueing on streams**, not completion, and that grouped initialization and collectives cannot be mixed in the same group.[^group]

The implementation rejects a group containing communicators with different blocking settings. In the nonblocking path it marks communicators `ncclInProgress`, starts a worker and returns `ncclInProgress`; the blocking path calls the launch routine synchronously.[^groupimpl] These are host-side launch semantics, not a guarantee of GPU completion. The API provides an async-error query and result codes including invalid usage and in-progress.[^errors]

## Real usage example

The upstream standalone test uses one communicator per GPU and groups its AllReduce calls:[^example]

```cpp
NCCLCHECK(ncclGroupStart());
for (int rank = 0; rank < numRanks; rank++)
  NCCLCHECK(ncclAllReduce(gpuInput[rank], gpuOutput[rank], N, ncclInt, ncclSum, comms[rank], stream[rank]));
ncclResult_t res = ncclGroupEnd();
```

This is upstream test code, not a suggested game implementation. It needs the surrounding test setup and GPU runtime.

[^init]: [src/nccl.h.in:181-228](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/nccl.h.in#L181-L228).
[^initall]: [src/nccl.h.in:230-244](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/nccl.h.in#L230-L244).
[^life]: [src/nccl.h.in:246-298](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/nccl.h.in#L246-L298).
[^allreduce]: [src/nccl.h.in:606-620](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/nccl.h.in#L606-L620).
[^reduce]: [src/nccl.h.in:545-559](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/nccl.h.in#L545-L559).
[^broadcast]: [src/nccl.h.in:584-600](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/nccl.h.in#L584-L600).
[^scattergather]: [src/nccl.h.in:646-687](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/nccl.h.in#L646-L687).
[^alltoall]: [src/nccl.h.in:786-802](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/nccl.h.in#L786-L802).
[^p2p]: [src/nccl.h.in:838-876](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/nccl.h.in#L838-L876).
[^operators]: [src/nccl.h.in:457-463](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/nccl.h.in#L457-L463).
[^group]: [src/nccl.h.in:957-992](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/nccl.h.in#L957-L992).
[^groupimpl]: [src/group.cc:58-66](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/group.cc#L58-L66); [src/group.cc:741-781](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/group.cc#L741-L781).
[^errors]: [src/nccl.h.in:50-61](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/nccl.h.in#L50-L61); [src/nccl.h.in:365-371](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/nccl.h.in#L365-L371).
[^example]: [test/StandaloneTests.cpp:223-226](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/test/StandaloneTests.cpp#L223-L226).
