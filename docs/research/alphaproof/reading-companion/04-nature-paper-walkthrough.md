# 04 — Section-by-section walk-through of the Nature paper

**Paper:** T. Hubert et al., "Olympiad-level formal mathematical reasoning with reinforcement learning", *Nature* 651(8106):607–613; published online 2025-11-12 ([Crossref](https://api.crossref.org/works/10.1038/s41586-025-09833-y); DOI [10.1038/s41586-025-09833-y](https://doi.org/10.1038/s41586-025-09833-y)). Full text read for this file at [PMC12999475](https://pmc.ncbi.nlm.nih.gov/articles/PMC12999475/) (re-read on 2026-11-28; section names below are the page's own headings).

> **Label legend:** **[Paper]** = the paper's own claim (peer-reviewed, but authored by the builders) · **[Independent]** = not by the builders · **[Vendor]** = company blog · **[Inference]** = our reasoning/arithmetic · **[Projection]** = forecast.
> **Prerequisites:** [02 Lean/formal statements](02-lean-and-formal-statements.md) and [03 search/RL/metrics](03-search-learning-and-metrics.md). Jargon is re-explained in parentheses at first use below.
> **Not opened:** the Supplementary Information PDF (605.8 KB: Supplementary Tables 1–7 and Figs 1–6, per the page) and Supplementary Data 1 (pseudocode zip). Where the paper says "see Supplementary Table N", we could not check it.

---

## 0. The paper in 60 seconds

1. **What:** AlphaProof, a system that finds proofs written in **Lean** (a proof-checking programming language; the checker is called the *kernel*) for maths-competition problems, trained by **reinforcement learning (RL)** (learning by trial, error and a reliable pass/fail signal).
2. **Key trick:** problems are translated automatically from English into Lean (*autoformalization*), giving ~80 million practice problems; Lean's checker is the referee. For hard targets it then does **test-time RL (TTRL)** (generating and training on many easier variants of the one target problem while solving it).
3. **Headline results [Paper]:** state of the art on three formal benchmarks (Table 1), and at the 2024 International Mathematical Olympiad (IMO) a combined system scored 28/42, "one point below the gold-medal threshold", with AlphaProof solving 3 of the 5 non-geometry problems.
4. **Costs [Paper]:** ~80,000 TPU-days for main RL; ~100,000 TPU-days for autoformalization; 2–3 days of TTRL per solved IMO problem.
5. **Biggest caveats:** multi-day compute per hard problem; humans formalised the IMO problems; single IMO event; no error bars in Table 1; training scale beyond most labs (the paper itself says so).

---

## 1. Abstract

**What it claims (**[Paper]**, Abstract):** AlphaProof is an "AlphaZero-inspired" RL agent; it uses millions of auto-formalised problems; for the hardest problems it uses TTRL; it improves the state of the art on historical competition benchmarks; at IMO 2024 it "solved three out of the five non-geometry problems, including the competition's most difficult problem", and — "to our knowledge" — this is the first time an AI system reached any medal-level performance at the IMO (the Discussion repeats this wording).

**How to read it:** "to our knowledge" and "any medal-level" are careful phrases. "Three out of five non-geometry problems" excludes geometry (P4), which was solved by a *different* system (AlphaGeometry 2; see §8 below), and does not say the system worked from the problems as printed — they were *formalised by humans* (see §8).

---

## 2. Main text — introduction (before the "AlphaProof" heading)

**Claims (**[Paper]**):**
* Formal languages turn mathematics into "an interactive, verifiable domain" in which reasoning "can be simulated, experimented with and learned"; RL is a natural fit; the AlphaZero family is cited as precedent (AlphaZero is ref. 2: Silver et al., *Science* 2018, DOI [10.1126/science.aar6404](https://doi.org/10.1126/science.aar6404)).
* Informal LLM-based reasoning has a limit: "This lack of guaranteed correctness limits their reliability for validating mathematical claims".
* Contribution list: AlphaProof, "an AlphaZero-inspired agent that learns to find formal proofs through RL by training on millions of auto-formalized problems", plus TTRL.

**How to interpret:** this motivates *why Lean*: the pass/fail signal is exact, so RL cannot be fooled by plausible-sounding but wrong text. (**[Inference]**: this does not remove the formal-statement fidelity problem — a wrong *statement* still verifies perfectly; see [02 §1–3](02-lean-and-formal-statements.md).)

---

## 3. Main text — "AlphaProof" (sub-headings: The Lean RL environment · Prover agent · Training · Inference)

### 3.1 The Lean RL environment — Fig. 1a; Extended Data Fig. 1

* **Claim [Paper]:** the *tactic mode* of Lean (stepwise proof construction; a **tactic** is a command such as `intro` or `simp` that transforms the current goal) is cast as an RL environment. A *state* is the complete logical context at a step (hypotheses plus remaining goals); an *observation* is that state as a pretty-printed string; an *action* is a tactic as text; a *transition* is Lean attempting the tactic (ED Fig. 1 caption).
* **The paper's own tiny example (Methods, "Lean environment"):** the theorem `∀ P Q, P ∧ Q → Q ∧ P` ("for all propositions P and Q, if both hold then Q and P hold") is proved by the term `fun P Q ⟨hp, hq⟩ ↦ ⟨hq, hp⟩`, or by tactics `intro P Q h; simp [h]`. The text says it is "ultimately this 'term mode' that Lean's trusted kernel consumes to verify the correctness of a proof". (We ran a comparable core-Lean example — not this one, and no Mathlib — in [09-lean-run-log.md](09-lean-run-log.md).)
* **Java analogy:** the environment is like a compiler-in-a-loop: each tactic is a candidate edit; the compiler either accepts it (new state) or rejects it (error). The *kernel* is the small, final type checker — the equivalent of the bytecode verifier.
* **Evidence level:** description of design, no numbers.

### 3.2 Prover agent — Fig. 1b, 1c

* **Claims [Paper]:** a 3-billion-parameter encoder–decoder transformer takes a tactic state and returns N promising tactics and a value ("a value estimating proof difficulty", Fig. 1b); a tree search "inspired by AlphaZero" uses these outputs; "key adaptations for formal theorem proving" are an AND–OR tree ("must all be solved"), sampled actions (from Sampled MuZero, ref. 18) and **progressive sampling** (gradually widening the set of candidate tactics at promising nodes).
* **Numbers explained:** *3 billion parameters* = 3×10⁹ adjustable weights; for scale (our context, **[Inference]**), that is small relative to the largest language models, so the compute cost is dominated by the volume of search and training, not model size.
* **Where the details live:** Methods → Prover agent → "Proof network", "Tree search algorithm" (selection, expansion, backpropagation); hyperparameters in Supplementary Table 3 (not opened).
* See [03 §2](03-search-learning-and-metrics.md) for a worked toy of the selection rule.

### 3.3 Training — Fig. 2a; Extended Data Fig. 2

* **Claims [Paper]:** three stages — pre-training; SFT (*supervised fine-tuning*: training on labelled examples) on Mathlib; main RL. The *matchmaker* assigns problems and compute budgets to distributed *actors* (workers that run searches), "randomly tasking them to either prove or disprove each statement". Lean-verified outcomes — "a proof, a disproof or a timeout" — are "grounded feedback". The network "move[s] far beyond imitating existing proofs".
* **Evidence in the main text:** none yet (numbers come later); Extended Data Fig. 2 shows an autoformalization example; Extended Data Table 1 gives its quality (60% pass@1 on 50 IMO problems; 64% on 50 Putnam problems; subject rates in [03 §5](03-search-learning-and-metrics.md)). These were rated by "an internal panel of approximately three Lean experts" (Methods) — **an internal, small panel, not an independent audit** (**[Inference]**).

### 3.4 Inference — Fig. 2b

* **Claims [Paper]:** two complementary scaling methods "both initialized from its main RL-trained agent": (1) more tree-search budget; (2) TTRL, "a bespoke curriculum of synthetic problem variants (for example, simplifications or generalizations)".
* **Interpretation:** (1) is "run the same program longer"; (2) is "retrain a specialist copy of the program on a custom practice set, then run it". The second one costs vastly more (Fig. 4).

---

## 4. "Benchmarks"

**Claims [Paper]:** three suites, "all manually formalized in Lean": a **corrected** miniF2F ([arXiv:2109.00110](https://arxiv.org/abs/2109.00110); high-school competitions); **formal-imo** (258 historical IMO problems excluding geometry; 107 algebra, 77 combinatorics, 74 number theory); **PutnamBench** (undergraduate Putnam competition) with a held-out **PutnamBench-test** of 189 problems from even-numbered years 1990 onwards. "Rigorous data separation was maintained throughout all training phases."

**Reading notes:**
* *Held-out* means not used for training or tuning. Using even years as the test set is a clean, checkable split rule.
* "Corrected miniF2F" means the authors fixed mis-formalised problems ("disprovable statements, or statements with contradictions in its hypothesis", Methods → Standard benchmarks). That is good hygiene, but it means AlphaProof's miniF2F numbers are on a **different version** than other systems' (the paper's Table 1 note says so).
* PutnamBench subject counts (algebra 78, analysis 57, number theory 33, geometry 20, linear algebra 18) sum to 206, more than 189, because "PutnamBench assigns to each one or more subjects" (Methods). Do not use them as a partition.
* formal-imo is built by the authors themselves; the repository exists ([google-deepmind/formal-imo](https://github.com/google-deepmind/formal-imo), Apache-2.0, not archived, last push 2026-04-23 — GitHub API checked 2026-11-28), so *anyone can re-check the statements*. It is not yet an independently used benchmark (**[Inference]**: we found no independent use in this task, but did not search for it).

---

## 5. "Main RL progress" — Fig. 3

**Claims [Paper]:** main RL took "approximately 80,000 tensor processing unit (TPU) days of training (equivalent to, for instance, 4,000 TPUs utilized for 20 days)". Three panels:
* **3a:** on the *training* set (auto-formalised problems), the fractions proved (green), disproved (red) and undecided (blue) over compute — the undecided share shrinks. Interpretation: learning is happening, but this panel is **training-set performance** and so is not evidence of generalisation by itself.
* **3b:** on *held-out* sets (miniF2F-valid, formal-imo, PutnamBench-test) at 4,000 simulations, solve rates rise through training, starting from the SFT model (the "0-TPU-day point"). This is the generalisation evidence. Note it uses **miniF2F-valid**, not miniF2F-test.
* **3c:** number of tree-search simulations (log scale) needed for a given solve rate on formal-imo at different checkpoints. "The final agent solves approximately 30% of problems with only 300 simulations, a level of performance that earlier agents could not reach even with vastly more search."

**Interpretation (mid-level maths):** a log-scale x-axis means each gridline is a multiplication (×10), so "300 vs vastly more" could mean orders of magnitude. The paper's reading: "the large computational cost of RL training is transformed into inference-time efficiency" (verbatim from the section). We did not extract the exact curve values; the figure itself must be read from the paper.

**Caveat:** Fig. 3 shows one training run (we found no mention of multiple runs).

---

## 6. "Inference-time scaling" — Fig. 4; Extended Data Table 2, Fig. 3, Fig. 4

**Claims [Paper]:**
* **4a (search):** "The agent's learned search policy enabled a strong performance baseline even with low inference budgets (for example, 2 minutes per problem on 1 TPU)"; "scaling the search from 2 TPU minutes to 12 TPU hours boosted solve rates by over 10 absolute percentage points on the formal-imo and PutnamBench-test".
* **4b (TTRL):** "rapid initial gains, solving many new problems within the first 50 TPU days", and "an additional 15 absolute percentage points on both formal-imo and PutnamBench-test compared with a 12 TPU hours search".
* **Axes differ on purpose:** 4a log TPU-**hours**; 4b linear TPU-**days**.
* **ED Fig. 3 (TTRL ablations):** more variants (from "Top 10" to "Top 100k") → higher final prove rate on targets; variants from the stronger Gemini 2.0 Flash gave a harder curriculum and a "notably higher prove rate" than Gemini 1.5 Flash (captions).
* **ED Fig. 4:** the same scaling broken down by subject.

**What "compute per problem" means (important):** both panels use "an average, calculated as the total TPU compute consumed during the evaluation, divided by the total number of problems in the benchmark" (Fig. 4 caption). Unpacking with the paper's numbers (our arithmetic, **[Inference]**; assumes the definition applies to the TTRL axis as written, which the caption says it does for "both panels"):

| Budget (average per problem) | Implied total over formal-imo (×258) | Implied total over PutnamBench-test (×189) | Solve rate formal-imo / Putnam (Table 1) |
|---|---|---|---|
| 2 TPU-minutes | 0.36 TPU-days (≈ 8.6 TPU-hours) | 0.26 TPU-days | 33.2% / 27.9% |
| 12 TPU-hours (0.5 TPU-day) | 129 TPU-days | 94.5 TPU-days | 43.7% / 39.4% |
| TTRL 50 TPU-days | 12,900 TPU-days | 9,450 TPU-days | 53.9% / 45.5% |
| TTRL 500 TPU-days | **129,000 TPU-days** | 94,500 TPU-days | 58.3% / 56.1% |

Observations (**[Inference]**):
1. The implied total for TTRL at 500 TPU-days/problem on formal-imo (129,000 TPU-days) is ~1.6× the paper's main-RL budget of ~80,000 TPU-days (129,000 / 80,000 = 1.61). Table 1's note says the budget excludes "the amortized cost of the main RL training loop", so the *full* cost of the top row is even larger.
2. Marginal cost per extra solved problem rises steeply. Treating percentages as fractions of 258 problems: 12 TPU-hr → TTRL 50 TPU-days adds ≈ +26 problems for ≈ 12,771 extra TPU-days (≈ 485 TPU-days per extra problem); 50 → 500 TPU-days adds ≈ +11 problems for ≈ 116,100 extra TPU-days (≈ 10,200 TPU-days per extra problem). For Putnam: ≈ 811 and ≈ 4,245 TPU-days per extra problem. (Caveat: the percentages are not exact integer fractions — see §7 — so treat these as orders of magnitude, not precise figures.)
3. This is the usual *diminishing returns* shape: the first 10× buys much more than the last 10×. It also says that the "58.3%" does not mean "cheap".

**Cross-reference slip (our finding):** Main text, "Final benchmark evaluation": "Detailed subject performance is presented in Extended Data Fig. 3 and Supplementary Table 1." But Extended Data Fig. 3 is the TTRL ablations figure; the per-subject figure is Extended Data Fig. 4 (captions verified on the page). **[Inference]** it is a typo in the paper; the substantive claims are unaffected.

---

## 7. "Final benchmark evaluation" — Table 1

**Table 1 (verbatim numbers, **[Paper]**):**

| System / compute | miniF2F-test | formal-imo | PutnamBench-test |
|---|---|---|---|
| GPT-F expert iteration (prior SOTA before IMO 2024) | 36.6% | – | – |
| Hypertree proof search | 41.0% | – | – |
| InternLM2-Math-Plus-7B | 43.4% | – | – |
| Kimina-Prover Preview (after IMO 2024) | 80.7% | – | 1.6% |
| DeepSeek-Prover-V2 (after IMO 2024) | 88.9% | – | 5.3% |
| **AlphaProof, 2 TPU-minutes** | 96.3% | 33.2% | 27.9% |
| **AlphaProof, 12 TPU-hours** | 97.7% | 43.7% | 39.4% |
| **AlphaProof + TTRL, 50 TPU-days** | 97.5% | 53.9% | 45.5% |
| **AlphaProof + TTRL, 500 TPU-days** | 99.6% | 58.3% | 56.1% |

**Notes quoted from the table footer:** others are "using the strongest reported result for each system, corresponding to their largest compute budgets"; "–" means "unavailable compute budgets or evaluation results"; the AlphaProof budget "is an inference-time budget only that does not include the amortized cost of the main RL training loop"; for other systems "direct comparison should therefore be made with caution, considering potential dataset differences"; for PutnamBench-test "scores for previous work were recalculated based on the publicly available proofs reported by each system ... these may differ from figures reported by those systems for the full PutnamBench".

**How to interpret, step by step:**
* **Headline reading:** on miniF2F-test the gap to previous systems is 96.3 vs 88.9 (DeepSeek-Prover-V2) — but different dataset versions; the miniF2F benchmark is near saturation (99.6%), so it no longer discriminates well (**[Inference]**; the paper itself says "near-perfect scores on the test split").
* **PutnamBench is where the gap is large:** 27.9% (2 TPU-minutes) vs 5.3% and 1.6%. But the other systems' scores were *recalculated by the AlphaProof authors from public proofs* on the authors' own split of 189 problems, so these two cells are the authors' reconstruction, not numbers published by those systems. For context, DeepSeek-Prover-V2's own paper reports 49 of 658 PutnamBench problems (≈ 7.4%, our arithmetic) — a different denominator and split ([arXiv:2504.21801](https://arxiv.org/abs/2504.21801), abstract read via the arXiv API; see [07](07-comparison-table.md)).
* **Per-step gains** (our arithmetic): formal-imo +10.5, +10.2, +4.4 points per step of ×360, ×100, ×10 compute; Putnam +11.5, +6.1, +10.6. See [03 §7.5](03-search-learning-and-metrics.md).
* **Non-monotone cell:** miniF2F-test 97.7% (12 TPU-hr) → 97.5% (TTRL 50 TPU-days). More compute, slightly lower score; the text does not comment (we read all of it).
* **Percentages that are not integer fractions:** on a fixed test set a solve rate is count ÷ size. formal-imo (258): 53.9% ≈ 139/258 = 53.88% fits; but 33.2% × 258 ≈ 85.7, 43.7% ≈ 112.7, 58.3% ≈ 150.4 do not. PutnamBench-test (189): 45.5% ≈ 86.0 and 56.1% ≈ 106.0 fit; 27.9% ≈ 52.7 and 39.4% ≈ 74.5 do not. The per-subject TTRL percentages quoted in the text show the same pattern (number theory 75.7% × 74 = 56.0 fits; algebra 72.6% × 107 = 77.7 and combinatorics 20.3% × 77 = 15.6 do not). **Unknown why**; possibilities include averaging over several runs or checkpoints, or a different denominator, but the text we read says nothing (we searched for "seeds", "several runs", "averaged", "confidence interval", "standard error", "error bar", "independent runs", "single run": no hits). Do not read meaning into the last decimal digit.
* **No uncertainty reported:** point estimates only. The usual rule of thumb (our inference): on a test of n problems a solve rate p has a sampling standard error of about √(p(1−p)/n); for p = 0.58, n = 258 that is ≈ 3.1 points. That is the *sampling* uncertainty of the benchmark as a sample of "possible problems"; it is not the run-to-run variation of the system, which the paper does not report. So the +4.4 step (50→500 TPU-days) on formal-imo is of the same size as one standard error of the benchmark itself, although both numbers are measured on the *same* problems, which makes the comparison tighter than that (paired). We cannot quantify it.
* **Subject breakdown (text):** with TTRL on formal-imo "number theory (75.7%) and algebra (72.6%)", "also made progress in combinatorics (20.3%)". The weighted average of the three (our arithmetic) is about 57.9%, close to but not exactly the 58.3% in Table 1 — another small unexplained mismatch.

---

## 8. "Performance at the 2024 IMO" — Fig. 5; Extended Data Figs 5–9

**Claims [Paper]:**
* The system is "AlphaProof ... operating as the core reasoning engine within a complete problem-solving pipeline"; "This version of AlphaProof was developed until July 2024 using a similar training and inference methodology" — so the IMO system is a *similar but earlier version*, not exactly the one in Table 1.
* **Geometry (P4):** done by AlphaGeometry 2 (ref. 3), because of "specific Mathlib library limitations for Olympiad-style geometry"; Methods → "IMO-style geometry": gaps (for example, incircles, congruence) made it "impractical to even state many questions".
* **Formalisation by humans:** "The remaining five non-geometry problems ... were manually formalized in Lean by experts immediately after the competition's release". Methods → "IMO 2024 evaluation protocol and methods": this was "following consultation with the designated IMO judges, who indicated that the primary evaluation concern was the system's ability to solve the formally stated problems, rather than its capacity for natural-language translation"; "P5 (combinatorics) proved exceptionally challenging to formalize, with initial attempts by experts being unsuccessful within the first day"; in a "side experiment" the autoformalization system "successfully formalized P1, P2 and P6".
* **Answers guessed:** P1, P2, P5, P6 needed an answer. "hundreds of candidate answers" (Methods: "k = 500") from public Gemini 1.5 Pro with Python tool use and hand-written few-shot examples; "successfully guessing the correct answers for all applicable problems". AlphaProof then disproved incorrect candidates in a low-compute mode (10-minute search each): "99% of incorrect Gemini-generated candidates for P1, 98% for P2 and 7% for P6". The main text's "rapidly refuting the vast majority" therefore holds for P1/P2 but not P6 (our reading of the Methods numbers, **[Inference]**).
* **Proofs:** P1, P2, P6 solved with "2–3 days of TTRL" each; P3 and P5 (combinatorics) unsolved. Proofs are in ED Figs 7–9. Human solve counts given in the captions (from the official IMO site, ref. 27): P1 413 of 609 contestants, P2 156 of 609, P6 5 of 609.
* **Judging:** "first verified for correctness by the Lean kernel", then "judged according to the official IMO point-awarding rules by Prof Sir Timothy Gowers and Dr Joseph Myers, who awarded full points for each solved problem". The Methods say an "agreement was established" with them "to serve as independent expert judges".
* **Score:** 4 of 6 problems × 7 points = 28/42 (our arithmetic), "within the silver-medal range ... one point below the gold-medal threshold" (Fig. 5 shows the official boundaries).
* **Freeze:** "The main RL training of AlphaProof was halted, and all system hyperparameters were frozen before the official release of the IMO 2024 problems."

**Interpretation and caveats:**
1. *Strong:* a pre-announced, frozen system, live problems, outside judges, Lean-verified proofs. These are the best anti-contamination features in the paper (**[Inference]**).
2. *Time:* "the multi-day computational effort ... significantly exceeds the time constraints faced by human contestants" (the paper says so). The exact TPU count for the IMO runs is **not stated** in the text we read (unknown).
3. *Human formalisation:* the headline is "solve the formal statement", not "solve the problem as a contestant sees it". The paper is open about this. The side experiment covers 3 of 5 problems.
4. *Scoring:* 28 includes AlphaGeometry 2's 7 points (P4). Without it, AlphaProof alone has 21/42 (3 × 7; our arithmetic). Whether 21 equals any medal is not claimed by the paper — we did not check boundaries and do not assert it.
5. *Sample size of one:* one competition with six problems is *anecdotal* in a statistical sense (**[Inference]**); the benchmark tables carry the systematic evidence.
6. *Combinatorics gap:* P3 and P5 unsolved; formal-imo combinatorics is 20.3% even with TTRL; autoformalization of combinatorics is weakest (33.3%). A consistent pattern across three separate measurements. (**[Paper]** for the numbers; the "consistent pattern" is our observation.)
7. *Answer-guessing step:* a *separate* system (Gemini) is part of the pipeline. "AlphaProof solved P1" therefore means "given the formalised statement with the right answer filled in by a pipeline stage".
8. **Vendor context:** the paper's ref. 28 is DeepMind's 2024 announcement, [AI solves IMO problems at silver-medal level](https://deepmind.google/blog/ai-solves-imo-problems-at-silver-medal-level/) (**[Vendor]**; URL returns HTTP 200 after redirect from the older `/discover/blog/` path, checked 2026-11-28). We did not re-read it in this task; this file relies on the paper's own text.

---

## 9. "Discussion and conclusion"

* **Claims [Paper]:** state of the art across the formal benchmarks; IMO 2024 "reaching the same score as a 2024 IMO silver medallist"; first medal-level AI performance at the IMO "to our knowledge".
* **Limitations stated [Paper]:** "the bespoke learning phase required by AlphaProof represents a scale of domain-specific training that is likely beyond the reach of most academic research groups"; "the multi-day inference time required by TTRL ... highlights the need for more efficient inference-time strategies"; current successes are "primarily within the domain of advanced high-school and undergraduate competition mathematics ... within a known fixed library of mathematical concepts with a certain degree of thematic consistency"; extending to research mathematics is "the considerable next step".
* **How to read it:** the authors themselves say the result is not (yet) evidence about open-ended research mathematics. **[Inference]**: a fortiori it is weaker evidence about unrelated domains such as software.

---

## 10. Methods (what is where)

| Methods sub-section | What you learn | Our notes |
|---|---|---|
| **Related work** (Interactive theorem proving; Machine learning for theorem proving; Auto-formalization of mathematics; Reasoning with LLMs; TTRL) | Positioning against prior work | Skim; useful for names to look up (GPT-F, HyperTree, DeepSeek-Prover, Kimina) |
| **AlphaProof → Lean environment** | Dependent type theory framing; `sorry` disallowed in final proofs; private axioms for disproofs; performance engineering; final check | Final check: "the standard Lean command-line tool" on a `.lean` file plus a custom command verifying only the three standard axioms (propositional extensionality, global choice, soundness of quotient types). Engineering: key tactics such as `linarith` "compiled to C code ... six-times faster"; wall-clock limit per tactic; numeral-size cap in the big-integer library. **Important modification:** the authors changed Lean's integer library inside the search environment, but the final check uses the standard command. |
| **Prover agent** (Proof network; Tree search algorithm; Standard tree search framework; Selection; ...) | Architecture and search | The details (PUCT variant, value transform) are in the text and Supplementary Table 3; our toy in [03 §2.1](03-search-learning-and-metrics.md) is *not* the paper's formula |
| **Training** (pretraining; SFT; auto-formalization; Main RL: start positions, matchmaker, actor experience, learner; computational budget) | "approximately 300 billion tokens of code and mathematical text" for pretraining (Lean code excluded); "approximately 300,000 state–tactic pairs" from Mathlib for SFT (≈ 5 million tokens of tactics); autoformalizer = a fine-tuned Gemini 1.5 Pro (≈ 2,500 expert-formalised problems → ≈ 7,000 triplets → ≈ 70,000 examples); ≈ 1M informal → ≈ 80M formal problems; ≈ 1M training steps; 10%/90% batch mix; ≈ 3,500 human-formalised problems | Compute: SFT ~10 TPU-days; autoformalization ~100,000 TPU-days "over the course of the project"; main RL ~80,000 TPU-days |
| **Inference** (Scaling with tree search; Scaling with TTRL: variant generation, focused RL) | TTRL recipe (791 exemplar pairs; N_evo = 15; hundreds of thousands of variants; specialist agent; stop on success) | Inspired, the paper says, by Pólya |
| **Evaluation** (Standard benchmarks; Data separation and generalization; IMO-style geometry; IMO 2024 protocol, incl. answer guessing) | Benchmarks, leakage controls, the human-formalisation story, the 99/98/7% refutation rates | **Read this subsection before trusting any number** |

**A note on "Lean environment" verification.** The paper says every proof "undergoes a final, independent verification step" with the standard Lean tool, "assuming the soundness of the Lean kernel and the declared axioms" (Methods → "Proof verification final check"). **[Inference]**: this means the kernel is part of the trusted base of *every* claim; it also means the *statement* (the formalisation) is as trusted as whoever wrote it. See [02 §4](02-lean-and-formal-statements.md) for the four holes a kernel check does not close.

---

## 11. Extended Data, Supplementary, availability, peer review

| Item | What it is | Status |
|---|---|---|
| ED Fig. 1 | Lean editor view, proof tree, search tree | Read via caption |
| ED Fig. 2 | Autoformalization example | Caption |
| ED Fig. 3 | TTRL ablations (variant quantity; generator model) | Captions read |
| ED Fig. 4 | Scaling by subject (formal-imo, Putnam) | Caption only; values in Supplementary Table 1 (not opened) |
| ED Fig. 5 | Example synthetic variants for IMO 2024 P1 | Caption |
| ED Fig. 6 | Problem-by-problem solved/unsolved map; "The IMO competition was not held in 1980 for political reasons" | Caption |
| ED Figs 7–9 | Complete Lean proofs of IMO 2024 P1, P2, P6; interactive versions via the DeepMind blog (ref. 28) | Captions; the captions say "protocol in section 6.4", which does not match any numbered section in the HTML we read (unknown whether it refers to the Supplementary Information) |
| ED Table 1 | Autoformalization performance, 50 IMO + 50 Putnam problems | Numbers quoted in the Methods |
| ED Table 2 | Detailed performance of configurations: "100% of the miniF2F valid split was proved"; "TTRL was not run on the PutnamBench-train set" | Notes read; numbers not extracted |
| **Supplementary Information (PDF)** | Tables 1–7 (solve rates, hyperparameters, autoformalization benchmark details) and Figs 1–6 (sample proofs "primarily from the PutnamBench benchmark") | **Not opened** |
| **Supplementary Data 1** | Python **pseudocode** "elaborating the high-level structure of AlphaProof: RL, auto-formalization and variant generation" (8.7 KB zip) | Not opened; so it is a *description*, not a runnable system |
| **Data availability** | Mathlib (SFT data); corrected benchmarks: [google-deepmind/miniF2F](https://github.com/google-deepmind/miniF2F), [google-deepmind/formal-imo](https://github.com/google-deepmind/formal-imo) (both Apache-2.0, last push 2026-04-23; GitHub API, 2026-11-28); PutnamBench at a pinned commit | Verified |
| **Interactive access** | A tool for researchers via [deepmind.google/alphaproof](https://deepmind.google/alphaproof) (application required, per the paper; the URL redirects to a Google Forms application page, HTTP 200, checked 2026-11-28) | We did not apply or test it; **no open weights or training code** are claimed in the sections we read |
| **Peer review** | "Nature thanks Matthew England, Talia Ringer, Armando Solar-Lezama and the other, anonymous, reviewer(s)" | Reviewer *names* only; the reviewers' comments are linked on the Nature site (not opened here) |

---

## 12. Caveat register (one-page summary)

| # | Caveat | Source | Impact on interpretation |
|---|---|---|---|
| 1 | Multi-day TTRL per hard problem; top-row "per problem" cost is an *average* with an implied total above the main-RL budget | Fig. 4 caption; our arithmetic in §6 | Capability ≠ cheap capability |
| 2 | Inference budget excludes main-RL training cost | Table 1 note | True total cost is higher |
| 3 | Human formalisation of IMO problems; autoformalization only a side experiment for 3 of 5 | Methods → IMO protocol | Not end-to-end "read the problem, answer it" |
| 4 | Answer guessing by Gemini 1.5 Pro (k = 500) is a separate pipeline stage | Methods → Answer guessing | Credit is shared across systems |
| 5 | Geometry by another system (AlphaGeometry 2) | Main + Methods | 28/42 is a combined-system score |
| 6 | IMO version ≠ final Table 1 version | Main, "developed until July 2024" | Don't mix IMO and Table 1 conclusions |
| 7 | One IMO event; one point short of gold | Main, Fig. 5 | Anecdotal for statistics |
| 8 | Table 1: point estimates; several non-integer fractions; no stated error bars or run counts | Our reading | Don't over-read the last digit |
| 9 | Other systems' numbers: different dataset versions; Putnam numbers recalculated by authors | Table 1 notes | Cross-system comparison is approximate |
| 10 | Contamination controls (Lean excluded from pretraining; SFT on Mathlib only; similar documents removed) are reported, not independently audited; natural-language discussions in web data may remain | Methods → Data separation | Residual risk on public benchmarks; IMO live test is the strongest control |
| 11 | Internal expert panel (≈ 3 people) rated autoformalization | Methods → Training | Not independent |
| 12 | Combinatorics is much weaker than algebra/number theory | Main + ED Table 1 | Capability profile is uneven |
| 13 | Training scale "likely beyond the reach of most academic research groups"; no open weights claimed | Discussion | Not reproducible by outsiders |
| 14 | Competition maths "within a known fixed library", per the authors | Discussion | Weak evidence beyond this domain |
| 15 | Supplementary Information not read by us | — | Some numbers/hyperparameters unchecked |

---

## 13. Self-check

1. Why does Table 1 say "inference-time budget only"? (Caveat 2; the training cost is separate.)
2. Name two separate systems besides AlphaProof that contributed to the 28/42. (AlphaGeometry 2 for P4; Gemini 1.5 Pro for answer candidates; plus human formalisers.)
3. What would you need to see to treat the 58.3% vs 56.1% difference between systems as meaningful? (Error bars or repeated runs, same dataset version; see §7.)
4. What does "Lean-verified" guarantee and not guarantee? ([02 §4](02-lean-and-formal-statements.md): the proof matches the statement; it does not guarantee the statement is the intended one.)

Next: [05 — Signal and cryptography from zero](05-signal-and-crypto-primer.md).
