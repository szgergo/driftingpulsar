# Drifting Pulsar — Lazy / Graph Execution Frameworks

---

## 📖 Reading Order — Readable Sources First, Papers as Secondary

The lazy-graph topic has excellent **official documentation** for every framework. The Naiad/Dryad/Spark academic papers are dense and historical — useful for *why* but rarely for *how*. Read official docs first.

### Tier 1 — Read These First (Free, Online, Framework-Authored)
1. **JAX Autodidax** — JAX's own from-scratch tutorial showing how lazy tracing, jaxprs, and transforms work. **The single best document in this entire research corpus** for understanding "describe-then-execute." https://jax.readthedocs.io/en/latest/autodidax.html
2. **JAX Official Docs** — quickstart through advanced. https://jax.readthedocs.io/en/latest/
3. **PyTorch `torch.compile` Guide** — the modern API, not TorchScript. https://pytorch.org/docs/stable/torch.compiler.html
4. **MLX Docs** — already covered in file 04's reading order; lazy-by-default is exactly this topic.
5. **Apache Spark RDD Programming Guide** — the official guide, not the paper. The lazy-lineage model is explained better here than in the academic paper. https://spark.apache.org/docs/latest/rdd-programming-guide.html

### Tier 2 — Engineer Blogs (Free, Online)
1. **PyTorch Dev Discussions / Blog** — design rationale for `torch.compile`, Dynamo, Inductor. https://pytorch.org/blog/
2. **Google AI / DeepMind blog on JAX/XLA** — https://ai.googleblog.com/ (search "JAX")
3. **NVIDIA Dev Blog on cuTile and CUDA Graphs** — the convergence between vendor CUDA and tile DSLs. https://developer.nvidia.com/blog/whats-new-and-important-in-cuda-toolkit-13-0/
4. **tinygrad README and source** — George Hotz's tinygrad is intentionally *small enough to read end-to-end*. Reading the source is the fastest way to internalize a complete lazy-graph engine. https://github.com/tinygrad/tinygrad

### Tier 3 — Books (Buy or Library)
1. **"Deep Learning with PyTorch"** — Stevens, Antiga, Viehmann. Practical and current.
2. **"Designing Data-Intensive Applications"** — Martin Kleppmann. Chapter on dataflow, batch processing, and stream processing covers Spark/Naiad-style systems for engineers, not researchers. https://dataintensive.net/

### Tier 4 — Talks (Free Video)
- **PyTorch Conference talks** — torch.compile internals, Dynamo design. https://www.youtube.com/@PyTorch
- **JAX talks at NeurIPS / SciPy** — search YouTube for "JAX overview"
- **GTC talks on cuTile and CUDA Graphs** — https://www.nvidia.com/gtc/on-demand/

### Tier 5 — Research Papers (Secondary; Useful for History, Not Design)
The body below cites the Naiad timely-dataflow paper, Dryad, the Spark RDD paper, the LazyTensor paper, Welder, Triton, and TVM papers. These are **secondary references**. Read them when:
- You want the historical "why was this designed this way" rationale, or
- You're writing a paper of your own and need a citation, or
- The framework's official docs leave a specific design choice unexplained.

For *building things*, the official docs and tinygrad source are sufficient.

---

## ⚠️ 2026 Update — What Has Changed Since the Original Research Pass

The conceptual claims in this file (lazy graph as unifying paradigm, JAX/XLA/PyTorch/MLX as instances) remain correct. Several version numbers, ecosystem positions, and one major hardware-substrate fact have moved.

### PyTorch
- **Current stable: PyTorch 2.11** (released March 2026). `torch.compile` is fully core; **TorchScript is legacy** (not removed, but not where new work goes).
- Volta GPU support **removed from CUDA 12.8 / CUDA 13 binaries**; older hardware needs CUDA 12.x builds or build-from-source.
- AMD ROCm and Apple Silicon backends for `torch.compile` are now first-class in 2.11; Apple Silicon path increasingly delegates to MLX-style kernels under the hood.
- Reference: https://github.com/pytorch/pytorch/releases — the canonical, version-tracking release feed.

### JAX
- JAX **is not deprecated** and continues to grow, particularly at Google DeepMind and in scientific-ML / large-scale training. It remains the dominant TPU framework. The agntdev 2026 framework comparison ranks JAX still strong for advanced research and large-mesh training, with `torch.compile` having narrowed the gap for most production cases. Reference: https://agntdev.com/deep-learning-frameworks-2026-pytorch-jax-comparison/
- JAX repo split: JAX is now an OpenXLA-aligned project; the underlying compiler is OpenXLA (formerly Google-internal XLA). The doc URLs in this file are still canonical.

