# Apple MLX — Primary Source Research Report for *Drifting Pulsar*

---

## 📖 Reading Order — Readable Sources First, Papers as Secondary

MLX is unusually well-served by *readable* documentation — Apple wrote it for engineers from day one, and there are very few formal academic papers about it. Read in this order.

### Tier 1 — Read These First (Free, Online, Engineer-Targeted)
1. **MLX Official Docs** — Apple's main MLX documentation. Quickstart → Lazy Evaluation → Unified Memory → Function Transforms. Reads like a friendly tutorial. https://ml-explore.github.io/mlx/build/html/index.html
2. **MLX Examples Repository** — runnable, well-commented examples (LLM inference, training, distributed). https://github.com/ml-explore/mlx-examples
3. **MLX Source README** — short, opinionated overview. https://github.com/ml-explore/mlx
4. **Apple ML Research Blog** — Apple's engineering writeups; the single best place for "what's new and why." Specifically: "Exploring LLMs on Apple Silicon with MLX and M5" https://machinelearning.apple.com/research/exploring-llms-mlx-m5
5. **Awesome MLX (Hannibal046)** — community-curated list of tutorials, projects, models. https://github.com/Hannibal046/Awesome-MLX

### Tier 2 — Videos (Free, Engineer-Targeted)
1. **WWDC 2024–2025 ML sessions** — Apple's own engineers explaining MLX, Foundation Models, and Apple Silicon ML. Search "MLX" on https://developer.apple.com/videos/
2. **Maxime Labonne's MLX talks/blogposts** — practitioner perspective on running LLMs locally on Apple Silicon. https://mlabonne.github.io/blog/

### Tier 3 — Practical Tutorials (Free, Online)
1. **`mlx-lm` package docs** — canonical install and usage for local LLM workflows. `pip install mlx-lm`. https://github.com/ml-explore/mlx-lm
2. **Hugging Face `mlx-community`** — thousands of pre-converted MLX models with model cards. https://huggingface.co/mlx-community

### Tier 4 — Comparison Material (Readable)
1. **PyTorch official docs** for any cross-comparison: https://pytorch.org/docs/stable/
2. **JAX official docs**: https://jax.readthedocs.io/

### Tier 5 — Research Papers (Secondary; Rarely Needed Here)
There is very little academic publication on MLX itself; the official docs *are* the primary source. If you ever want depth on the underlying ideas (lazy graphs, autodiff transforms), see file 07's reading order — those JAX/PyTorch papers apply equally to MLX since the design space is shared. Treat any paper-heavy citation in the body below as **secondary**; the official docs above are sufficient for design work.

---

## ⚠️ 2026 Update — What Has Changed Since the Original Research Pass

MLX has matured rapidly and is now the dominant local-AI runtime on Apple Silicon. The architectural claims in this file (lazy-by-default, unified memory, function transforms, distributed) remain correct. The hardware substrate, the ecosystem position, and the benchmarks have moved.

