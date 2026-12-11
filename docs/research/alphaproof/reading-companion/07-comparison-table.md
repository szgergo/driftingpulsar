# 07 — AlphaProof vs AlphaProof Code vs AlphaGeometry vs other published Lean provers

> **Purpose:** put the two works you are reading into context without over-claiming. Only systems with a primary source we opened in this task are included. **All "claims" are the claimants' own unless the "Label" column says otherwise.** None of the numbers below should be read as a leaderboard (see §3).
> **Checked:** 2026-11-28 (arXiv abstract pages via the arXiv API; repositories via `gh api`; URLs via HTTP status).
> **Label legend:** **[Paper]** peer-reviewed article's own claim · **[Preprint]** arXiv preprint by the developers (not peer reviewed as far as we found) · **[Vendor]** company blog/announcement · **[Independent]** evaluated by parties unaffiliated with the developers · **[Inference]** our reasoning.
> **Terms (explained at first use):** *Lean 4* = a proof assistant and programming language whose kernel (a small checker) validates proofs (see [02](02-lean-and-formal-statements.md)); *Mathlib* = the community mathematics library for Lean; *miniF2F*, *PutnamBench*, *formal-imo* = benchmark sets of formalised competition problems ([03 §7](03-search-learning-and-metrics.md)); *pass@k* = fraction solved when the system gets k attempts ([03 §7.1](03-search-learning-and-metrics.md)); *IMO* = International Mathematical Olympiad.

---

## 1. The comparison table

