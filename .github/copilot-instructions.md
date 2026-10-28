# Drifting Pulsar — Copilot Instructions

## Repository nature

This repository currently contains **design and research only** — no source code, no build system, no tests, no package manifests. Do not create, invent, or scaffold any of these unless explicitly asked. There is nothing to lint, build, or run.

The product being designed is *Drifting Pulsar*: a seasonal, open-source, developer-focused coding game where the player's local machine acts as an "observer node" anchoring part of a simulated GPU-like computational planet. The intended implementation language is **Rust** (small CLI + local file watcher + locally-simulated world), but no Rust code, build files, or project structure exist yet. This language choice is architectural context for design discussions only — do not draft code stubs, Cargo.toml sketches, module layouts, or type signatures unless the user explicitly requests "write code" or "sketch implementation".

## Layout

- `README.md` — placeholder only.
- `docs/summary.md` — the **canonical product brief**. Read this first for any design question. Covers the premise, world laws, learning targets, language sketch, CLI sketch, tone, and MVP scope.
- `docs/research/00-index.md` — research map. Read this before opening any other research file; it explains source tiering, cross-cutting themes, and how to map a lore concept to a primary source.
- `docs/research/03..08-*.md` — topic deep-dives (GPU/CUDA, Apple MLX, world simulation LOD/AoI, ownership/region types, lazy graph execution, SIMD). Each opens with a "Reading Order" section.
- `docs/research/gpu_gmmu_bottlenecks/` — sub-folder of GPU MMU / bottleneck notes referenced from file 03.

Files numbered `01-` and `02-` were intentionally removed (distributed systems, hosting). See `00-index.md` "MVP Scope Update" — do **not** re-add distributed-systems or hosting/backend material to the MVP design.

## Hard MVP constraints (do not violate when proposing designs)

The MVP is **local-only**. Any proposal that requires the following is out of scope and should be flagged rather than designed:

- A remote backend, hosted scheduler, or shared server.
- Real cross-player synchronization, CRDTs, gossip, or consensus.
- A database to provision (Postgres, etc.) or any cloud hosting (Fly.io, Cloud Run, Hetzner, Neon, Spring Boot deploys).
- Mandatory CUDA, MLX, GPU hardware, or a custom IDE/editor.
- Long artificial waits, pay-to-win timers, or anything that blocks local progression.

"Shared world" feel (echoes, other-engineer artifacts, scheduler pressure) must be **simulated locally** in the MVP using deterministic seeded RNG + scripted templates — never via real networking.

## Design conventions (from `docs/summary.md`)

- **Fun first, learning second.** Never frame mechanics as lessons ("this teaches GPU coalescing"). The world should *behave* according to GPU/distributed-systems rules so players internalize them through play.
- **Tone:** cold, technical, mysterious, atmospheric. Log lines look like machine output, e.g.
  ```
  [relay] pulse drift increasing
  [scheduler] task accepted
  [sector] coherence degraded
  ```
- **Lore-coded terminology** over generic dev terms. A daemon is an *observer node* / *reality anchor* / *synchronization relay*. `dp anchor`, `dp watch`, `dp submit`, `dp logs` are the CLI sketch — keep new commands consistent with this vocabulary.
- **Custom language (`.dp` files)** starts as a simple "ancient protocol" (e.g. `observe reactor_alpha`, `maintain pressure below 40`) and grows over time. Do **not** propose starting with a full compiler or fake ISA.
- **"Coherence ownership"**, not memory ownership, is the language's intended core constraint system — inspired by Rust's borrow checker but encoding observation/locality/synchronization as the scarce resource. See `docs/research/06-language-design-ownership-region-types.md`.
- **Dual-layer execution:** local = instant, deterministic, debuggable; planetary = shared, persistent, async, resource-constrained (locally simulated in MVP). Local testing must always be fast.

## When designing new mechanics

`docs/research/00-index.md` documents the intended workflow: lore concept → map to one of the four cross-cutting themes (Lazy Graph Execution, Coherence/Ownership, GPU Mental Model, Game DSL Precedent) → open the relevant topic file → cite the primary source. Every mechanic should rest on at least one citation already present in the research corpus. If no existing citation supports a proposed mechanic, either (a) propose adding a new Tier 1–4 source to the relevant research file, or (b) drop the mechanic. Do not propose uncited mechanics.

**Source tier preference** (from `00-index.md`): Prefer Tier 1–4 sources (official documentation, practitioner books, conference talks, engineer blogs) over Tier 5 (research papers). If unsure of a source's tier, check the source tiering section in `docs/research/00-index.md` before citing.

## Editing the research files

- The research files are a **living document** (per the bottom of `00-index.md`). Update them in place when adding or correcting claims, and keep citations to verifiable primary sources.
- Preserve the "Reading Order" and "⚠️ 2026 Update" sections at the top of files that have them.
- Do not add implementation guidance to research files — they are explicitly the *why* and *how*, not the *what to code*.
- If you want to propose a new mechanic based on a research claim, add the mechanic to the product brief (`docs/summary.md`) and link to the relevant research claim in the "Research Basis" section of the brief. Do not add mechanics to the research files themselves.
- If you want to propose a new mechanic that is not directly supported by an existing research claim, either (a) propose a new claim with a verifiable primary source in the relevant research file, or (b) drop the mechanic. Do not propose uncited mechanics.
- If you want to propose a new mechanic that is based on a research claim but requires an additional leap of inference, add the mechanic to the product brief (`docs/summary.md`) and link to the relevant research claim in the "Research Basis" section of the brief. Do not add mechanics to the research files themselves.
- Always use links and credible sources whenever you answer a question, or research, plan something. Never make up unverifiable claims or mechanics. If you are unsure about a claim, mechanic, or source, flag it rather than inventing details.
- Every question based on code must be answered with traceable file name, line number, and code snippet citations. Do not answer code questions with invented code or unverifiable claims.
- Try to use context7 and Microsoft Academic Search to find credible sources for any claim or mechanic you propose. If you cannot find a credible source, flag the claim rather than inventing it.
- Prefer in-depth articles to research papers since this is not a scientific project, rather a game design project that requires credible, verifiable claims to support design decisions. If you do cite a research paper, make sure to link to the full text and cite specific sections, not just the abstract or a summary.
- For researches, always create a new directory under docs/research/ with a descriptive name and a 00-index.md that explains the research topic, its relevance to the project, and the source tiering for that topic. Do not add research files directly under docs/research/ without a dedicated subdirectory.
- For design discussions, always link to the relevant research claims in the "Research Basis" section of the product brief (`docs/summary.md`). Do not add design discussions to the research files themselves.

