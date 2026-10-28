# Drifting Pulsar — Research Index

This folder contains the deep research compiled to inform the design of *Drifting Pulsar* (see `../summary.md`). All findings come from credible sources with verifiable links. **No implementation guidance is provided** — these are the *why*s and *how*s, the resources, the theoretical and engineering foundations the implementation will rest on. The implementation itself is yours to do.

## 📖 Source Tiering Philosophy

Each topic file opens with a **"Reading Order"** section that ranks sources by readability:

- **Tier 1 — Official documentation, engineer-targeted** (NVIDIA dev blog, MLX docs, JAX Autodidax, the Rust Book, CUDA Programming Guide). Free, online, written for working developers. **Read these first.**
- **Tier 2 — Practitioner books and curated guides** (Programming Massively Parallel Processors, Crafting Interpreters, Game Engine Architecture, ZACH-LIKE design book). Bought or library; written for engineers, not researchers.
- **Tier 3 — Conference talks** (GDC, RustConf, PyTorch Conference, GTC on-demand). Free video; 30–60 minutes of an engineer explaining their own work in plain English.
- **Tier 4 — Vendor whitepapers and engineer blogs** (Hopper deep-dive, Apple ML Research blog, Niko Matsakis "Baby Steps," Glenn Fiedler "Gaffer On Games"). Authoritative, readable, current.
- **Tier 5 — Research papers** (RustBelt, Iris, Naiad, Stacked Borrows, Tofte-Talpin, etc.). **Secondary references.** Use only when:
  - A Tier 1–4 source uses a term you need the formal definition for,
  - You are about to make a soundness claim and want a proof to cite, or
  - You're writing your own paper.

**Why this tiering matters:** academic papers in PLT, distributed systems, and ML compilers are dense formal logic that takes weeks to absorb. They are valuable but not the right shape for design inspiration. The Tier 1–4 sources cover the *same intellectual territory* in 1/10th the reading time, and are written by the same people who wrote (or implemented) the papers — Niko Matsakis blogs about Polonius, Apple's MLX team writes the MLX docs, Tarn Adams gives GDC talks about Dwarf Fortress. The papers exist below them in the citation lists for **completeness and rigor**, not as the front door.

---

## ⚠️ MVP Scope Update

The MVP is **local-only** with simulated other-player activity (see `../summary.md` final section). As a consequence, two earlier research files have been removed from this folder:

- ~~`01-distributed-systems.md`~~ — CRDTs, vector clocks, gossip, consensus, real distributed substrate. **Removed.** Not relevant for the MVP because there is no real cross-player synchronization; "other players" are simulated locally. Re-introduce when the post-MVP networked planet is on the roadmap.
- ~~`02-hosting-and-production.md`~~ — Fly.io / Cloud Run / Hetzner / Neon / Spring Boot deployment. **Removed.** The MVP has no backend to host. Re-introduce when post-MVP infrastructure design begins.

The remaining five files inform the **in-game world's lore, mechanics, and player-facing language** — these are relevant regardless of whether the world is real-distributed or locally-simulated, because the *fiction* of a distributed computational planet still has to feel right.

---

## File Map

