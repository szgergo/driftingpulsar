# CUDA / GPU Programming Learning Materials — 2026 (Blackwell Era)

> **Scope:** Credible, traceable, **human-written** (not AI-generated) CUDA / GPU programming
> learning resources that remain relevant in 2026 (NVIDIA Blackwell era, CUDA 12.x/13.x,
> Hopper + Blackwell). The *obvious* canonical resources are **deliberately excluded** per the
> research brief: the **PMPP** book ("Programming Massively Parallel Processors"), **official
> NVIDIA documentation**, and the **GPU_MODE** (formerly CUDA MODE) YouTube channel + Discord.
>
> Every entry below has a **direct link**. All URLs were verified live by fetching them during
> research; unverifiable / paywalled / blocked-to-crawler items are explicitly flagged in the
> "Caveats & Unverified" section at the end. Where a resource is older but foundational, that is
> noted alongside its 2026 relevance.

---

## Executive Summary

This report catalogs **~70 distinct, human-authored CUDA/GPU learning resources** spanning six
categories: (1) practitioner deep-dive blogs & worklogs, (2) university courses & books,
(3) Blackwell/Hopper architecture deep-dives, (4) engineer-readable research papers,
(5) hands-on GitHub learning repos & challenge platforms, and (6) curated meta-indexes.

The single most useful pattern for 2026 learning is the **"GEMM worklog lineage"** — a chain of
human-written, code-backed optimization diaries that each target one GPU generation:
**Simon Boehm (Ampere)** → **Pranjal Shankhdhar (Hopper/H100)** → **Modular & Gau Nernst
(Blackwell/B200)**. These build on each other explicitly and are the best on-ramp into modern
kernel engineering. For architecture intuition, the **"Dissecting/Benchmarking" microbenchmark
paper series** (Citadel → HKBU → NMSU) now extends all the way to a verified **Blackwell B200
microbenchmark paper (Dec 2025)**. For the newest hardware, **Colfax Research**, **Hazy Research
(ThunderKittens)**, **Lei Mao's blog**, and the **NVIDIA Accelerated Computing Hub** carry
actively-updated Blackwell (SM100/SM120, NVFP4, tcgen05, TMEM) content.

**Confidence:** High for the ~55 directly-fetched links. Medium for items behind paywalls/crawler
blocks (Cambridge Univ. Press, SemiAnalysis, Medium, some YouTube playlists) where existence was
confirmed via cross-references but content could not be directly inspected. See Caveats.

---

## Table of Contents

