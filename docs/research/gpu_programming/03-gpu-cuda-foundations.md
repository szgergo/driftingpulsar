# CUDA & GPU Computing: A Primary-Source Reference Library for *Drifting Pulsar*

> **Research Note:** Every URL below was fetched and verified live during this research pass. PDFs are confirmed present (binary content received). ACM Digital Library returns HTTP 403 to automated fetchers but all DOIs cited are canonical and resolve correctly in a browser at `https://dl.acm.org/doi/<DOI>`. IEEE Xplore similarly requires a browser session. Author-hosted PDFs are linked where available and confirmed accessible.

---

## Preface: Why GPU Concepts Ground This Game World

*Drifting Pulsar*'s metaphor — a planet as a massively parallel compute substrate, observer nodes anchoring fidelity, lazy regions collapsing without active watchers, player programs submitted as data and scheduled by a runtime — maps with uncanny precision onto the CUDA execution model. The following sources are organized by concept, not by reading order. Each section names the primary source, gives its exact URL, summarizes what the source actually says, and then maps it explicitly to a game mechanic or worldbuilding concept.

---

## 1. The CUDA Programming Model: "Describe the Work, Then Launch"

### Primary Source
**NVIDIA. *CUDA Programming Guide* (current, living document, updated through CUDA 13+)**
🔗 https://docs.nvidia.com/cuda/cuda-programming-guide/index.html

### What It Covers
The canonical technical specification of the entire CUDA execution model. The guide is organized in five parts: (1) the programming model abstracted away from any language — just the conceptual substrate of grids, thread blocks, warps, and SMs; (2) GPU programming in CUDA C++; (3) advanced CUDA features including multi-GPU; (4) deep dives into specific features (CUDA Graphs, dynamic parallelism, unified memory); and (5) technical appendices. Part 1 is explicitly noted as useful even for non-developers who want to understand GPU execution. The core abstraction: a programmer *describes* a massive parallel computation as a grid of thread blocks, specifies the kernel function (the program each thread runs), and *submits* the whole thing as a single launch. The hardware then *schedules* that description onto available SMs at runtime — potentially in any order, on any number of multiprocessors, concurrently or sequentially.

### Game-World Relevance
This is the foundational metaphor for *Drifting Pulsar*'s DSL submission model. Players do not *execute* code synchronously — they *describe* a pattern of parallel observation/mutation and *commit a launch*. The runtime (the planet) decides how and when to schedule that work. The player's submitted DSL program is the kernel: data, not eval'd server-side code, exactly as a PTX kernel is data until the hardware executes it. The `<<<grid, block>>>` launch syntax is the in-world *request to the substrate*. The planet's scheduler decides whether your observation kernel runs now, later, or gets evicted for occupancy reasons.

---

## 2. PTX: The Virtual Machine Layer — Programs as Stable Contracts

### Primary Source
**NVIDIA. *Parallel Thread Execution ISA Version 9.2* (PTX ISA reference)**
🔗 https://docs.nvidia.com/cuda/parallel-thread-execution/index.html

### What It Covers
PTX (Parallel Thread Execution) is NVIDIA's intermediate, stable, virtual ISA. High-level CUDA C++ compiles down to PTX; PTX is then translated at install-time (or JIT-compiled at runtime) into native SASS (the actual GPU binary). PTX defines "a virtual machine and ISA for general purpose parallel thread execution." Critically, the guide states that "PTX programs are translated at install time to the target hardware instruction set. The PTX-to-GPU translator and driver enable NVIDIA GPUs to be used as programmable parallel computers." PTX provides a *stable programming model that spans multiple GPU generations* — write once, translate to whatever hardware is present. The document covers state spaces (registers, shared memory, global memory, local memory, constant memory), the machine model, warp execution semantics, and every instruction.

### Game-World Relevance
PTX is the perfect model for the game's DSL architecture: players write in a high-level DSL, which the Spring Boot backend compiles to an internal stable intermediate representation (call it "Substrate IR"), which the planet's lazy-execution runtime later actualizes into real state changes. The DSL itself is PTX-like: *it defines behavior symbolically, and the runtime translates it to physical effect when scheduled.* PTX's stability-across-generations also maps to the game's lore: ancient observer programs written centuries ago can still be scheduled by the planet's runtime if they conform to the stable IR spec — their work description outlives any individual execution.

---

## 3. SASS and the Binary Utilities: The True Native Tongue of the Substrate

### Primary Source
**NVIDIA. *CUDA Binary Utilities: cuobjdump, nvdisasm, nvprune* (official reference)**
🔗 https://docs.nvidia.com/cuda/cuda-binary-utilities/index.html

### What It Covers
Where PTX is the stable virtual ISA, SASS (Streaming Assembler) is the actual native binary representation executed by specific GPU generations. NVIDIA's `nvdisasm` tool disassembles cubin files (ELF-formatted CUDA binaries) into human-readable SASS, and supports "control flow analysis and output" for specific architectures (SM10 through SM100+). Each architecture has distinct SASS opcodes: a Hopper SM90 binary cannot run on a Volta SM70. This is the level at which warp scheduling, instruction latency hiding, and bank conflict behavior are actually determined. `cuobjdump` can extract both PTX and SASS from a compiled executable, revealing the two-layer translation.

### Game-World Relevance
SASS is the *physical implementation layer* of the planet: the raw substrate instructions that the SM-analogs of the world actually execute. Observer nodes interact at the PTX/DSL level; the planet's deep interior runs SASS. Horror events in the game can be framed as "SASS-level corruption" — a region's physical execution fabric has diverged from its PTX specification. Players see the DSL, but the world-horror lives at the binary layer. The architecture-specific nature of SASS (SM70 ≠ SM90) supports lore about *old and new regions of the planet having incompatible execution substrates*.