| # | File | Topic | What's inside |
|---|------|-------|---------------|
| 00 | `00-index.md` | This file | Map, cross-cutting themes, recommendations |
| 03 | `03-gpu-cuda-foundations.md` | GPU & CUDA primary references | CUDA C++ guide, PTX, SASS, warps, SIMT, memory hierarchy, cooperative groups, CUDA Graphs, Volta independent thread scheduling, Hopper TMA, Blackwell, Rubin, the GPU programming model as world-design metaphor |
| 04 | `04-apple-mlx.md` | Apple MLX framework | Lazy graphs, unified memory, Metal Performance Shaders, MLX Swift / C++ / Python, M5 Neural Accelerators, comparison with PyTorch/JAX, design ideas to borrow |
| 05 | `05-game-world-simulation-lod-aoi.md` | Game-world simulation patterns | Simulation LOD, Area-of-Interest, lazy evaluation in MMOs, speculative execution, "living world" design (Dwarf Fortress, EVE Online), DIS/HLA, tick scheduling |
| 06 | `06-language-design-ownership-region-types.md` | Coherence ownership language theory | Rust borrow checker (NLL, Polonius, Oxide, RustBelt, Stacked Borrows), region/linear types, session types, capabilities, effect systems (Koka, Eff, Frank), CSL/Iris, DSL design, Zachtronics & game DSLs |
| 07 | `07-lazy-graph-execution-frameworks.md` | Lazy / graph execution at scale | JAX, XLA, TensorFlow, PyTorch (TorchScript / Dynamo / LazyTensor / fx), MLX, tinygrad, Dryad, Naiad, Spark RDD, Welder, Triton, TVM, CUDA cuTile |
| 08 | `08-simd-visual-explainer.md` | SIMD: a visual explainer | Flynn's taxonomy, lanes & vector registers, x86 (MMX→SSE→AVX→AVX-512→AVX10), ARM NEON & SVE/SVE2, RISC-V V, AltiVec; AoS vs SoA vs AoSoA; shuffles/permutes/masks; SIMD vs SIMT bridge to file 03; programming models (auto-vec, intrinsics, Highway, ISPC, Rust `std::simd` / `wide`); pitfalls. ASCII-diagram heavy. |
| — | `gpu_gmmu_bottlenecks/` | Sub-folder | GPU MMU and bottleneck notes referenced from file 03. Open the folder's `00-foundation-*.md` files first. |
| — | `nvidia_open_gpu_kernel_modules/` | Sub-folder | Citation-heavy deep dive into the open-source NVIDIA GPU kernel modules: GSP firmware split, repo structure, `nvidia.ko` lifecycle, CPU↔GSP RPC, satellite modules, ioctl ABI, end-to-end CUDA trace, build system + `conftest.sh`. Primary-source backing for any GPU-mental-model claims in `../summary.md`. Open the folder's `00-index.md` first. |

---

## Cross-Cutting Themes

Four themes recur across the five remaining topic files. They are the conceptual spine of the project's *world simulation and player-facing language*.

### Theme 1 — Lazy Graph Execution as the Unifying Metaphor