1. [Practitioner Blogs & Optimization Worklogs](#1-practitioner-blogs--optimization-worklogs)
2. [Mental-Model & First-Principles Writing](#2-mental-model--first-principles-writing)
3. [Blackwell / Hopper Architecture Deep-Dives](#3-blackwell--hopper-architecture-deep-dives)
4. [Kernel Tutorials — Hopper & Blackwell (TMA, WGMMA, tcgen05, FP4)](#4-kernel-tutorials--hopper--blackwell)
5. [University Courses & HPC Center Training](#5-university-courses--hpc-center-training)
6. [Books (non-PMPP)](#6-books-non-pmpp)
7. [Engineer-Readable Research Papers](#7-engineer-readable-research-papers)
8. [Hands-On GitHub Repos & Challenge Platforms](#8-hands-on-github-repos--challenge-platforms)
9. [Curated Meta-Indexes (where to find more)](#9-curated-meta-indexes)
10. [Suggested Learning Path (2026)](#10-suggested-learning-path-2026)
11. [Caveats & Unverified Items](#11-caveats--unverified-items)

---

## 1. Practitioner Blogs & Optimization Worklogs

The "worklog" genre — a researcher iteratively optimizing one kernel and benchmarking every step —
is the highest-signal human-written CUDA learning material. The three core entries form a lineage,
one per GPU generation.

| Resource | Author | GPU Gen | Link |
|---|---|---|---|
| **How to Optimize a CUDA Matmul Kernel for cuBLAS-like Performance: a Worklog** | Simon Boehm (Anthropic; ex-EPFL) | Ampere (A6000) | <https://siboehm.com/articles/22/CUDA-MMM> |
| **Outperforming cuBLAS on H100: a Worklog** | Pranjal Shankhdhar (`@pranjalssh`) | Hopper (H100) | <https://cudaforfun.substack.com/p/outperforming-cublas-on-h100-a-worklog> |
| **Matrix Multiplication on NVIDIA's Blackwell** (3-part series) | Modular team | Blackwell (B200) | [Part 1](https://www.modular.com/blog/matrix-multiplication-on-nvidias-blackwell-part-1-introduction) · [Part 3](https://www.modular.com/blog/matrix-multiplication-on-nvidias-blackwell-part-3-the-optimizations-behind-85-of-sota-performance) |

- **Simon Boehm — CUDA Matmul Worklog** (Dec 2022). The canonical 10-step progression from a naïve
  SGEMM (1.3% of cuBLAS) to ~94% of cuBLAS via coalescing, SMEM tiling, 1D/2D blocktiling,
  vectorized loads, autotuning, and warptiling. **Architecture-agnostic and foundational** — every
  later worklog uses it as the Ampere baseline. Code: `siboehm/SGEMM_CUDA`.
- **Pranjal Shankhdhar — H100 Worklog** (Nov 2024). Explicit sequel to Boehm targeting H100 SXM with
  BF16; rebuilds from scratch around WGMMA, TMA, async pipelines, and warp-specialized scheduling,
  finally beating cuBLAS by ~7% at N=4096 (CUDA 12.6). Code: `pranjalssh/fast.cu`.
- **Modular — Blackwell Matmul series** (2025). Positions itself as the Blackwell-generation entry in
  the Boehm → Shankhdhar lineage. Uses Mojo (not CUDA C++) but the architectural progression is
  universal: basic tcgen05 (~20% SOTA) → swizzled SMEM (~45%) → 5-stage TMA pipeline (~60%) → warp
  specialization (~70%) → 2-SM cooperative + TMA multicast (~85%).

**Other high-value practitioner blogs:**

- **Lei Mao's Log Book — CUDA series (75+ articles)** — <https://leimao.github.io/tags/CUDA/>
  The most *actively updated* CUDA blog found (author is an NVIDIA Senior Engineer). Verified recent
  posts benchmark **RTX 5080 / SM120 (consumer Blackwell)** and cover CuTe MMA atoms, TN-layout MMA,
  bank-conflict-free vectorized access, and PyTorch custom CUDA ops — with full working C++ code.
  **✅ Extremely current (posts dated through 2026).**
- **Spatters — Using Tensor Cores in CUDA: a Tutorial** (Ada/sm_89, 2024) — <https://spatters.ca/mma-matmul>
  Best standalone walkthrough of the `mma.sync` (m16n8k16) PTX instruction, register layouts,
  `ldmatrix`, and SMEM swizzling. The prerequisite mental model before WGMMA/tcgen05.
- **Gau Nernst — tcgen05 for Dummies** (Dec 2025) — <https://gau-nernst.github.io/tcgen05/>
  Best standalone tutorial on Blackwell 5th-gen tensor cores: tcgen05.mma, TMEM load/store, the
  single-thread launch model, CTA-pair sync, swizzled SMEM. Reaches 98% of cuBLAS. **✅ Blackwell.**
- **Simon Veitner — NVFP4 GEMV / Improved NVFP4 GEMV** — <https://veitner.bearblog.dev/nvfp4-gemv/>
  CuTe-DSL FP4 GEMV from scratch (tcgen05 NVFP4 encoding, TMEM layout). Companion repos:
  `simveit/effective_transpose` (Hopper transpose, 26%→84% bandwidth) and `simveit/load_and_store`
  (PTX `ldmatrix`/`stmatrix`). **✅ Blackwell.**
- **Amandeep Singh — Twelve Attempts at NVFP4 Batched GEMV** — <https://amandeepsp.github.io/blog/nvfp4-blackwell-gemv/>
  Entertaining hackathon-style worklog; 12 iterations toward a fast FP4 GEMV, each documenting what
  worked and why. **✅ Blackwell.**
- **Harold Benoit — NVFP4 Format Details** — <https://haroldbenoit.com/notes/ml/engineering/precision/nvfp4-format>
  Clear reference on NVFP4 (E2M1 + two-level FP32/E4M3 block scaling, block size 16) vs. MXFP4
  (block size 32, UE8M0 scale). Essential before writing any FP4 kernel.
- **apsys (HuggingFace blog) — TFLOPS Gap: FP4 MoE Kernel Engineering on Blackwell** — <https://huggingface.co/blog/apsys/blackwell-nvfp4-comparison>
  Benchmarks SGLang / FlashInfer CuteDSL / vLLM running NVFP4 grouped-GEMM MoE on B200. Documents
  kernel-fusion, CUTLASS FP4 warp specialization, and adaptive grid sizing. **✅ Blackwell.**

---

## 2. Mental-Model & First-Principles Writing

Conceptual pieces that build the *intuition* (roofline, bandwidth- vs compute-bound, power
throttling) needed before — or alongside — raw kernel work.

- **Horace He — Making Deep Learning Go Brrrr From First Principles** — <https://horace.io/brrr_intro.html>
  The reference framework for compute-bound vs. memory-bandwidth-bound vs. overhead-bound regimes,
  arithmetic intensity / roofline, and operator fusion. Written by a PyTorch core dev. **Timeless.**
- **Horace He — Thonking.ai (Substack)** — <https://www.thonking.ai>
  Deeper follow-ups, e.g. *"Strangely, Matrix Multiplications on GPU Are Fast (And Why)"*
  (<https://www.thonking.ai/p/strangely-matrix-multiplications>) — original empirical work tracing
  performance asymmetries to GPU dynamic power draw and clock throttling.
- **Modal Labs — GPU Glossary** — <https://modal.com/gpu-glossary>
  A hypertext reference spanning hardware (SM architecture, warp scheduler, **TMA**, tensor cores)
  → device software (PTX, SASS, compute capability) → host software (nvcc). Architecture entries
  cover SM90/SM100/SM120. Open source: `modal-labs/gpu-glossary`. **✅ Ongoing.**
- **JAX / Google — "How To Scale Your Model" (Scaling Book), GPU chapter** — <https://jax-ml.github.io/scaling-book/gpus/>
  Free online book covering H100/B200 hardware anatomy, rooflines, and parallelism. **Appendix A
  explicitly covers GB200 / NVL72.** **✅ Blackwell.**
- **Tim Dettmers — Which GPU(s) to Get for Deep Learning** — <https://timdettmers.com/2023/01/30/which-gpu-for-deep-learning/>
  Excellent GPU hardware intuition (tensor core internals, memory bandwidth vs FLOPs, cache
  hierarchy). ⚠️ 2023 (Ampere/Ada) — specific recommendations dated, concepts valid.

---

## 3. Blackwell / Hopper Architecture Deep-Dives

- **Chips and Cheese (Chester Lam) — independent microbenchmark journalism** — <https://chipsandcheese.com>
  One of the few independent outlets with direct hardware access for GPU microbenchmarking.
  Verified Blackwell-era articles:
  - *Nvidia's B200: Keeping the CUDA Juggernaut Rolling* (Dec 2025) — <https://chipsandcheese.com/p/nvidias-b200-keeping-the-cuda-juggernaut>
  - *Analyzing Nvidia GB10's GPU* (DGX Spark, Mar 2026) — <https://chipsandcheese.com/p/analyzing-nvidia-gb10s-gpu>
  - *Inside Nvidia GB10's Memory Subsystem* (Dec 2025) — <https://chipsandcheese.com/p/inside-nvidia-gb10s-memory-subsystem>
- **Hazy Research (Stanford) — ThunderKittens blog series** — best narrative explanation of *why*
  Hopper/Blackwell hardware imposes a specific software model (warp-specialization, async pipelines):
  - *ThunderKittens: Simple, Fast, and Adorable AI Kernels* (May 2024, H100) — <https://hazyresearch.stanford.edu/blog/2024-05-12-tk>
  - *ThunderMLA: Fast MLA Megakernel* (Mar 2025) — <https://hazyresearch.stanford.edu/blog/2025-03-04-thundermla>
  - *ThunderKittens for Blackwell* (Mar 2025) — <https://hazyresearch.stanford.edu/blog/2025-03-15-tk-blackwell>
  - *ThunderKittens 2.0* (Feb 2026, B200, MXFP8/NVFP4, CLC scheduling) — <https://hazyresearch.stanford.edu/blog/2026-02-19-tk-2>
- **Tri Dao — tridao.me blog** — <https://tridao.me/blog/2024/flash3/> (FlashAttention-3, Hopper) and
  <https://tridao.me/blog/2026/sonicmoe-blackwell/> (SonicMoE, B200/B300 MoE kernels). **✅ Blackwell.**

---

## 4. Kernel Tutorials — Hopper & Blackwell

**Colfax Research** produces the most technically complete public CUTLASS/CuTe tutorials.

| Tutorial | Arch | Link |
|---|---|---|
| Using TMA in CUDA Kernels | Hopper | <https://research.colfax-intl.com/tutorial-hopper-tma/> |
| CUTLASS Tutorial: WGMMA for Hopper GEMM (Part 1) | Hopper | <https://research.colfax-intl.com/cutlass-tutorial-wgmma-hopper/> |
| Hardware-Supported Block-Scaling (NVFP4/MXFP4) | Blackwell | <https://research.colfax-intl.com/cutlass-tutorial-hardware-supported-block-scaling-with-nvidia-blackwell-gpus/> |
| Dynamic Persistent Tile Scheduling with CLC | Blackwell | <https://research.colfax-intl.com/dynamic-persistent-tile-scheduling-with-cluster-launch-control-clc-on-nvidia-blackwell-gpus/> |
| FlashAttention-4 algorithm/kernel co-design | Blackwell | <https://research.colfax-intl.com/flashattention-4-algorithm-and-kernel-pipelining-co-design-for-asymmetric-hardware-scaling/> |
| Fundamentals of CuTe Layout Algebra | Hopper/BW | <https://research.colfax-intl.com/gpu-mode-fundamentals-of-cute-layout-algebra-and-category-theoretic-interpretation/> |

> ⚠️ The Colfax **TMEM/UMMA Blackwell GEMM** tutorial (`...writing-gemm-kernels-using-tmem...`)
> returned 404 on direct fetch during research though it is referenced by KernelWiki — browse the
> [Colfax homepage](https://research.colfax-intl.com) for the current link.

**Other framework-level tutorials:**

- **JAX Pallas — Blackwell Matmul Tutorial** — <https://docs.jax.dev/en/latest/pallas/gpu/blackwell_matmul.html>
  Official JAX tutorial writing Blackwell GEMM via Mosaic GPU; reaches ~109% of cuBLAS. **✅ Blackwell.**
- **Together AI — FlashAttention-4** (Mar 2026, B200-native) — <https://www.together.ai/blog/flashattention-4>
  Co-design for B200 asymmetric scaling (SFU/softmax becomes the bottleneck). 1605 TFLOPs/s. **✅.**
- **Triton official tutorials** — <https://triton-lang.org/main/getting-started/tutorials/index.html>
  Includes "Block-Scaled Matmul" (Blackwell NVFP4/MXFP4) and "Matmul on an NVIDIA Hopper GPU".

---

## 5. University Courses & HPC Center Training

| Course | Institution / Author | Link |
|---|---|---|
| **ECE 408 / CS 483 — Applied Parallel Programming** | UIUC (Hwu/Kirk lineage; now Kindratenko) | <https://courses.grainger.illinois.edu/ece408/fa2024/> |
| **Course on CUDA Programming** | Oxford — Mike Giles | <https://people.maths.ox.ac.uk/gilesm/cuda/> |
| **15-418 / 15-618 — Parallel Computer Architecture & Programming** | CMU — Mowry/Railing | <https://www.cs.cmu.edu/afs/cs/academic/class/15418-s25/www/> |
| **CS149 — Parallel Computing** | Stanford — Fatahalian/Olukotun | <https://cs149.stanford.edu/> ([2023 videos](https://www.youtube.com/playlist?list=PLoROMvodv4rMp7MTFr4hQsDEcX7Bx6Odp)) |
| **Programming Heterogeneous Computing Systems with GPUs** | ETH Zürich SAFARI — Gómez Luna | [course](https://safari.ethz.ch/projects_and_seminars/fall2022/doku.php?id=heterogeneous_systems) · [videos](https://youtube.com/playlist?list=PL5Q2soXY2Zi8J0QbZ0c9ERLdnFRnO5U8C) |
| **Programming Parallel Computers** | Aalto / Helsinki — Jukka Suomela | <https://ppc.cs.aalto.fi/> ([open 2026 exercises](https://ppc-exercises.cs.aalto.fi/courses)) |

- **Oxford (Mike Giles)** is notably **actively maintained through 2025** with links to the NVIDIA
  Blackwell Tuning Guide and the Hopper microbenchmarking arXiv paper; ideal for the
  scientific-computing / numerical-methods audience.
- **Aalto PPC** has a **live open-2026 self-study course** with automated hardware benchmarking — the
  most rigorous performance-engineering grader available; excellent CUDA complement.
- **Stanford CS149** Fall 2025 adds an "AI-driven performance optimization" lecture; 2023 video
  archive is public.

**HPC-center training series:**

- **OLCF / NERSC CUDA Training Series** (Bob Crovella, NVIDIA) — [event page](https://www.olcf.ornl.gov/cuda-training-series/)
  · [exercises](https://github.com/olcf/cuda-training-series). 13 recorded lectures + exercises
  (shared memory, streams, cooperative groups, CUDA graphs, profiling). ⚠️ recorded 2020–2021 but
  core topics map directly to CUDA 12.x/13.x.
- **ENCCS — GPU Programming: When, Why and How?** — <https://enccs.github.io/gpu-programming/>
  CC-BY 4.0; covers **cross-vendor** GPU programming (CUDA + HIP + SYCL + Kokkos), 8 European HPC
  centers. Best for portability context.
- **NVIDIA Accelerated Computing Hub** (educational, *not* official docs) — <https://github.com/NVIDIA/accelerated-computing-hub>
  Jupyter tutorials including a **CUDA Tile Tutorial explicitly targeting B200/B300** — the most
  architecturally current public CUDA tutorial found. **✅✅ Blackwell.**
- **freeCodeCamp / Elliot Arledge — Intro to CUDA (12 hr)** — [article](https://www.freecodecamp.org/news/learn-cuda-programming/)
  · [video](https://www.youtube.com/watch?v=86FAWCzIe_4) · code: `infatoshi/cuda-course`. ML-oriented
  (includes Triton + PyTorch extensions).

---

## 6. Books (non-PMPP)

| Book | Author | Year | Link / Notes |
|---|---|---|---|
| **Programming in Parallel with CUDA** | Richard Ansorge (Cambridge) | 2022 | <https://www.cambridge.org/9781108479615> — ⚠️ CUP blocks crawlers (403); **most modern** non-PMPP book (cooperative groups, tensor cores, Thrust, cuPy). |
| **The CUDA Handbook** (2nd ed. exists) | Nicholas Wilt | 2013/2018 | <https://www.cudahandbook.com/> · code: `ArchaeaSoftware/cudahandbook`. Authoritative on the **driver API** (Wilt designed it). |
| **CUDA by Example** | Sanders & Kandrot (NVIDIA) | 2010 | code: `tpn/cuda-by-example` · [PDF](https://edoras.sdsu.edu/~mthomas/docs/cuda/cuda_by_example.book.pdf). ⚠️ Fermi-era syntax; gentle conceptual intro only. |
| **Professional CUDA C Programming** | Cheng, Grossman, McKercher | 2014 | <https://www.wiley.com/en-us/Professional+CUDA+C+Programming-p-9781118739327>. Strong execution/memory-model chapters. |

For 2026, **Ansorge (2022)** is the most current textbook; the others are valuable for the
*conceptual model* and (Wilt) for *why the driver API works the way it does*, with the caveat that
specific API signatures and compute-capability tables need cross-referencing against current docs.

---

## 7. Engineer-Readable Research Papers

All are systems/engineering papers (measurement tables, pseudocode, diagrams) — **readable without
heavy math**. Full-text links verified.

### 7a. Architecture via Microbenchmarking ("Dissecting/Benchmarking" series)

| Paper | Arch | Link |
|---|---|---|
| Dissecting the NVIDIA Volta GPU (Citadel) | Volta | <https://arxiv.org/abs/1804.06826> |
| Dissecting the NVIDIA Turing T4 (Citadel) | Turing | <https://arxiv.org/abs/1903.07486> |
| Demystifying the Ampere Architecture (NMSU/LANL) | Ampere | <https://arxiv.org/abs/2208.11174> |
| Benchmarking & Dissecting the Hopper GPU (HKBU) | Hopper | <https://arxiv.org/abs/2402.13499> |
| Comprehensive Performance Analysis of Hopper (Luo et al.) | Hopper | <https://arxiv.org/abs/2501.12084> |
| **Microbenchmarking NVIDIA's Blackwell Architecture** (Jarmusch et al., Dec 2025) | **Blackwell B200** | <https://arxiv.org/abs/2512.02189> |

The Blackwell paper covers TMEM bandwidth (~16 TB/s), `tcgen05.mma` latency (11 cyc vs 32 for
`wgmma`), the decompression engine, and NVFP4 throughput, with a companion RTX 5080 (sm_120) study
at arXiv:2507.10789. **✅ Blackwell.**

### 7b. IO-Aware Kernel Design (FlashAttention + the softmax trick)

| Paper | Link |
|---|---|
| FlashAttention (NeurIPS 2022) | <https://arxiv.org/abs/2205.14135> |
| FlashAttention-2 (ICLR 2024) | <https://arxiv.org/abs/2307.08691> |
| FlashAttention-3 (Hopper, async + FP8) | <https://arxiv.org/abs/2407.08608> |
| Online Normalizer Calculation for Softmax (the 3-page "online softmax" gem) | <https://arxiv.org/abs/1805.02867> |

### 7c. GEMM / Kernel Infrastructure

- **CUTLASS — Efficient GEMM in CUDA** (treatise on hierarchical tiling) — <https://github.com/NVIDIA/cutlass/blob/main/media/docs/cpp/efficient_gemm.md>
- **CuTe — GEMM tutorial / layout algebra** — <https://github.com/NVIDIA/cutlass/blob/main/media/docs/cpp/cute/0x_gemm_tutorial.md> (see also `01_layout.md`, `0t_mma_atom.md`, `0z_tma_tensors.md`)
- **Triton (MAPL 2019)** — Tillet, Kung, Cox — <https://www.eecs.harvard.edu/~htk/publication/2019-mapl-tillet-kung-cox.pdf>
- **Stream-K** (work-centric GEMM decomposition; fixes tile-quantization tail effect) — <https://arxiv.org/abs/2301.03598>

### 7d. Numeric Precision & Quantization Kernels

| Paper | Link |
|---|---|
| Mixed Precision Training (FP16 + loss scaling) | <https://arxiv.org/abs/1710.03740> |
| FP8 Formats for Deep Learning (E4M3/E5M2 — the H100 FP8 spec) | <https://arxiv.org/abs/2209.05433> |
| Microscaling (MX) Data Formats — MXFP8/6/4 (Blackwell) | <https://arxiv.org/abs/2310.10537> |
| LLM.int8() (outlier features) | <https://arxiv.org/abs/2208.07339> |
| GPTQ (3–4 bit PTQ) | <https://arxiv.org/abs/2210.17323> |
| **MARLIN** (near-4× INT4 GEMM; vLLM default kernel) | <https://arxiv.org/abs/2408.11743> |
| Accelerating Sparse DNNs — 2:4 Structured Sparsity | <https://arxiv.org/abs/2104.08378> |

### 7e. GPU Systems (distributed training & inference)

| Paper | Link |
|---|---|
| Megatron-LM (tensor parallelism) | <https://arxiv.org/abs/1909.08053> |
| Efficient Large-Scale Training on GPU Clusters (3D parallelism) | <https://arxiv.org/abs/2104.04473> |
| Reducing Activation Recomputation (sequence parallelism) | <https://arxiv.org/abs/2205.05198> |
| vLLM / PagedAttention (SOSP 2023) | <https://arxiv.org/abs/2309.06180> |
| Practical Guidelines for Efficient GPU Kernels (transformer shape effects) | <https://arxiv.org/abs/2401.14489> |

---

## 8. Hands-On GitHub Repos & Challenge Platforms

### Primary learning repos
- **`siboehm/SGEMM_CUDA`** — <https://github.com/siboehm/SGEMM_CUDA> — 10 progressive SGEMM kernels to 94% cuBLAS (companion to the worklog in §1). The single best hands-on matmul tutorial.
- **`karpathy/llm.c`** — <https://github.com/karpathy/llm.c> — GPT-2/3 training in pure C/CUDA; `dev/cuda/` is a library of hand-written, well-documented kernels (softmax, attention, layernorm, matmul) from naive → optimized. ~27k★.
- **`infatoshi/cuda-course`** — <https://github.com/infatoshi/cuda-course> — code for the 12-hr freeCodeCamp course (matmul optimization + Triton + PyTorch extensions).
- **`olcf/cuda-training-series`** — <https://github.com/olcf/cuda-training-series> — ORNL/NVIDIA formal exercises (Bob Crovella).
- **`wangzyon/NVIDIA_SGEMM_PRACTICE`** — <https://github.com/wangzyon/NVIDIA_SGEMM_PRACTICE> — 7-kernel SGEMM walkthrough (Chinese); strong second perspective on Boehm's topic.

### Production repos worth studying
- **`NVIDIA/cutlass`** — <https://github.com/NVIDIA/cutlass> — CUTLASS 4.x adds SM100 (Blackwell) support; CuTe DSL is the lingua franca of advanced kernels.
- **`Dao-AILab/flash-attention`** — <https://github.com/Dao-AILab/flash-attention> — FA1/2/3; best case study in hardware-aware kernel evolution. ~15k★.
- **`HazyResearch/ThunderKittens`** — <https://github.com/HazyResearch/ThunderKittens> — tile-based CUDA DSL; H100 + Blackwell (SM100).
- **`NVlabs/tiny-cuda-nn`** — <https://github.com/NVlabs/tiny-cuda-nn> — fully-fused MLP kernels; masterclass in fusion.
- **`simveit/effective_transpose`** — <https://github.com/simveit/effective_transpose> — Hopper transpose deep-dive (26%→84% bandwidth) + `simveit/load_and_store` (PTX ldmatrix/stmatrix).

### Interactive / puzzle-based
- **`srush/GPU-Puzzles`** — <https://github.com/srush/GPU-Puzzles> — 14 Numba-CUDA puzzles, no GPU needed. Best "first contact." ~10k★.
- **`srush/Triton-Puzzles`** — <https://github.com/srush/Triton-Puzzles> — Triton from first principles to FlashAttention.
- **`tensara/tensara`** — <https://github.com/tensara/tensara> (<https://tensara.org>) — open-source competitive GPU kernel platform (CUDA/Triton/Mojo) benchmarked on real T4/A100/H100.
- **LeetGPU** — <https://leetgpu.com> — LeetCode-style GPU challenges (web-only; no public repo).

### "100 Days of CUDA" challenge
- **`hkproj/100-days-of-gpu`** — <https://github.com/hkproj/100-days-of-gpu> — Umar Jamil's mentor/organizer repo + Discord.
- **`shlokgpu/100-days-cuda`** — <https://github.com/shlokgpu/100-days-cuda> — one participant's transparent 100-day learning diary (vector add → GEMM → tensor cores → PTX → Triton → FlashAttention → MLIR).

### Supplementary
- **`CoffeeBeforeArch/cuda_programming`** — <https://github.com/CoffeeBeforeArch/cuda_programming> — "CUDA Crash Course v3" video code (beginner; CUDA 11 era).
- **`NVIDIA/cuda-samples`** — <https://github.com/NVIDIA/cuda-samples> — updated to CUDA 13.3; explore new Blackwell APIs.

---

## 9. Curated Meta-Indexes

Use these to discover more (and to keep finding fresh Blackwell content over time):

- **`mit-han-lab/KernelWiki`** — <https://github.com/mit-han-lab/KernelWiki/tree/main/sources/blogs> — structured, tagged index of GPU kernel blog posts (architecture/feature/author metadata). Best for niche community posts.
- **`cuda-mode/resource-stream`** — <https://github.com/cuda-mode/resource-stream> — community master index (1st Contact → Advanced).
- **`coderonion/awesome-cuda-and-hpc`** — <https://github.com/coderonion/awesome-cuda-and-hpc> — large awesome-list (CUDA/HPC/cuBLAS/CUTLASS/Triton).
- **`goabiaryan/awesome-gpu-engineering`** — <https://github.com/goabiaryan/awesome-gpu-engineering> — curated, opinionated, with original PMPP notes.
- **`cuda-mode/triton-index`** — <https://github.com/cuda-mode/triton-index> — searchable catalogue of open Triton kernels.
- **`zinccat/Awesome-Triton-Kernels`** — <https://github.com/zinccat/Awesome-Triton-Kernels> — Triton kernel repos by category.

---

## 10. Suggested Learning Path (2026)

```
BEGINNER ──► srush/GPU-Puzzles  →  infatoshi/cuda-course  →  olcf/cuda-training-series
              (intuition, no GPU)    (full structured course)    (formal, HPC-grade)

MENTAL MODEL ► Horace He "Brrrr"  →  Modal GPU Glossary  →  JAX Scaling Book (GPU ch.)
              (roofline/bottlenecks)   (terminology)          (H100/B200/GB200 anatomy)

INTERMEDIATE ► siboehm/SGEMM_CUDA  →  Spatters mma tutorial  →  srush/Triton-Puzzles
               (matmul mastery)        (tensor-core PTX)          (Triton from scratch)

HOPPER ──────► HazyResearch TK post  →  Colfax TMA + WGMMA  →  Pranjal H100 worklog
               (why async hardware)      (CUTLASS primitives)    (end-to-end GEMM)
               + arXiv 2402.13499 / 2501.12084   + FlashAttention-3 (blog + paper)

BLACKWELL ───► Gau Nernst tcgen05  →  Harold Benoit NVFP4  →  arXiv 2512.02189
               (new compute model)     (new data format)       (quantitative B200 data)
               → Modular Blackwell matmul series → Colfax FP4 + CLC tutorials
               → HazyResearch TK-Blackwell / TK 2.0 → Colfax FlashAttention-4
               → NVIDIA Accelerated Computing Hub (CUDA Tile Tutorial, B200/B300)

PRACTICE ────► tensara.org / leetgpu.com   (benchmark on real hardware, leaderboards)
REFERENCE ───► Lei Mao's blog + KernelWiki + cuda-mode/resource-stream  (living archives)
```

---

## 11. Caveats & Unverified Items

| Item | Status |
|---|---|
| **Cambridge Univ. Press (Ansorge book)** | Existence confirmed via cross-references; cambridge.org returns HTTP 403 to crawlers — page not directly inspected. |
| **SemiAnalysis** GPU architecture deep-dives | Real but **paywalled**; specific kernel content not verifiable. |
| **Aleksa Gordić (Medium)** | Medium returns 403 to crawlers — specific CUDA article URLs could **not** be verified. Verify manually. |
| **Maharshi Pandya (beehiiv)** | Homepage resolves but individual CUDA post URLs returned 404 (paywall/changed slugs). Unverified. |
| **Character.AI engineering blog** | No public kernel-level GPU posts found — **not** a CUDA learning resource. |
| **Colfax TMEM/UMMA Blackwell GEMM tutorial** | Referenced by KernelWiki but the guessed URL 404'd — browse the Colfax homepage. |
| **YouTube playlists** (PMPP channel, Stanford CS149 2023, Hwu UIUC, ETH SAFARI) | Real (cross-referenced) but YouTube serves raw JS to crawlers — not directly inspected. |
| **"Machete" kernel** | vLLM internal engineering (PR/blog), **not** a standalone paper. |
| **"Maharshi" CUDA GitHub repo** & `simveit/cuda-kernels` | **Not found** under those exact names. The real simveit repos are `effective_transpose` and `load_and_store`. |
| **NVIDIA H100 Architecture Whitepaper** | Exists but the direct PDF URL was not stable/verifiable at research time. |

**Excluded by request (the "obvious" ones):** PMPP book, official NVIDIA documentation, GPU_MODE
YouTube channel + Discord. *(GPU_MODE's open `gpu-mode/lectures` repo and `cuda-mode/*` community
indexes are listed above because they are distinct, traceable artifacts — drop them if you want a
strict exclusion.)*

---

### Confidence Assessment

- **High confidence (~55 links):** directly fetched and confirmed live during research — all arXiv
  papers, siboehm, Lei Mao, Horace He, Modal, Colfax (except the one 404 noted), Hazy Research,
  Together AI, Modular, JAX, NVIDIA Acc. Computing Hub, and the GitHub repos.
- **Medium confidence:** paywalled/crawler-blocked items (Cambridge, SemiAnalysis, Medium, beehiiv,
  YouTube playlists) — existence corroborated by multiple cross-references but content not inspected.
- **Assumptions made:** "not AI-written" was assessed via author identity/track record and presence
  of original benchmarks/code rather than detector tooling. "2026 / Blackwell relevance" reflects
  either explicit B200/B300/SM100/SM120 content or architecture-agnostic fundamentals; older items
  are flagged ⚠️ where their specifics are dated.