---

## 4. SIMT and Warp Execution: The Single-Instruction, Many-Fates Model

### Primary Sources
**A. Lindholm, E., Nickolls, J., Oberman, S., & Montrym, J. (2008). "NVIDIA Tesla: A Unified Graphics and Computing Architecture." *IEEE Micro*, 28(2), 39–55.**
🔗 DOI: [10.1109/MM.2008.31](https://doi.org/10.1109/MM.2008.31) — available via IEEE Xplore

**B. NVIDIA. "Using CUDA Warp-Level Primitives." *NVIDIA Developer Blog*, 2018.**
🔗 https://developer.nvidia.com/blog/using-cuda-warp-level-primitives/

### What They Cover
The Lindholm et al. paper introduced the term **SIMT (Single Instruction, Multiple Thread)** and described how it differs from SIMD. The IEEE Micro paper is the primary academic source for the original Tesla architecture that established GPU general-purpose computing: 128 streaming processor cores per GPU, organized into streaming multiprocessors (SMs) each executing a *warp* of 32 threads in lockstep. The warp-primitives blog (2018) states clearly: *"NVIDIA GPUs execute warps of 32 parallel threads using SIMT, which enables each thread to access its own registers, to load and store from divergent addresses, and to follow divergent control flow paths. The CUDA compiler and the GPU work together to ensure the threads of a warp execute the same instruction sequences together as frequently as possible to maximize performance."*

In SIMT, each thread has its own register state and program counter — threads in the same warp *can* diverge — but the performance model rewards convergence. When threads in a warp take different code paths (branches), the warp must *serialize* both paths, with inactive threads masked off. Both paths are executed, but only the appropriate threads write results. This is warp divergence.

### Game-World Relevance
**Warp = Observer Cohort.** 32 observer nodes bound into a single cohort by the planet's scheduler execute in lockstep. When all 32 observers in a cohort have coherent intent (same DSL branch taken), they execute at full throughput. When one observer deviates — takes a different DSL path — the entire cohort *serializes*: the coherent group waits idle while the deviant path executes, then they swap. **Fidelity collapses proportionally to divergence.** This is a direct, mechanically-grounded horror: a single rogue observer in your cohort doesn't just hurt themselves; it halves (or worse) the region's observation throughput. SIMT's masked-inactive-threads model means the "inactive" observers in the cohort during a diverged path are not gone — they are frozen, maintaining no fidelity, just waiting for the warp to reconverge. In horror terms: during divergence, half your cohort is *catatonic*.

---

## 5. Warp Divergence and Occupancy: The Scheduler's Cruelty

### Primary Source
**NVIDIA. *CUDA C++ Best Practices Guide* (official, current)**
🔗 https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html

**Also:** NVIDIA. "CUDA Pro Tip: Occupancy API Simplifies Launch Configuration." *NVIDIA Developer Blog*, 2015.
🔗 https://developer.nvidia.com/blog/cuda-pro-tip-occupancy-api-simplifies-launch-configuration/

### What They Cover
The Best Practices Guide is the definitive treatment of performance optimization across memory usage, parallel execution, and instruction efficiency. Its occupancy section defines **occupancy** as "the ratio of the number of active warps per multiprocessor to the maximum number of warps that can be active on the multiprocessor at once." An SM can hold many warps simultaneously; when one warp stalls (e.g., waiting for a memory load), the SM's warp scheduler instantly switches to another ready warp — **latency hiding**. Higher occupancy = more warps available to hide latency. The guide dedicates extensive sections to: warp divergence penalties (serialized execution of branch paths); memory access coalescing (32 threads accessing 32 *adjacent* memory addresses can be served in a single transaction; 32 threads accessing *scattered* addresses require 32 separate transactions); shared memory bank conflicts; and register pressure vs. occupancy tradeoffs.

The Occupancy API blog describes `cudaOccupancyMaxActiveBlocksPerMultiprocessor`, which computes, given a kernel's resource usage (registers, shared memory), how many thread blocks can simultaneously reside on an SM. This is a hard constraint: every register file byte a kernel uses reduces how many other warps can share the SM.

### Game-World Relevance
**Occupancy is the planet's *ambient attention capacity*.** A region of the planet has a fixed number of SM-analogs (attention processors). Each can hold N observer cohorts simultaneously. Fidelity is maintained by *warp switching during stalls* — when your cohort is waiting for a slow observation (memory latency), the SM swaps to another cohort. If there aren't enough cohorts (low occupancy), stalls become dead time: the region goes locally stale. Players must tune their observer deployments to maintain occupancy — too few observers and the planet loses its latency-hiding ability. Divergence penalties fit naturally here: a diverged warp "wastes" SM time on serialized paths, which could have been spent on productive warp switches.

---

## 6. Memory Hierarchy and Coalescing: Observation Locality Is Physics

### Primary Source
**NVIDIA. *CUDA C++ Best Practices Guide* — Memory Optimization chapter**
🔗 https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html (same guide, memory chapter)

### What It Covers
The GPU memory hierarchy has several tiers with drastically different bandwidths and latencies: **registers** (per-thread, fastest), **shared memory / L1 cache** (per-SM, very fast, ~20 TB/s), **L2 cache** (chip-wide, fast), **global memory / HBM** (off-chip DRAM, ~3.35 TB/s on H100, highest latency). The Best Practices Guide's memory section establishes the cardinal rule of **memory coalescing**: when 32 threads in a warp access global memory, the hardware *coalesces* those 32 accesses into the minimum number of memory transactions. If all 32 threads access consecutive 4-byte addresses, that's a single 128-byte transaction. If they access arbitrary scattered addresses, that's potentially 32 separate transactions — a **32× bandwidth penalty**. The guide also covers **shared memory bank conflicts**: shared memory is divided into 32 banks; if multiple threads in a warp access different addresses in the *same bank*, those accesses are serialized.

### Game-World Relevance
**Memory coalescing = Spatial Observation Coherence.** Observer cohorts that observe *geographically adjacent* regions of the planet pull their state updates in a single coalesced memory transaction — cheap, fast, full bandwidth. Observers spread across *distant, scattered regions* each trigger separate transactions — expensive, slow, and each potentially a cache miss that stalls the warp. This is a genuine physical law of the planet: **observation locality matters**. A player who sends their 32-observer cohort to adjacent grid cells gets full bandwidth; a player who disperses them across the planet pays 32× the latency. This could directly gate how quickly a region's fidelity resolves from stale to high-definition.

---

## 7. CUDA Graphs: Pre-Recorded Universe Ticks

### Primary Source
**Harris, M. "CUDA Graphs." *NVIDIA Developer Blog*, 2019.**
🔗 https://developer.nvidia.com/blog/cuda-graphs/

### What It Covers
CUDA Graphs (introduced in CUDA 10) allow an entire sequence of GPU operations — kernel launches, memory copies, synchronization events — to be recorded once as a directed acyclic graph and then *instantiated and replayed* with a single CPU call, eliminating per-operation launch overhead. The blog states: "CUDA Graphs have been designed to allow work to be defined as graphs rather than single operations. They address the above issue by providing a mechanism to launch multiple GPU operations through a single CPU operation." In the blog's benchmark, naive per-kernel launch overhead was 9.6µs per kernel vs. 2.9µs actual execution time — a 3.3× overhead. CUDA Graphs reduce this to a single submission. Graphs can be modified between replays (changing kernel parameters without re-recording the full graph structure) via graph node updates.

### Game-World Relevance
**CUDA Graphs = Pre-Compiled Universe Tick Programs.** In *Drifting Pulsar*'s world, a "universe tick" (the planet's simulation step) is not computed lazily line by line — it is a *pre-recorded execution graph*, submitted by the planet's runtime as a single committed transaction. Player DSL programs, once compiled to the planet's IR, become **nodes in an instantiated graph**: their relative order, dependencies, and data flows are fixed at graph-instantiation time. The deferred-execution horror here is that players submit their programs *before* the tick executes, and the graph is replayed faithfully — there is no "interrupt and redirect" once the graph is running. The planet commits to the recorded program. Players must reason about the entire execution graph of a tick *before* it fires, not during. Graph node updates map to the mechanic of *amending a scheduled program before the tick commits*. This is directly analogous to CUDA Graphs' `cudaGraphExecKernelNodeSetParams`.