### TensorFlow
- TensorFlow is **not formally deprecated** but research mindshare has clearly migrated to JAX (inside Google) and PyTorch (everywhere else). For *new* projects in 2026, neither this research nor industry consensus recommends TensorFlow. TF Serving, TFLite, TF.js remain in production at large enterprises but are maintenance-track.

### MLX
- MLX is now the **default local-LLM runtime on Apple Silicon** (Ollama, LM Studio backends) — see the 2026 update in `04-apple-mlx.md` for full details.
- **Apple M5 (March 2026)** with Neural Accelerators embedded in GPU cores has changed the substrate MLX runs on. Lazy-by-default + unified memory now spans CPU + GPU + per-core Neural Accelerators uniformly.
- `pip install mlx-lm` is the canonical LLM-on-MLX install path.

### CUDA / Compiler Layer
- **CUDA 13.x (late 2025 → 2026)** introduces **CUDA Tile / cuTile** — a tile-based programming model that aligns CUDA's mainstream design with Triton/Welder's tile-graph approach. This is a *direct convergence event* for everything in §8 of this file: the gap between "high-level fused-kernel DSLs" and "vendor CUDA" has narrowed dramatically in 2026. cuTile (Python DSL) reportedly hits ~2.5× over best-in-class kernels on Blackwell B200. Reference: https://developer.nvidia.com/blog/whats-new-and-important-in-cuda-toolkit-13-0/
- See the 2026 update in `03-gpu-cuda-foundations.md` for the broader CUDA-13 / Blackwell / Rubin substrate context.

### Triton
- Triton has fully merged into the PyTorch ecosystem as the kernel layer for `torch.compile` / TorchInductor on NVIDIA. Now the dominant fused-kernel DSL for ML in production.

### Foundational Distributed Dataflow Papers
- Dryad, Naiad, Spark RDD: **unchanged.** These are foundational; their relevance is permanent. No 2026 update needed.

### What to Treat as Out of Date in the Body Below
- "PyTorch 2.0 announcement" framings — the announcement is correct, but in 2026 reach for the latest 2.11 release notes for current behavior.
- Any URL with `pytorch.org/docs/2.1/` → these still resolve, but `pytorch.org/docs/stable/` always resolves to the current line (2.11 in 2026).
- "TorchScript" mentions → it works, but **`torch.compile` is the recommended path for any new code**; TorchScript is legacy.
- "Tile-based programming exists only in Triton/Welder" → CUDA itself now has cuTile; the design space has converged.
- M-series chip mentions in the MLX section → see file 04 for the M5/Neural Accelerators substrate update.

---


The unifying metaphor for the planet-as-runtime: *describe the universe, never run it until observed.* This file collects the canonical primary sources for every modern ML framework that implements deferred / graph-based execution, plus the foundational distributed dataflow papers that established the model.

---

## Part 1 — JAX

JAX's design — Python as a surface description language, tracing as world-capture, XLA as deferred execution — is the closest real-world analogue to the game's core mechanic.

### 1.1 JAX JIT Compilation & Tracing

**URL:** https://jax.readthedocs.io/en/latest/jit-compilation.html

JAX never executes Python eagerly inside `jit`. It wraps every argument in an abstract **Tracer** that records operations symbolically, building a pure functional expression graph (a `jaxpr`) before XLA compilation. Side-effects in Python (list appends, prints) are silently dropped — JAX captures only what the computation *structurally is*. **Game mapping:** the "event horizon" mechanic — the universe records only the clean topology of data dependencies; observer side-effects are artifacts, not part of the graph.

### 1.2 Key Concepts: Static vs. Traced Values

**URL:** https://jax.readthedocs.io/en/latest/key-concepts.html

The fundamental duality: **static values** resolved at trace time and burned into program shape, vs. **traced values** as symbolic placeholders resolved only at execution. `jit`, `vmap`, and `grad` are all *interpreters* over the same tracer machinery. **Game mapping:** physical constants "compiled into" the world vs. quantum-undetermined values awaiting `realize()`.

### 1.3 Jaxpr — JAX's Internal IR

**URL:** https://jax.readthedocs.io/en/latest/jaxpr.html

