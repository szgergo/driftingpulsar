# Glossary for a Java software architect

These are working explanations, not exact Java equivalents. Follow the links for the source-backed usage.

| Term | Explanation |
|---|---|
| GPU kernel | A function launched for execution on a GPU; unrelated to the Linux kernel. See the [driver trace](../rocm-linux-driver/01-submission.md). |
| HIP / ROCm | HIP is the GPU programming interface used by the cited RCCL API; ROCm is AMD's software stack. A real RCCL setup requires supported hardware and ROCm.[^scope] |
| Rank | A participant's integer identifier within a communicator. Think of a member ID in a group, not a priority.[^ranks] |
| Communicator | The context identifying the members that participate in operations. Unlike a Java collection, it has explicit creation and asynchronous lifecycle rules.[^ranks] |
| Collective | An operation involving the communicator's participants, such as AllReduce. It is not simply a local Java stream operation.[^collectives] |
| Root | The rank designated as the source or destination for certain operations, such as broadcast or reduce.[^collectives] |
| Stream | The GPU execution stream supplied to the API. Enqueueing work on it does not mean work has completed.[^group] |
| Enqueue | Put work into a stream or execution plan for later progress; roughly like submitting a task, without implying a Java `Future` contract.[^group] |
| Channel | A unit used by RCCL's plan to partition communication work; it is not necessarily a network socket.[^channel] |
| Ring / tree | Communication arrangements between participants. In the ring trace, each rank has previous and next neighbors; a tree is hierarchical.[^ringtree] |
| Protocol | The details of how an algorithm exchanges and signals data, such as Simple or LL. It is separate from the choice of ring or tree algorithm.[^cost] |
| Chunk | A portion of a larger transfer processed as part of the plan.[^chunk] |
| P2P, SHM, NET | Peer-to-peer, shared-memory, and network transport choices in the source; availability is checked rather than assumed.[^transport] |
| XGMI | An AMD interconnect represented in the topology code. The exact physical configuration is platform-dependent.[^xgmi] |
| Proxy | A CPU-side progress mechanism used by transports that provide proxy progress; not every transport is assumed to need it.[^transport] |
| `#if` / `#ifdef` | C/C++ preprocessor conditions: they include or exclude code at build time. The cited cost model has separate AMD and non-AMD branches.[^cost] |
| `*`, `&`, `nullptr` | In the examples, `*` can denote a pointer, `&` can take an address, and `nullptr` represents a null pointer. Unlike a Java reference, a pointer may refer to a particular raw memory address; exact meaning depends on context.[^example] |
| `nccl*` names | RCCL's API uses NCCL-style names, so the prefix alone does not mean the call is an NVIDIA-only operation.[^example] |

[^scope]: [ROCm/rccl README:15-22](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/README.md#L15-L22).
[^ranks]: [src/nccl.h.in:181-195](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/nccl.h.in#L181-L195).
[^collectives]: [src/nccl.h.in:545-620](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/nccl.h.in#L545-L620).
[^group]: [src/nccl.h.in:957-992](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/nccl.h.in#L957-L992).
[^channel]: [src/enqueue.cc:1808-1821](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/enqueue.cc#L1808-L1821).
[^ringtree]: [src/graph/connect.cc:217-233](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/graph/connect.cc#L217-L233); [src/graph/trees.cc:88-103](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/graph/trees.cc#L88-L103).
[^cost]: [src/graph/tuning.cc:986-1012](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/graph/tuning.cc#L986-L1012).
[^chunk]: [src/enqueue.cc:2395-2407](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/enqueue.cc#L2395-L2407).
[^transport]: [src/transport.cc:15-52](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/transport.cc#L15-L52).
[^xgmi]: [src/graph/topo.cc:584-629](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/src/graph/topo.cc#L584-L629).
[^example]: [test/StandaloneTests.cpp:192](https://github.com/ROCm/rccl/blob/57e58688f44c77076ad536ef1f6b68741fc6e694/test/StandaloneTests.cpp#L192).