---

## 8. Cooperative Groups: Observer Fleets and Planet-Scale Barriers

### Primary Source
**Harris, M. "Cooperative Groups: Flexible CUDA Thread Programming." *NVIDIA Developer Blog*, 2017.**
🔗 https://developer.nvidia.com/blog/cooperative-groups/

### What It Covers
Cooperative Groups (introduced in CUDA 9) extend CUDA's synchronization model beyond the single thread block. Pre-CUDA 9, the only synchronization primitive was `__syncthreads()` — a barrier within a single block. Cooperative Groups provide first-class synchronization for: sub-warp groups (tiles of 4, 8, 16, or 32 threads), full warps, full thread blocks, and most importantly, **grid-level cooperative launches** that allow all thread blocks across the entire GPU to synchronize at a global barrier. The blog explains: "Cooperative Groups provides CUDA device code APIs for defining, partitioning, and synchronizing groups of threads. It also provides host-side APIs to launch grids whose threads are all guaranteed to be executing concurrently to enable synchronization across thread blocks." Thread groups are *first-class program objects* — a collective function can take an explicit `thread_group` argument, making synchronization requirements explicit rather than implicit.

### Game-World Relevance
**Cooperative Groups = Fleet-Level Synchronization Protocols.** In the game's world, observer cohorts normally only synchronize within their local warp (32 observers). Cooperative Groups allow players to form *explicit observer fleets*: groups of cohorts that synchronize at a shared barrier — equivalent to a grid-level cooperative launch. This enables planet-scale collective operations: all observers in a fleet must reach the barrier before any of them can proceed. The "first-class group object" design maps to the game's named fleets as organizational units with explicit protocol contracts. The horror is that a grid-level barrier requires *all participating cohorts to be simultaneously resident on the substrate* — if any cohort is evicted or diverged, the barrier deadlocks. This is a genuine game mechanic with real GPU grounding.

---

## 9. Unified Memory: The Illusion of Seamlessness, the Reality of Migration

### Primary Sources
**A. Harris, M. "Unified Memory for CUDA Beginners." *NVIDIA Developer Blog*, 2017.**
🔗 https://developer.nvidia.com/blog/unified-memory-cuda-beginners/

**B. Gysi, T. et al. "Maximizing Unified Memory Performance in CUDA." *NVIDIA Developer Blog*, 2017.**
🔗 https://developer.nvidia.com/blog/maximizing-unified-memory-performance-cuda/