JAX's IR is a **first-order, purely functional, statically typed expression language in algebraic normal form**: `lambda <inputs>. let <equations> in <outputs>`, no mutation, no free variables. Every JAX transformation reifies Python into a jaxpr, then interprets that jaxpr under different semantics. **Game mapping:** a jaxpr is a *pending universe* — a frozen, immutable declaration awaiting `mark_step()` collapse into reality.

### 1.4 Autodidax — Implementing JAX from Scratch

**URL:** https://jax.readthedocs.io/en/latest/autodidax.html

The most valuable single tutorial in this list for game design. Builds a **stack of interpreters** — standard evaluation, JVP, vmap — all operating on the same primitive-dispatch machinery. Insight: transformations are not rewrites but *re-interpretations*. **Game mapping:** different "physical laws" in different sectors of the world are literally different interpreters over the same deferred computation graph.

### 1.5 Automatic Differentiation (`grad`)

**URL:** https://jax.readthedocs.io/en/latest/automatic-differentiation.html

`jax.grad` is a function-to-function transformation working entirely at the symbolic level *before* any number is computed. By tracing the forward pass and constructing its derivative as a new jaxpr, JAX differentiates to arbitrary order by stacking transforms. **Game mapping:** global optimization passes that read the entire pending graph before committing physical resources.

### 1.6 Automatic Vectorization (`vmap`)

**URL:** https://jax.readthedocs.io/en/latest/automatic-vectorization.html

`vmap` traces a function and **automatically lifts every operation to a batched version** without rewriting. The deep insight: a computation written for one element is structurally valid for a fleet of elements, and the compiler discovers this from the graph alone. **Game mapping:** when a "computation node" replicates across a fleet, the graph-level batching rule fires automatically.

### 1.7 Sharding & Automatic Parallelization

- **URL:** https://jax.readthedocs.io/en/latest/parallel.html
- **Multi-host:** https://jax.readthedocs.io/en/latest/multi_process.html

JAX expresses three modes — automatic, explicit, manual — over the same `jax.Array`. Programmer writes for one giant unified machine; compiler partitions across a physical mesh. **Game mapping:** "plasma-distributed materialization" — runtime distributes the pending graph across mesh nodes; player observes a unified result.

### 1.8 JAX Original Paper — Frostig, Johnson, Leary (SysML 2018)

**URL:** https://research.google/pubs/compiling-machine-learning-programs-via-high-level-tracing/

The founding paper. Python + NumPy as a *tracing surface language*: interpreter runs Python eagerly to capture an XLA HLO graph, hands it to XLA for global optimization. Key choice: full Python expressivity *for control flow at trace time*; pure linear algebra *for data flow at run time*. **Game mapping:** the world's "description language" is rich and Turing-complete; the "physical execution layer" only sees the immutable graph tracing produced.

### 1.9 GSPMD — Auto-Parallelization (Xu, Lee, et al.)

**arXiv:** https://arxiv.org/abs/2105.04663

Compiler-based auto-parallelization on XLA. Users annotate a single-device program with sharding hints; GSPMD's compiler infers shardings for *every operator* via propagation rules. Achieved 50–62% compute utilization on 2048 TPU v3 cores for trillion-parameter models. **Game mapping:** archetype of "annotate intent at the boundary; runtime resolves the interior."

---

## Part 2 — XLA (Accelerated Linear Algebra)

The actual deferred-execution compiler that JAX and TensorFlow flow through. Understanding XLA = understanding the machinery of "reality commit."

### 2.1 XLA Overview

**URL:** https://openxla.org/xla

Whole-program optimizing compiler for ML. Takes graphs in HLO (or portable StableHLO), runs dozens of optimization passes — constant folding, algebraic simplification, operation fusion, layout optimization, rematerialization — and emits target-specific machine code. **Game mapping:** the "physics compiler" — receives the declared universe-state, runs global passes, emits the minimal physical kernel that materializes it.

### 2.2 XLA Architecture Deep-Dive

**URL:** https://openxla.org/xla/architecture

Two-level IR: **HLO IR** (high-level, op-centric) → **LHO/Thunk IR** (low-level, buffer-addressable). Pipeline: layout assignment → fusion → buffer assignment → codegen. The **fusion pass** identifies HLO clusters whose dependencies permit merging into a single kernel, eliminating intermediate materialization. **Game mapping:** "reality materialization" is multi-staged — semantic optimization first (HLO), then memory-layout (buffer assignment), before any physical execution.

