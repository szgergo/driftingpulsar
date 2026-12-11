# Reading companion: AlphaProof (Nature 2025) and AlphaProof Code (DeepMind report, 2026)

> **Research cutoff:** 2026-11-28. **Reader:** a Java software architect with little AI background, no Rust, no cryptography, mid-level maths, who has not read a research paper end to end.
> **What this is:** a guided, section-by-section companion to two works. It *adds* to, and does not repeat, the earlier short guide ([../00-index.md](../00-index.md) and its files 01–04).
> **Two works:**
> 1. Hubert et al., "Olympiad-level formal mathematical reasoning with reinforcement learning", *Nature* 651(8106):607–613; published online 2025-11-12 — [PMC12999475](https://pmc.ncbi.nlm.nih.gov/articles/PMC12999475/), DOI [10.1038/s41586-025-09833-y](https://doi.org/10.1038/s41586-025-09833-y) (venue and date as recorded in [01](01-how-to-read-these-papers.md), via [Crossref](https://api.crossref.org/works/10.1038/s41586-025-09833-y)).
> 2. "AlphaProof Code: Verifying Signal's Security at the Machine-Code Level" (technical report, dated 2026-11-10, **not peer-reviewed** as far as we could find) — <https://google-deepmind.github.io/code-verification/>; repository <https://github.com/google-deepmind/code-verification>.
> **Jargon rule:** every file explains each technical term in parentheses at its first use in that file.

---

## 1. Topic in plain words

* **Work 1** is about a program (AlphaProof) that learns to write mathematical proofs in a language (Lean 4) whose checker (the *kernel*) accepts only correct proofs. The learning loop is trial and error (reinforcement learning, RL), with the checker as an incorruptible referee. **[Paper]** It reports state-of-the-art results on three benchmark sets and, at the 2024 International Mathematical Olympiad (IMO), a combined-system score of 28/42 — "one point below the gold-medal threshold" ([04 §0](04-nature-paper-walkthrough.md)).
* **Work 2** uses general-purpose AI coding agents (not the Work-1 system; whether the two share any model is not established by either source — see [../00-index.md](../00-index.md)) to write Lean proofs about a *compiled program*: a command-line wrapper around Signal's Rust library `libsignal`, built for 64-bit Arm Linux. The proofs say, under stated assumptions, that the machine code correctly and securely performs Signal's PQXDH key-agreement. **[Report]** Details and limits: [06](06-code-report-walkthrough.md).

## 2. Relevance for a Java architect (summary; full treatment in [08](08-engineering-relevance.md))

* **Evidence (from the works):** a pattern of *untrusted generator + small trusted checker*; the specification (what you claim) is the hard and trusted part; the result is conditional on an explicit list of assumptions.
* **Inference (ours):** the pattern transfers as architecture and review practice; nothing here verifies Java/JVM code, and nothing here is a purchasable product.
* **Not established:** industrial cost-benefit, independent replication, or any statement about Java.

## 3. Reading order

Rough time estimates are **[Inference]** (ours, for a first-time reader).

| Step | File | Purpose | ~Time |
|---|---|---|---|
| 1 | [01 — How to read these papers](01-how-to-read-these-papers.md) | Anatomy of a Nature article and of the technical report; three-pass plan; the claim-label habit | 30 min |
| 2 | [02 — Lean and formal statements](02-lean-and-formal-statements.md) | Informal vs formal statements; Lean 4 kernel; tactics; Mathlib; a tiny proof you can run | 45 min |
| 3 | [03 — Search, learning and metrics](03-search-learning-and-metrics.md) | Search trees; MCTS with numbers; RL and AlphaZero; neural nets as scoring functions; autoformalization; TTRL; pass@k; benchmark/TPU-day terms | 60 min |
| 4 | [04 — Nature paper walkthrough](04-nature-paper-walkthrough.md) | Section-by-section: claims, evidence, how to read the numbers, caveats | 90 min |
| 5 | [05 — Signal and cryptography primer](05-signal-and-crypto-primer.md) | Key exchange, post-quantum, KEM, random-oracle model, symbolic vs computational proofs, ELF/machine-code level — from zero | 60 min |
| 6 | [06 — Code report walkthrough](06-code-report-walkthrough.md) | Section-by-section: what is and is not proven; hooks/panics/`sorry` register | 90 min |
| 7 | [07 — Comparison table](07-comparison-table.md) | AlphaProof vs AlphaProof Code vs AlphaGeometry vs other published provers; labels vendor vs independent | 30 min |
| 8 | [08 — Engineering relevance](08-engineering-relevance.md) | Evidence vs inference vs projection; a checklist for any "formally verified" claim; maintained tools | 30 min |
| ref | [09 — Lean run log](09-lean-run-log.md) | Exactly what we executed (Lean 4.36.0 in Docker), literal output, tool maintenance evidence | reference |

**Shortcut:** if you only have 90 minutes, read 01 §4, 02 §1–2, 04 §0 and §7–8, 06 §0, §1, §11 and §12, and 08 §7.

## 4. Label legend (used in every file)

| Label | Meaning |
|---|---|
| **[Paper]** | The Nature paper's own claim |
| **[Report]** | The AlphaProof Code technical report's own claim |
| **[Repo]** | The Code repository's README/docs (same authors as the report) |
| **[Vendor]** | A company announcement or blog (e.g. the DeepMind blog posts) |
| **[Independent]** | Written by someone other than the system's builders |
| **[Secondary]** | A third-party article or summary (not a primary source) |
| **[Preprint]** | An arXiv paper (not necessarily peer-reviewed) |
| **[Standard]** | A standard or official documentation (NIST, Lean, JEPs, Linux man pages, Signal specs) |
| **[Background]** | Widely known context that we did not re-verify against a primary source |
| **[Run]** | Something we executed ourselves in this task (see [09](09-lean-run-log.md) and the demos in [03](03-search-learning-and-metrics.md), [05](05-signal-and-crypto-primer.md)) |
| **[Inference]** | Our own reasoning from evidence |
| **[Projection]** | A forecast — ours or the authors' (the authors' are marked "Authors' projection") |