| # | System (maker) | Date of primary source | Kind of task | What the primary source claims (quoted from the source we opened) | Label | Available artefacts and maintenance (checked 2026-11-28) |
|---|---|---|---|---|---|---|
| 1 | **AlphaProof** (Google DeepMind) — [Nature 651(8106):607–613](https://doi.org/10.1038/s41586-025-09833-y), [full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC12999475/) | Published online 2025-11-12 (Crossref); the IMO 2024 result was announced earlier in a [2024 blog](https://deepmind.google/blog/ai-solves-imo-problems-at-silver-medal-level/) | Prove formal Lean 4 statements; RL + tree search + test-time RL | Abstract: "solved three out of the five non-geometry problems" at IMO 2024; Table 1: 99.6% miniF2F-test, 58.3% formal-imo, 56.1% PutnamBench-test at the largest budget (500 TPU-days per problem for the last row) | **[Paper]** (peer-reviewed, authors are the developer). Two independent expert judges (Gowers, Myers) scored the IMO 2024 solutions under an agreement (paper's Methods) | The paper offers pseudocode (Supplementary Data 1, not opened by us) and Extended Data; interactive access [requires a Google Forms application](https://deepmind.google/alphaproof) (page returns HTTP 200); we found no downloadable weights. Training "likely beyond the reach of most academic research groups" (the paper's own words) |
| 2 | **AlphaProof Code** (Google DeepMind, Google) — [technical report](https://google-deepmind.github.io/code-verification/), [repository](https://github.com/google-deepmind/code-verification) | 2026-11-10 (live page); repo last push 2026-11-20 | *Not* competition mathematics: prove security properties of a compiled Signal implementation, with agents writing Lean proofs against a human-approved specification | "about 6.3 million lines of machine-checked Lean proof code, resting on about 27,000 lines of trusted specifications and AArch64 semantics" | Technical report, **not peer reviewed**; vendor announcement ([blog](https://deepmind.google/blog/introducing-alphaproof-code/)) is stronger in wording than the report ([06 §13](06-code-report-walkthrough.md)). We found no independent replay | Repo not archived; Apache-2.0 per README, GitHub API reports `NOASSERTION`; Lean pin v4.35.0; build takes hours and 15–34 GiB RAM per README ([06 §14](06-code-report-walkthrough.md)) |
| 3 | **AlphaGeometry** (Trinh et al., Google DeepMind) — [Nature 625:476–482](https://doi.org/10.1038/s41586-023-06747-5), [PMC10794143](https://pmc.ncbi.nlm.nih.gov/articles/PMC10794143/) | 2024-01-17 | Euclidean geometry olympiad problems; **not Lean** — a specialised symbolic geometry engine plus a language model | Neuro-symbolic system trained on synthetic data without human demonstrations; "25 of 30" olympiad geometry problems solved vs the previous best of 10 (as read earlier in this task from the article's abstract) | **[Paper]** (peer-reviewed; developer-authored) | Not re-checked for code in this pass |
| 4 | **AlphaGeometry 2 (AG2)** (Google DeepMind) — [arXiv 2502.03544](https://arxiv.org/abs/2502.03544) | v1 2025-02-05; v3 2025-12-08 | Same domain, improved (Gemini-based language model, wider formal language) | Coverage of IMO 2000–2024 geometry problems "from 66% to 88%"; overall solving rate "to 84% on all geometry problems over the last 25 years, compared to 54% previously"; "AG2 was also part of the system that achieved the silver-medal standard at IMO 2024" | **[Preprint]** (developer-authored) | Repo [google-deepmind/alphageometry2](https://github.com/google-deepmind/alphageometry2): Apache-2.0, last push 2026-01-07 (`gh api`) |
| 5 | **DeepSeek-Prover-V2** (DeepSeek) — [arXiv 2504.21801](https://arxiv.org/abs/2504.21801), [repo](https://github.com/deepseek-ai/DeepSeek-Prover-V2) | v1 2025-04-30; v2 2025-07-18 | Lean 4 theorem proving by one large language model; subgoal decomposition from DeepSeek-V3 and RL | "88.9% pass ratio on the MiniF2F-test and solving 49 out of 658 problems from PutnamBench"; introduces ProverBench (325 problems, 15 from AIME 2024–25 of which 6 solved) | **[Preprint]** (developer-authored; open weights allow independent testing) | Repo last push 2025-07-18 (static release; ~1.3k stars), licence `NOASSERTION` in API; weights on Hugging Face (HTTP 200 on the model page earlier in this task). We found no independent re-evaluation |
| 6 | **Kimina-Prover Preview** (preprint; first authors Haiming Wang, Mert Unsal; author affiliations not extracted by us — the distilled models are hosted under the Hugging Face organisation `AI-MO`) — [arXiv 2504.11354](https://arxiv.org/abs/2504.11354) | 2025-04-15 | Lean 4 whole-proof generation; RL on Qwen2.5-72B | "new state-of-the-art on the miniF2F benchmark, reaching 80.7% with pass@8192"; "We open source distilled versions with 1.5B and 7B parameters" | **[Preprint]** | Hugging Face model [AI-MO/Kimina-Prover-Preview-Distill-7B](https://huggingface.co/AI-MO/Kimina-Prover-Preview-Distill-7B) returns HTTP 200. Its GitHub project URL we tried returned 404, so repository status is **unverified** |
| 7 | **Seed-Prover** (ByteDance Seed) — [arXiv 2507.23726](https://arxiv.org/abs/2507.23726), [repo](https://github.com/ByteDance-Seed/Seed-Prover) | v1 2025-07-31; v2 2025-08-01 | Lean 4 "lemma-style whole-proof reasoning model" + Seed-Geometry | "proves 78.1% of formalized past IMO problems, saturates MiniF2F, and achieves over 50% on PutnamBench"; "fully prove 5 out of 6 problems" at IMO 2025 | **[Preprint]** (developer-authored). Whether the IMO coordinators certified the 2025 result: **unknown** to us | Repo Apache-2.0, last push 2026-02-13 (`gh api`), ~443 stars |
| 8 | **Aristotle** (Harmonic) — [arXiv 2510.01346](https://arxiv.org/abs/2510.01346) | v1 2025-10-01; v2 2025-10-10 | Lean search + informal-reasoning lemma generator + geometry solver | "gold-medal-equivalent performance on the 2025 International Mathematical Olympiad problems" (abstract); the repository README states "Aristotle achieved gold medal performance, solving 5 problems" and contains "the lean statement files and proofs for Problems 1-5" (checked via `gh api`, 2026-11-28) | **[Preprint]**, company-authored. IMO certification: **unknown** | Statements/proofs for P1–5 in [harmonic-ai/IMO2025](https://github.com/harmonic-ai/IMO2025) (HTTP 200; last push 2025-07-30). The product/system itself is not in a public repo we found |

**Not included (no primary source opened):** other IMO-2025 announcements (e.g. natural-language-only systems), and any third-party "wiki" summaries; we deliberately excluded aggregator sites such as aiwiki.ai as non-authoritative.

---

## 2. What differs between them, in plain terms

| Dimension | AlphaProof (2025) | AlphaProof Code (2026) | AlphaGeometry / AG2 | DeepSeek / Kimina / Seed / Aristotle |
|---|---|---|---|---|
| Goal | Prove formal maths statements (competition level) | Prove security of a real binary against an approved spec | Geometry problems (a niche, highly structured domain) | Prove formal maths statements (competition level) |
| Who writes the statement? | Humans (benchmarks, IMO problems); an LLM autoformaliser produced ~80M extra training problems | Humans + agents write the specification; humans must approve it | Fixed geometry language | Humans (benchmarks) |
| Who finds the proof? | A network guided tree search; plus per-problem test-time RL (TTRL) | Teams of general-purpose LLM coding agents | Symbolic engine + language model | LLM generating whole proofs and/or lemma sequences, checked by Lean |
| Checker | Lean kernel | Lean kernel plus `comparator` against a held-out spec | AG1/AG2 symbolic engine (not Lean) | Lean kernel |
| Training compute disclosed | Yes: ~80,000 TPU-days main RL and ~100,000 TPU-days autoformalisation (paper's Methods) | No total disclosed (**unknown**) | Not compared here | Mostly not compared here (**unknown** to us) |
| Peer review | Nature | None found | AG1: Nature; AG2: none found | None found (preprints) |

**Why AlphaProof Code is a different kind of work [Inference]:** it re-uses the *idea* "an AI proposes, Lean checks", but the thing proved is a software-security statement. We found **no statement in the report that AlphaProof Code uses the AlphaProof model** (the existing [00-index.md](../00-index.md) also says this is not established). Its agents are "powered by Gemini 4 Carbon" (**[Report]** §7), and the report does not discuss RL/TTRL of the Nature paper. Do not transfer the Nature paper's benchmark numbers to the report or vice versa.

---

## 3. Why you cannot rank them from this table (the warning that matters)

1. **Different datasets and splits.** AlphaProof's Table 1 uses miniF2F **test** (with its corrected statements), a 258-problem **formal-imo**, and a **189-problem PutnamBench-test subset** (even years from 1990). DeepSeek's abstract reports solving 49 of **658** PutnamBench problems (49/658 ≈ 7.4%, our arithmetic). In the Nature paper's Table 1, DeepSeek-Prover-V2's Putnam figure is **5.3%**, "recalculated based on the publicly available proofs" on the paper's subset — the paper says "these may differ from figures reported by those systems for the full PutnamBench" (Table 1 footer). 5.3% of 189 is about 10 problems (**[Inference]**, arithmetic).
2. **Different compute budgets.** Kimina's 80.7% is at pass@8192 (8,192 attempts per problem). AlphaProof's 96.3% is at 2 TPU-minutes per problem and 99.6% at 500 TPU-days per problem. Table 1's footer says the budget "is an inference-time budget only that does not include the amortized cost of the main RL training loop" and "direct comparison should therefore be made with caution" (**[Paper]**). See [04 §7](04-nature-paper-walkthrough.md) for our implied-total-compute arithmetic.
3. **Different problem versions and formalisations.** "5/6 IMO 2025" claims by different teams used each team's own formalisation of the statements (we did not verify whether they match each other). The IMO 2024 AlphaProof result used expert-made formalisations reviewed with the judges ([04 §8](04-nature-paper-walkthrough.md)).
4. **Different evidence tiers.** One system's number is peer-reviewed, others are preprints; **none has, as far as we found, been independently replicated end to end** — [Inference] from absence of evidence in our searches, not a proof of absence.
5. **Benchmark contamination.** Problems and solutions on the internet may have leaked into training data; each paper has its own mitigation (the Nature paper's data-separation procedure is in [04 §4](04-nature-paper-walkthrough.md)); we cannot compare mitigations across papers.
6. **A saturated benchmark carries little signal.** Seed-Prover says it "saturates MiniF2F"; AlphaProof's miniF2F-valid is 100% proved (ED Table 2 notes). Differences at ≥ 95% say little about difficulty (**[Inference]**).

---

## 4. What the table suggests (inference, flagged)

* **[Inference]** By late 2025 several groups published systems that solved most of a standard competition benchmark in Lean; the research frontier moved to (a) IMO-level whole problems, (b) formalisation (statement faithfulness), and (c) how to spend inference compute. The existence of five apparently independent developer groups (DeepMind, DeepSeek, the Kimina authors, ByteDance, Harmonic) is evidence the *approach* is reproducible *in principle*; it is not evidence that any particular number is reproducible.
* **[Inference]** None of these proves anything about everyday software correctness. AlphaProof Code is the only entry on software; and it targets a single library with a narrow environment ([06 §11](06-code-report-walkthrough.md)).
* **Open-source availability matters for scrutiny:** DeepSeek and Kimina (distilled) release weights, ByteDance and Google release repositories; AlphaProof offers application-only access. That means *outside testing* is easiest for the first group. We did not find a third-party test of any of them (**unknown**).

---

## 5. Recommending tools?

None of the AI provers above is recommended for adoption by this research: they are research artefacts, and (except Seed-Prover and AG2) their repositories show no recent updates. If you want to experiment, the maintained, boring foundation is **Lean 4 + Mathlib + `elan`** (evidence and dates in [09 §6](09-lean-run-log.md): Lean v4.36.0 released 2026-11-16; Mathlib latest commit 2026-11-28; elan v4.4.0 released 2026-11-18). See [08](08-engineering-relevance.md).

---

## 6. Primary sources used in this file (all opened 2026-11-28)

* AlphaProof (Nature): <https://doi.org/10.1038/s41586-025-09833-y>, <https://pmc.ncbi.nlm.nih.gov/articles/PMC12999475/>.
* AlphaProof Code: <https://google-deepmind.github.io/code-verification/>, <https://github.com/google-deepmind/code-verification>.
* AlphaGeometry: <https://doi.org/10.1038/s41586-023-06747-5>; AG2: <https://arxiv.org/abs/2502.03544>.
* DeepSeek-Prover-V2: <https://arxiv.org/abs/2504.21801>; Kimina-Prover Preview: <https://arxiv.org/abs/2504.11354>; Seed-Prover: <https://arxiv.org/abs/2507.23726>; Aristotle: <https://arxiv.org/abs/2510.01346>.
* Benchmarks (existence checked; contents not re-read here): miniF2F <https://arxiv.org/abs/2109.00110>; PutnamBench <https://arxiv.org/abs/2407.11214> and <https://github.com/trishullab/PutnamBench>.

Next: [08 — engineering relevance](08-engineering-relevance.md).