### 2.3 HLO Operation Semantics

**URL:** https://openxla.org/xla/operation_semantics

Complete formal specification of all HLO operations — the instruction set of the deferred-execution layer. Each op defined by mathematical semantics, type signature, broadcasting rules, hardware-independent. **Game mapping:** the *physics law codex* — complete enumeration of primitive interactions the universe supports.

### 2.4 StableHLO — Portable ML IR Standard

- **Overview:** https://openxla.org/stablehlo
- **Specification:** https://openxla.org/stablehlo/spec

Versioned, portable superset of HLO designed as stable interchange between ML frameworks (JAX, PyTorch, TF) and compilers (XLA, IREE). Forward and backward compatibility guarantees across versions. **Game mapping:** "preserved quantum inscription" format — a graph described in one era can be materialized in a future era.

---

## Part 3 — TensorFlow

TF pioneered explicit graph-first ML. TF1 vs. TF2 reveals the tension between expressivity and optimizability.

### 3.1 `tf.function` & AutoGraph

**URL:** https://www.tensorflow.org/guide/function

Traces a Python function on first call to produce a `ConcreteFunction` — a frozen, polymorphic graph passed to XLA. AutoGraph rewrites Python control flow (if/while) into graph-level conditional and loop ops during tracing. **Game mapping:** "deferred declaration" primitive — Python runs once to capture intent; thereafter every "call" is a graph execution.

### 3.2 TF1 vs TF2 — Graph Mode vs. Eager

**URL:** https://www.tensorflow.org/guide/migrate/tf1_vs_tf2

The fundamental design tension: TF1's static graph (`Session`, `placeholder`, `feed_dict`) maximized compiler visibility but had poor programmability; TF2's eager execution improved programmability at the cost of optimization scope. `tf.function` bridges both. **Game mapping:** the more statically declared (graph mode), the more globally optimizable; the more dynamically described (eager), the less the compiler can see. The essential trade-off Drifting Pulsar's world encodes.

### 3.3 TensorFlow OSDI 2016 (Abadi, Barham, Dean, et al.)

**arXiv:** https://arxiv.org/abs/1605.08695

The foundational paper: **dataflow graph model** with stateful nodes, tensor edges, device placement, session execution. §4 describes graph partitioning across devices, automatic insertion of send/receive nodes for cross-device data movement. **Game mapping:** origin document for "computation = directed dataflow graph on named nodes; execution = traversal with concrete values filling tensor edges."

---

## Part 4 — PyTorch

Evolution from eager-first to graph-capable: TorchScript → TorchDynamo → LazyTensor → torch.compile traces the complete design-space.

### 4.1 TorchScript

**URL:** https://pytorch.org/docs/2.11/jit_language_reference.html

Statically typed, restricted Python subset. Traced or scripted from `nn.Module` to a serializable, optimizable IR. Scripting captures full control flow; tracing captures only one execution path. **Game mapping:** first attempt at "static inscription" in PyTorch — its limitations directly motivate TorchDynamo.

### 4.2 `torch.compile` / TorchDynamo

- **Compiler docs:** https://pytorch.org/docs/2.1/torch.compiler.html
- **Dynamo overview:** https://pytorch.org/docs/2.11/torch.compiler_dynamo_overview.html

**TorchDynamo** intercepts at CPython's Frame Evaluation API to capture sub-graphs from arbitrary code; **AOT Autograd** captures forward + backward ahead of time; **TorchInductor** (backed by OpenAI Triton) generates fused GPU kernels. Critical innovation: instead of requiring user rewriting, Dynamo intercepts at Python bytecode level and automatically extracts safe-to-compile graph regions. **Game mapping:** the "ambient observer" — watches the universe's Python shell, finds pure-graph regions, captures them as frozen computation, hands them to the kernel fusion engine invisibly.

### 4.3 PyTorch 2.0 Release Announcement

**URL:** https://pytorch.org/blog/pytorch-2.0-release/

Official announcement framing `torch.compile` as the main PyTorch 2.0 API, with technical overview of TorchDynamo + AOT Autograd + TorchInductor. **Game mapping:** captures the paradigm shift moment — deferred-execution infrastructure grafted invisibly onto an eager framework.

### 4.4 LazyTensor Paper (Saeta et al.)

**arXiv:** https://arxiv.org/abs/2102.13267

