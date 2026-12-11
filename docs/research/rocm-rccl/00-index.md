# RCCL: collective communication

## Executive summary

RCCL is a library for communication among participating GPUs: its API includes collective operations such as AllReduce, as well as point-to-point send and receive.[^scope] The implementation selects communication plans using topology and estimated costs, then schedules work across channels.[^selection] This research examines a **historical, retired** RCCL source snapshot, not an assertion about current releases.[^retired] It is relevant to Drifting Pulsar as a source of observable constraints and trade-offs, not as a required dependency or a claim that the game needs GPUs.

## Reading order

1. [Collectives, communicators, and completion](01-collectives.md)
2. [Topology, selection, and execution](02-execution.md)
3. [Glossary for Java architects](03-glossary.md)
4. [Related AMD Linux driver research](../rocm-linux-driver/00-index.md)

For possible game applications, see the Research Basis in the [product brief](../summary.md). Those applications are design inferences, not RCCL capabilities.

## Source tiering and version

| Tier | Source | Use |
|---|---|---|
| 1 | [ROCm/rccl](https://github.com/ROCm/rccl), pinned at `57e58688f44c77076ad536ef1f6b68741fc6e694` | Implementation and API contract for this dossier |
| 1 | [ROCm/rocm-systems](https://github.com/ROCm/rocm-systems), pinned at `232903f76011d661f5cf3f41135ee1d9b92172ba` | Evidence that the successor contains RCCL, not validation of historical behavior |
| Context | [Product brief](../summary.md) and [GPU programming research index](../gpu_programming/00-index.md) | Project relevance and research conventions |

The legacy repository says it is retired and directs readers to ROCm/rocm-systems.[^retired] The successor snapshot contains an [AllReduce implementation](https://github.com/ROCm/rocm-systems/blob/232903f76011d661f5cf3f41135ee1d9b92172ba/projects/rccl/src/collectives.cc#L867) and a reorganized [enqueue implementation](https://github.com/ROCm/rocm-systems/blob/232903f76011d661f5cf3f41135ee1d9b92172ba/projects/rccl/src/enqueue/enqueue.cc#L469). Do not assume details or line numbers from the old tree apply unchanged to the successor.

## Confidence assessment

**High:** the cited source and header show the behavior of the pinned legacy snapshot. **Qualified:** compile-time conditions, device characteristics, configuration, and selected code paths matter. No RCCL build or hardware test was performed, and the successor's internal behavior was not compared comprehensively. The product applications are proposed analogies, not statements about RCCL or measured performance.

[^scope]: [ROCm/rccl README:15-22](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/README.md#L15-L22).
[^selection]: [src/enqueue.cc:2062-2122](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/enqueue.cc#L2062-L2122).
[^retired]: [ROCm/rccl README:3-4](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/README.md#L3-L4).