The "describe the universe, never run it until observed" mechanic is not a novel invention — it is the *dominant paradigm* in modern ML compilers (file 07), in distributed dataflow systems (Dryad, Naiad, Spark — file 07), in game world simulation (file 05's lazy world sim, sim LOD), and in CUDA's recent direction (CUDA Graphs, cuTile — file 03). The same intellectual content — *separate the description of computation from its execution; optimize the description globally; materialize on demand at well-defined commit points* — appears in:

- **JAX `jaxpr` + XLA HLO** (file 07 §1, §2): Python traces a pure functional graph; XLA optimizes globally; execution is a separate phase.
- **PyTorch LazyTensor + `mark_step()`** (file 07 §4.4–4.6): operations recorded into IR; barrier triggers compile + execute.
- **MLX deferred-by-default** (file 04, file 07 §5): `eval()` is the explicit observation.
- **CUDA Graphs and cuTile** (file 03): record kernel sequence once, replay many times with reduced launch overhead; tile-based programming layered above SIMT.
- **Dwarf Fortress / EVE single-shard** (file 05): worldgen and history simulation as lazy graph computation.
- **Spark RDD lineage** (file 07 §7.3): immutable, lazy, lineage-tracked — actions trigger materialization; failures recompute from lineage.

**For the game:** the planet *is* a runtime in the literal CS sense. The player writes "code" that traces a graph; the planet's engine (locally simulated in MVP) optimizes and materializes it. Every analogue you see in the game has an exact PLT or systems-research counterpart.

### Theme 2 — Ownership, Capabilities, and Coherence

The "coherence ownership" type system (file 06) is a synthesis of:

- **Rust's borrow checker** (NLL, Polonius, RustBelt, Stacked Borrows) for *exclusive vs. shared* with lifetime/region scoping.
- **Region types** (Tofte-Talpin, Cyclone) for *spatial scoping* — references can't escape their region.
- **Linear & affine types** (Wadler 1990, Walker ATTAPL) for *consumed-on-use* tokens.
- **Object capabilities** (Miller 2006) for *unforgeable observation rights*.
- **Session types** (Honda, Yoshida, Carbone) for *protocol-as-type* — the "ancient planet protocol" enforced statically.
- **Effect systems** (Koka, Eff, Frank) for *typed side-effects* — `observe`, `sync`, `mutate` as tracked effects.
- **Concurrent separation logic** (O'Hearn, Iris) for *resources fight over coherence* — the formal statement of "too many simultaneous observers degrade coherence."

These aren't speculative — they are decades-mature theories with implementations and proofs. The game's mechanic of "the world has rules and the rules are types" is implementable because the theory exists.

### Theme 3 — GPU Mental Model as World-Design Vocabulary

File 03 covers GPU programming not because the MVP will run CUDA — it explicitly will not — but because **the SIMT model, warp-level scheduling, memory hierarchy, and cooperative groups are an unusually rich vocabulary for designing the in-game world's mechanics**. Concepts to borrow:

- **Warps as squads** of 32 threads executing in lockstep (file 03 §SIMT).
- **Memory hierarchy** (registers → shared → L2 → global → host) as the locality system of the planet (file 03).
- **Memory coalescing** rules as constraints the player must respect when "addressing" sectors.
- **Independent thread scheduling** (Volta) as the freedom that comes with discipline (file 03).
- **CUDA Graphs and cuTile** (file 03) as the actual mechanism for "describe once, materialize many times."

File 04 (MLX) shows how to take these GPU concepts and give them a dramatically friendlier surface — unified memory, lazy graphs by default — which is the right design vector for the game's player-facing language.

### Theme 4 — Game DSL Precedent

File 06 (§8) and file 05 establish that **constraint-based programming-as-game-mechanic is a proven genre** (Zachtronics: TIS-100, SHENZHEN I/O, EXAPUNKS) with a primary-source design book (ZACH-LIKE, free PDF on Steam). EXAPUNKS' "too many simultaneous EXAs" is essentially the same constraint as "too many simultaneous observers" — it works, it is fun, and the design rationale is documented. Screeps and hackmud demonstrate the alternative — sandboxed unrestricted JS with API-imposed budgets.

---

## Top Recommendations Distilled From the Research

These are the conclusions the research most strongly supports for the **MVP** (local-only). They are not commands.

### Language & Type System (file 06)

1. Read **Stacked Borrows blog series** (file 06 §1f) and **Iris/RustBelt** (file 06 §1e, §6b) before committing to coherence-token semantics. The formal models exist; reusing one will save months.
2. Treat **Koka** (file 06 §5a) as the closest design reference for an effect-typed coherence language. Its row-polymorphic effects are exactly the right shape.
3. Read **TIS-100 manual + EXAPUNKS + ZACH-LIKE design book** (file 06 §8a) for the player-facing constraint-feedback design.
4. Implement the language with **Crafting Interpreters** as the engineering reference (file 06 §7c).

### World Simulation (file 05)

1. **Sim LOD + AoI + lazy world updates** are the standard MMO tools — adapt them to a *single-player local simulation* that fakes inhabitedness. Don't simulate distant sectors at full fidelity until observed.
2. **Dwarf Fortress worldgen** and **EVE Online's single-shard sharding** are the inspirational primary sources for "everything is one universe but only what's observed is materialized." Dwarf Fortress in particular is *single-machine*, which is exactly the MVP's substrate.
3. **Tick scheduling** patterns — fixed tick, jittered tick, work-conserving tick — are well-documented in DIS/HLA (file 05).
4. **For simulating other players:** generate plausible synthetic activity using deterministic seeded RNG + scripted templates. Dwarf Fortress's history-generation phase is the closest primary-source pattern.

### GPU / Hardware Inspiration (files 03, 04)

1. **CUDA C++ Programming Guide** (file 03) is the canonical reference. Read §SIMT, §memory hierarchy, §cooperative groups, §CUDA Graphs, §cuTile.
2. **MLX official docs + Hannibal046 examples** (file 04) for the "lazy by default + unified memory" design lens.
3. Don't actually use GPUs. Use the GPU *vocabulary* in the game's worldbuilding.

### Lazy Graph Execution (file 07)

1. **JAX Autodidax** (file 07 §1.4) is the single best tutorial in the entire research corpus — it shows from scratch how to build a stack of interpreters over the same primitive-dispatch machinery.
2. **PyTorch LazyTensor paper** (file 07 §4.4) is the cleanest formalization of "record + barrier + materialize."
3. **Naiad timely dataflow** (file 07 §7.2) is the right reference if/when sectors need logical clocks embedded in the graph (post-MVP).

---

## How To Use These Files When Designing

When designing a new game mechanic, check whether one of the four cross-cutting themes already has a primary source for the underlying idea. The most common workflow:

1. **Lore concept** → e.g., "a sector that resolves accumulated work when re-observed."
2. **Map to theme** → Theme 1 (Lazy Graph) → MLX `eval()` + Spark RDD lineage.
3. **Open file 07** → §5 (MLX) and §7.3 (Spark) → primary sources.
4. **Read primary source** → understand which behaviors are guaranteed vs. emergent.
5. **Design lore-to-mechanic mapping** → "re-observation triggers materialization of the deferred lineage; partial failures recompute the affected fragment from lineage."

The research is the bridge between *evocative lore* and *implementable mechanic*. Every mechanic should rest on at least one citation.

---

## Gaps & Things Not Covered

These were intentionally out of scope or only briefly touched:

- **Hosting / backend infrastructure** — out of scope for MVP (see top of file). When a post-MVP networked planet is planned, that research pass will need to be re-done from scratch (the 2026 cloud landscape moves fast).
- **Real distributed-systems substrate** — out of scope for MVP. The "echoes from other players" feeling is locally simulated. When real cross-player sync is on the roadmap, CRDTs, vector clocks, and gossip protocols will need a dedicated research pass; the foundational papers (Shapiro, Lamport, Demers) remain stable references.
- **Sound design / audio middleware** (FMOD, Wwise) — relevant for the Rust CLI client but orthogonal to current research.
- **Procedural worldgen algorithms** (noise functions, L-systems, wave function collapse) — partially covered in file 05 via Dwarf Fortress references; deserves its own research pass when worldgen design starts.
- **Anti-cheat / sandboxing for player code execution** — for the MVP, all execution is on the player's own machine, so this is mostly a non-issue. Becomes a major topic post-MVP if any player code ever runs server-side.
- **Telemetry / observability** — out of scope for MVP (no backend). For the local CLI, basic structured logs to a `~/.driftingpulsar/logs/` directory is enough.
- **Accessibility** — not yet researched.

---

## 2026 Refresh

A 2026 currency pass added prominent **"⚠️ 2026 Update"** sections at the top of files 03, 04, 06, and 07. Read those first when reading the body — they document what has changed since the original research pass:

- **File 03 (GPU/CUDA):** CUDA 13.x with cuTile (tile programming model) is the current line; Blackwell B200/GB200 has replaced Hopper as the apex (FP4 native, 5th-gen NVLink); Rubin shipping H2 2026 (FP4 50 PFLOPS, 6th-gen Tensor Cores, HBM4); Volta dropped from CUDA 13.
- **File 04 (MLX):** Apple M5 (March 2026) embeds Neural Accelerators inside GPU cores; MLX is now the default backend for Ollama and LM Studio; 70B LLMs run interactively on a single M5 Max; `mlx-lm` is canonical for LLM workflows.
- **File 06 (PLT):** Polonius is still not default in `rustc` as of mid-2026; Rust 2024 Edition shipped async closures + precise capturing without Polonius itself.
- **File 07 (lazy graph):** PyTorch 2.11; TorchScript is legacy; TF lost research mindshare to JAX (Google) and PyTorch (everywhere else); CUDA cuTile is a convergence event between vendor CUDA and Triton/Welder-style tile DSLs.

The high-level recommendations of the index (coherence ownership built on Rust/RustBelt/Iris foundations; sim-LOD + AoI for world simulation; MLX-style lazy graphs as the player-facing model) **are unchanged** by the 2026 refresh — the underlying theory and architectural patterns are stable; only the version numbers and product specifics moved.

---

## Citation Hygiene

Every claim in the five topic files links to at least one verifiable primary source. Where a source was paywalled or had access issues, this is noted in that file's "Gaps and Uncertainties" or "Access Notes" section, with one or more open-access alternatives or mirrors. If you find any link broken or any primary source that contradicts a claim, the file is a living document — update it.