Formalizes **recording a graph by intercepting operations on a custom tensor type** — operations are recorded into IR, graph is compiled and executed only at explicit "barrier" points (`mark_step()`). Originally for PyTorch/XLA (TPU), later Swift for TensorFlow. **Game mapping:** purest formalization of "deferred reality" — every operation on a "reality tensor" is recorded; the world commits only on barrier crossing.

### 4.5 PyTorch Lazy Tensor Performance

**URL:** https://pytorch.org/blog/understanding-lazytensor-system-performance/

Internal machinery: how XLA tensors accumulate IR graphs, what triggers compilation (barriers, shape changes, explicit `mark_step()`), how to read and debug the accumulated IR. **Game mapping:** engineering manual for "how the pending universe grows and how it commits" — exact lifecycle of a deferred computation.

### 4.6 PyTorch/XLA — TPU Execution

**URL:** https://pytorch.org/xla/release/2.5/index.html

`xm.mark_step()` (the materialization barrier), device placement, multi-host distributed training with SPMD, the `torch_xla` tensor type. **Game mapping:** `mark_step()` is "observation commit" — until called, all tensor operations are phantom; after, the universe has crystallized them on the TPU mesh.

### 4.7 torch.fx (Reed, DeVito, et al., MLSys 2022)

**arXiv:** https://arxiv.org/abs/2112.08429

Python-native framework for **symbolic tracing, inspection, and transformation** of PyTorch programs. Reifies a module as a typed DAG (`torch.fx.Graph`) — readable, traversable, programmatically rewritable. Design choice: accept that long-tail Python dynamism is unrepresentable in exchange for a clean hackable graph for 90% of real models. **Game mapping:** "reality editor" API — first-class object representing the pending universe that can be inspected, rewired, re-optimized before commit.

---

## Part 5 — MLX (Apple Silicon)

MLX makes lazy evaluation its **explicit default** — everything is deferred until `mx.eval()`; `mx.compile()` adds fusion on top. (See also the dedicated `04-apple-mlx.md`.)

### 5.1 MLX Lazy Evaluation

**URL:** https://ml-explore.github.io/mlx/build/html/usage/lazy_evaluation.html

Canonical: "When you perform operations in MLX, no computation actually happens. Instead a compute graph is recorded. The actual computation only happens if an `eval()` is performed." Two concrete benefits: (1) unused subgraphs never materialize; (2) weights declared in float32 can be reloaded as float16 before any allocation. **Game mapping:** `eval()` is the exact "observation" mechanic — the universe is described freely; spending the "reality token" causes physical resource consumption.

### 5.2 MLX Compilation

**URL:** https://ml-explore.github.io/mlx/build/html/usage/compile.html

`mx.compile()` caches the graph on first call and fuses element-wise operations (`mx.exp(-x) + y` → single kernel). Recompiles only on shape/dtype/input-count changes. **Game mapping:** "world-law enforcement pass" — finds operations that can be collapsed into a single physical event, merging their timelines.

### 5.3 MLX Examples Repository

**URL:** https://github.com/ml-explore/mlx/tree/main/examples

Real working examples (MNIST, LLM inference, stable diffusion) demonstrating the full lazy pattern: model construction, weight loading, training loops all using deferred computation until explicit `mx.eval()`. **Game mapping:** what a full application looks like when reality is lazy by default — `eval()` is the extraordinary event.

---

## Part 6 — tinygrad

The most intellectually transparent implementation in this list — a complete ML stack in ~5,000 lines.

### 6.1 tinygrad README

**URL:** https://github.com/tinygrad/tinygrad

Documents **laziness** as a first-class feature: operations build a graph, `realize()` materializes. Multi-level pipeline: Tensor API → lazy IR → scheduled ops → kernel fusion (BEAM search over kernel-scheduling space, inspired by TVM autotuning) → codegen. The comparison table with JAX/PyTorch/TVM positions tinygrad: ships full front-end + complete compiler + IR, making the entire stack visible. **Game mapping:** "transparent universe" — runtime where the player can inspect every level from `Tensor.matmul()` down to GPU assembly.

---

## Part 7 — Foundational Distributed Dataflow Papers

Theoretical and systems ancestors — papers that established **computation graphs as first-class objects** worth describing, optimizing, and executing separately.

### 7.1 Dryad (Isard, Budiu, Yu, Birrell, Fetterly — EuroSys 2007)