### Hardware Substrate: M4 → M5 (2025–2026)
- **Apple M5 (launched March 2026)** introduces **Fusion Architecture**: dedicated **Neural Accelerators embedded directly into each GPU core** (40 accelerators in the M5 Max). Previously, neural workloads were offloaded to a separate ANE (Apple Neural Engine) or split across CPU/GPU. Now: hardware-level matmul tuned for transformer / LLM workloads, with no CPU↔ANE↔GPU coordination overhead.
- **M5 Max memory bandwidth: 153 GB/s** (up from M4's 120 GB/s); directly speeds large-model inference.
- **Benchmarks (Apple-published + community):** 70B-parameter LLMs (Qwen, Llama-3 70B class) now run **interactively on a single M5 Max**; 20–30% faster inference than `llama.cpp`; sub-3-second time-to-first-token on 30B MoE models. M5 vs M4: up to **4× faster first-token generation** (e.g., Qwen 14B), 20–30% faster subsequent tokens.
- Reference: Apple ML Research https://machinelearning.apple.com/research/exploring-llms-mlx-m5 ; 9to5Mac coverage https://9to5mac.com/2025/11/20/apple-shows-how-much-faster-the-m5-runs-local-llms-compared-to-the-m4/

### MLX Ecosystem (2026)
- **MLX is now the default backend for Ollama and LM Studio on Apple Silicon** — ~2× speedup vs. earlier Metal/CUDA-translated paths. This means MLX is no longer a research-only framework; it is the production local-LLM runtime on Mac. Reference: https://byteiota.com/ollama-mlx-2x-faster-local-ai-on-apple-silicon-2026/
- **`mlx-lm`** is the canonical LLM-on-MLX package: `pip install mlx-lm`. The **mlx-community** Hugging Face org hosts thousands of pre-converted MLX-format models — distributed inference is trivial.
- **Apple Foundation Models framework** (Swift, WWDC 2025) is the higher-level *application-developer* path for ~3B-parameter on-device models; MLX remains the *researcher / advanced-developer* path.
- **MLX Swift** has full feature parity with the Python frontend in 2026 — relevant if any client-side ML lands in a Swift host app.
- **All M-series chips (M1 → M5)** can run any MLX model thanks to unified memory + lazy graph; performance scales with chip generation, but the *code does not change*. This is the design value the file describes — the lore-mapping is unchanged.

### What Is Now Different About Drifting Pulsar's Lore Mapping
- The "all observers share one world (unified memory)" mapping is **stronger** in 2026: with M5, even the *neural accelerators* live inside the GPU cores, so there is one memory pool, one execution domain, and three classes of computational substrate (CPU / GPU / Neural Accelerator) all addressing it without copies. The "no observer can see a result before its causal prerequisite" guarantee now spans neural ops as well.
- The "law-transform reinterpretation" mapping (`grad`, `vmap`, `compile`) is **unchanged** — this is the architectural core and is stable.

### What to Treat as Updated in the Body Below
- Performance numbers benchmarked on M1 Max → multiply by ~3–4× for M5 Max equivalents.
- "MLX has no separate ML-research blog post" → still mostly true, but Apple ML Research has now published several MLX-specific posts (https://machinelearning.apple.com/research/exploring-llms-mlx-m5 is the most relevant).
- Any reference to "research framework" status → MLX is now production runtime for Ollama/LM Studio.
- Any reference to ANE as a separate accelerator → still true on M1–M4; **on M5 the matmul-heavy work has moved into per-GPU-core Neural Accelerators**, and the standalone ANE is now relegated to lower-power background workloads.

---


*Researched from primary sources: GitHub repositories, official documentation, source headers, and Apple developer sessions. All URLs verified live as of this research pass.*

---

## Summary

Apple MLX is a NumPy-like array framework for machine learning on Apple Silicon, created by Apple ML Research and published in December 2023. Its four structural pillars — **lazy-by-default computation**, **unified memory**, **composable function transformations**, and **distributed execution** — map directly onto the *Drifting Pulsar* world law: *"Reality has limited compute. Operations are described, not executed, until an observer forces materialization."* Every API described below has a direct, citable game-mechanic parallel. MLX has no formal academic paper; it uses a software citation. There are 18 distinct verifiable primary sources below.

---

## Section I: The Framework & Its Authors

---

### 1. `ml-explore/mlx` — Primary GitHub Repository

- **URL:** https://github.com/ml-explore/mlx
- **Citation:** `ml-explore/mlx:README.md` (SHA `fb30a24`)
- **Authors (from `CITATION.cff`, SHA `ef4168f`):** Awni Hannun, Jagrit Digani, Angelos Katharopoulos, Ronan Collobert — all Apple affiliates at time of creation.
- **What it is:** The canonical, MIT-licensed source for all framework design decisions. The README directly enumerates the five design properties:
  1. Familiar APIs (NumPy / PyTorch-like)
  2. Composable function transformations (grad, vmap, compile)
  3. **Lazy computation** — *"Arrays are only materialized when needed."*
  4. **Dynamic graph construction** — *"Computation graphs in MLX are constructed dynamically."*
  5. **Multi-device** — CPU and GPU
  6. **Unified memory** — *"A notable difference from MLX and other frameworks is the unified memory model. Arrays in MLX live in shared memory. Operations on MLX arrays can be performed on any of the supported device types without transferring data."*

> **Drifting Pulsar relevance:** The README is the design manifesto. Every one of these six properties maps onto a game mechanic: lazy = the pending universe; dynamic graph = your DSL program is a living description, not a plan; unified memory = all observers (CPU/GPU/player) share one world state without copies.

---

### 2. Awni Hannun — Primary Author

- **URL:** https://awnihannun.com/
- **Writing page:** https://awnihannun.com/writing.html
- **Personal blog:** https://awni.github.io/
- **What it is:** Hannun is now at Anthropic; at Apple he co-led the creation of MLX. His personal site lists his academic writing (automata, speech, Fisher information), but has **no MLX-specific blog post** accessible as of this research pass. His public blog (awni.github.io) was last updated in 2021, before MLX's creation. His identity as co-author is confirmed via `CITATION.cff` and his bio: *"I was a Research Scientist at Apple where I co-created MLX."*

> **Drifting Pulsar relevance:** Hannun is the human author-of-the-runtime. Useful for establishing creator credibility; no accessible design essays beyond the repo itself.

---

### 3. Apple ML Research — Institutional Portal

- **URL:** https://machinelearning.apple.com/
- **What it is:** Apple's official ML research publication portal. Live and publishing in 2025–2026. Confirms Apple's institutional commitment to sharing ML research (ICLR, ICASSP participation, RNN scaling research, etc.). There is **no dedicated Apple ML Research blog post specifically about MLX** accessible as of this pass; the framework is credited in papers and the GitHub README, but Apple has not published a separate MLX launch post on this portal.

> **Drifting Pulsar relevance:** Establishes MLX as institutional research output, not a hobby framework — the world-laws of your planet were written by researchers with institutional backing, not rogue coders.

---

## Section II: The Lazy Compute Graph — The Pending Universe

---

### 4. MLX Docs: Lazy Evaluation

- **URL:** https://ml-explore.github.io/mlx/build/html/usage/lazy_evaluation.html
- **Source RST:** `ml-explore/mlx:docs/src/usage/lazy_evaluation.rst` (SHA `8fd855e`)

**Canonical statement (verified):**
> *"When you perform operations in MLX, no computation actually happens. Instead a compute graph is recorded. The actual computation only happens if an `eval()` is performed."*

**Key mechanics documented:**

1. **Graph-as-description, not execution:** Every Python/C++ operation call appends a node to a growing acyclic graph. Nothing runs.
2. **"Only Compute What You Use":** If you discard an output (`y, _ = fun(x)`), the discarded branch is never materialized — even though the *description* of the discarded computation was still recorded (incurring a small graph-build cost).
3. **Memory deferral:** A large model can be instantiated (`model = Model()`) with zero actual memory allocated. Only when `eval()` is called — or weights are loaded — does memory get committed.
4. **Implicit evaluation triggers:** Printing an array, converting to numpy, calling `.item()`, or saving via `mx.save()` all force an implicit `eval()`. Control-flow branching on an array value (`if y > 0`) also forces evaluation.
5. **Graph sizing tradeoff:** MLX explicitly documents that graphs of "a few tens to many thousands of operations per evaluation" are optimal — too-small graphs (eval every iteration) waste scheduling overhead; too-large graphs have growing bookkeeping costs.

> **Drifting Pulsar relevance:** This is the world law in software. Every `mx.add(a, b)` call writes a *description* of future reality — an event in the event log, a promise in the pending universe. The planet's compute budget is exactly analogous to the cost noted: the compute graph itself has overhead; unbounded lazy accumulation has a price. `eval()` is the observation act. Control-flow branching on array values is a particularly sharp analog: *the moment you let a player query a value for branching logic, reality collapses*.

---

### 5. `mlx/array.h` — The Array as Graph Node

- **URL:** https://github.com/ml-explore/mlx/blob/main/mlx/array.h
- **Citation:** `ml-explore/mlx:mlx/array.h` (SHA `60d5e50`)

**Key internal structure (verified):**

The opening comment in the file:
```
/* An array is really a node in a graph. It contains a shared ArrayDesc object */
```

The `Status` enum directly encodes the lifecycle of reality materialization:
```cpp
enum Status {
    // The output of a computation which has not been scheduled.
    // For example, the status of `x` in `auto x = a + b`.
    unscheduled,
    // The array's `eval_*` function has been run, but the computation is not
    // necessarily complete.
    evaluated,
    // If the array is the output of a computation then the computation is complete.
    available
};
```

Additional verifiable facts:
- Every array carries a `std::shared_ptr<Primitive> primitive` — the recipe for computing it.
- Every array carries `std::vector<array> inputs` — its upstream dependencies.
- A "leaf" array has `has_primitive() == false` (it's already a ground truth).
- Arrays share data via `std::shared_ptr<Data>` — multiple arrays can alias the same backing buffer without copying it.
- There's an `Event` field for GPU/CPU synchronization between streams.

> **Drifting Pulsar relevance:** An array is literally a *promise* — an unresolved node in a causality graph. `unscheduled` = pending-universe entry; `evaluated` = scheduled but not yet observable; `available` = collapsed to fact. This three-state lifecycle is a direct game-mechanic template for the DSL object lifecycle.

---

### 6. `mlx/graph_utils.cpp` — Graph Traversal and Visualization

- **URL:** https://github.com/ml-explore/mlx/blob/main/mlx/graph_utils.cpp
- **Citation:** `ml-explore/mlx:mlx/graph_utils.cpp` (SHA `854881b`)

**Key verified content:**

`depth_first_traversal` — the engine that walks the compute graph before eval, using a visited-set cache to avoid redundant traversal of shared nodes. This is called by both `eval()` and `compile()` to walk the pending DAG.

`print_graph` — renders the DAG as a human-readable tape of operations (inputs → primitives → outputs).

`export_to_dot` — exports the compute graph as Graphviz DOT notation, classifying nodes as inputs (rank=source), intermediates, and outputs (rank=sink).

> **Drifting Pulsar relevance:** The compute graph *can be printed and visualized* — it is a legible structure. The `export_to_dot` function is a model for the game's "world inspector" mechanic: a player with the right observational power could print the pending-universe graph and see what causal chains are waiting to collapse.

---

## Section III: Observation Barriers — eval() and async_eval()

---

### 7. MLX Docs: Transforms API Reference (eval, async_eval)

- **URL:** https://ml-explore.github.io/mlx/build/html/python/transforms.html

**Complete transform surface (verified):** `eval`, `async_eval`, `compile`, `checkpoint`, `custom_function`, `disable_compile`, `enable_compile`, `grad`, `value_and_grad`, `jvp`, `vjp`, `vmap`.

### 8. MLX Docs: `async_eval` API Reference

- **URL:** https://ml-explore.github.io/mlx/build/html/python/_autosummary/mlx.core.async_eval.html

**Canonical statement (verified):**
> *"Asynchronously evaluate an array or tree of arrays."*
> *"Note: This is an experimental API and may change in future versions."*

The documented behavior: `mx.async_eval(y)` kicks off computation in the background. Code can continue running. Later code that depends on `y` will automatically wait. You can chain: `mx.async_eval(y)` → `z = y + 3` → `mx.async_eval(z)` and the scheduler resolves the dependency automatically.

> **Drifting Pulsar relevance:** `eval()` is a **synchronous observation** — execution blocks until reality collapses. `async_eval()` is an **asynchronous observation trigger** — an observer fires the collapse but doesn't wait to witness it. This maps to different *observer types* in the game: a synchronous observer (a player character) blocks world-time; an asynchronous observer (an automated sensor) fires and moves on, receiving results when they arrive.

---

### 9. `mlx/scheduler.h` — The Dispatch Engine

- **URL:** https://github.com/ml-explore/mlx/blob/main/mlx/scheduler.h
- **Citation:** `ml-explore/mlx:mlx/scheduler.h` (SHA `c84ab62`)

**Key verified content:**

```cpp
struct StreamThread {
    std::mutex mtx;
    std::queue<std::function<void()>> q;
    std::condition_variable cond;
    bool stop;
    std::thread thread;
    // ...
    void enqueue(std::function<void()> f);
};
```

The `Scheduler` class manages a map of `StreamThread`s (one per stream/device). When `eval()` or `async_eval()` is called, the scheduler performs `depth_first_traversal` on the pending graph and enqueues compute tasks in topological order onto the appropriate stream threads. Cross-stream dependencies are tracked: a task on stream B that depends on stream A's output will only run after stream A's task completes.

> **Drifting Pulsar relevance:** The scheduler is the **world-law enforcement engine**. It guarantees that causal order is preserved across observer streams. No two pieces of reality can be computed out of causal order. This is a mechanic for the game: the planet's runtime enforces causality, but at a cost — scheduling itself consumes compute.

---

## Section IV: Compilation — mx.compile() as World-Law Fusion

---

### 10. MLX Docs: Compilation

- **URL:** https://ml-explore.github.io/mlx/build/html/usage/compile.html
- **Source RST:** `ml-explore/mlx:docs/src/usage/compile.rst` (SHA `bfe7f09`)

**Canonical statement (verified):**
> *"MLX has a `compile()` function transformation which compiles computation graphs. Function compilation results in smaller graphs by merging common work and fusing certain operations. In many cases this can lead to big improvements in run-time and memory use."*

**Key mechanics documented:**

1. **Trace-and-cache:** The first call to a compiled function traces with placeholder inputs, builds and optimizes the graph, and JIT-compiles Metal/CPU kernels. Subsequent calls reuse the cached compilation.
2. **Recompilation triggers:** Shape changes (partial recompilation), type changes (full recompilation), or number of inputs changes.
3. **Kernel fusion example:** `gelu(x) = x * (1 + erf(x / sqrt(2))) / 2` involves multiple element-wise ops. `mx.compile(gelu)` fuses all of them into a **single GPU kernel**, achieving 5× speedup on an M1 Max (15.5ms → 3.1ms).
4. **Purity requirement:** Compiled functions must be pure. Side effects (appending to external state) require explicit `inputs=` / `outputs=` declarations to capture implicit state.
5. **Tracing with placeholders:** Inside a compiled function, arrays are placeholder objects. You cannot print or branch on them (this would force an eval of a placeholder, causing a crash). `mx.disable_compile()` is the debug escape hatch.
6. **`shapeless=True`:** Compiles for variable-shape inputs, at the cost of less aggressive optimization.

> **Drifting Pulsar relevance:** `mx.compile()` is the **world-law fusion pass**. It takes a description of causal chains and rewrites them into a more efficient canonical form — fewer operations, less memory bandwidth, single fused kernels. In the game: a player who learns to invoke the compile pass on their DSL program is writing *laws of the world* that collapse multiple causal steps into one. The purity requirement is a direct mechanic: **compiled world-laws cannot have side effects**; any mutation of external state must be declared explicitly or it will be silently ignored.

---

## Section V: Function Transforms — Different Physical Regimes

---

### 11. MLX Docs: Function Transforms

- **URL:** https://ml-explore.github.io/mlx/build/html/usage/function_transforms.html
- **Source RST:** `ml-explore/mlx:docs/src/usage/function_transforms.rst` (SHA `045c36c`)

**Canonical statement (verified):**
> *"The key idea behind composable function transformations is that every transformation returns a function which can be further transformed."*

**Verified transform inventory (from transforms API reference):**

| Transform | Input | Output | What it does |
|-----------|-------|--------|-------------|
| `grad(f)` | function | function | Returns ∂f/∂x — same graph, differentiation regime |
| `value_and_grad(f)` | function | function | Returns (f(x), ∂f/∂x) in one pass |
| `jvp(f, primals, tangents)` | function + inputs | (primals, tangents) | Jacobian-vector product (forward-mode AD) |
| `vjp(f, primals, cotangents)` | function + inputs | (primals, cotangents) | Vector-Jacobian product (reverse-mode AD) |
| `vmap(f, in_axes, out_axes)` | function | function | Automatic vectorization — maps a scalar function over a batch dimension |
| `compile(f)` | function | function | Fused, cached execution |
| `checkpoint(f)` | function | function | Gradient checkpointing — trades memory for recomputation |
| `custom_function(f)` | function | function | Attaches custom grad/vmap rules |

**Composability (verified):** `mx.grad(mx.grad(mx.sin))` gives the second derivative — transformations nest to arbitrary depth. `mx.compile(mx.grad(f))` compiles the gradient computation.

**Key AD architectural note:** MLX performs automatic differentiation on *functions* (functional AD), not on implicit mutable graphs. There is no `requires_grad`, `backward()`, or `zero_grad()`. This is a fundamental difference from PyTorch.

**Primitive-level implementation:** Every custom operation must implement `jvp` (Jacobian-vector product) and `vjp` (vector-Jacobian product) methods in its `Primitive` subclass (verified in `docs/src/dev/extensions.rst`). This is how MLX propagates gradients through custom ops.

> **Drifting Pulsar relevance:** This is the most direct game-world mechanic in all of MLX. A function `f` — a causal chain in the pending universe — can be **reinterpreted** under a different physical regime without rewriting it: `grad(f)` reads the same graph under the laws of calculus; `vmap(f)` reads it under the laws of parallelism; `compile(f)` reads it under the laws of optimization. In the game, players write one DSL program and *apply different law-transforms to it* to get different physical effects. A wizard who applies `grad` to a heat-diffusion function gets a function that tells you which inputs are most responsible for a hot spot. The *same description of fire*, reinterpreted under the law of sensitivity.

---

### 12. MLX Docs: Custom Extensions (Primitives, Operations, and Transform Rules)

- **URL:** https://ml-explore.github.io/mlx/build/html/dev/extensions.html
- **Source RST:** `ml-explore/mlx:docs/src/dev/extensions.rst` (SHA `f98f096`)

**Canonical statement (verified):**
> *"Operations in MLX build the computation graph. Primitives provide the rules for evaluating and transforming the graph."*

The `Primitive` base class is the fundamental unit of world-law:
```cpp
class Axpby : public Primitive {
    void eval_cpu(inputs, outputs);   // How to run on CPU
    void eval_gpu(inputs, outputs);   // How to run on GPU
    std::vector<array> jvp(...);      // Forward-mode AD rule
    std::vector<array> vjp(...);      // Reverse-mode AD rule
    std::pair<...> vmap(...);         // Vectorization rule
};
```

A single primitive declaratively encodes: *how to compute*, *how to differentiate*, and *how to vectorize* the same operation.

> **Drifting Pulsar relevance:** A `Primitive` is a **physical law in crystallized form** — it specifies what an operation does in every regime simultaneously. When a player defines a new DSL operator in the game, they are writing a `Primitive`: specifying the base evaluation, the sensitivity rule (grad), and the parallelism rule (vmap). This is a direct model for how the game's "law editor" could work.

---

## Section VI: Unified Memory — The Shared Coherence Substrate

---

### 13. MLX Docs: Unified Memory

- **URL:** https://ml-explore.github.io/mlx/build/html/usage/unified_memory.html
- **Source RST:** `ml-explore/mlx:docs/src/usage/unified_memory.rst` (SHA `57f54bc`)

**Canonical statements (verified):**
> *"Apple silicon has a unified memory architecture. The CPU and GPU have direct access to the same memory pool. MLX is designed to take advantage of that."*

> *"In MLX, rather than moving arrays to devices, you specify the device when you run the operation. Any device can perform any operation on `a` and `b` without needing to move them from one memory location to another."*

**Cross-stream dependency management (verified):**
```python
c = mx.add(a, b, stream=mx.cpu)
d = mx.add(a, c, stream=mx.gpu)
# MLX automatically inserts a dependency: GPU waits for CPU to finish c
```

**Performance example (verified on M1 Max):**
A computation mixing a large GPU matmul with many small CPU operations runs 2× faster when workloads are explicitly split between CPU (`d2=mx.cpu`) and GPU (`d1=mx.gpu`), because both run in parallel on the unified memory without any data transfer.

> **Drifting Pulsar relevance:** This is the **shared coherence substrate** — all observers (CPU, GPU, player, NPC) read and write the same world-state without copying it. The game world law "all observers share one world" is literally how Apple Silicon's memory bus works. The cross-stream auto-dependency is the game's **causal coherence guarantee**: no observer can see a result before its causal prerequisite is computed. The ML scheduler enforces the world's causal integrity automatically.

---

### 14. WWDC 2020: "Bring Your Metal App to Apple Silicon Macs"

- **URL:** https://developer.apple.com/videos/play/wwdc2020/10631/
- **Session by:** Gokhan Avkarogullari (Graphics Acceleration Driver, Apple Silicon)

**Key verified content:**

The session describes the Apple Silicon GPU as a **tile-based deferred renderer (TBDR)** — a fundamentally different architecture from Intel/AMD/NVIDIA immediate-mode renderers. The TBDR processes an entire screen tile at once, keeping intermediate buffers (color, depth, stencil) in **on-chip memory** rather than main memory, eliminating round-trip memory bandwidth. This is the *hardware basis* for unified memory efficiency:

> *"We never need to access [the color buffer in main memory] for alpha testing, write mask, or blending, or for anything else."*

The session also confirms the Apple Silicon Mac supports a **"unified Metal feature set"** combining what was previously separate on macOS (Mac 2 family) and iOS (Apple GPU family) — a single hardware feature set across all observers on the platform.

> **Drifting Pulsar relevance:** The TBDR architecture is the hardware manifestation of "limited compute is managed by locality." Keeping world-state in on-chip tile memory (rather than broadcasting it to all of DRAM and back) is the hardware equivalent of the game's "deferred computation until observation" — the GPU doesn't render what it can't observe yet. The unified feature set across Mac/iOS = the unified game-world that runs on the same laws regardless of which device (observer node) accesses it.

---

## Section VII: Streams — Concurrent Execution Channels

---

### 15. MLX Docs: Using Streams

- **URL:** https://ml-explore.github.io/mlx/build/html/usage/using_streams.html
- **Source RST:** `ml-explore/mlx:docs/src/usage/using_streams.rst` (SHA `058bc59`)

**Canonical statement (verified):**
> *"All operations (including random number generation) take an optional keyword argument `stream`. The `stream` kwarg specifies which Stream the operation should run on. If the stream is unspecified then the operation is run on the default stream of the default device: `mx.default_stream(mx.default_device())`."*

A `Stream` is bound to a `Device` (CPU or GPU). Multiple streams can run concurrently on the same device. The scheduler (`scheduler.h`) tracks `n_active_tasks_` and uses condition variables (`completion_cv`) to sequence dependent work across streams.

> **Drifting Pulsar relevance:** Streams are **parallel reality threads** — independent causal chains that execute concurrently within the same unified memory space. The stream assignment to a device maps onto the game's "observer channels" — different observers can process reality in parallel on the same shared substrate, with the scheduler enforcing that their outputs don't collide in causally inconsistent ways.

---

## Section VIII: mx.distributed — The Planetary Mesh

---

### 16. MLX Docs: Distributed Communication

- **URL:** https://ml-explore.github.io/mlx/build/html/usage/distributed.html
- **Source RST:** `ml-explore/mlx:docs/src/usage/distributed.rst` (SHA `1f271835`)

**Key verified content:**

Supported backends and their topology:

| Backend | Transport | Notes |
|---------|-----------|-------|
| **RING** | TCP sockets | Ring all-reduce/all-gather; always available |
| **JACCL** | RDMA over Thunderbolt 5 | *"Low latency communication with RDMA over thunderbolt. Necessary for things like tensor parallelism."* Available from macOS 26.2 |
| **MPI** | Full MPI | Full-featured, mature |
| **NCCL** | CUDA | For Linux/CUDA environments |

**RING topology (verified):**
> *"The nodes are connected in a ring which means that rank 1 can only communicate with rank 0 and rank 2, rank 2 only with rank 1 and rank 3 and so on."*

**Singleton behavior (verified):**
> *"All operations in `mx.distributed` are noops when the distributed group has a size of one."*

The `mlx.launch` helper SSHes into remote hosts and runs the same script across all nodes. The JACCL backend achieves *"communication latency an order of magnitude lower than the ring backend"* via RDMA over Thunderbolt.

Examples: Data Parallelism (each node processes different data, gradients all-reduced) and Tensor Parallelism (the model itself is split across nodes — each node holds a slice of the weight tensors).

> **Drifting Pulsar relevance:** `mx.distributed` is the **planetary mesh of observer nodes**. Each node in the ring holds a partial view of the reality graph; `all_sum` (all-reduce) collapses the partial observations into a globally coherent state. The RING backend is a direct metaphor for the planetary mesh: each continent (rank) is connected only to its neighbors; information must travel the ring to reach all nodes. Tensor parallelism — where the world's weight matrix is *physically split across nodes* — maps directly onto the game mechanic of "distributed physical law": no single observer holds the complete laws of reality; they must cooperate to evaluate them.

---

## Section IX: Function Export — Crystallized World Snapshots

---

### 17. MLX Docs: Exporting Functions

- **URL:** https://ml-explore.github.io/mlx/build/html/usage/export.html
- **Source RST:** `ml-explore/mlx:docs/src/usage/export.rst` (SHA `ac1ec21`)

**Key verified content:**

`mx.export_function("file.mlxfn", fun, sample_input)` traces `fun` with the sample input to build the compute graph, then **serializes the entire graph** (including primitive types, shapes, dtypes, and any enclosed constant arrays) to a `.mlxfn` file. The exported function can then be loaded and run in any MLX frontend (Python, C++, Swift) via `mx.import_function("file.mlxfn")`.

Critical constraint: **shapes and dtypes are fixed at export time.** Calling the imported function with different shapes raises an exception. This is identical to `mx.compile()` shape-locking.

The `shapeless=True` flag exports for dynamically shaped inputs, trading optimization for flexibility.

Function transforms (`grad`, `vmap`) can be applied to imported functions — the graph is re-interpreted under the new law even after serialization.

The `exporter()` context manager allows multiple traces of the same function (with different control-flow paths) to be saved to one file, sharing constant data (e.g. model weights) across traces.

> **Drifting Pulsar relevance:** An exported `.mlxfn` is a **crystallized world-law** — a compute graph frozen in time, shape-locked to specific dimensions, portable across runtimes. In the game, a player who "exports" a world-description has created a *canonical world snapshot*: a static plan that can be loaded into any observer node and executed without re-tracing. The shape-lock is a game mechanic: exported laws cannot adapt to input changes without re-export (re-tracing = re-learning the law).

---

## Section X: Custom Metal Kernels — Writing New Laws from Substrate Up

---

### 18. MLX Docs: Custom Metal Kernels

- **URL:** https://ml-explore.github.io/mlx/build/html/dev/custom_metal_kernels.html
- **Source RST:** `ml-explore/mlx:docs/src/dev/custom_metal_kernels.rst` (SHA `4c4ce65`)

**Key verified content:**

`mx.fast.metal_kernel(name, input_names, output_names, source)` accepts **raw Metal Shading Language (MSL) code** as a string. MLX auto-generates the function signature, template parameters, and buffer bindings. The kernel is JIT-compiled on first use and cached.

The `source` parameter is the *body only* of the GPU kernel — thread ID, reads from input buffers, writes to output buffers. MLX handles all the boilerplate.

Shape/stride utilities from `mlx/backend/metal/kernels/utils.h` (e.g. `elem_to_loc`) are automatically included, enabling stride-aware kernel implementations.

The `[[thread_position_in_grid]]` and other Metal attributes (from Table 5.8 of the Metal Shading Language Specification) are automatically parsed and injected as function arguments.

> **Drifting Pulsar relevance:** Custom Metal kernels are the **substrate-level law editor** — the deepest level of world-law creation. A player who can write MSL is writing the literal compute instructions that run on the GPU die. This maps to the game's "runic inscription" mechanic: writing laws at the hardware level, using the language of the silicon itself.

---

## Section XI: Metal Shading Language — The Compute Substrate Language

---

### 19. Metal Shading Language Specification

- **URL:** https://developer.apple.com/metal/Metal-Shading-Language-Specification.pdf *(PDF — confirmed reachable, Apple Developer portal)*
- **Referenced directly** by MLX's custom Metal kernel docs: *"All the attributes defined in Table 5.8 of the Metal Shading Language Specification are supported."*

**What it is:** Apple's formal specification for the C++14-based GPU programming language used on all Apple platforms. MSL is the substrate language for every GPU operation in MLX — `eval_gpu()` calls in every `Primitive` eventually dispatch MSL kernel code.

Key MSL concepts relevant to worldbuilding:
- **`[[kernel]]` functions** — SPMD ("single program, multiple data") functions that run in parallel across thread groups, each thread computing one element of the output.
- **`[[thread_position_in_grid]]`** — the thread's position in the execution grid, used to index into arrays.
- **`device` address space** — pointers to unified memory visible to both CPU and GPU.
- **`threadgroup` memory** — fast on-chip shared memory within a thread group, analogous to cache.

> **Drifting Pulsar relevance:** MSL is the **ur-language of computation** — the DSL that describes work to the GPU. The `[[kernel]]` decorator is a declaration that a function runs *simultaneously across all threads* — massively parallel execution of the same law. The `device` address space maps directly onto the game's unified world substrate: all threads can address the same memory. The game's "DSL" is a higher-level abstraction over this substrate language.

---

## Section XII: The mlx-examples Repository

---

### 20. `ml-explore/mlx-examples` — Applied Computation Demonstrations

- **URL:** https://github.com/ml-explore/mlx-examples
- **Citation:** `ml-explore/mlx-examples:README.md` (SHA `dcdf983`)

**What it is:** ~8,600-star repository of standalone MLX programs. Key examples from a worldbuilding perspective:

- **Transformer LM training** — iterative gradient descent, one `eval()` per training step
- **Stable Diffusion / FLUX** — multi-step denoising loops; each step is a lazy graph evaluated once
- **LLaMA / Mistral / Mixtral** — autoregressive generation; each token is one `eval()` call expanding the graph
- **LoRA fine-tuning** — sparse gradient updates via rank-decomposed weight matrices
- **Normalizing flows** — invertible transformations of probability distributions (relevant to `vmap`)
- **GCN (graph neural networks)** — graph-structured computation on graph-structured data (recursive irony)

> **Drifting Pulsar relevance:** Each model type maps onto a different planetary computation pattern. Diffusion models are iterative materialization — reality coalesces step by step through repeated partial observations. Autoregressive generation is *causal chain extension* — each new token/observation adds one node to the graph and immediately forces its evaluation. Normalizing flows are *bijective law transforms* — the same world-state interpreted under a different density measure.

---

## Section XIII: mlx-lm — Distributed LLM Inference

---

### 21. `ml-explore/mlx-lm` — LLM Inference with Distributed Execution

- **URL:** https://github.com/ml-explore/mlx-lm
- **Citation:** `ml-explore/mlx-lm:README.md` (SHA `ce71596`)

**Key verified features:**

- **`mx.distributed` integration** — distributed inference and fine-tuning explicitly listed as a key feature: *"Distributed inference and fine-tuning with `mx.distributed`"*
- **Prompt caching** — the KV cache is a *materialized prefix* of the lazy graph. Caching a prompt = forcing an `eval()` of the attention computations for the prefix, then preserving the result for future queries. This is explicitly documented: *"Caching prompts can substantially speedup reusing the same long context with different queries."*
- **Rotating KV cache** — a fixed-size sliding window into the evaluated state, explicitly trading quality for memory: *"Smaller values like 512 will use very little RAM but result in worse quality."*
- **Large model wiring** — for models that exceed RAM: *"mlx-lm will attempt to make them faster by wiring the memory occupied by the model and cache. This requires macOS 15 or higher."*

> **Drifting Pulsar relevance:** Prompt caching is the **observation cache** — previous observations are preserved to avoid re-evaluating causal history. The rotating KV cache is a **finite memory budget for the world's causal history**: only the last N observations are kept in hot memory; older history degrades. This is a direct mechanic for "limited planetary memory" — the world can only remember the last K steps of causal history before older states decay. The distributed inference path shows how a single lazy graph can be sharded across multiple physical nodes — each node holds a slice of the world's physical law.

---

## Section XIV: mlx-swift — Cross-Language Graph Execution

---

### 22. `ml-explore/mlx-swift` — Swift Bindings

- **URL:** https://github.com/ml-explore/mlx-swift
- **Citation:** `ml-explore/mlx-swift:README.md` (SHA `540607e`)

**Key verified content:**

MLX Swift exposes the same lazy-eval, unified-memory, function-transform API in Swift. It runs on both iOS and macOS. The README notes: *"Note: SwiftPM (command line) cannot build the Metal shaders so the ultimate build has to be done via Xcode."*

The Swift API surfaces the same `eval()`, `grad()`, `vmap()`, `compile()` semantics — the compute graph is the same internal structure, exposed through a different language surface.

> **Drifting Pulsar relevance:** The same compute graph can be authored in Python, C++, Swift — or in the game's custom DSL. The graph is language-agnostic. This confirms the architectural choice for the Java/Spring Boot backend: the game's DSL compiles into a graph representation that could be evaluated by any observer, regardless of what language they used to author it.

---

## Section XV: JAX and PyTorch Comparison — Architectural Differences

The MLX README explicitly acknowledges design inspiration from NumPy, PyTorch, JAX, and ArrayFire. Key differences from a worldbuilding perspective:

| Property | PyTorch | JAX | MLX |
|----------|---------|-----|-----|
| **Default execution mode** | Eager (immediate) | Eager by default, JIT opt-in | **Lazy by default** |
| **Graph construction** | Dynamic (autograd tape) | Functional tracing (jit) | **Dynamic, built on every call** |
| **Function transforms** | Object-based (`.backward()`, `requires_grad`) | Functional (`jax.grad`, `jax.vmap`, `jax.jit`) | Functional (`mx.grad`, `mx.vmap`, `mx.compile`) |
| **Memory model** | Explicit device placement (`tensor.to("cuda")`) | Explicit device placement (`jax.device_put`) | **Unified memory — no placement needed** |
| **Multi-device** | Separate CPU/GPU memory with explicit copies | Explicit sharding (`jax.sharding`) | **Arrays live in shared memory; operation specifies device** |
| **Compilation** | `torch.compile()` (Dynamo/TorchInductor) | `jax.jit()` (XLA compilation) | `mx.compile()` (Metal kernel fusion) |
| **AD system** | Autograd (implicit graph) | Functional AD (functionally pure) | Functional AD (functionally pure, like JAX) |
| **Platform** | Cross-platform (CUDA focus) | Cross-platform (TPU/CUDA focus) | Apple Silicon only (Metal GPU) |

**Key worldbuilding distinctions:**
- **PyTorch** is eager: reality is computed the moment you describe it. No pending universe.
- **JAX** uses traced JIT: graphs are traced once, compiled by XLA, then run many times. The graph is *static* after tracing.
- **MLX** is lazy by default, dynamic: every call builds a fresh graph that is evaluated lazily. The graph is never static; it is re-traced on every call (unless `compile()` is used).

This "dynamic but lazy" combination is unique to MLX. PyTorch is eager and dynamic; JAX is traced and somewhat static; MLX is **dynamic and lazy** — the ideal model for a game world where reality is always being freshly described but never eagerly executed.

---

## Section XVI: Gaps and Uncertainties

1. **No formal MLX academic paper exists.** The only citation is the software citation in `CITATION.cff` and `README.md`. arXiv searches for "MLX Apple Silicon" returned no matching preprint. The correct citation is:
   > Awni Hannun, Jagrit Digani, Angelos Katharopoulos, Ronan Collobert. *MLX: Efficient and Flexible Machine Learning on Apple Silicon.* 2023. https://github.com/ml-explore

2. **Awni Hannun's `awnihannun.com/writing/mlx_design.html` returns HTTP 403.** No accessible design essay from him about MLX exists on his personal site. His blog (`awni.github.io`) predates MLX (last post 2021). *He is now at Anthropic, not Apple.*

3. **Apple ML Research has no dedicated MLX blog post.** The `machinelearning.apple.com/research/mlx` and `/research/mlx-launch` URLs return 404. MLX is credited in the repo but Apple has not published a standalone article about it on their research portal as of this pass.

4. **Apple Silicon unified memory whitepapers do not exist in traditional form.** Apple does not publish chip architecture whitepapers in the style of Intel/AMD. The best primary sources are WWDC sessions (WWDC 2020 session 10631 verified above) and the MLX docs themselves. The AnandTech A14/M1 deep-dive articles (now absorbed into Tom's Hardware) are the best third-party architectural analyses, but they are not primary Apple sources.

5. **Metal Performance Shaders (MPS) docs** — MLX does **not** use MPS; it writes custom Metal kernels directly. MPS is a separate Apple framework for pre-built neural network layers. Conflating MPS and MLX would be incorrect. The relevant primary source is the Metal Shading Language Specification (verified above) and the custom Metal kernel docs.

6. **The MLX C binding and mlx-c repo** are referenced in the README (`https://github.com/ml-explore/mlx-c`) but were not independently fetched. They expose the same graph API in plain C.

---

## Quick-Reference Table: Sources × Game Mechanics

| # | Resource | URL | Game Mechanic |
|---|----------|-----|---------------|
| 1 | `ml-explore/mlx` README | https://github.com/ml-explore/mlx | Design manifesto — all six pillars |
| 2 | `CITATION.cff` | https://github.com/ml-explore/mlx/blob/main/CITATION.cff | Author provenance |
| 3 | Lazy Evaluation docs | https://ml-explore.github.io/mlx/build/html/usage/lazy_evaluation.html | Pending universe, deferred compute |
| 4 | `mlx/array.h` | https://github.com/ml-explore/mlx/blob/main/mlx/array.h | Array-as-node, Status lifecycle |
| 5 | `mlx/graph_utils.cpp` | https://github.com/ml-explore/mlx/blob/main/mlx/graph_utils.cpp | DFS traversal, graph printing |
| 6 | Transforms API ref | https://ml-explore.github.io/mlx/build/html/python/transforms.html | All available transforms |
| 7 | `async_eval` API | https://ml-explore.github.io/mlx/build/html/python/_autosummary/mlx.core.async_eval.html | Async observation barrier |
| 8 | `mlx/scheduler.h` | https://github.com/ml-explore/mlx/blob/main/mlx/scheduler.h | Causal dispatch engine |
| 9 | Compilation docs | https://ml-explore.github.io/mlx/build/html/usage/compile.html | World-law fusion pass |
| 10 | Function Transforms docs | https://ml-explore.github.io/mlx/build/html/usage/function_transforms.html | Physical law reinterpretation |
| 11 | Custom Extensions docs | https://ml-explore.github.io/mlx/build/html/dev/extensions.html | Primitive = crystallized law |
| 12 | Unified Memory docs | https://ml-explore.github.io/mlx/build/html/usage/unified_memory.html | Shared coherence substrate |
| 13 | WWDC 2020 – Apple Silicon GPU | https://developer.apple.com/videos/play/wwdc2020/10631/ | TBDR hardware basis for unified memory |
| 14 | Streams docs | https://ml-explore.github.io/mlx/build/html/usage/using_streams.html | Concurrent observer channels |
| 15 | Distributed Communication docs | https://ml-explore.github.io/mlx/build/html/usage/distributed.html | Planetary mesh, ring topology |
| 16 | Export Functions docs | https://ml-explore.github.io/mlx/build/html/usage/export.html | Crystallized world snapshots |
| 17 | Custom Metal Kernels docs | https://ml-explore.github.io/mlx/build/html/dev/custom_metal_kernels.html | Substrate-level law editor |
| 18 | Metal Shading Language Spec | https://developer.apple.com/metal/Metal-Shading-Language-Specification.pdf | Ur-language of compute |
| 19 | `ml-explore/mlx-examples` | https://github.com/ml-explore/mlx-examples | Applied lazy computation patterns |
| 20 | `ml-explore/mlx-lm` | https://github.com/ml-explore/mlx-lm | Distributed inference, prompt caching |
| 21 | `ml-explore/mlx-swift` | https://github.com/ml-explore/mlx-swift | Cross-language graph polymorphism |
| 22 | Awni Hannun bio | https://awnihannun.com/ | Author provenance, MLX co-creator |
| 23 | Apple ML Research | https://machinelearning.apple.com/ | Institutional context |