## 5. Source tiering

This follows the requested ordering (official documentation first, papers last). Note what the tiers do *not* mean: a paper is the primary source for what the authors *did and claim*, but it is not independent evidence that the claim holds ([01 §5](01-how-to-read-these-papers.md)).

| Tier | What | Sources used (all opened in this task unless marked) |
|---|---|---|
| **1 — Official documentation and standards** | Lean 4 docs; Signal specifications; NIST FIPS 203; OpenJDK JEPs; Linux manual page | [Theorem Proving in Lean 4](https://lean-lang.org/theorem_proving_in_lean4/); [Functional Programming in Lean](https://lean-lang.org/functional_programming_in_lean/) (book source last pushed 2024-02-06, see [02 §2](02-lean-and-formal-statements.md)); [Signal PQXDH specification](https://signal.org/docs/specifications/pqxdh/) (Revision 3); [Signal SPQR blog](https://signal.org/blog/spqr/) (2025-10-02; a Signal blog, so closer to Tier 3 for claims); [NIST FIPS 203](https://csrc.nist.gov/pubs/fips/203/final); [elf(5)](https://man7.org/linux/man-pages/man5/elf.5.html); JEPs [452](https://openjdk.org/jeps/452), [496](https://openjdk.org/jeps/496), [497](https://openjdk.org/jeps/497), [527](https://openjdk.org/jeps/527) |
| **2 — Primary artefacts and repository docs** | Code, READMEs and docs published by the authors; tool repositories and their maintenance metadata | [code-verification repository](https://github.com/google-deepmind/code-verification) (README, `docs/PAPER_MAP.md`, `Computational/docs/TRUSTED_BASE.md`, `lean-toolchain`, read via `gh api` on 2026-11-28); [lean4](https://github.com/leanprover/lean4), [mathlib4](https://github.com/leanprover-community/mathlib4), [elan](https://github.com/leanprover/elan), [comparator](https://github.com/leanprover/comparator) (archived), [formal-imo](https://github.com/google-deepmind/formal-imo), [miniF2F](https://github.com/google-deepmind/miniF2F); maintenance dates in [09 §6](09-lean-run-log.md), [07 §5](07-comparison-table.md), [08 §6](08-engineering-relevance.md) |
| **3 — Vendor announcements** | Blogs/press by the system's builders | [DeepMind 2024 silver-medal post](https://deepmind.google/blog/ai-solves-imo-problems-at-silver-medal-level/); [Introducing AlphaProof Code](https://deepmind.google/blog/introducing-alphaproof-code/) (2026-11-10). Comparison in [06 §13](06-code-report-walkthrough.md) |
| **4 — Independent / secondary reporting** | Third-party articles and trackers | [The Frontier Wire](https://thefrontierwire.com/articles/alphaproof-code-signal-verification/) — says it "has not rerun the proofs"; useful for version history of the hook counts ([06 §12](06-code-report-walkthrough.md)). A secondary site (aiwiki.ai) was excluded as not reliable enough |
| **5 — Papers and preprints** | Peer-reviewed article, non-peer-reviewed report, and arXiv preprints | Work 1 ([PMC12999475](https://pmc.ncbi.nlm.nih.gov/articles/PMC12999475/), peer-reviewed; reviewer names listed in the paper) and Work 2 (report; not peer-reviewed); AlphaGeometry ([Nature 625:476–482](https://doi.org/10.1038/s41586-023-06747-5)); preprints [AG2 2502.03544](https://arxiv.org/abs/2502.03544), [DeepSeek-Prover-V2 2504.21801](https://arxiv.org/abs/2504.21801), [Kimina-Prover Preview 2504.11354](https://arxiv.org/abs/2504.11354), [Seed-Prover 2507.23726](https://arxiv.org/abs/2507.23726), [Aristotle 2510.01346](https://arxiv.org/abs/2510.01346); Mathlib paper [arXiv 1910.09336](https://arxiv.org/abs/1910.09336); cryptography primary references identified through Crossref (Diffie–Hellman 1976, Shor 1997, Dolev–Yao 1983, Bellare–Rogaway 1993 — bibliographic records only; we did not read their full texts) |

## 6. Key findings in brief (each detailed, with citations, in the linked file)

1. **Table 1 of Work 1** reports, for miniF2F-test / formal-imo / PutnamBench-test: 2 TPU-minutes 96.3 / 33.2 / 27.9 %; 12 TPU-hours 97.7 / 43.7 / 39.4 %; TTRL at 50 TPU-days 97.5 / 53.9 / 45.5 %; TTRL at 500 TPU-days 99.6 / 58.3 / 56.1 % **[Paper]** — [04 §7](04-nature-paper-walkthrough.md). The top row implies ≈129,000 TPU-days on formal-imo alone, about 1.6× the main-RL budget **[Inference]**.
2. **IMO 2024:** 28/42 includes the 7 points for P4 from AlphaGeometry 2; AlphaProof itself solved P1, P2, P6; experts formalised the statements by hand; solutions took 2–3 days of TTRL each **[Paper]** — [04 §8](04-nature-paper-walkthrough.md).
3. **Answer-guessing:** k = 500 answers from Gemini 1.5 Pro; AlphaProof refuted 99 % (P1), 98 % (P2) and only 7 % (P6) of wrong candidates in a 10-minute search each **[Paper]** (Methods, "Answer guessing") — see Corrections.
4. **Caveat register** for Work 1 (compute, human formalisation, IMO scoring, contamination checks, no error bars): [04 §12](04-nature-paper-walkthrough.md).
5. **Work 2 trusted base:** ≈19,000 lines of specification/definitions + ≈8,000 lines of semantics + 23 symbol-table addresses; Lean's kernel checks the ≈6.3 million proof lines **[Report]** — [06 §5, §11](06-code-report-walkthrough.md).
6. **Hooks:** the live report says 55 routines are verified as machine code, with zero non-panic hooks and only 18 Rust panic entry points overridden; an earlier version had 39 hooks, per [The Frontier Wire](https://thefrontierwire.com/articles/alphaproof-code-signal-verification/) — [06 §12](06-code-report-walkthrough.md).
7. **`sorry` (Lean's "proof omitted" placeholder):** the repository's PAPER_MAP says no headline or main-body theorem uses it; 17 non-default mutation stubs remain open; no disproof of the mutants is on `main` **[Repo]** — [06 §11–12](06-code-report-walkthrough.md).
8. **Computational theorem limits:** classical adversaries only; one clause conditional on an unproved hypothesis (`KeyIndRoGap`); a MAC-forgery term whose bound reaches 1 at about 4.5 × 10⁸ queries **[Report]** — [05 §6](05-signal-and-crypto-primer.md), [06 §5](06-code-report-walkthrough.md).
9. **Symbolic guarantees** are modelled with a perfect-cryptography abstraction; the report says a replayed prekey message counts as the same session, so its forward-secrecy theorems "do not rule out" the replay-based loss of forward secrecy described in prior work **[Report]** §5.1.6 — [06 §5](06-code-report-walkthrough.md).
10. **Effort:** five people, four weeks, over six million lines of Lean; "the majority of our effort went not into proofs but into specifications" **[Report]** §7. The four weeks include specification work (correction below).
11. **Reproduction:** the README says checking takes "several hours, ~15–34 GiB peak RAM" and needs Lean v4.35.0 per `lean-toolchain`; the comparator script is Linux-only **[Repo]** — [06 §14](06-code-report-walkthrough.md). We did not rebuild it.
12. **Tool drift:** the standalone `comparator` (the report's final gatekeeper) is archived; its function moved into Lean core as `lake comparator` as of v4.35.0 **[Standard]** — [09 §6](09-lean-run-log.md).
13. **Comparison:** the eight systems in [07](07-comparison-table.md) use different benchmarks, budgets and sampling rules; the table cannot be used to rank them. Most claims are vendor/self-reported; we found no independent replication of any of them.
14. **[Run] evidence:** Lean 4.36.0 compiled a small proof and rejected a broken one in a throw-away Docker container ([09](09-lean-run-log.md)); the JDK 25.0.3 (Temurin) `X25519` and `ML-KEM-768` demos succeeded ([05 §3–4](05-signal-and-crypto-primer.md)).

## 7. Corrections (§Corrections)

Corrections made to the earlier collection during this pass (each re-checked against the primary source on 2026-11-28):

| # | File | What was wrong | Correct statement and source | Status |
|---|---|---|---|---|
| C1 | [../02-mathematical-alphaproof.md](../02-mathematical-alphaproof.md) §5 and line 7 | Said the paper gives no exact count and that "500 candidate answers" was unsupported | Methods, "Answer guessing": "We generated k = 500 answers"; the main text says "hundreds of candidate answers" ([PMC text](https://pmc.ncbi.nlm.nih.gov/articles/PMC12999475/)) | **Edited** |
| C2 | Same, §5 | Said AlphaProof "refuted most wrong candidates" | Methods: it "disproved 99% of incorrect Gemini-generated candidates for P1, 98% for P2 and 7% for P6" within a 10-minute search per candidate — so *most* is true only for P1 and P2 | **Edited** |
| C3 | Same, §5 | "Two 4.5-hour sessions" presented as background | Kept, but now labelled as our background knowledge, not stated in the paper and not re-verified against IMO regulations | **Edited** |
| C4 | [../00-index.md](../00-index.md) "Second-review verdict" | Listed the "500 candidate answers" as an unsupported claim that had been corrected | k = 500 is supported (C1); line rewritten | **Edited** |
| C5 | [../04-evidence-and-interpretation.md](../04-evidence-and-interpretation.md) | Said the four weeks were "the five-person proof phase after specifications and tooling existed (the semantics and workflow predate it)" | Report §7: the five people spent the four weeks "directing specification work and launching proof campaigns"; early in the project source changes "required large proof repairs" and "Better program-semantics infrastructure later reduced this". Whether the AArch64 semantics predated the four weeks is not stated (unknown) ([report §7](https://google-deepmind.github.io/code-verification/)) | **Edited** |

Findings recorded here but **not** edits to existing files:

| # | Finding | Where detailed |
|---|---|---|
| F1 | The Nature main text says "Detailed subject performance is presented in Extended Data Fig. 3 and Supplementary Table 1", but Extended Data Fig. 3 is the TTRL-ablation figure; per-subject scaling is Extended Data Fig. 4 (probable typo in the paper) | [04 §6](04-nature-paper-walkthrough.md) |
| F2 | The Extended Data Fig. 7–9 captions refer to "section 6.4", which does not match a numbered section in the HTML we read (it may refer to the Supplementary Information, which we did not open) | [04 §11](04-nature-paper-walkthrough.md) |
| F3 | The vendor blog's "just one percent of the codebase" has no match for "one percent" or "1%" in the report HTML | [06 §13](06-code-report-walkthrough.md) |
| F4 | The blog's "first … by any method" wording is stronger than the report's own, whose related-work section discusses earlier verified implementations; the report says it replicates the state of the art at the symbolic level and connects it to the assembly implementation "for the first time" | [06 §13](06-code-report-walkthrough.md) |
| F5 | The earlier collection's statement that Context7 documentation was consulted cannot be re-verified and should not be relied on (the earlier index already carries this warning) | [../00-index.md](../00-index.md) |
| F6 | The earlier collection's Frontier Wire "37 → 27" hook count is consistent with the article; both numbers refer to older report versions than the live HTML (zero non-panic hooks) | [06 §12](06-code-report-walkthrough.md) |
| F7 | The `comparator` tool named by the report is archived in favour of `lake comparator` (Lean ≥ v4.35.0), while the repository's `lean-toolchain` is v4.35.0 | [09 §6](09-lean-run-log.md) |

## 8. What we could not verify (§Not verified)

**Nature paper (Work 1)**
* The **Supplementary Information** (Tables 1–7, Figs 1–6) and **Supplementary Data 1** (pseudocode) were not opened; per-subject numbers and hyper-parameters in them are unchecked ([04 §11](04-nature-paper-walkthrough.md)).
* The **peer-review file** was not read; only the reviewers' names appear in the paper.
* The **total TPU count for the IMO runs** is not stated in the text we read (unknown).
* Why some Table 1 percentages are not simple fractions of the benchmark sizes (unknown; we did not find the explanation).
* No independent re-run of AlphaProof (weights and training code are not released; access is by application), so every benchmark and IMO number is the authors' own.
* The independent judges' grading (Gowers and Myers) is reported by the authors and DeepMind; we did not see independent documentation.

**AlphaProof Code (Work 2)**
* **No proof was rebuilt or replayed.** The README's cost ("several hours, ~15–34 GiB peak RAM") was not tested; `lake comparator` and `leanchecker` were not run on the repository.
* The DeepMind-hosted **PDF** of the report was not read or compared with the live HTML (the HTML may change).
* Report references [7], [28], [40], [78], [107] and the report's size comparisons to other verification projects (e.g. Fermat's Last Theorem formalisation at ~13 million lines, Prime Number Theorem at 25,000 lines) were not opened.
* The Arquint et al. (Go/Java, WireGuard) description comes only from the report's related-work section.
* Whether the **AArch64 semantics predated** the four weeks; the **total cost** of the agent campaigns; whether Signal's team **audited** the ≈27,000-line trusted base — none is stated (unknown).
* No independent review of the report and no independent replication were found (inference from absence: we did a limited search, not an exhaustive one).
* The Signal side: the PQXDH specification is Revision 3 (2023-05-24, last updated 2024-01-23); whether the binary's behaviour tracks later revisions is unknown. Arm architecture documentation returned HTTP 403 to our client, so AArch64 is described only through the report.

**Comparison and tools**
* The Kimina-Prover GitHub URL we tried returned 404, so its repository status is unverified (the Hugging Face page was reachable).
* IMO-coordinator certification of the 2025 results claimed by Seed-Prover and Aristotle is unknown; no independent replication of any comparison system was found.
* The Science DOI for the AlphaZero paper (10.1126/science.aar6404) returned HTTP 403 to our client (a publisher bot-block, not a bad DOI; title and venue were verified through Crossref). We therefore rely on the [arXiv:1712.01815](https://arxiv.org/abs/1712.01815) abstract for the AlphaZero background in [03 §3](03-search-learning-and-metrics.md), and we cite the Science article only as the published version.
* **Java verification tools** (KeY, OpenJML, VerCors) were checked for maintenance only (GitHub API, 2026-11-28); they were **not investigated or evaluated**, and we make no recommendation about them ([08 §6.3](08-engineering-relevance.md)).
* TLS hybrid key exchange in the JDK (JEP 527) was read from the JEP page only; not tested.
* **No Mathlib-dependent proof was run** (our Lean run used core Lean only; [09](09-lean-run-log.md)).

## 9. What was run in this task (summary; details in the linked files)

| What | Where | Result |
|---|---|---|
| Lean 4.36.0 in Docker (core only; no Mathlib): a proof that compiles, a broken proof that is rejected, and a `sorry` demonstration | [09](09-lean-run-log.md) | Outputs recorded literally; temp files removed (§7 of 09) |
| Python (standard library only, in memory): toy Diffie–Hellman (p = 23), 2⁻⁶⁴ arithmetic, PUCT selection toy, pass@k and TPU-day ratios | [03](03-search-learning-and-metrics.md), [05](05-signal-and-crypto-primer.md) | Numbers in those files |
| `jshell` on JDK 25.0.3 (Temurin): X25519 key agreement and ML-KEM-768 via `javax.crypto.KEM` | [05 §3–4](05-signal-and-crypto-primer.md) | Secrets equal on both sides (32 bytes); ML-KEM-768 ciphertext 1,088 bytes |
| `gh api` and `curl` checks of repository metadata and URL status | [07 §5](07-comparison-table.md), [08 §6](08-engineering-relevance.md), [09 §6](09-lean-run-log.md) | Dates recorded in the tables |

## 10. Maintenance evidence for tools named anywhere in this collection (checked 2026-11-28)

| Tool | Evidence | Where used |
|---|---|---|
| Lean 4 | Release v4.36.0 (2026-11-16); last push 2026-11-28 | [02](02-lean-and-formal-statements.md), [09](09-lean-run-log.md) |
| Mathlib | Last push 2026-11-28; Apache-2.0 | [02 §4](02-lean-and-formal-statements.md) |
| elan | Release v4.4.0 (2026-11-18) | [09](09-lean-run-log.md) |
| Theorem Proving in Lean 4 | Last push 2026-11-23 | [02](02-lean-and-formal-statements.md) |
| `lake comparator`, `lake check`, `leanchecker` | Built into Lean core (comparator since v4.35.0; leanchecker since v4.28.0); standalone repos archived | [09 §6](09-lean-run-log.md) |
| *Not recommended as current:* Functional Programming in Lean | Source repository last pushed 2024-02-06 | [02](02-lean-and-formal-statements.md) |
| *Unevaluated candidates only:* KeY, OpenJML, VerCors | Pushed 2026-11-28, 2026-11-24, 2026-11-27; none archived | [08 §6.3](08-engineering-relevance.md) |

---
Back to the earlier short guide: [../00-index.md](../00-index.md).