**ACM DOI:** https://dl.acm.org/doi/10.1145/1272996.1273005

Computation as a **DAG of vertices connected by channels** — vertices are arbitrary sequential programs, channels are data-movement primitives (pipes, files, shared memory). Scheduler maps DAG to cluster, handles failures by replaying fragments, optimizes data locality. **Game mapping:** origin of "computation as a portable, schedulable graph" — description and execution cleanly separated; execution fault-tolerant and repeatable.

### 7.2 Naiad — Timely Dataflow (Murray, McSherry, Isaacs, Isard, Barham, Abadi — SOSP 2013)

- **ACM DOI:** https://dl.acm.org/doi/10.1145/2517349.2522738
- **Open PDF:** https://sigops.org/s/conferences/sosp/2013/papers/p439-murray.pdf

Extends dataflow with **timestamps** — each record carries a logical timestamp indicating which iteration of which loop it belongs to. Enables **notifications** when all records for a timestamp have processed → stateful, iterative, streaming computations in one graph. **Game mapping:** archetype of "the universe has a logical clock embedded in its graph" — events are time-dependent; materialization happens in waves at logical timestamp boundaries.

### 7.3 Spark RDD (Zaharia et al., NSDI 2012, Best Paper)

**USENIX:** https://www.usenix.org/conference/nsdi12/technical-sessions/presentation/zaharia

RDDs are **immutable, lazily-evaluated, lineage-tracked distributed collections**. Transformations (`map`, `filter`, `join`) build a logical lineage DAG but produce no data. An **action** (`count`, `collect`, `save`) triggers traversal and physical materialization. On failure, lost partitions recompute from lineage. **Game mapping:** exact data model of Drifting Pulsar's world — every datum is a description of how it was derived, not the data itself; "reading" triggers materialization via lineage replay; the universe is resilient because any lost result re-derives from declaration.

---

## Part 8 — Kernel Fusion / Op Fusion

The deepest layer of "global optimization before commit" — fusing many declared operations into a single physical kernel, eliminating intermediate materialization.

### 8.1 Welder (Shi, Yang, Xue et al. — OSDI 2023)

**USENIX (open):** https://www.usenix.org/conference/osdi23/presentation/shi

Introduces the **tile-graph** — tracks data at tile granularity across the entire DNN compute graph simultaneously. Exploits "optimization independence across memory layers" to decompose the global optimization space into independent sub-problems, finding execution plans covering 89 more optimization patterns than prior systems. **Game mapping:** philosophical endpoint of deferred execution — the runtime reasons about the entire model's memory access pattern as one unified tile-graph and derives a schedule no local approach could discover.

### 8.2 Triton (Tillet, Kung, Cox — MAPL 2019)

- **ACM DL:** https://dl.acm.org/doi/10.1145/3315508.3329973
- **Programming guide:** https://triton-lang.org/main/programming-guide/chapter-1/introduction.html

Programming model based on **blocked algorithms** — programs operate on *tiles* (contiguous sub-blocks) rather than scalars or full tensors. Compiler reasons about memory coalescing, shared memory, arithmetic intensity at tile granularity, producing kernels matching hand-tuned cuBLAS. **Game mapping:** Triton's tile-block model is the "quantum of materialization" — smallest indivisible unit of physical reality-commit; full materialization decomposes the pending universe into tile-sized reality packets.

### 8.3 Apache TVM (Chen, Moreau, Jiang, Zheng, et al. — OSDI 2018)

- **arXiv:** https://arxiv.org/abs/1802.04799
- **Docs:** https://tvm.apache.org/docs/get_started/overview.html

Separates **graph-level optimization** (operator fusion, layout) from **tensor-level optimization** (loop tiling, vectorization, memory reuse), with a **learning-based cost model** searching the joint optimization space. The scheduler explores valid implementations; ML predicts which will be fastest on target hardware. **Game mapping:** "universe-optimizer-as-search-problem" — the pending graph isn't lowered greedily; it's explored combinatorially, and the best physically realizable schedule is found by cost-model-guided search before any operation materializes.

---

## Quick-Reference Index

