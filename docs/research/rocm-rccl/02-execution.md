# Topology, selection, and execution

This is a source trace of the historical snapshot in the [index](00-index.md), not a claim about all versions or all hardware. See the [glossary](03-glossary.md) for GPU and C++ terminology.

```mermaid
flowchart TD
  A[Collective API call] --> B[Enqueue task]
  B --> C[Estimate eligible algorithm and protocol costs]
  D[Discovered topology and channel graphs] --> C
  C --> E[Partition and schedule channel work]
  E --> F[Launch GPU kernel]
  F --> G[Device work batches and communication primitives]
  D --> H[Choose peer transports and establish connections]
  H --> G
```

The diagram summarizes the cited paths; conditional paths, including MSCCL, are omitted. The AllReduce entry point constructs operation information and can try MSCCL before the ordinary path.[^api]

## Topology and transport

The topology model distinguishes path classes and stores precomputed paths between hardware nodes.[^paths] If direct peer-to-peer access is unavailable, the path computation inserts a CPU intermediate step.[^cpu] This is a source-level routing decision; it does not imply a particular measured latency.

Graph search follows paths while checking and reserving link bandwidth, recurses, then releases the reservation during backtracking. It also has a search budget.[^search] Ring construction records previous and next ranks per channel; tree construction derives a separate hierarchical layout.[^graphs]

Transport selection tries an ordered list and chooses the first transport whose `canConnect` accepts the peer pair, with a special graph condition that can restrict the choice to network transport. The selected transport indicates whether it has proxy progress.[^transport] Setup exchanges connection information over bootstrap calls; proxy progress is a separate mechanism.[^bootstrap] A bootstrap exchange is not itself proof of how payload bytes move.

## Model, algorithm, and protocol

The legacy selection code builds an algorithm/protocol cost table, skips ineligible pairs and selects a minimum nonnegative cost. A tuner plugin may modify the table.[^select] The legacy cost function uses:

```text
estimated time = latency * latency-count + bytes / (1000 * bandwidth)
```

The variables and scaling are those of that source model; this is not a calibrated performance prediction for Drifting Pulsar. Zero bandwidth marks an unavailable combination, and AMD-specific correction factors apply in the indicated branches.[^cost] The legacy selection loop excludes LL128 when its all-XGMI topology condition is not met; that check itself is not guarded by an AMD-only preprocessor conditional.[^ll128]

In the traced AllReduce implementation, the ring variant uses previous and next neighbors. It sends a chunk and then performs repeated receive/reduce/send steps.[^ring] Tree variants are also implemented, but a universal claim that one always wins for small or large inputs is not justified: choices depend on eligibility, tuning, and overrides.[^select]

## Work partition and GPU execution

For some ring/tree cases, the legacy code reduces channel count for smaller messages.[^channels] The scheduler partitions collective work into channel batches, and the kernel launch uses a grid whose first dimension is the number of channels.[^schedule] Device code dispatches batches through a function table into collective-specific implementations.[^device]

The LL primitive writes two data words with two flags and checks flags on receipt.[^ll] LL128 has a separate line layout with a flag element.[^lllayout] These source details support discussion of payload versus protocol metadata, but they do not prove a fixed performance advantage.

## Boundaries

- The model and path search are source facts for one revision; numeric tuning values are not gameplay constants.
- Transport availability and actual performance depend on platform and configuration.
- No benchmark, compiled build, or hardware execution was observed. Current RCCL may behave differently.
- Actual shared networking and required GPU hardware are outside the project's local-only MVP; applications are discussed separately in the [product brief](../summary.md).

[^api]: [src/collectives.cc:252-259](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/collectives.cc#L252-L259).
[^paths]: [src/graph/topo.h:69-105](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/graph/topo.h#L69-L105); [src/graph/paths.cc:688](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/graph/paths.cc#L688).
[^cpu]: [src/graph/paths.cc:714-725](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/graph/paths.cc#L714-L725).
[^search]: [src/graph/search.cc:99-116](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/graph/search.cc#L99-L116); [src/graph/search.cc:341-352](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/graph/search.cc#L341-L352); [src/graph/search.cc:583-599](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/graph/search.cc#L583-L599).
[^graphs]: [src/graph/connect.cc:217-233](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/graph/connect.cc#L217-L233); [src/graph/trees.cc:88-103](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/graph/trees.cc#L88-L103).
[^transport]: [src/transport.cc:15-52](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/transport.cc#L15-L52).
[^bootstrap]: [src/transport.cc:146-209](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/transport.cc#L146-L209); [src/proxy.cc:980](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/proxy.cc#L980).
[^select]: [src/enqueue.cc:2062-2122](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/enqueue.cc#L2062-L2122); [src/enqueue.cc:2292-2312](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/enqueue.cc#L2292-L2312).
[^cost]: [src/graph/tuning.cc:986-1012](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/graph/tuning.cc#L986-L1012).
[^ll128]: [src/enqueue.cc:2083-2089](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/enqueue.cc#L2083-L2089).
[^ring]: [src/device/all_reduce.h:74-132](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/device/all_reduce.h#L74-L132).
[^channels]: [src/enqueue.cc:2166-2196](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/enqueue.cc#L2166-L2196).
[^schedule]: [src/enqueue.cc:647-718](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/enqueue.cc#L647-L718); [src/enqueue.cc:1808-1821](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/enqueue.cc#L1808-L1821).
[^device]: [src/device/common.h:670-679](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/device/common.h#L670-L679); [src/device/all_reduce.h:590-597](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/device/all_reduce.h#L590-L597).
[^ll]: [src/device/prims_ll.h:151-187](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/device/prims_ll.h#L151-L187); [src/device/prims_ll.h:262-270](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/device/prims_ll.h#L262-L270).
[^lllayout]: [src/include/device.h:163-164](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/include/device.h#L163-L164).
