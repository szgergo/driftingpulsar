# 01 — How to read these two works (and any research paper) without getting lost

> **Reader:** Java software architect who has never read a research paper end-to-end.
> **Label legend:** **[Paper]** = Nature paper's own claim · **[Report]** = AlphaProof Code report's own claim · **[Independent]** = not written by the builders · **[Vendor]** = company blog/announcement · **[Inference]** = our reasoning · **[Projection]** = forecast.
> **Sources opened for this file:** Nature paper [PMC12999475](https://pmc.ncbi.nlm.nih.gov/articles/PMC12999475/) (DOI [10.1038/s41586-025-09833-y](https://doi.org/10.1038/s41586-025-09833-y), *Nature* 651:607–613, published online 2025-11-12 per [Crossref](https://api.crossref.org/works/10.1038/s41586-025-09833-y)); Code report [google-deepmind.github.io/code-verification](https://google-deepmind.github.io/code-verification/) (dated 2026-11-10); DeepMind blog [Introducing AlphaProof Code](https://deepmind.google/blog/introducing-alphaproof-code/); S. Keshav, "How to Read a Paper", *ACM SIGCOMM CCR* 37(3):83–84 (2007), DOI [10.1145/1273445.1273458](https://doi.org/10.1145/1273445.1273458) (venue/title verified via Crossref; article text not read — we only use its title as a pointer to a well-known three-pass reading approach).

---

## 1. What kind of documents are these?

| | Nature paper (Work 1) | AlphaProof Code report (Work 2) |
|---|---|---|
| **Type** | Peer-reviewed journal article | **Technical report** — a lab-published document, **not peer-reviewed** (we found no peer-review statement in the report; **unknown** whether a journal submission exists) |
| **Venue/date** | *Nature* 651(8106):607–613; published online 2025-11-12, print issue date 2026-03-19 ([Crossref record](https://api.crossref.org/works/10.1038/s41586-025-09833-y), checked 2026-11-28) | HTML dated 2026-11-10 (the DeepMind blog of the same date links a PDF, `Formal_Verification_of_Signal_4.pdf`, HTTP 200; we read the HTML, not the PDF) |
| **Authors** | Hubert et al., Google DeepMind | Chaudhuri, Ferraiuolo, Kovsharov, Chajed, Schlesinger, Seth, Katz, Sutton, Kohli (Google DeepMind and Google) |
| **Evidence you can re-check** | Benchmarks (public data), pseudocode only, no weights or training code claimed | Lean proofs and specs published as a repository: [google-deepmind/code-verification](https://github.com/google-deepmind/code-verification) (not archived, last push 2026-11-20; licence field "NOASSERTION" per GitHub API) |
| **Reviewer comments visible** | Yes — the paper lists a "Peer review" section (reviewers named on the page: Matthew England, Talia Ringer, Armando Solar-Lezama, plus one anonymous) | No |
| **Independent verification of main claim** | IMO scoring by two named mathematicians (Gowers, Myers) is part of the protocol (**[Paper]**) — that is the authors' arrangement, not an external audit | Lean kernel + gatekeeper check; human review of specs by the authors' team |

**Why this matters (**[Inference]**):** a Nature paper has passed external scrutiny of methods and claims (not of reproduction). A technical report is closer to a design document plus evidence: you should trust what is *machine-checkable* (Lean proofs) more than what is *narrated*.

---

## 2. Anatomy of a Nature article (as seen on the PMC page)

Nature papers have a layout that surprises first-time readers: the **Methods come after the main text** and are where most details live. The structure of Hubert et al. (verified by reading the full PMC page):

| Part | What it contains | When to read |
|---|---|---|
| **Abstract** (one paragraph) | The claims in compressed form | Pass 1 |
| **Main** (the article body before Methods) | Intro; **AlphaProof** (sub-headings: *The Lean RL environment*, *Prover agent*, *Training*, *Inference*); **Benchmarks**; **Main RL progress**; **Inference-time scaling**; **Final benchmark evaluation** (Table 1); **Performance at the 2024 IMO**; **Discussion and conclusion**. Figures 1–5 live here | Pass 1–2 |
| **Methods** | *Related work* (Interactive theorem proving; Machine learning for theorem proving; Auto-formalization of mathematics; Reasoning with LLMs; TTRL); *AlphaProof* → *Lean environment*, *Prover agent*, *Training*, *Inference*; *Evaluation* → *Standard benchmarks*, *Data separation and generalization*, *IMO-style geometry*, *IMO 2024 evaluation protocol and methods* (the "Answer guessing" paragraph sits at the end of that last sub-section) | Pass 3, targeted |
| **Extended Data** | Figures 1–9 and Tables 1–2: overflow figures that did not fit in Main (e.g., TTRL ablations, per-subject scaling, the actual IMO proofs) | Look up when Main cites them |
| **Supplementary Information** | A separate PDF (605.8 KB) with Supplementary Tables 1–7 and Figs 1–6: numeric solve rates behind Extended Data Fig. 4, hyper-parameters, autoformalization benchmark details, and sample proofs. **We did not open it in this task** | Optional |
| **Supplementary Data 1** | `alphaproof_pseudocode.py` (8.7 KB zip) — Python pseudocode of the RL, autoformalization and variant-generation structure. **Not opened** | For the curious |
| **Data / Code availability** | Benchmarks: [google-deepmind/miniF2F](https://github.com/google-deepmind/miniF2F) and [google-deepmind/formal-imo](https://github.com/google-deepmind/formal-imo); pseudocode only; Lean and Mathlib are open | Check before assuming reproducibility |
| **References** | Numbered; the text cites them as superscript numbers (e.g., "ref. 2" = AlphaZero) | When a claim needs backing |
| **Peer review information** | Reviewer names and the review file link | Optional but valuable |

**Figure/table cheat sheet** (what each shows; walk-through in [04](04-nature-paper-walkthrough.md)):

* Fig. 1 — Lean environment, proof network, tree search. Fig. 2 — main-RL loop and TTRL loop. Fig. 3 — main-RL progress. Fig. 4 — inference scaling (search in TPU-hours; TTRL in TPU-days). Fig. 5 — IMO 2024 score vs medal boundaries.
* Extended Data Fig. 1 (the Lean tactic environment and its framing for tree search), 2 (autoformalization example), 3 (TTRL ablations), 4 (inference scaling by mathematical subject), 5 (example synthetic variants for IMO 2024 P1), 6 (problems solved on formal-imo and PutnamBench-test), 7–9 (complete proofs of IMO 2024 P1, P2, P6); Extended Data Table 1 (performance of the auto-formalization process on fifty representative IMO and fifty Putnam problems), Table 2 (detailed performance of AlphaProof configurations across all benchmarks).

---

## 3. Anatomy of the AlphaProof Code technical report

A technical report has no fixed layout; this one reads like a combination of a systems paper and a proof-engineering log. Its structure (read in full for the sections listed in [06](06-code-report-walkthrough.md)):

| Part | Purpose |
|---|---|
| Abstract, §1 Introduction | The claim (verified Signal "at the machine-code level"), headline scale (about 6.3M lines of Lean proof resting on about 27,000 trusted lines), and contributions |
| §2 AlphaProof Code (2.1 Specification Writing; 2.2 Machine-Code Semantics; 2.3 Proof Synthesis; 2.4 Gatekeeping) | **The method** — four components |
| §3 Background on Signal | What Signal's protocols are; Table 1 |
| §4 Setup for Verification (4.1 Binary-Level Guarantees) | *Exactly what program, what environment, what inputs* are verified |
| §5 Verifying Signal (5.1 Symbolic; 5.2 Computational; 5.3 Trusted Computing Base) | **The theorems**, and the list of what must be trusted |
| §6 Finding Historical Bugs | Sanity test: can the system reject buggy code? |
| §7 AlphaProof Code in Practice | Effort, people, models, lessons |
| §8 Related Work; §9 Discussion | Positioning; limits; future |
| References; Appendix A (Signal in detail), B (Symbolic proofs), C (Computational proofs, including **C.6 Restrictions**) | Detailed definitions and *the full list of caveats* |

**Reader tip:** in this kind of report the **appendices contain the real caveats** (e.g., Appendix C.6 "Restrictions"). Read §5.3, §9 and C.6 before forming a view.

---

## 4. A reading order that works

Adapted from the well-known "three-pass" idea (Keshav 2007: first a bird's-eye pass, then a careful pass without proofs, then a deep pass — we use the title as a pointer; the details below are our own plan, **[Inference]**).

### Pass 1 — Orient (about 20–30 minutes per work)

| Nature paper | Code report |
|---|---|
| Abstract → Figs 1, 2, 5 and captions → Table 1 → Discussion and conclusion | Abstract → §1 Introduction → Figure/diagram of the method (§2) → §9 Discussion |
| Question to answer: *What did they build, what did they test on, what is the headline number?* | Question to answer: *What exactly was verified, by whom, with what trust assumptions?* |

### Pass 2 — Understand the argument (about 2 hours per work)

* Nature: Main text front to back; ignore Methods; read [02](02-lean-and-formal-statements.md) and [03](03-search-learning-and-metrics.md) first so that the jargon is not new.
* Report: §2, §3, §4, §5.3, §6, §7; read [05](05-signal-and-crypto-primer.md) first.

### Pass 3 — Audit selected claims (open-ended)

* Pick *one* headline number and trace it back: Table 1 → Fig. 4 → Methods → Extended Data Table 2 → (Supplementary).
* For the report: pick *one* theorem (e.g., Theorem 2) and trace its assumptions in §5.2 and Appendix C.

**Time-boxing advice (**[Inference]**):** most readers get 80% of the value from Pass 1 plus the Discussion/Limitations; spend remaining time on Methods "Evaluation" (Nature) and §5.3/C.6 (report).

---

## 5. How to read a result: five questions every time

1. **What is the exact claim?** (Quote it; note who made it — see label legend.)
2. **What is the evidence?** (Benchmark? Human-judged? Machine-checked?)
3. **What is the baseline and is it fair?** E.g., Table 1 compares to prior systems "as reported in their respective publications, based on the dataset versions they utilized" with a caution by the authors (**[Paper]**).
4. **What did it cost?** (Compute, people, calendar time. The paper: "compute budget ... is an inference-time budget only that does not include the amortized cost of the main RL training loop".)
5. **What is *not* shown?** (Limits stated in the Discussion, in appendices, and in "restrictions" lists.)

### Reading numbers and figures

* **Axes:** log vs linear (Fig. 4 deliberately uses log TPU-hours for search and linear TPU-days for TTRL — the caption says so).
* **Averages hide distributions:** "compute per problem" is an average over all problems.
* **Percentages are fractions:** convert to counts (e.g., 189 problems × 56.1% ≈ 106). See [03 §7.5](03-search-learning-and-metrics.md) for odd cells.
* **Point estimates:** look for error bars/confidence intervals; if absent, say so.

---

## 6. Paper-reading vocabulary

| Term | Meaning | Java-world analogy |
|---|---|---|
| **State of the art (SOTA)** | Best previously published result | Current benchmark leader |
| **Baseline** | The comparison point | The control group in an A/B test |
| **Ablation** | Remove one component to see how much it mattered | Feature flag off |
| **Held-out set** | Data not used in training or tuning | Test set that never ran in CI before release |
| **Contamination** | Test data leaking into training | Test fixtures copy-pasted into production code |
| **Extended Data / Supplementary** | Overflow material | Appendix/ADR attachments |
| **Preprint** | Public manuscript before peer review (e.g., arXiv) | RFC draft |
| **Technical report** | Lab-published document, usually not peer-reviewed | Vendor whitepaper with source code attached |
| **TCB (trusted computing base)** | Everything you must trust for the result to hold | The set of components inside your security perimeter that you don't verify |
| **Vendor vs independent** | Is the claimant the builder? | Vendor benchmark vs third-party audit |

---

## 7. A claim-labelling habit (used in this whole collection)

Whenever you read "AlphaProof achieved X", ask which of these applies:

* **Paper's own claim** — the authors assert it (even in Nature, this means the authors' account, reviewed).
* **Independent evidence** — someone else measured/verified it (e.g., the Lean kernel check is *automatic*, but the authors still ran it; true independence would be re-running the proofs on your own machine).
* **Vendor announcement** — blog/press (e.g., the DeepMind posts). Example of a difference: the Code blog says the agents "audited the proof and highlighted areas that needed a second look by a human – just one percent of the codebase" (**[Vendor]**, [blog](https://deepmind.google/blog/introducing-alphaproof-code/)); when we searched the HTML text of the report for "one percent", "1%" and "second look" we found **no matching statement** (**[Inference]**: the figure may be in the PDF or elsewhere, but we could not verify it).
* **Our inference / projection** — flagged explicitly.

Next: [02 — Lean and formal statements](02-lean-and-formal-statements.md).
