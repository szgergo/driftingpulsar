# Drifting Pulsar — Copilot Instructions

## Repository status and commands

This repository contains **design and research documents only** — no source code, build system, tests, linter, or package manifests. There are currently no build, test, lint, or single-test commands. Do not create or scaffold implementation files or tooling unless explicitly asked to write or sketch code. When explicitly asked for code, provide it inline in the response (or in the product brief's CLI/language sketch sections if asked to update docs); do not add source files, Cargo manifests, or tooling to the repository unless the user explicitly requests creating files.

## Product architecture

*Drifting Pulsar* is a seasonal, open-source coding game where a player's local machine acts as an observer node anchoring part of a GPU-like computational planet. The intended product is a small Rust CLI, a local file watcher, and a locally simulated world; this is design context, not permission to invent implementation structure.

Players edit local challenge files, including `.dp` directives; the intended CLI and watcher provide immediate local validation and connect their work to the simulated planetary scheduler. Local execution is fast, deterministic, and debuggable, while planetary work is asynchronous and resource-constrained. The MVP simulates the planetary runtime and apparent other-player activity locally. The language begins as a simple ancient protocol and can evolve toward coherence-aware constraints, not a full compiler or fake ISA.

## Documentation map

- `README.md` is a placeholder.
- `docs/research/summary.md` is the **canonical product brief**. Read it first for design questions; it covers the premise, world laws, learning targets, language and CLI sketches, tone, research basis, and MVP scope.
- `docs/research/gpu_programming/00-index.md` is the main research index. Read it before topic research; it explains source tiers and cross-cutting themes.
- Topic research lives in subdirectories under `docs/research/`. Use each directory's `00-index.md` and the topic files' "Reading Order" sections when present.

## Hard MVP constraints (do not violate when proposing designs)

The MVP is **local-only**. Any proposal that requires the following is out of scope and should be flagged rather than designed:

- A remote backend, hosted scheduler, or shared server.
- Real cross-player synchronization, CRDTs, gossip, or consensus.
- A database to provision (Postgres, etc.) or any cloud hosting (Fly.io, Cloud Run, Hetzner, Neon, Spring Boot deploys).
- Mandatory CUDA, MLX, GPU hardware, or a custom IDE/editor.
- Long artificial waits, pay-to-win timers, or anything that blocks local progression.

"Shared world" feel (echoes, other-engineer artifacts, scheduler pressure) must be **simulated locally** in the MVP using deterministic seeded RNG and scripted templates — never via real networking.

## Design conventions (from `docs/research/summary.md`)

- **Fun first, learning second.** Never frame mechanics as lessons ("this teaches GPU coalescing"). The world should *behave* according to GPU/distributed-systems rules so players internalize them through play.
- **Tone:** cold, technical, mysterious, atmospheric. Log lines look like machine output, e.g.
  ```
  [relay] pulse drift increasing
  [scheduler] task accepted
  [sector] coherence degraded
  ```
- **Lore-coded terminology** over generic dev terms. A daemon is an *observer node* / *reality anchor* / *synchronization relay*. `dp anchor`, `dp watch`, `dp submit`, `dp logs` are the CLI sketch — keep new commands consistent with this vocabulary.
- **Custom language (`.dp` files)** starts as a simple "ancient protocol" (e.g. `observe reactor_alpha`, `maintain pressure below 40`) and grows over time. Do **not** propose starting with a full compiler or fake ISA.
- **"Coherence ownership"**, not memory ownership, is the language's intended core constraint system — inspired by Rust's borrow checker but encoding observation/locality/synchronization as the scarce resource. See `docs/research/gpu_programming/06-language-design-ownership-region-types.md`.
- **Dual-layer execution:** local = instant, deterministic, debuggable; planetary = shared, persistent, async, resource-constrained (locally simulated in MVP). Local testing must always be fast.

## When designing new mechanics

`docs/research/gpu_programming/00-index.md` documents the intended workflow: lore concept → map to a cross-cutting theme → open the relevant topic file → cite a primary source. Every proposed mechanic must rest on at least one citation already present in the research corpus. If none supports it, propose a verifiable Tier 1–4 source for the relevant research topic or drop the mechanic.

Prefer Tier 1–4 sources (official documentation, practitioner books, conference talks, and engineer blogs) over Tier 5 research papers. Check the source-tiering section of the research index when unsure. Distinguish documented source behavior from design inference, and do not invent claims or citations.

## Editing the research files

- The research files are a **living document**. Update them in place when adding or correcting claims, and keep citations to verifiable primary sources.
- Preserve the "Reading Order" and "⚠️ 2026 Update" sections at the top of files that have them.
- Research files explain how underlying systems (GPUs, schedulers, distributed systems) behave and why that matters for the design. They must not contain code, CLI/API designs, data structures, or step-by-step implementation plans for Drifting Pulsar.
- If you want to propose a new mechanic based on a research claim, add it to the product brief (`docs/research/summary.md`) and link the relevant claim in its "Research Basis" section. Do not add mechanics to research files.
- If you want to propose a new mechanic that is not directly supported by an existing research claim, either (a) propose a new claim with a verifiable primary source in the relevant research file, or (b) drop the mechanic. Do not propose uncited mechanics.
- If a proposed mechanic requires an additional leap of inference from a research claim, add it to the product brief (`docs/research/summary.md`) and label/link the basis in its "Research Basis" section.
- Use links and credible sources for factual research claims. Flag claims or sources that cannot be verified instead of presenting them as fact.
- Every question based on code must be answered with traceable file name, line number, and code snippet citations. If the question concerns code and no code exists in the repository, state that the repo contains no implementation and point to the relevant design document instead. Do not answer code questions with invented code or unverifiable claims.
- Prefer in-depth articles to research papers since this is not a scientific project, rather a game design project that requires credible, verifiable claims to support design decisions. If you do cite a research paper, make sure to link to the full text and cite specific sections, not just the abstract or a summary.
- For a new research topic, create a descriptive subdirectory under `docs/research/` with a `00-index.md` explaining the topic, project relevance, and source tiering. Do not add topic research files directly under `docs/research/`.
- For design discussions, link supporting research in the "Research Basis" section of the product brief (`docs/research/summary.md`); do not add design proposals to research files.