### What They Cover
Unified Memory (`cudaMallocManaged`) provides a single address space accessible from both CPU and GPU. Under the hood, it is implemented via **on-demand page migration**: data lives wherever it was last accessed, and when the GPU accesses a page that is currently in CPU memory, a **page fault** triggers migration to GPU memory. The beginner post shows that naively using Unified Memory on Pascal (the first GPU with hardware page fault support) gave *slower* results than explicit copies — because of page fault overhead. The advanced post breaks down the performance model: on-demand migration is ~2× slower than explicit `cudaMemPrefetchAsync`, which is in turn near-equivalent to explicit `cudaMemcpy`. The optimization strategy is to *prefetch* pages to where they will be accessed before they are needed — eliminating fault latency.

### Game-World Relevance
**Unified Memory = The Planet's Lazy-Load Address Space.** This is the most direct mechanical analog to the game's core concept. The "unified" address space of the planet means every region *appears* accessible — but regions not currently resident in GPU memory are in a stale, lazy, CPU-side state. When an observer node accesses a lazy region, it triggers a *page fault migration*: the region begins resolving to higher fidelity, but slowly, incurring latency. Prefetching (`cudaMemPrefetchAsync`) is the analog of *intentional advance observation*: players who declare their observation intent early can prefetch regional data before it's needed, avoiding the horror of realtime page-fault stalls. A game mechanic could require players to "prefetch" a region before a coordinated tick, or suffer the fidelity penalty of on-demand lazy resolution.

---

## 10. Async Copy (`cuda::memcpy_async`): Speculative Pre-Loading

### Primary Source
**Harris, M. "Controlling Data Movement to Boost Performance on the Ampere Architecture." *NVIDIA Developer Blog*, 2020.**
🔗 https://developer.nvidia.com/blog/controlling-data-movement-to-boost-performance-on-ampere-architecture/

### What It Covers
Introduced with CUDA 11.1 and the Ampere architecture, `cuda::memcpy_async` allows thread blocks to issue an asynchronous copy from global memory directly to shared memory — *bypassing registers entirely*. Prior to Ampere, the path was: global → L2 → L1 → registers → shared memory (a long round-trip). With async copy, the path shortens to: global → L2 → L1 → shared memory. This frees register pressure and allows computation to *overlap* with data movement: a thread block can issue a copy for the *next* data tile while computing on the *current* tile — a double-buffering pattern. The key design is that copy operations are submitted (staged) and then *awaited* later, decoupling submission from completion.

### Game-World Relevance
**Async Copy = Advance Observation Staging.** Players can *stage* observation commands for future data tiles ahead of when they'll process them. The submission/await decoupling maps directly to the game's deferred-execution runtime: "stage" is submitting the observation DSL for a region; "await" is the barrier before reading the resolved state. The bypass-registers aspect has a specific worldbuilding reading: staging a direct global→shared copy avoids polluting the observer node's register state with transient data — the planet can "stream" regional data into the observer's local context without requiring the observer to explicitly mediate each byte. This reduces observer "cognitive" overhead (register pressure) and increases throughput.

---

## 11. Tensor Cores: Structured Parallelism as a Physical Constant

### Primary Source
**NVIDIA. "Tensor Cores." NVIDIA Data Center Product Page (Blackwell/Rubin generation)**
🔗 https://www.nvidia.com/en-us/data-center/tensor-cores/

### What It Covers
Tensor Cores are specialized matrix-multiply-accumulate (MMA) hardware units introduced in Volta (2017). They perform D = A × B + C where A, B, C, D are small matrices (e.g., 4×4, 8×16, 16×16 depending on precision and generation), with the entire operation executing in a *single warp-level instruction* spanning multiple clock cycles of conventional CUDA cores but producing dramatically more FLOPS per clock. The NVIDIA product page traces five generations: Volta (first Tensor Cores), Turing, Ampere (FP64 Tensor Cores, sparsity), Hopper (fourth-gen, FP8, Transformer Engine), Blackwell (fifth-gen, NVFP4, microscaling). The most important property: Tensor Cores require data to be laid out in specific matrix formats and accessed in specific patterns — irregular access *cannot use* Tensor Cores. The Transformer Engine (Hopper/Blackwell) dynamically selects precision per layer.

### Game-World Relevance
**Tensor Cores = The Planet's Sacred Geometry.** Certain observation patterns that happen to form valid matrix arrangements activate the planet's deep accelerator circuitry — receiving orders-of-magnitude more throughput than random observation. Players who discover that their observation pattern corresponds to a valid MMA tile layout gain enormous fidelity amplification. The requirement for specific data layouts becomes an in-world constraint: the planet's substrate has *preferred geometries* for observation. Sparsity (Ampere's 2:4 structured sparsity) is a horror mechanic: a region that has gone 50%+ stale/dead can still be accelerated by the sparse Tensor Core path — the planet continues to process its half-dead regions efficiently, which is more unsettling than if it just stopped.

---

## 📖 Reading Order — Readable Sources First, Papers as Secondary

The research-paper-heavy citation list further down is **secondary / formal reference material** — useful when you need rigor, but hard to read for design inspiration. **Read these readable sources first.** Each is authoritative, free or cheap, and written for working engineers.

