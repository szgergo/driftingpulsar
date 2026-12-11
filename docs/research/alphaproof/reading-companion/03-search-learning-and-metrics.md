# 03 — Prerequisites B: search trees, MCTS, reinforcement learning, neural scoring, autoformalization, TTRL, and how to read benchmark numbers

> **Label legend:** **[Paper]** = Nature paper's own claim · **[Report]** = AlphaProof Code report · **[Independent]** = not written by the builders · **[Vendor]** = company blog · **[Inference]** = our reasoning/calculation · **[Background]** = textbook/primary source we opened · **[Run]** = we executed it.
> **Sources opened for this file:** Nature paper [PMC12999475](https://pmc.ncbi.nlm.nih.gov/articles/PMC12999475/) (DOI [10.1038/s41586-025-09833-y](https://doi.org/10.1038/s41586-025-09833-y)); AlphaZero preprint [arXiv:1712.01815](https://arxiv.org/abs/1712.01815) and its published version, Silver et al., *Science* 362:1140–1144 (2018), DOI [10.1126/science.aar6404](https://doi.org/10.1126/science.aar6404) (title/venue verified via Crossref); Kocsis & Szepesvári, "Bandit Based Monte-Carlo Planning" (2006), DOI [10.1007/11871842_29](https://doi.org/10.1007/11871842_29) (title/venue verified via Crossref; content not read); Chen et al., "Evaluating Large Language Models Trained on Code" ([arXiv:2107.03374](https://arxiv.org/abs/2107.03374)); miniF2F ([arXiv:2109.00110](https://arxiv.org/abs/2109.00110)); PutnamBench ([arXiv:2407.11214](https://arxiv.org/abs/2407.11214)).

---

## 1. Search trees (the shape of the problem)

**Search tree.** A tree whose nodes are *states* and whose edges are *actions*. In a proof search, a node is a Lean tactic state ("here are the hypotheses and what is left to prove") and an edge is a tactic (one proof step). The AlphaProof paper's Fig. 1c shows exactly this (**[Paper]**).

**Java analogy:** a backtracking solver (think a Sudoku solver, a regex engine's backtracking, or a dependency resolver that tries version combinations). Each state has several possible moves; wrong moves must be undone.

**Why plain search fails:** with *b* choices per state and a proof of depth *d*, there are about b^d paths. With b = 10 and d = 20 that is 10^20 paths (our arithmetic, **[Inference]**). Worse, the set of possible tactics is open-ended text, not a menu; the paper says it "samples actions" and uses "progressive sampling" to manage "the large, open-ended space of possible tactics" (**[Paper]**, Main, "Prover agent").

**AND–OR structure.** Proofs are not simple paths. A tactic can split one goal into several subgoals that must **all** be proved (AND); alternative tactics for the same goal are choices (OR). Java analogy: a build graph — a target requires *all* its dependencies (AND), but you may have several alternative ways to produce a given artifact (OR). The paper says AlphaProof uses "an AND–OR tree structure to handle the decomposition of proofs into multiple independent subgoals" (**[Paper]**, Main).

---

## 2. Monte Carlo Tree Search (MCTS) and the AlphaZero-style selection rule

**MCTS in one sentence:** instead of exploring everything, repeatedly run "simulations" from the root; each simulation walks down the tree choosing promising moves, expands a new leaf, scores it, and updates the statistics on the path back up (*backup*). The classic bandit-based formulation is Kocsis & Szepesvári (2006) (**[Background]**; title/venue verified, content not read).

**What AlphaZero changed.** In the AlphaZero paper each simulation selects "in each state *s* a move *a* with low visit count, high move probability and high value (averaged over the leaf states of simulations that selected *a* from *s*) according to the current neural network *f_θ*" ([arXiv:1712.01815](https://arxiv.org/abs/1712.01815), **[Background]**; text read this task). So the network supplies (a) a *prior* probability for each move and (b) a *value* estimate for positions; the search spends its simulations where prior, value and under-exploration say to go.

### 2.1 A worked toy example with numbers **[Inference]** (our own simplified illustration, computed in memory with Python)

> The rule below is a simplified textbook-style version in the spirit of the quote above. **It is not AlphaProof's actual rule**; the paper's Methods use a different value transform and extra machinery (progressive sampling, AND-node handling) (**[Paper]**, Methods, "Prover agent"/search). The point is the *behaviour*, not the formula.

Setup. A proof state has three candidate tactics A, B, C. The network's **prior** (how promising it thinks each is): A = 0.6, B = 0.3, C = 0.1. Suppose that, unknown to the search, the state reached by each tactic has "true promise" (value) A = 0.2, B = 0.7, C = 0.9 (so C is actually best, but the network under-rates it).

Selection score for a child: `score = Q + c · P · √(N_parent) / (1 + N_child)`, where Q = average value seen so far in that child (0 if never visited), P = prior, N = visit counts, c = exploration constant (here c = 1). The first term *exploits* what we've learned; the second term *explores* moves that have high prior and few visits.

| Simulation | Score A | Score B | Score C | Picks | Visits (A, B, C) |
|---|---|---|---|---|---|
| 1 | 0.600 | 0.300 | 0.100 | A | (1, 0, 0) |
| 2 | 0.500 | 0.300 | 0.100 | A | (2, 0, 0) |
| 3 | 0.483 | 0.424 | 0.141 | A | (3, 0, 0) |
| 4 | 0.460 | 0.520 | 0.173 | B | (3, 1, 0) |
| 5 | 0.500 | 1.000 | 0.200 | B | (3, 2, 0) |
| 6 | 0.535 | 0.924 | 0.224 | B | (3, 3, 0) |
| 7 | 0.567 | 0.884 | 0.245 | B | (3, 4, 0) |
| 8 | 0.597 | 0.859 | 0.265 | B | (3, 5, 0) |

What happens when we keep going (same computation, c = 1): visits after 20 simulations (4, 16, 0); after 50 (7, 43, 0); the search **first tries C at simulation 57**; after 100 simulations (8, 48, 44); after 200 (11, 48, 141). With a larger exploration constant it finds C sooner: c = 2 → simulation 21; c = 3 → simulation 15; with c = 0.5 → simulation 204.

**Lessons for reading the paper:**

1. A good *prior* focuses effort: 8 of the first 8 simulations went to A and B, the two moves the network liked. If the prior is wrong (C here), search wastes budget before correcting itself.
2. This is why the paper's claim in Fig. 3c matters: as main RL training progresses, "later-stage agents are not only stronger but also more efficient" — "the final agent solves approximately 30% of problems with only 300 simulations, a level of performance that earlier agents could not reach even with vastly more search" (**[Paper]**, Fig. 3c caption). Training improves the priors/values, so each simulation is worth more.
3. "Simulations" are the unit of search budget, not seconds. The paper's Fig. 3b evaluates "at 4,000 simulations" (**[Paper]**).
4. Java analogy: the score is a *query planner* mixing statistics (the prior = a learned cost model) with measured runtimes (Q), plus a bonus to occasionally re-measure plans you have tried too rarely.

### 2.2 AlphaProof's value, return and the "min over subgoals" rule (**[Paper]**, Main, "The Lean RL environment")

Every applied tactic gives reward −1, so the **return** from a state is minus the number of steps still needed — shorter proofs score higher. When a state splits into independent subgoals that all need proofs, the return is defined as the **minimum** over subgoals ("corresponding to the longest proof branch") rather than the sum. Tiny example (**[Inference]**): two subgoals needing 3 and 7 more tactics have returns −3 and −7; the state's return is −7 (min), not −10 (sum). Effect: only the hardest branch matters for the value, which encourages decompositions into balanced pieces — the paper's stated reason is the "longest proof branch" interpretation; the balance consequence is our inference.

---

## 3. Reinforcement learning (RL) as a feedback loop, and the AlphaZero background

**RL in one paragraph.** An *agent* repeatedly observes a *state*, chooses an *action*, and receives a *reward* from an *environment*; it adjusts its behaviour to maximise the total future reward (the *return*). The paper's wording: "Reinforcement learning (RL) offers a powerful paradigm for learning through interaction and experience, where agents optimize their behaviour through trial and error to achieve specified goals" (**[Paper]**, Main, introduction; text re-checked against the PMC page on 2026-11-28).

**Java analogy:** an auto-tuning feedback loop — like a CI system that automatically tries configuration changes, runs the test suite, keeps what scores better, and uses those results to decide what to try next. The **environment** is the test harness that provides ground truth; in AlphaProof that is Lean.

```text
          +-----------------------------+
          |  proof network (policy+value)|  <-- weights updated from outcomes
          +--------------+--------------+
                         | proposes tactics, estimates value
                         v
   +---------------+   tree search   +--------------------+
   | problem       |  ------------>  | Lean (environment) |
   | (formal stmt) |                 | applies tactic,    |
   +---------------+  <------------  | reports new state  |
                       success/fail  +--------------------+
```

**AlphaZero background (primary source).**

* Source: Silver et al., "A general reinforcement learning algorithm that masters chess, shogi, and Go through self-play", *Science* 362:1140–1144 (2018), DOI [10.1126/science.aar6404](https://doi.org/10.1126/science.aar6404); preprint [arXiv:1712.01815](https://arxiv.org/abs/1712.01815), whose abstract says AlphaZero, "starting from random play, and given no domain knowledge except the game rules", reached superhuman level in chess, shogi and Go (**[Background]**; the Nature paper cites this as ref. 2).
* The loop (from the preprint, our read of its Methods): self-play games are played with MCTS guided by the network; each finished game gives an outcome *z* (−1 loss, 0 draw, +1 win); the network is trained by gradient descent on the loss `l = (z − v)² − πᵀ log p + c‖θ‖²`, i.e. make the predicted outcome *v* match the real outcome *z*, and make the move probabilities *p* match the search's visit-count distribution *π* (**[Background]**, preprint Eq. 1).
* **The key idea to carry over:** *search is a policy-improvement operator.* The network's raw guess is improved by search, and then the network is trained to predict the improved answer; repeat.
* **Differences in AlphaProof** (**[Paper]**, Methods → Training → "Main RL", sub-parts "Matchmaker system" and "Actor experience generation"):
  * there is no opponent and no game to "win": success means a Lean-verified proof (or disproof);
  * problems come from automatically formalised statements rather than a fixed game; a **matchmaker** (a scheduler) "randomly assigns the objective as either proving or disproving the statement" and prioritises "interesting" problems — ones never tried, tried few times, or with a *mixed* success record — while "statements that are successfully disproved are not retried" and the simulation budget grows with the number of failures on that problem;
  * "Unlike previous work, the agent never commits to one action and instead searches until it either finds a Lean-verified proof or disproof, or when its allocated simulation budget is exhausted" (AlphaZero commits to a move each turn of a game);
  * only successes teach: "Proofs and disproofs discovered in the course of search are extracted and sent to the learner, failed attempts are filtered out and do not contribute to network updates";
  * the learner trains on batches "with a fixed ratio of 10% from the Mathlib SFT dataset and 90% from a replay buffer filled with proofs and disproofs collected from the actors" (a **replay buffer** = a store of past experience that is re-sampled for training).
  The paper calls AlphaProof "an AlphaZero-inspired agent" (Main, introduction), not AlphaZero unchanged.

**Why formal systems suit RL (the paper's argument, **[Paper]** Main intro):** RL needs trustworthy feedback; informal LLM reasoning "lacks guaranteed correctness", whereas a Lean proof either checks or does not.

---

## 4. A neural network as a learned scoring function

**Neural network (NN), minimal definition:** a function with millions or billions of adjustable numbers (*parameters* or *weights*), tuned on data so that its output is useful. **Transformer** is a specific NN architecture that processes sequences of *tokens* (chunks of text). You do not need its internals to read the papers.

**AlphaProof's network** (**[Paper]**, Main, "Prover agent"): a "3-billion-parameter encoder–decoder transformer" that reads the Lean tactic state and produces two outputs:

| Output | What it is | Java analogy |
|---|---|---|
| **Policy** | A ranked/sampled list of N promising tactics (text strings) | A recommender/`Comparator` that proposes the next refactoring to try |
| **Value** | An estimate of the return (≈ minus steps remaining) | A heuristic cost estimate, like a query planner's cost model, but learned |

("Encoder–decoder" = one part reads the input state, the other writes the output tactic text. **[Paper]**, Fig. 1b caption: "a list of N promising tactics to try and a value estimating proof difficulty".) Methods → Prover agent → "Proof network" gives the wiring: "The encoder takes the pretty-printed Lean tactic state as input and outputs a latent representation of the current proof state. This latent representation serves as input to two distinct heads: the decoder, which acts as the policy and generates K tactics in parallel at inference, and a value head situated atop the encoder", and "the value head parameterizes the value as a categorical distribution, estimating the expected return" (**[Paper]**; a *categorical distribution* = the network outputs a probability for each of several buckets of possible values instead of one number). The training losses (Methods, "Learner and network updates"): the policy head uses "a cross-entropy loss" to predict the tactic found in a successful proof; the value head is trained "to predict the return obtained at the current proof (sub)goal".

**Training stages (**[Paper]**, Main "Training" and Methods):** (1) *pre-training* on ~300 billion tokens of code and mathematical text, Lean code excluded; (2) *supervised fine-tuning (SFT)* on ~300k state–tactic pairs from Mathlib; (3) *main RL* on automatically formalised problems. Note the careful phrase in the Methods "Data separation": pretraining "explicitly excluded all Lean code".

**Why this matters for interpretation:** the network never has to be *right*; it only has to be *useful enough* to steer search, because Lean checks the final proof. A wrong tactic simply fails. (**[Inference]**, consistent with the paper.)

---

## 5. Autoformalization

**Definition:** automatically translating informal problems (natural language) into formal Lean statements. **Java analogy:** auto-generating an executable contract or test from a requirements document — useful and error-prone for the same reason.

What the paper reports (**[Paper]**, Methods, "Autoformalization"; also Extended Data Fig. 2 and Extended Data Table 1):

* A fine-tuned Gemini 1.5 Pro model produces Lean statements; training data started from ~2,500 expert problems and was expanded via self-training to ~70,000 examples.
* About 1 million informal problems became roughly 80 million formal problems (multiple translations per problem, with plausible answers inserted for problems asking "find all …").
* Measured quality, rated by about three Lean experts: **pass@1 of 60% on 50 IMO problems** (algebra 81.3%, number theory 76.9%, combinatorics 33.3%) and **64% on 50 Putnam problems**.
* An **equivalence check**: a low-compute AlphaProof run tries to prove that the generated statement equals a hand-written reference.

**How to interpret:** at 60–64%, roughly 4 in 10 translations are *not* judged right. The paper itself makes the key point for training: "each auto-formalized statement, regardless of its fidelity to the original natural-language problem, provides a valid formal problem that AlphaProof can" attempt (**[Paper]**, Methods → Training, "Auto-formalization"; sentence continues beyond what we quote). A mistranslated problem is still *a* problem (and the matchmaker can even try to disprove it). It would be unacceptable for **evaluation** (**[Inference]**) — which is exactly why the paper's benchmarks and the 2024 IMO problems were formalised by human experts. The subject breakdown also foreshadows the results: combinatorics is hardest to formalise (33.3%) and hardest to solve (formal-imo with TTRL: 20.3% vs 75.7% number theory — see [04 §7](04-nature-paper-walkthrough.md)).

---

## 6. Test-time reinforcement learning (TTRL)

**Definition (**[Paper]**, abstract):** "a method of generating and learning from millions of related problem variants at inference time to enable deep, problem-specific adaptation."

**Java analogy:** you have one failing, hard-to-fix test. Instead of trying more random patches, you auto-generate hundreds of thousands of simpler/related variants of that test (weaker preconditions, special cases, generalisations), train a *specialist* on solving those variants (learning from successes), and re-attack the original — repeated until it passes. Unlike running more search with a fixed network, **TTRL changes the model's weights** specifically for this one problem.

Mechanics reported in the Methods (**[Paper]**):

* Variants are generated by a Gemini model "prompted with few-shot examples from a curated dataset of 791 (problem, variant) Lean pairs", plus programmatically generated variants (e.g., "systematically altering hypotheses or goals"); all are checked for syntactic validity in Lean; an evolutionary refinement loop (up to N_evo = 15 iterations "for our reported results") yields "hundreds of thousands of unique, syntactically valid Lean variants" per target (Methods → Inference → "Variant generation for TTRL curriculum"). The paper names the generator only as "Gemini" in that paragraph; Extended Data Fig. 3 compares variants from Gemini 1.5 Flash and Gemini 2.0 Flash, and reports that the *stronger* 2.0 Flash gave harder variant curricula and a "notably higher prove rate on the target problems" (**[Paper]**, ED Fig. 3c–d captions).
* The specialist is initialised from the main-RL model, "the matchmaker ceases assigning new attempts for T and its associated variants" once the target is proven, and several targets can share one run (Methods, "Focused RL").
* Cost: ~50–500 TPU-days per problem on average in Table 1; each IMO 2024 solution "required 2–3 days of TTRL" (**[Paper]**, "Performance at the 2024 IMO").
* The effect: "an additional 15 absolute percentage points on both formal-imo and PutnamBench-test compared with a 12 TPU hours search" (**[Paper]**, "Inference-time scaling"). Our check from Table 1: 58.3 − 43.7 = 14.6 and 56.1 − 39.4 = 16.7 points (**[Inference]**).

**Caution:** TTRL is *per-target specialisation at inference time*; it is neither a general model upgrade nor free. The paper itself says multi-day inference is a limitation (Discussion).

---

## 7. pass@k, benchmarks and compute units — reading the numbers

### 7.1 pass@k (with a numeric example)

**pass@k** = the fraction of problems for which *at least one* of *k* independent attempts is correct. The standard estimator comes from Chen et al. (2021): generate *n ≥ k* samples per problem, count *c* correct ones, and compute

`pass@k = E_problems [ 1 − C(n−c, k) / C(n, k) ]`

([arXiv:2107.03374](https://arxiv.org/abs/2107.03374), Eq. 1, text read via ar5iv this task; **[Background]**). They also warn that the shortcut `1 − (1 − p̂)^k` (using the measured single-attempt rate p̂) "is biased" (same source).

Our numbers (**[Inference]**, computed with Python): if n = 200 samples contain c = 10 correct ones, pass@1 = 0.0500; pass@10 = 0.4085 by the unbiased formula versus 0.4013 by the shortcut; pass@100 = 0.9992 versus 0.9941.

**Why large k is meaningful here:** if each guess had even a 1% chance, k = 500 independent guesses succeed with probability 1 − 0.99^500 = 0.9934 (our arithmetic, assuming independence — **[Inference]**, a hypothetical). The IMO 2024 answer-guessing step was explicitly "optimized for pass@k where k was large" with k = 500, and found the correct answers for all applicable problems (**[Paper]**, Methods, "Answer guessing"). In free-text maths, large k is risky because you cannot reliably tell which of 500 answers is right; in Lean, the verifier (kernel + AlphaProof's refutation search) does the sorting: AlphaProof disproved 99% (P1), 98% (P2) and only 7% (P6) of the incorrect candidates within a 10-minute search each (**[Paper]**, same section).

### 7.2 Benchmarks (all human-made formalisations)

| Benchmark | What it is | Source |
|---|---|---|
| **miniF2F** | 488 formal problem statements from AIME, AMC and IMO plus high-school/undergraduate material; split into *valid* and *test* | [arXiv:2109.00110](https://arxiv.org/abs/2109.00110) (**[Independent]** of DeepMind; the paper uses DeepMind's *corrected* fork, [google-deepmind/miniF2F](https://github.com/google-deepmind/miniF2F), Apache-2.0, last push 2026-04-23) |
| **PutnamBench** | Hand-built formalisations of William Lowell Putnam competition problems (1692 formalisations of 640 theorems across Lean 4, Isabelle, and some Coq) | [arXiv:2407.11214](https://arxiv.org/abs/2407.11214) (**[Independent]**). AlphaProof's held-out PutnamBench-test = 189 problems from even-numbered years, 1990 onwards (**[Paper]**, Methods, Evaluation) |
| **formal-imo** | 258 non-geometry historical IMO problems formalised by DeepMind's experts: 107 algebra, 77 combinatorics, 74 number theory | **[Paper]**, Methods; repo [google-deepmind/formal-imo](https://github.com/google-deepmind/formal-imo) (Apache-2.0) |

Terms: *held-out* = never used for training or tuning; *valid/test split* = the tuning set and the final exam; *solve rate* = share of problems with a Lean-verified proof within a budget; *state of the art (SOTA)* = best published prior result.

### 7.3 Contamination (does the model remember the answers?)

**Contamination** = evaluation problems or their solutions leaking into training data. Defences the paper reports (**[Paper]**, Methods, "Data separation and generalization"): Lean code was explicitly excluded from pretraining, the SFT used only Mathlib (which does not contain the benchmark problems), the main RL used only auto-formalised and human-formalised curricula, and documents "too similar" to evaluation problems were removed from the autoformalization pipeline. **Acknowledged residual risk:** the web corpus "might have incidentally contained natural-language discussions or solutions to some historical problems" (same section). The strongest anti-contamination evidence is the IMO 2024 protocol: the system was frozen "before the official release of the IMO 2024 problems" (**[Paper]**, Methods). **[Inference]** For public benchmarks, treat the data-separation steps as good practice but not a guarantee.

### 7.4 TPU-days and "compute per problem"

A **TPU** (Tensor Processing Unit) is Google's AI accelerator chip; the paper uses "Google Cloud 'TPU v6e's" (**[Paper]**, Fig. 3 caption). A **TPU-day** = one chip for 24 hours; the paper's own conversions: 80,000 TPU-days "equivalent to, for instance, 4,000 TPUs utilized for 20 days" (Main RL progress), and "50 TPU days or 1 day on 50 TPUs per problem" (Fig. 4 caption). Important reading rules:

* "Compute per problem" in Fig. 4 and Table 1 is an **average**: "the total TPU compute consumed during the evaluation, divided by the total number of problems in the benchmark" (**[Paper]**, Fig. 4 caption). It is **not** a per-problem guarantee.
* It is an **inference-time budget only** and "does not include the amortized cost of the main RL training loop" (**[Paper]**, Table 1 note). Training cost reported separately: SFT ~10 TPU-days; autoformalization ~100,000 TPU-days; main RL ~80,000 TPU-days (Methods; examples such as 4,000 TPUs × 20 days). Our arithmetic: 4,000 × 20 = 80,000 ✓.
* No money figures are given (**unknown**); do not convert to dollars without a source for TPU pricing.

### 7.5 Reading Table 1 with mid-level maths (**[Inference]** on the paper's numbers)

| Step | Compute change | formal-imo gain | PutnamBench-test gain |
|---|---|---|---|
| 2 TPU-min → 12 TPU-hr | ×360 | +10.5 points (33.2 → 43.7) | +11.5 points (27.9 → 39.4) |
| 12 TPU-hr → TTRL 50 TPU-days (= 1,200 TPU-hr) | ×100 | +10.2 (→ 53.9) | +6.1 (→ 45.5) |
| TTRL 50 → 500 TPU-days | ×10 | +4.4 (→ 58.3) | +10.6 (→ 56.1) |

Reading: roughly a constant number of points per *multiplication* of compute (logarithmic returns), not per addition — the usual pattern behind the paper's log-scale Fig. 4a. The paper's own statements: "scaling the search from 2 TPU minutes to 12 TPU hours boosted solve rates by over 10 absolute percentage points on the formal-imo and PutnamBench-test benchmarks" (**[Paper]**).

**Three quiet cautions (all **[Inference]**):**

1. *Point estimates only.* Table 1 shows single numbers with no error bars or confidence intervals in the text we read; we found no statement about averaging over repeated runs (searched the PMC text for "seeds", "averaged", "confidence interval", "error bar": no hits).
2. *Odd granularity.* Percentages on a fixed test set should be integer counts divided by the set size. 53.9% of formal-imo's 258 problems is 139 problems (139/258 = 53.88%), but 33.2% × 258 = 85.7 and 58.3% × 258 = 150.4 are not whole numbers; similarly 27.9% and 39.4% of PutnamBench-test's 189 problems are 52.7 and 74.5. So some cells are not simple counts. The paper text we read does not explain why (possibilities: averages over runs; different denominators; unknown). Do not over-read decimal places.
3. *Non-monotone cell.* miniF2F-test goes 97.7% (12 TPU-hr) → 97.5% (TTRL 50 TPU-days) → 99.6%. That is a slight dip with *more* compute, again consistent with noise or procedure differences; the paper does not comment in the text we read.

### 7.6 Comparing to other systems (what Table 1 says and does not)

Table 1's own notes warn: results are "using the strongest reported result for each system, corresponding to their largest compute budgets"; "Results for other methods on miniF2F-test are as reported in their respective publications, based on the dataset versions they utilized; direct comparison should therefore be made with caution, considering potential dataset differences"; and for PutnamBench-test "scores for previous work were recalculated based on the publicly available proofs reported by each system, for consistent comparison against our PutnamBench-test split; these may differ from figures reported by those systems for the full PutnamBench" (**[Paper]**, Table 1 notes). Another trap: Fig. 4 and Fig. 3b plot **miniF2F-valid**, while Table 1 reports **miniF2F-test** — different splits (**[Paper]**). See [07-comparison-table.md](07-comparison-table.md) for later systems.

---

## 8. Self-check

1. In the toy example, why does the search not try C for 56 simulations at c = 1, and what would that mean for a real prover with a poor prior? (§2.1)
2. Why is "minimum over subgoals" not "sum"? (§2.2)
3. What is the difference between "more search simulations" and TTRL? (§6)
4. Why does a 60% autoformalization pass@1 not undermine the training but would undermine the benchmark? (§5)
5. If a paper says "50 TPU-days per problem", does it mean any single problem took 50 days? (§7.4: No — average, and it can be 1 day × 50 TPUs.)

Next: [04 — Nature paper walk-through](04-nature-paper-walkthrough.md).