| # | Resource | URL | Format |
|---|----------|-----|--------|
| 1 | JAX JIT & Tracing | https://jax.readthedocs.io/en/latest/jit-compilation.html | Docs |
| 2 | JAX Key Concepts | https://jax.readthedocs.io/en/latest/key-concepts.html | Docs |
| 3 | JAX Jaxpr IR | https://jax.readthedocs.io/en/latest/jaxpr.html | Docs |
| 4 | JAX grad | https://jax.readthedocs.io/en/latest/automatic-differentiation.html | Docs |
| 5 | JAX vmap | https://jax.readthedocs.io/en/latest/automatic-vectorization.html | Docs |
| 6 | JAX Sharding | https://jax.readthedocs.io/en/latest/parallel.html | Docs |
| 7 | JAX Multi-host | https://jax.readthedocs.io/en/latest/multi_process.html | Docs |
| 8 | JAX Autodidax | https://jax.readthedocs.io/en/latest/autodidax.html | Tutorial |
| 9 | JAX Paper (Frostig et al.) | https://research.google/pubs/compiling-machine-learning-programs-via-high-level-tracing/ | Paper |
| 10 | GSPMD | https://arxiv.org/abs/2105.04663 | Paper |
| 11 | XLA Overview | https://openxla.org/xla | Docs |
| 12 | XLA Architecture | https://openxla.org/xla/architecture | Docs |
| 13 | HLO Operation Semantics | https://openxla.org/xla/operation_semantics | Docs |
| 14 | StableHLO Overview | https://openxla.org/stablehlo | Docs |
| 15 | StableHLO Specification | https://openxla.org/stablehlo/spec | Spec |
| 16 | tf.function | https://www.tensorflow.org/guide/function | Docs |
| 17 | TF1 vs TF2 | https://www.tensorflow.org/guide/migrate/tf1_vs_tf2 | Docs |
| 18 | TensorFlow OSDI 2016 | https://arxiv.org/abs/1605.08695 | Paper |
| 19 | TorchScript | https://pytorch.org/docs/2.11/jit_language_reference.html | Docs |
| 20 | torch.compile | https://pytorch.org/docs/2.1/torch.compiler.html | Docs |
| 21 | TorchDynamo | https://pytorch.org/docs/2.11/torch.compiler_dynamo_overview.html | Docs |
| 22 | PyTorch 2.0 | https://pytorch.org/blog/pytorch-2.0-release/ | Blog |
| 23 | LazyTensor | https://arxiv.org/abs/2102.13267 | Paper |
| 24 | LazyTensor Perf | https://pytorch.org/blog/understanding-lazytensor-system-performance/ | Blog |
| 25 | PyTorch/XLA | https://pytorch.org/xla/release/2.5/index.html | Docs |
| 26 | torch.fx | https://arxiv.org/abs/2112.08429 | Paper |
| 27 | MLX Lazy Evaluation | https://ml-explore.github.io/mlx/build/html/usage/lazy_evaluation.html | Docs |
| 28 | MLX Compile | https://ml-explore.github.io/mlx/build/html/usage/compile.html | Docs |
| 29 | MLX Examples | https://github.com/ml-explore/mlx/tree/main/examples | Code |
| 30 | tinygrad | https://github.com/tinygrad/tinygrad | Code |
| 31 | Dryad | https://dl.acm.org/doi/10.1145/1272996.1273005 | Paper |
| 32 | Naiad | https://dl.acm.org/doi/10.1145/2517349.2522738 | Paper |
| 33 | Spark RDD | https://www.usenix.org/conference/nsdi12/technical-sessions/presentation/zaharia | Paper |
| 34 | Welder | https://www.usenix.org/conference/osdi23/presentation/shi | Paper |
| 35 | Triton (paper) | https://dl.acm.org/doi/10.1145/3315508.3329973 | Paper |
| 36 | Triton Guide | https://triton-lang.org/main/programming-guide/chapter-1/introduction.html | Docs |
| 37 | TVM | https://arxiv.org/abs/1802.04799 | Paper |
| 38 | TVM Docs | https://tvm.apache.org/docs/get_started/overview.html | Docs |

---

## Access Notes

- **arXiv links** (10, 18, 23, 26, 37): All open-access PDFs confirmed.
- **USENIX links** (33, 34): USENIX is committed to open access.
- **ACM DL links** (31, 32, 35): Canonical citation URLs; full-text access requires ACM membership/institutional subscription. Open-access mirrors via author pages and MSR archive are common for Dryad/Naiad.
- **Google/PyTorch/JAX/TF doc links**: All confirmed live and free.
- **tinygrad** README is updated frequently; the laziness mechanic (`.realize()`) is stable.