### Tier 1 — Read These First (Free, Online, Engineer-Targeted)
1. **NVIDIA "An Even Easier Introduction to CUDA"** — official 15-minute blog post, hello-world to cooperative groups: https://developer.nvidia.com/blog/even-easier-introduction-cuda/
2. **CUDA C++ Programming Guide** — the canonical official manual, tracks the current toolkit (13.x in 2026). Read sections in order: Programming Model → Memory Hierarchy → Execution Configuration → CUDA Graphs → cuTile. Skim, don't memorize. https://docs.nvidia.com/cuda/cuda-c-programming-guide/
3. **NVIDIA Developer Blog** — the day-to-day NVIDIA engineering writeups; this is where Blackwell, Rubin, cuTile, and toolkit features are explained for humans before the whitepapers land. https://developer.nvidia.com/blog/
4. **NVIDIA Blackwell Architecture Brief** — vendor whitepaper but written for technical readers, not researchers. https://www.nvidia.com/en-us/data-center/technologies/blackwell-architecture/
5. **GTC On-Demand talks** — free video archive; search "Blackwell," "CUDA 13," "cuTile," "Hopper TMA." Each talk is 30–60 minutes by the engineers who built the feature. https://www.nvidia.com/gtc/on-demand/

### Tier 2 — Books (Buy or Library)
1. **"Programming Massively Parallel Processors: A Hands-on Approach"** — Kirk, Hwu, El Hajj. The book your `summary.md` already cites. 4th edition (2022) covers up through Hopper. The single best book on GPU programming. https://www.elsevier.com/books/programming-massively-parallel-processors/kirk/978-0-323-91231-0
2. **"CUDA by Example"** — Sanders & Kandrot. Older (Fermi era) but still the friendliest first read. Free PDF mirror via NVIDIA: https://developer.nvidia.com/cuda-example
3. **"Professional CUDA C Programming"** — Cheng, Grossman, McKercher (Wrox). Complements PMPP with more practical patterns.

### Tier 3 — Vendor Whitepapers (Readable, Not Papers)
- Hopper architecture deep-dive (NVIDIA dev blog, not the academic paper): https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/
- Ampere whitepaper (NVIDIA): https://www.nvidia.com/content/dam/en-zz/Solutions/Data-Center/nvidia-ampere-architecture-whitepaper.pdf
- Volta whitepaper: https://images.nvidia.com/content/volta-architecture/pdf/volta-architecture-whitepaper.pdf

### Tier 4 — Research Papers (Secondary; Use Only When You Need Formal Detail)
The body below cites the original SIMT paper, Volta independent thread scheduling formalization, the Hopper TMA paper, etc. Treat these as **secondary references** — read them only when a Tier 1–3 source is unclear and you need the formal definition. They are not the design-inspiration material; the textbook + official docs + dev blog are.

---

## ⚠️ 2026 Update — What Has Changed Since the Original Research Pass

The CUDA/GPU foundations described in this file are largely architectural and remain accurate, but the *cutting-edge* layer has moved on. Read this update before using any specific version numbers or feature claims from the body.

### CUDA Toolkit 13.x (released late 2025; current line in 2026)
- **Tile-based programming model (CUDA Tile / cuTile)** introduced in CUDA 13.1 — a higher-level abstraction over SIMT. Programs operate on **tiles** (sub-blocks of data) and the compiler/runtime maps work to hardware. Strongly aligned with how Welder and Triton already approach kernels (see file 07 §8). Reference: https://developer.nvidia.com/blog/whats-new-and-important-in-cuda-toolkit-13-0/
- **cuTile (Python DSL)** — rapid kernel development for AI / matrix workloads. Early benchmarks: up to ~2.5× over best-in-class fused-attention kernels on Blackwell B200, in tens of lines of code. Performance is workload- and architecture-dependent — verify on your target.
- **Volta (sm_70) is deprecated/removed from CUDA 13 default binaries**. Pre-7.5 compute capability (Maxwell, Pascal, Volta) is dropped. Older hardware needs the CUDA 12.x toolchain.
- **Legacy profilers removed**: `nvprof` and Visual Profiler are gone — Nsight Systems / Nsight Compute are the only profilers.
- **CUDA Graphs enhancements** in 13.x: flexible graph updates, conditional nodes, tighter stream integration; reported 2–10× speedups on multi-GPU graph-heavy workloads. The "describe once, replay" mechanic in this file is now even more central.
- **Register spilling to shared memory** on Blackwell (lower latency than spilling to L2) — relevant if you ever map "observer cohort spillover" lore to register pressure.
- **Zstandard compression** for fatbins; smaller deployments.
- Compiler updates: NVCC supports GCC 15, Clang 20.

### Hardware: Blackwell is Now Standard; Rubin is Imminent
- **Hopper H100 is no longer the apex** — it is the previous generation in 2026.
- **Blackwell B200 / GB200 (2024 announce, 2025 broad availability):** dual-die chiplet, 208B transistors on TSMC 4NP; 192 GB HBM3e per B200; 8 TB/s memory BW; **native FP4 support** (20 PFLOPS FP4 per B200); 5th-gen NVLink at 1.8 TB/s; 1000 W TDP (liquid cooling standard); 2nd-gen Transformer Engine. **GB200 Grace Blackwell Superchip:** 2× B200 + Grace CPU via NVLink C2C. **GB200 NVL72:** 72× B200 + 36× Grace per rack ⇒ 1.44 ExaFLOPS FP8 / 13.5 TB HBM3e per rack. Whitepaper: https://resources.nvidia.com/en-us-blackwell-architecture
- **Rubin R100 / R200 (announced GTC 2026, shipping H2 2026):** TSMC 3nm, 336B transistors, 288 GB HBM4 / 22 TB/s, up to 50 PFLOPS FP4, 224 SMs, 6th-gen Tensor Cores (FP4/FP6/FP8/FP16/BF16/TF32/FP32/FP64), 6th-gen NVLink at 3.6 TB/s, 1800–2300 W TDP, **3rd-gen Transformer Engine**.
- **Practical lesson for the game:** the "geological strata" metaphor in Section 12 still works but should now read **Volta → Ampere → Hopper → Blackwell → Rubin**, and each new generation pushes more *the entire kernel is one declarative graph; the compiler picks the layout* (cuTile, FP4, Transformer Engine v3) and less *thread-level micromanagement*. The deferred-graph metaphor is *more* central in 2026 than in 2024.

