# AlphaProof: which paper, and what does it establish?

**Research cutoff: 28 November 2026.** This is an evidence-led guide for a Java architect with no assumed background in AI, formal methods, Rust, or cryptography. The request names “AlphaProof” but supplies no paper, author, date, or link. **Its exact referent cannot be established from the request.** We investigated both plausible DeepMind publications rather than silently choosing a cryptography paper.

## Reading order

1. [Formal proofs and AI, from first principles](01-foundations.md).
2. [Mathematical AlphaProof: paper walkthrough](02-mathematical-alphaproof.md).
3. [AlphaProof Code: Signal verification walkthrough](03-alphaproof-code.md).
4. [Evidence, limitations and reproducibility](04-evidence-and-interpretation.md).

## Disambiguation

| | Mathematical AlphaProof | AlphaProof Code |
|---|---|---|
| Original | Hubert et al., [“Olympiad-level formal mathematical reasoning with reinforcement learning”](https://pmc.ncbi.nlm.nih.gov/articles/PMC12999475/), *Nature*, first published 12 November 2025, DOI [10.1038/s41586-025-09833-y](https://doi.org/10.1038/s41586-025-09833-y) | Chaudhuri et al., [“AlphaProof Code: Verifying Signal’s Security at the Machine-Code Level”](https://google-deepmind.github.io/code-verification/), dated 10 November 2026; also [DeepMind-hosted PDF](https://deepmind.google/documents/36/Formal_Verification_of_Signal_4.pdf) |
| Problem | Find formal proofs of mathematical statements, including olympiad problems. | Prove selected security properties of a particular compiled messaging-protocol executable. |
| Method | A trained proof network, Lean-guided tree search and reinforcement learning, including problem-specific learning at test time. | Human-guided specifications plus teams of general-purpose AI coding agents producing Lean proofs, checked against approved specifications. |
| Relationship | This is the best **name-only** match: its actual system is called AlphaProof, without a suffix. | A real, distinct DeepMind system with a similar name; the target happens to be Rust-based cryptographic software. Nothing in the request specifically selects it. Sharing Lean and branding does **not** establish that the mathematics system's specialized network or training runs inside Code. |
| Status of evidence | Peer-reviewed Nature paper; formal statements and some proofs are published; full training implementation and model weights are not identified as released in the paper. | Technical report and public proof artifacts; we did not establish peer-review or independent full reproduction by the cutoff. The report's live HTML may change. |

Both reports deserve a reading because either may be intended. The correct interpretation is conditional until the requester identifies the intended paper.

## Second-review verdict

Most quantitative claims matched the primary texts. Corrections made: an earlier revision wrongly called the “500 candidate answers” unsupported (the paper's Methods say “k = 500 answers”; corrected again in the 2026-11-28 deepening pass, see [reading-companion/00-index.md §Corrections](reading-companion/00-index.md)), an unsourced IMO time-limit statement (now labelled as our background knowledge), missing Kyber1024-versus-ML-KEM clarification, missing prior-system comparison rows, missing contrast between the announcement’s promotional claims and the report, and a mischaracterisation of what the report's “four weeks” covered (it includes specification work). Remaining uncertainty: the Code report is a 2026 non-peer-reviewed technical report that may change; no independent rebuild of the Lean proofs was performed here; whether “AlphaProof Code” and AlphaProof share any model is not established by either source.

## Why this matters here

The local product brief, [research summary](../summary.md), describes a coding game with fast local feedback. These papers are relevant background for the distinction between *finding* a candidate and *checking* a claim, and for thinking about bounded assumptions and evidence. They do **not** establish a game mechanic, require a server, or imply that the expensive research systems should run on players' machines. This research makes no product-design proposal or change to the brief.

## Source tiers for this topic

The historical root research index referenced by repository instructions was not present when checked. For this directory, the following transparent topical ordering is used rather than claiming its unavailable rubric was read:

1. **Primary specifications and artifacts:** [Lean's theorem-proving manual](https://lean-lang.org/theorem_proving_in_lean4/Propositions-and-Proofs/), [Signal's PQXDH specification](https://signal.org/docs/specifications/pqxdh/), and the [Code verification repository](https://github.com/google-deepmind/code-verification).
2. **Original studies:** the full texts above. These are primary evidence for the authors' reported methods and results, not independent confirmations of them. The mathematics paper is peer reviewed; independent peer review of the Code report was not established.
3. **Primary companion reports:** [2024 DeepMind announcement](https://deepmind.google/blog/ai-solves-imo-problems-at-silver-medal-level/), [2026 Code announcement](https://deepmind.google/blog/introducing-alphaproof-code/), and the separate [Signal Shot project](https://www.beneficialaifoundation.org/signal-shot).
4. **Independent reporting and analysis:** [The Frontier Wire's account](https://thefrontierwire.com/articles/alphaproof-code-signal-verification/) is useful for context but explicitly did not rerun proofs and describes an earlier, more heavily hooked target. It is not proof of the current HTML report's claims.

Prefer the original report for its own experiments and the original standard for protocol definitions. A source's tier does not make all its assertions independently verified. This second-pass review re-fetched the Nature/PMC text, the live Code report, both DeepMind posts and the Frontier Wire article, and checked that every cited link and in-page anchor resolves (HTTP 200 and element IDs present). The statement that Context7 was consulted could not be re-verified and should not be relied on. No independent reproduction is claimed by this research.

**Version warning:** the live Code report retrieved at the cutoff says about **6.3 million proof lines**, 19,000 specification lines plus 8,000 semantics lines, and only 18 panic overrides. The 12 November independent article describes a previous 6.5-million-line, 39-hook version. Do not mix their counts or scope. The repository's `main` resolved to [`8c8d371f1962ac73435c8eb148678991f5c3470d`](https://github.com/google-deepmind/code-verification/tree/8c8d371f1962ac73435c8eb148678991f5c3470d) when checked; we did not independently verify that this commit exactly corresponds to every statement in the live HTML or PDF.

## Deeper material (added 2026-11-28)

A section-by-section **reading companion** for a Java architect new to AI, cryptography and research papers lives in [reading-companion/00-index.md](reading-companion/00-index.md). It adds, without repeating the files above:

* [How to read these papers](reading-companion/01-how-to-read-these-papers.md) and prerequisite concepts with Java analogies and worked examples: [Lean and formal statements](reading-companion/02-lean-and-formal-statements.md); [search, learning and metrics](reading-companion/03-search-learning-and-metrics.md).
* Walk-throughs: [Nature paper](reading-companion/04-nature-paper-walkthrough.md); [cryptography primer](reading-companion/05-signal-and-crypto-primer.md); [AlphaProof Code report](reading-companion/06-code-report-walkthrough.md).
* [Comparison with other published Lean provers](reading-companion/07-comparison-table.md); [relevance for everyday engineering (evidence vs inference vs projection)](reading-companion/08-engineering-relevance.md); [Lean run log](reading-companion/09-lean-run-log.md) (what we actually executed).
* The companion's index lists every correction made to this directory and what we could not verify.