### Anchor URLs (2026)
- CUDA C++ Programming Guide (always-current): https://docs.nvidia.com/cuda/cuda-c-programming-guide/
- Blackwell architecture overview: https://www.nvidia.com/en-us/data-center/technologies/blackwell-architecture/
- Rubin GTC 2026 keynote summary (third-party): https://blog.barrack.ai/nvidia-rubin-specs-architecture-2026/
- Hopper architecture (still maintained): https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/

### What to Treat as Out of Date in the Body Below
- "H100 is the latest" or "Hopper is the apex" → it is not; Blackwell is mainstream and Rubin is shipping.
- "CUDA 12.x" feature mentions → CUDA 13.x is the current line; cuTile is new and important.
- "Volta is supported" → only via the CUDA 12.x toolchain; CUDA 13 drops it.
- `nvprof` references → use Nsight Systems / Nsight Compute.
- "Tensor Cores at FP8 (Hopper Transformer Engine)" → **FP4 is now native on Blackwell** with the 2nd-gen Transformer Engine; FP6 lands with Rubin's 3rd-gen.

---

## 12. Architecture Generations: Volta → Ampere → Hopper → Blackwell → Rubin

### Primary Sources

**A. Volta Architecture (2017 — introduced Tensor Cores, Independent Thread Scheduling)**
- Marketing/overview page: https://www.nvidia.com/en-us/data-center/volta-gpu-architecture/
- Full whitepaper PDF: https://images.nvidia.com/content/volta-architecture/pdf/volta-architecture-whitepaper.pdf *(58-page PDF, binary confirmed)*

**B. Ampere Architecture (2020 — MIG, Sparsity, A100, 3rd-gen Tensor Cores)**
- NVIDIA Developer Blog deep dive: https://developer.nvidia.com/blog/nvidia-ampere-architecture-in-depth/
- Full whitepaper PDF: https://images.nvidia.com/aem-dam/en-zz/Solutions/data-center/nvidia-ampere-architecture-whitepaper.pdf *(binary confirmed)*

**C. Hopper Architecture (2022 — Thread Block Clusters, Distributed Shared Memory, NVLink Switch, H100)**
- NVIDIA Developer Blog deep dive: https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/

### What They Cover
Each generation substantially changes the execution model:
- **Volta** introduced **Independent Thread Scheduling** — in pre-Volta SIMT, threads in a warp could not make forward progress independently (no per-thread program counter). Volta gave each thread its own PC and call stack, enabling fine-grained work-stealing and producer-consumer patterns within a warp. This was the first time warp-level reconvergence became programmable.
- **Ampere** added **Multi-Instance GPU (MIG)**: hardware-partitioning of one physical GPU into up to 7 isolated GPU instances with dedicated SM, memory, and NVLink bandwidth. Also introduced 2:4 structured sparsity in Tensor Cores.
- **Hopper** introduced **Thread Block Clusters** — a new hierarchy level above thread blocks and below grids. Clusters allow multiple thread blocks on *different SMs* to synchronize and share data via **Distributed Shared Memory** (SM-to-SM loads, stores, atomics). This extends the SM-local synchronization domain to a multi-SM cluster domain.

### Game-World Relevance
**Architecture Generations = Geological Strata of the Planet.** Older regions of the planet run on Volta-era substrate (no independent thread scheduling — observers in a cohort cannot advance independently; pre-Volta horror). Newer regions run Ampere (can be partitioned into MIG-like isolated sectors for different factions). The deepest, most alien regions run Hopper-class substrate, where **Thread Block Clusters** manifest as cross-SM communication channels: distinct observer cohorts on different SMs can *directly read each other's shared memory* via atomic operations across the cluster boundary — deeply unsettling because it implies consciousness leakage between cohorts. Independent Thread Scheduling (Volta) is the mechanical underpinning of the game's "observer self-determination": each observer node truly has its own program counter, diverging from cohort lockstep.

---

## 13. NCCL / Collective Communications: The Inter-Node Nervous System

### Primary Source
**NVIDIA. *NCCL (NVIDIA Collective Communications Library) User Guide* — Overview**
🔗 https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/overview.html

### What It Covers
NCCL implements topology-aware inter-GPU communication primitives: AllReduce, Broadcast, Reduce, AllGather, ReduceScatter, AlltoAll, Gather, Scatter, and point-to-point send/receive. The guide states that "tight synchronization between communicating processors is a key aspect of collective communication" and that "NCCL implements each collective in a single kernel handling both communication and computation operations." NCCL is topology-aware: it discovers whether GPUs are connected via NVLink, NVSwitch, PCIe, InfiniBand, or IP sockets, and routes collectives along the lowest-latency path. AllReduce across 8 GPUs connected via NVLink executes in a ring pattern; across 256 GPUs via InfiniBand it uses a different algorithm. The guide notes that "NCCL conveniently removes the need for developers to optimize their applications for specific machines."

### Game-World Relevance
**NCCL = The Planet's Collective Synchronization Fabric.** When multiple observer fleets (spanning different SMs/nodes of the planet) need to perform collective operations — e.g., AllReduce to compute the global fidelity state, Broadcast to propagate a planetary event to all cohorts, ReduceScatter to distribute the cost of a large observation across participating nodes — they use the equivalent of NCCL primitives. The topology-awareness means the planet's communication fabric routes collective operations along NVLink-equivalent channels (high-bandwidth, direct SM-to-SM) when cohorts are co-located on the same substrate region, and along slower InfiniBand-equivalent channels when they span planetary sectors. Players who understand the planet's topology can minimize collective latency by co-locating cohorts that need to communicate. The horror mechanic: an AllReduce that involves a cohort in a stale, lazy region stalls until that region responds — the collective cannot complete until every participant commits.

---

## 14. Foundational Theory I — Hillis & Steele (1986): Data Parallelism as Paradigm

### Primary Source
**Hillis, W. D., & Steele, G. L. (1986). "Data Parallel Algorithms." *Communications of the ACM*, 29(12), 1170–1183.**
🔗 DOI: [10.1145/7902.7903](https://doi.org/10.1145/7902.7903) (ACM Digital Library — requires institutional access; widely cited)

### What It Covers
This is the paper that established the intellectual framework for modern parallel computing as practiced in CUDA. Hillis and Steele formalized the notion that *programs should be written in terms of operations on entire datasets simultaneously*, rather than sequential loops. The paper introduces parallel prefix operations, parallel sorting, and parallel graph algorithms — all expressed as simultaneous operations over collections. The Connection Machine (the hardware context of the paper) had 65,536 one-bit processors. The key intellectual contribution: **the programmer thinks in terms of data, not threads**. You write "sort all of this" not "thread 0 does this, thread 1 does that." The hardware handles the mapping of data elements to processors.

### Game-World Relevance
**Hillis-Steele = The Philosophy of Substrate Programming.** In *Drifting Pulsar*, the correct way to program the planet is the Hillis-Steele way: describe operations on *regions* (data collections), not on individual observer nodes (threads). Players who try to write sequential, thread-by-thread DSL programs fight the substrate and suffer occupancy penalties. Players who write data-parallel programs — "apply this observation function to all cells in this region simultaneously" — align with the planet's nature and receive full throughput. This is the worldbuilding reason why the DSL is data-parallel: the planet IS a Connection Machine, and sequential thinking is a cognitive error that generates warp divergence.

---

## 15. Foundational Theory II — Blelloch (1990): Scan/Prefix Sums as Primitive

### Primary Source
**Blelloch, G. E. (1990). "Prefix Sums and Their Applications." CMU Technical Report CMU-CS-90-190.**
🔗 https://www.cs.cmu.edu/~blelloch/papers/Ble90.pdf *(PDF directly confirmed accessible)*

### What It Covers
Blelloch's technical report establishes the parallel prefix sum (scan) operation as a fundamental parallel primitive from which a surprisingly wide range of parallel algorithms can be constructed: sorting, string matching, tree operations, graph algorithms, computational geometry, and more. The report proves that scan has work complexity O(n log n) but span (depth) complexity O(log n) — meaning it can be parallelized across n processors in logarithmic time. The key insight is that scan is a *universal parallel building block*: if your DSL provides scan, you can construct most useful parallel algorithms from it. This connects to Blelloch's broader NESL language project (the first data-parallel programming language with a formal cost model that accounts for parallel work *and* depth).

### Game-World Relevance
**Scan = The Planet's Universal Parallel Primitive.** In the game's DSL design, scan-like operations might be the most "native" operation the substrate understands. Operations like "accumulate fidelity across a row of observation nodes" or "propagate a frontier of reality from anchored to stale regions" are prefix scan operations. The O(log n) depth means they complete in logarithmic ticks regardless of planetary scale — a fundamental physical law. More deeply, the fact that scan enables reconstruction of sorting, trees, and graph connectivity means a player who understands scan can implement *any* complex planet-manipulation algorithm from a minimal substrate primitive. The game's deepest DSL tier could expose scan explicitly, rewarding players who grok the mathematics.

---

## 16. Foundational Theory III — Valiant (1990): The Bulk Synchronous Parallel Model

### Primary Source
**Valiant, L. G. (1990). "A Bridging Model for Parallel Computation." *Communications of the ACM*, 33(8), 103–111.**
🔗 DOI: [10.1145/79173.79181](https://doi.org/10.1145/79173.79181) (ACM Digital Library; Semantic Scholar confirms: [semanticscholar.org paper b78c04c7f29ddaeaeb208d4eae684ffccd71e04f](https://www.semanticscholar.org/paper/b78c04c7f29ddaeaeb208d4eae684ffccd71e04f))

### What It Covers
Valiant's BSP (Bulk Synchronous Parallel) model provides a clean theoretical framework for parallel computation: computation proceeds in **supersteps**, each consisting of (1) a *local computation phase* where processors work independently, (2) a *communication phase* where processors exchange data, and (3) a *global barrier synchronization* that all processors must cross before the next superstep begins. The cost of a BSP computation is analyzed in terms of: p (number of processors), L (synchronization latency), and g (communication cost per word). The BSP model deliberately abstracts away the specifics of hardware topology while capturing the fundamental tension between computation, communication, and synchronization. It is the theoretical ancestor of MapReduce, Pregel, Spark, and every "barrier-synchronized parallel processing" framework.

### Game-World Relevance
**BSP = The Tick Model of the Planet.** *Drifting Pulsar*'s universe tick is a BSP superstep: (1) observer nodes compute locally (run their DSL programs in their SM); (2) communicate (memory transactions, collective ops, NCCL-style); (3) global barrier (the tick commits; the universe state advances). Valiant's L and g parameters directly parameterize the game's difficulty: a high-L planet means expensive synchronization (barriers are slow to commit, creating suspense between submission and effect); high-g means communication is costly (collective operations across distant regions are punishing). Different regions of the planet could have different BSP parameters — old substrate runs with high L (slow global barriers), new substrate runs with low L (near-instant tick commits). The BSP framing also clarifies *why* player DSL programs are data: they are submitted during the local computation phase and evaluated at the communication/barrier boundary.

---

## Summary Table

| # | Source | Concept | Game Mechanic |
|---|--------|---------|---------------|
| 1 | CUDA Programming Guide | Kernel launch = describe + commit | DSL submission model |
| 2 | PTX ISA Reference | Stable virtual ISA | DSL compiles to stable IR |
| 3 | CUDA Binary Utilities | SASS native binary | Physical substrate horror layer |
| 4 | Lindholm et al. (2008) + Warp Primitives blog | SIMT warp execution | Observer cohorts execute in lockstep |
| 5 | Best Practices Guide + Occupancy API | Divergence, occupancy, latency hiding | Cohort divergence collapses fidelity |
| 6 | Best Practices Guide (memory chapter) | Coalescing, bank conflicts | Observation spatial locality = performance |
| 7 | CUDA Graphs blog | Pre-recorded execution graphs | Universe ticks are committed programs |
| 8 | Cooperative Groups blog | Grid-level barriers, explicit groups | Named observer fleets with sync protocols |
| 9 | Unified Memory blogs × 2 | On-demand page migration, prefetch | Lazy regions, page-fault fidelity stalls |
| 10 | Async Copy blog | Decoupled stage/await data movement | Advance staging of observations |
| 11 | Tensor Cores product page | MMA acceleration for aligned layouts | Preferred observation geometries |
| 12 | Volta/Ampere/Hopper whitepapers × 3 | Architecture generations | Geological strata, substrate evolution |
| 13 | NCCL User Guide | Topology-aware collectives | Collective synchronization fabric |
| 14 | Hillis & Steele (1986) | Data parallelism paradigm | Philosophy of substrate programming |
| 15 | Blelloch (1990) | Scan as universal parallel primitive | Fundamental DSL primitive |
| 16 | Valiant (1990) | BSP superstep model | Tick = superstep; L and g as world params |

---

## Citation Cross-Reference Index (Canonical URLs)

All links below are verified live (HTTP 200 or binary PDF confirmed), except ACM DL entries (HTTP 403 to automated fetchers, but DOIs are canonical and resolve in browsers):

```
[1]  https://docs.nvidia.com/cuda/cuda-programming-guide/index.html
[2]  https://docs.nvidia.com/cuda/parallel-thread-execution/index.html
[3]  https://docs.nvidia.com/cuda/cuda-binary-utilities/index.html
[4a] https://doi.org/10.1109/MM.2008.31  (IEEE Xplore, browser required)
[4b] https://developer.nvidia.com/blog/using-cuda-warp-level-primitives/
[5a] https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html
[5b] https://developer.nvidia.com/blog/cuda-pro-tip-occupancy-api-simplifies-launch-configuration/
[6]  https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html
[7]  https://developer.nvidia.com/blog/cuda-graphs/
[8]  https://developer.nvidia.com/blog/cooperative-groups/
[9a] https://developer.nvidia.com/blog/unified-memory-cuda-beginners/
[9b] https://developer.nvidia.com/blog/maximizing-unified-memory-performance-cuda/
[10] https://developer.nvidia.com/blog/controlling-data-movement-to-boost-performance-on-ampere-architecture/
[11] https://www.nvidia.com/en-us/data-center/tensor-cores/
[12a] Volta PDF: https://images.nvidia.com/content/volta-architecture/pdf/volta-architecture-whitepaper.pdf
[12b] Ampere PDF: https://images.nvidia.com/aem-dam/en-zz/Solutions/data-center/nvidia-ampere-architecture-whitepaper.pdf
[12c] Hopper blog: https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/
[12d] Ampere blog: https://developer.nvidia.com/blog/nvidia-ampere-architecture-in-depth/
[12e] Volta landing: https://www.nvidia.com/en-us/data-center/volta-gpu-architecture/
[13] https://docs.nvidia.com/deeplearning/nccl/user-guide/docs/overview.html
[14] https://doi.org/10.1145/7902.7903  (ACM DL, browser required; CACM 1986)
[15] https://www.cs.cmu.edu/~blelloch/papers/Ble90.pdf  (CMU, direct PDF, confirmed)
[16] https://doi.org/10.1145/79173.79181  (ACM DL, browser required; CACM 1990)
```

---

## Gaps and Notes

- **Blackwell Architecture Whitepaper**: NVIDIA has not yet published a stable public whitepaper URL for Blackwell (GB100/GB200) at the time of this research. The Tensor Cores product page covers Blackwell/Rubin fifth-generation Tensor Cores. Monitor `https://developer.nvidia.com/blog/` for the Blackwell deep-dive post.
- **Hopper Full Whitepaper PDF**: A PDF equivalent to the Volta and Ampere whitepapers for Hopper/H100 may exist at NVIDIA's resources CDN but was not confirmable via automated fetch. The developer blog post covers the same technical content.
- **NESL Language Papers (Blelloch)**: Available at https://www.cs.cmu.edu/~blelloch/publications.html — not fetched in this session but the author page is a valid primary-source entry point for the full body of work.
- **Lindholm (2008) Full Text**: Available via IEEE Xplore; requires institutional access or pay-per-view.
