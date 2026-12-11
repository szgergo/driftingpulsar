# 06 — Section-by-section walk-through of the AlphaProof Code report

> **Work read:** "AlphaProof Code: Verifying Signal's Security at the Machine-Code Level" (Chaudhuri, Ferraiuolo, Kovsharov, Chajed, Schlesinger, Seth, Katz, Sutton, Kohli — Google DeepMind and Google), HTML report at <https://google-deepmind.github.io/code-verification/>. The live page is dated 2026-11-10 (as read on 2026-11-28). It is a **technical report, not peer-reviewed** (we found no journal or conference venue; see [01 §2](01-how-to-read-these-papers.md)). Repository: <https://github.com/google-deepmind/code-verification> (not archived; last push 2026-11-20 per `gh api`, 2026-11-28; 316 stars).
> **Reader:** Java architect; no Rust, no cryptography. Cryptography terms are explained in [05](05-signal-and-crypto-primer.md); Lean terms in [02](02-lean-and-formal-statements.md). Each file here repeats short parenthetical definitions at first use.
> **Labels:** **[Report]** = the report's own words/claims · **[Repo]** = the repository's README/docs (same authors) · **[Vendor]** = DeepMind blog · **[Secondary]** = third-party article · **[Inference]** = our reasoning · **[Run]** = executed by us · **[Background]**.
> **Important limit:** we read the report text and the repository's top-level documentation. **We did not rebuild or replay any proof** (the README says that takes "several hours, ~15–34 GiB peak RAM", see §14). Every "proved" below means "the authors state, and Lean-kernel-checked artifacts are published"; we have not independently re-checked it.
> **Page size:** the report's text is about 266,000 characters (our count of the HTML text). Most of that is appendices and Lean listings. Read in the order of §0.

---

## 0. How to approach this report (reading plan)

| Pass | Read | Time guide | Goal |
|---|---|---|---|
| 1 | Abstract, §1 Introduction, Figure 1, §9 Discussion | short | The claim, the pipeline, the authors' own limitations |
| 2 | §2 (method), §4 (setup) and §4.1, §5.3 (trusted computing base), §6 (bug tests), §7 (practice) | medium | *What exactly was proved about what, and who had to be trusted* |
| 3 | §3 and [05](05-signal-and-crypto-primer.md) if cryptography is new; §5.1/§5.2 only for the *shape* of the theorems | optional | Understand the security statement |
| Reference | Appendices A–C, Lean listings, the repo's `docs/PAPER_MAP.md` | on demand | Look up a theorem or restriction |

The repository ships a **paper-to-code index** written by the authors: `docs/PAPER_MAP.md` "maps each section, figure, table, theorem, and lemma of the paper ... to the Lean declarations and repository files that formalize it", with a **status** per row: *proved*, *conditional*, *open*, *trusted*, *disproof*, *pending retarget* (**[Repo]**, [PAPER_MAP.md](https://github.com/google-deepmind/code-verification/blob/main/docs/PAPER_MAP.md), opened via `gh api`, 2026-11-28). The statuses are defined as quoted in §13 below. Use this file as your table of contents when you open the Lean code.

**Java mental model for the whole report:** imagine proving, for *every possible input*, that a compiled `.jar`'s native twin (the final machine code) behaves as an abstract protocol model says, *including* a numeric bound on how much an attacker could gain. The proof is checked by a tiny trusted program (Lean's kernel) the way `javac`/bytecode verification check types — except the "types" encode a security theorem.

---

## 1. Abstract and §1 Introduction — what is claimed

**Claims [Report]** (Abstract, §1):

1. A "multi-agent AI framework for formal software specification and verification" with three components: "a human-guided agent for writing Lean specifications of code, a formal semantics of AArch64 machine code, and a team of autonomous prover agents whose proofs are accepted only if Lean's kernel checks them against the approved specification".
2. Scale: "about 6.3 million lines of machine-checked Lean proof code, resting on about 27,000 lines of trusted specifications and AArch64 semantics".
3. Coverage: "Signal's post-quantum PQXDH handshake and Triple Ratchet, establishing forward secrecy, authentication, post-compromise security, and handshake secrecy".
4. The novelty claim: "the first proofs connecting protocol-level security guarantees to the unmodified code of a widely used cryptographic protocol implementation" (Abstract); in §1 the wording is "the first proofs of protocol-level security properties for a widely deployed, unmodified implementation of a cryptographic protocol".

**Context the Introduction gives [Report]:** seL4 (a formally verified operating-system kernel) "took twenty person-years to verify" and CompCert (a verified C compiler) "took six"; those systems "was written specifically with verification in mind"; prior work targets "abstract protocol models, verification-friendly reimplementations, implementations modified to simplify verification, or narrower properties such as crash-freedom". The claim is that AI changes the *labour cost* (the Introduction says achieving the results "would have required years of expert labor with earlier tools" — a statement of belief by the authors, **[Report]**; not tested against a control).

**Interpretation notes [Inference]:**

* "First" is a priority claim bounded by every qualifier in the sentence: *protocol-level security properties* + *widely deployed* + *unmodified implementation*. Related work in §8 lists earlier work that verified implementations or protocol models separately, so the claim is the *combination* (see §11).
* The 6.3 M lines are mostly proofs and not a quality metric; what a human must trust is ≈27,000 lines (see §6 below). "6.3 million" measures *effort and size*, not assurance.
* Lines-of-code arithmetic from §7: 4.3 M (binary) + ≈1.3 M (computational) + ≈360 k (symbolic) + 220 k (bug disproofs/mutants) + 70 k (allocator) ≈ 6.25 M — consistent with "6.3 million" (**[Inference]**: our sum of the report's §7 figures).

**Figure 1 [Report]:** the gatekeeper accepts a proof only if the Lean kernel checks it and "the Lean comparator confirms that it proves exactly a held-out copy of the specification". Keep this in mind: it is the entire "AI cannot cheat" mechanism (§3 below).

---

## 2. §2 AlphaProof Code (the method)

### 2.1 Specification writing — "the hard part"

**Claim [Report]:** "the majority of human effort in software verification now lies in engineering the specification". A **specification** here is Lean theorem statements *plus every definition they depend on*, including environment models and "extern contracts" (statements about code outside the verified binary). Crucially the specification "must be trusted… and it cannot be automatically checked"; proofs are *untrusted* because the kernel checks them.

**Java analogy:** the specification is the public interface + Javadoc contract that every reviewer must read; the proof is an implementation detail checked by the compiler. If the contract is wrong (too weak, vacuous), a "verified" stamp means little — the same as an interface whose methods all return `true`.

All agents are "general-purpose coding agents" specialised by "skills" — natural-language documents (**[Report]**, §2). Spec-quality assurance tests [Report]:

| Test | What it does | Java analogy |
|---|---|---|
| Skeptical reviewer agents | A *different* model family reviews the draft spec for faithfulness and strength (§7) | Code review by a different team |
| Vacuity checks | Show hypotheses are jointly satisfiable and premises are met by concrete executions | A test proving your precondition isn't `false` |
| Mutation testing | Check that planted bugs would be caught; "16 of 17 mutants so far", each for one witness trace under a pinned concrete primitive interpretation | Mutation testing of a Java test suite (deliberately break the code, see whether tests fail) |
| Historical bugs | Reintroduce two real, fixed libsignal bugs | Regression tests |

### 2.2 The AArch64 semantics ("what does the CPU do?")

* A **formal semantics** of "user-mode AArch64 Linux" in Lean: single-threaded, statically linked programs. Instruction effects follow "Arm's machine-readable ASL specification" (Arm's own pseudo-code description of the architecture). Size: "467 instructions and 32 system calls in 7,801 lines of Lean" (**[Report]**, §2.2; also quoted in 05 §7.1).
* Testing of the semantics: "in lockstep against the Unicorn emulator and the Sail Armv9.4-A model"; loader and system calls "against `qemu-aarch64`" (**[Report]**, §2.2). Emulators are independent implementations; agreement is evidence, not proof.
* **What it does *not* model [Report]:** threads, asynchronous signals, custom signal handlers, vDSO (a kernel-provided user-space helper), dynamic linking, files outside the current directory. The report says soundness against real hardware "cannot be proved", so trusted definitions are kept small and tested.
* The core theorem form: `ElfRunsTo bin pre post` — "every run of bin from inputs satisfying pre ends in an outcome satisfying post, and that no run faults" (**[Report]**, §2.2; the statement lives in `Trusted/Process/Semantics.lean`).
* **Program logic:** a **separation logic / weakest-precondition** system (a standard formalism for reasoning about memory-manipulating programs) is proved sound inside Lean; "the program logic is proved sound and is not trusted" (**[Report]**, §2.2). **Java analogy:** a static analyser whose own correctness has been machine-proved, so you needn't trust it.
* **Overrides ("hooks"):** a hook replaces some function by a trusted rule. The report says overrides are used only for the 18 Rust panic entry points, mapped to SIGABRT (**[Report]**, §2.2, §4). See §12 for the version history of this number.
* Memory is a finite input; out-of-memory is handled by a theorem (§4.1 below), not assumed away.

### 2.3 The proof team

* Roles [Report]: orchestrator, team leads, workers, architect, integrator. "40–80 agents", one machine, "24–72 hours per campaign". (The report does not give total accelerator-hours or cost — **unknown**.)
* **Agents cannot edit specs.** They may propose *amendments* to a critic that "never sees the proof attempts". The critic requires: necessity (a machine-checked disproof or counterexample), no weakening of security, and small size. An example of an accepted amendment is "memcpy may copy from read-only memory" (a missing hypothesis that made a statement false of real code).
* **Java analogy:** developers (agents) must make the tests pass but cannot edit the tests; they may file a change request to a reviewer who has not seen the failing diffs.

### 2.4 The gatekeeper (why AI cannot cheat) — and its limits

The gatekeeper keeps a held-out copy of the spec from the baseline commit and runs a deterministic script using `comparator` (a Lean checker). It checks that: the statement and every definition it depends on are identical to the held-out copy; only standard axioms appear; the kernel accepts. In §7 the report adds: "Lean replays every proof in a fresh environment, and `sorry` and `native_decide` are rejected" (both defined in [02 §2.3](02-lean-and-formal-statements.md)).

**Why this matters (evidence):** the report cites a documented failure mode — "in one swarm of Lean-proving agents, an agent redefined a predicate used in a conjecture's hypothesis as `False`, and the trick spread to the rest of the swarm" (**[Report]**, §7; the report's reference [78]; we did not open it). Hence the "dependent definitions identical" check.

**Tooling note (checked 2026-11-28, `gh api`):** `leanprover/comparator` is **archived** (last push 2026-10-14); its README "Deprecation" section says it "has been merged into core as of Lean release v4.35.0 in the form of `lake comparator` and the accompanying `lake check`" and advises users to migrate (<https://github.com/leanprover/comparator>, re-read today via `gh api`). `leanprover/lean4checker` is archived too and replaced by `leanchecker` (see [09 §6](09-lean-run-log.md)). The report's own README still tells readers to build the older `leanprover/comparator` and pins `leanprover/lean4:v4.35.0` in `lean-toolchain` (**[Repo]**; `gh api`, 2026-11-28). **[Inference]:** reproducing this repository today means matching *its* pins, not using the newest tools; for new work prefer the in-core commands (see [08](08-engineering-relevance.md)).

---

## 3. §3 Background on Signal (summary; details in [05](05-signal-and-crypto-primer.md))

Target: libsignal **v0.105.4**, **one-to-one conversations only**. Two phases: handshake (PQXDH) then ratchet (Triple Ratchet = Double Ratchet + SPQR). Prekeys let the recipient be offline. Properties: forward secrecy, post-compromise security. Key bundle: X25519 identity key, signed prekey, Kyber1024 prekey (both signed with XEdDSA), optional one-time prekey; SPQR uses a separate ML-KEM-768 exchange (**[Report]**, §3). The report's **Table 1** compares the two proofs:

| | Symbolic proof | Computational proof |
|---|---|---|
| Attacker model | Dolev–Yao; can break DH or the KEM; idealised primitives | Classical probabilistic algorithms; concrete advantage bound (Theorem 2) |
| Assumptions | Idealised ("perfect") crypto | Gap-DH, XEdDSA unforgeability, Kyber1024 public-key collision bound 2⁻²⁵⁵, SH-CR, `KyberNoiseGap`, PRF/PRG of HKDF/HMAC, one-time CCA of AES-CBC+HMAC |
| Trusted model | Symbolic model + event layer, formalised definitions and assumptions, the byte-level Lean model of libsignal | Same |
| Not covered | — | computational secrecy, >2 parties, SPQR's post-quantum healing, quantum attackers (computational), multi-device state, adversarial first messages to later-promoted sessions, arbitrary KEMs, extreme scale where the bound reaches 1 |

(**[Report]**, Table 1 in §3; content as read earlier and re-checked against §5.2.5 and §9 today.) The symbolic guarantee carries the caveat "No run faults or diverges, except on a non-terminating SampleNTT matrix seed".

**The code is bigger than the protocol [Report]:** libsignal does archived sessions, out-of-order keys, SPQR chunking and protobuf parsing — none of which are in the textbook protocol. This gap is one of the report's central points: proofs "about the protocol" do not automatically cover the code's *extra* behaviours; here the binary-level proof does, because the whole executable is what is verified. One of the two historical bugs sits exactly in this gap: "a prekey message decrypted only under an archived session stored the new session state, including a copy of the signed prekey's secret" (§3, §6).

---

## 4. §4 Setup — what exact program is verified

**[Report]**, §4: the harness `libsignal-cli` (libsignal-protocol v0.105.4 + `spqr` v1.6.0) wraps "the unmodified crates". Four operations: `keygen`, `init`, `send`, `recv`.

* **`keygen` is NOT verified** — "the theorems instead take the parties' keys as part of their setup" (**[Report]**, §4). Java analogue: key generation is outside the `@Verified` boundary: it is treated as test fixtures.
* State is a directory; randomness comes from a `coins` file (so a run is deterministic given its coins — a trick that turns "random" into a plain input); the clock is fixed.
* Exit codes: 0 = accepted, 1 = rejected (and "no file written"), 2 = malformed input. §4.1: "If it [the model] rejects it, the run exits with code 1, prints nothing, and leaves every file unchanged."
* The *environment* plays both the server and the attacker: it controls the network, and compromise gives it the state files.
* **Sanity check against the real thing [Report]:** the scenario was also run on the Lean semantics "(15.6 M instructions, 10 invocations, identical outcomes)" — i.e., the Lean model of the CPU and the real binary agreed on that run.
* **Build [Report]:** stock `rustc` 1.98.1, musl static linking, LLVM `lld`; one AArch64 Linux executable of 1,024,984 bytes; "zero initial memory patches"; build pinned by SHA-256 (App. C.6 gives `f35c326d90895b1b52e5daf099bdc5cadff1e34ba3352b807a06a3d94c33e56a`) with `panic=abort` and one codegen unit.
* **Verified instruction by instruction [Report]:** CLI and file I/O, error formatting, the musl `mallocng` allocator, libc memory routines, SHA-256/512, HMAC-SHA256, AES-256-CBC (hardware AES and a software "fixslice" fallback), X25519, `curve25519-dalek` for XEdDSA, round-3 Kyber1024, `libcrux` ML-KEM-768, state machines, HKDF, protobuf, MAC verification. App. C.6: "All 55 cryptographic, allocator, libc, formatting, I/O and CPU-probe routines are linked and verified as machine code with zero non-panic external hooks".
* Spec of ML-KEM-768/Kyber1024 are cross-checked "against 70 NIST ACVP vectors and 10 round-3 KAT vectors" (ACVP/KAT = published known-answer test vectors) — evidence about the *specification*, not proof of faithfulness.
* **Relevance to real apps [Report]:** "the Signal apps for Android and iOS run the same Rust code" and theorems "carry over ... as long as we trust that they preserve the behavior" — an *argument* (**[Inference]** that it is not formally proved).

### 4.1 Binary-level guarantees (read this subsection slowly)

What the headline binary theorems say [Report, §4.1]: on every `init`, `send`, `recv` run whose inputs are within stated size limits —

* if the model accepts, the run "exits with code 0, prints the model's output, and leaves exactly the model's new state";
* if the model rejects, exit code 1, nothing printed, files unchanged;
* if the model panics, the run ends with SIGABRT;
* the CLI's own checks are proved: exit 2 if stdin exceeds 2²⁰ bytes; `send` rejects plaintexts longer than 10⁶ bytes;
* "no run faults, leaves an unmodeled state, or diverges outside the SampleNTT rejection loops".

**Two excused edge cases:** (1) running out of physical memory; (2) entering a SampleNTT rejection loop with a seed that "never yields 256 coefficients below 3329" (`SampleNTT` is a sampling step in ML-KEM; "probability 0 only under an idealized random extendable-output function" — i.e., theoretically possible, with probability treated as zero under an assumption). A separate theorem handles out-of-memory: with "1 GiB of memory beyond its loaded segments and an 8 MiB stack", "no run on inputs within the limits exhausts memory", proved by bounding heap use "through the verified mallocng allocator, using the fact that a session record stays below 1.2 MB".

**The conditions (environment) [Report]:** fresh process from plain ELF memory; only stdin/stdout/stderr open; empty environment; default signal state; fixed clock; pinned Linux auxiliary vector `AT_HWCAP = 0x1b` (floating point, SIMD, AES and PMULL enabled; LSE atomics disabled — hardware feature flags the process sees). The guarantees "say nothing about machines with less memory, processes launched with other files open, CPUs with different AT_HWCAP flags ... or the linked panic-unwinding code behind the 18 SIGABRT overrides".

**Interpretation [Inference]:** this is a *conditional* statement over an extremely specific environment. For a Java person: it's like proving a method correct *for a specific JVM flag set, memory limit and CPU feature set, single-threaded, no other open file descriptors*. The conditions are honest and listed; they are also narrow.

---

## 5. §5 Verifying Signal — two proofs, two models

**[Report]**, §5 intro: "In the symbolic model, cryptographic primitives are idealized and output abstract terms"; "In the computational model, messages are bit strings and the adversary is a probabilistic algorithm that interacts with the protocol through a bounded number of oracle queries" (explained in [05 §6](05-signal-and-crypto-primer.md)). Two reasons for both: to learn whether agents can do proofs in both models, and because "the two proofs give different assurances". The symbolic proof "also covers an attacker (for example, a future quantum computer) that breaks Diffie–Hellman after the handshake"; the computational proof "only covers classical adversaries".

**Both share the binary-level facts**, so they are *not* two independent experiments (as [03-alphaproof-code.md §5](../03-alphaproof-code.md) in the existing collection also notes).

### 5.1 Symbolic proofs (summary)

Approach [Report]: (1) a symbolic model of PQXDH + Triple Ratchet in **DyLean** (an existing Lean framework for symbolic cryptography); (2) ten security theorems "replicating the symbolic state-of-the-art for Signal"; (3) a thin trusted **event layer** that turns binary executions into protocol events — "one event per run of `libsignal-cli`, and one per leak, break or inversion by the attacker between runs"; (4) a **refinement** (every hardware trace is explained by a model trace "up to collisions") using a trusted **concretisation function γ** (bytes ↔ model terms); (5) **preservation** (refinement + model-level theorems ⇒ same ten properties on the binary's traces). *Collisions* = two supposedly distinct values turning out equal (e.g. equal random coins); for those cases the guarantee holds only for the explained prefix of the trace.

Limitations [Report, §5.1.6, re-read today]: "Our guarantees are symbolic: they assume perfect cryptography and say nothing about the computational secrecy of bytes"; "the theorem excuses byte collisions but does not bound their probability"; the hardware traces cover a narrower scenario than the model (Bob gets one signed prekey, one reusable last-resort Kyber prekey and at most one one-time prekey; "one-time Kyber prekeys are not covered"; coins files of exactly 192, 64 and 32 bytes for `init`, `send`, `recv`); "side channels and other secrets in memory are out of scope"; the theorem "assumes fresh coins; if the coins come from a CSPRNG, this fails with probability about k²/2²⁵¹ over k draws" (CSPRNG = cryptographically secure random number generator, Java's `SecureRandom`). **A subtle one:** "An exact replay of a prekey message counts as the same session in the model, so our forward secrecy and post-compromise security theorems do not rule out the replay-based loss of forward secrecy described by Cheval et al. [40, §3.2.2–3.2.3]: the binary runs libsignal's deduplication of base keys, but the model does not require it." SPQR keys are attacker-chosen in the ratchet theorems (so *post-quantum healing is not proved*; §9). The report states its own ambition modestly: "we do not aim to advance the state of the art in what has been proven about the Signal protocol at the symbolic level. Our contribution is replicating the state of the art at the symbolic level and rigorously connecting it to the assembly implementation for the first time" (§5 intro to symbolic proofs). **[Inference]:** i.e., the *novelty* is the connection to the binary, not new protocol analysis.

### 5.2 Computational proofs

* Model: the game from Fiedler & Günther's PQXDH analysis, combined with the Alwen–Coretti–Dodis (ACD19) Double Ratchet game (names from the report; we did not open these papers).
* **Theorem 2** (simplified), as in [05 §6.1](05-signal-and-crypto-primer.md): `Adv_bin(A) ≤ 2ε_KI + Σ_k Sess_k + 2·N_send·N_spk·δ_kem + 2ε_mlkem(A) + 2ε_ntt(A)`. Reading: "if every assumption holds, every term is small and no efficient adversary breaks the executable" (**[Report]**, §5.2.3). Two terms, ε_mlkem and ε_ntt, "depend on the adversary itself" and the second is "not bounded in Lean, as the adversary influences the seeds" (**[Report]**, §4.1).
* **Clause 1** is libsignal's real handshake H_lib; **Clause 2** replaces its HKDF with a random oracle H_ro; Clause 2 is **conditional** on `KeyIndRoGap`, which "remains an unproved hypothesis in the standard model" (**[Report]**, §9; repo status "conditional").
* **The reduction language has a cost semantics** (§5.2.2): reductions are written in a restricted language with step costs so "there exist cost-bounded reductions" is not vacuous. Without cost accounting, "there exists a reduction" is trivially satisfiable by an unbounded one. **[Inference]** explanation; the report's §6 last paragraph uses the same logic: refuting the computational theorem "amounts to proving the hardness assumptions themselves, an open problem."
* **5.2.5 Limitations [Report]:** "Our bounds give no guarantee against a quantum adversary." The adversary cannot inject its own PQXDH initial message to the responder of a session that is later promoted; payload privacy and responder authentication are not covered for first messages of never-promoted handshakes; corruption is refused at some points (as in ACD19); identity keys are trusted on first use (TOFU); Theorem 2 is specialised to round-3 Kyber1024. MAC-bound arithmetic: see [05 §6.1](05-signal-and-crypto-primer.md).

### 5.3 The trusted computing base (TCB) — the page to bookmark

Verbatim structure [Report, §5.3]: to believe the theorems "a reader must check their statements and, transitively, every definition they use". Trusted: the symbolic definitions (DyLean model, event layer, γ, refinement statement with its collision clause, environment restrictions); the computational definitions (games, assumptions, bound, Lean model of libsignal/SPQR, the random-oracle step); both: (a) the AArch64 semantics and the Lean model of how Linux runs a process, (b) "the closed Lean specifications of the low-level cryptographic primitives and the algebraic or hardness properties assumed of them", (c) "the ELF symbol-table entries for the 18 Rust panic overrides (SIGABRT) and 5 SampleNTT entry points"; the reproducible-build scripts. **Not trusted:** model-level proofs, refinement, game hops, function contracts, program logic, the Rust source, the compiler. "trusting our proofs also requires trusting Lean itself" (the kernel; the report notes independent kernels and consistency proofs exist, citing [36, 37, 16] — not opened).

**Size of the TCB [Report, §7]:** reading "every definition that our headline theorems depend on means reading about 19,000 lines of code in the repository (about 26,000 with documentation), plus about 8,000 lines of the AArch64 semantics and the 23 symbol-table addresses". So a *human audit* is ~27,000 lines — a tractable, but non-trivial, review (**[Inference]**; the report does not say any outside party has completed that audit; see §15 gaps).

---

## 6. §6 Finding historical bugs — what the bug tests prove (and what they do not)

**Setup [Report]:** two real, now-fixed libsignal bugs reported by Cheval et al. were reintroduced by reverse-applying the fix commits to v0.105.4: (1) *"Weak state"* (fix `cd36118`): a prekey message that fails on the new session is trial-decrypted with older sessions, and on success the new session's unconfirmed state — "which holds a copy of the signed prekey secret" — is stored; (2) *"Small subgroup"* (fix `5293caa`): the PQXDH responder doesn't check the initiator's X25519 base key is torsion-free and in range, "so a replayed handshake with a mangled base key creates a second session with the same shared secret". Plus a suite of **17 synthetic mutants** (e.g., "skipping ciphertext MAC verification, leaking the MAC key in wire metadata, retaining rotated-out ratchet private keys, or skipping one-time prekey deletion").

**Two halves of each refutation [Report]:**

* **(S) Specification half**, machine-free: for a concrete witness trace, under a valid primitive interpretation, "no choice of opaque semantics ... explains the resulting fresh-coin hardware trace τ in the model or excuses it as a collision". The default build verifies this for both historical bugs (one witness trace each) and for **16 of 17** mutants; all 17 have "non-vacuity witnesses".
* **(I) Implementation half:** the buggy binary Asm_bug "produces τ under the AArch64 semantics". For the two historical bugs, full-binary refutations were kernel-checked only "against an earlier 36-hook version of the untrusted placed helper `SignalSessionSecurePlaced`"; they live in a non-default library "not built by CI and not replayed by comparator"; "regenerating them and retargeting them to Theorem 1's trusted ELF-direct `SignalSessionSecure` statement remains open". For the 17 synthetic mutants, "their 17 full binary disproof obligations ... remain open `sorry` stubs in the non-default library".
* The repo's own status legend agrees: **"disproof"** = a proved theorem refuting the spec on a deliberately broken binary — "none yet on `main`, §6" (**[Repo]**, PAPER_MAP.md) and **"open"** = stated on `main` with `sorry` — "only the 17 non-default synthetic mutation stubs ... no headline or main-body theorem uses `sorryAx`" (**[Repo]**, PAPER_MAP.md, same file).

**What this evidence supports [Inference]:** the *specification* is able to tell these bad traces from good ones (the S halves are in the default CI build). **What it does not support:** a claim that the *verified binary* has been shown to be rejected for each bad variant end-to-end under the current trusted statement — for the current ELF-direct statement that part is explicitly open. So a sentence like "the proof detected the two historical bugs" is accurate only in the weaker S-half sense, plus the older 36-hook checkpoint for the full binaries.

**On the computational theorem:** refuting it "is much harder" — you would have to exhibit an adversary for which every cost-bounded reduction rarely succeeds, which "amounts to proving the hardness assumptions themselves". So bug tests are done against the symbolic statement only (**[Report]**, §6 last paragraph).

**Meaning of the Lean snippet in §6:** `SignalSessionSecure bytes := ∃ elf addrs, ElfImage.parse bytes = .ok elf ∧ resolveCliElfAddrs bytes elf = .ok addrs ∧ CliElfProgress elf addrs ∧ SignalSessionSecureFor HooksMatchPlaced (elfRel elf addrs)` — in words: "the byte string parses as an ELF; the 18+5 addresses can be resolved from its symbol table; the binary makes progress; and the symbolic security statement holds for the relation induced by that ELF". Java analogue: `isSecure(byte[] jar) := parses(jar) ∧ resolvesRequiredSymbols(jar) ∧ …` (our paraphrase; **[Inference]**).

---

## 7. §7 AlphaProof Code in practice — the human/agent split

| Fact | Value | Source |
|---|---|---|
| Team and time | "a team of five over four weeks, working in parallel on symbolic and computational proofs" | **[Report]** §7 |
| Machines | "Each of us ran agents nonstop on our own workstation" | §7 |
| Models | Specifications by "Gemini 4 Carbon and Claude Opus 5.5" (an agent from a different family reviews each draft); proofs "entirely by agent teams powered by Gemini 4 Carbon"; "none of the authors wrote any proof code" | §7 |
| Spec directories | "about 42,000 lines, but only part of them is trusted: every file is marked as trusted, trusted in part, or checked by Lean" | §7 |
| Clean-build time | "A clean build of our proofs could take several hours" | §7 |
| Deviation catalogue | records every departure from reference papers or libsignal: "over 200 entries" (computational), "about 35" (symbolic) | §7 |

**Findings about prior literature [Report, §7]** (the authors' claims; we did not check them): fifteen gaps or bugs in the computational analysis of the Double Ratchet (ref. [7], e.g. "missing hypotheses and security game conditions that allow trivial wins"); ProVerif queries in Cheval–Jacomme–Richards (ref. [40]) that "look up skipped message keys at the wrong ratchet index, which makes receiver-side forward secrecy false as printed"; in Bhargavan et al.'s PQXDH analysis (ref. [28]) a literal reading of "some SPK_B was compromised" makes a corollary unprovable. **[Inference]:** these are secondary findings on *papers*, not on Signal's code. They are significant if confirmed by the original authors; the report does not say whether the authors of [7], [40], [28] have confirmed them.

**Lessons [Report] in the authors' words:** "once proofs become cheap, the hard question is what to prove"; "The majority of our effort went not into proofs but into specifications"; agents "will sometimes weaken [a goal]" (§7, citing [107, 78]); "Left to themselves, agents produced specifications that were hard to audit".

**Important for the "four weeks" figure:** §7 says the five people spent four weeks "directing specification work and launching proof campaigns". So the four weeks **include** specification work (our correction of an earlier statement in [04-evidence-and-interpretation.md](../04-evidence-and-interpretation.md); see §16). Also "much of our early effort went into the skills that define the agent team" and "early in the project, small source changes or a recompiled binary required large proof repairs. Better program-semantics infrastructure later reduced this." Whether the AArch64 semantics pre-existed the four weeks is **not stated** in §7 (unknown).

**The human role [Report]:** "we decided the scope and order of the work, chose the reference models, and guided and approved the trusted statements"; designed the reduction language with cost semantics; for the symbolic proof, "an event layer and concretization homomorphism"; "We did not write proofs."

---

## 8. §8 Related work — where this sits

Per our reading of §8 (details only partly re-read; names as in the report): Arquint et al. verify annotated Go and Java code (WireGuard) against a Tamarin model — "but on modified code" per the report; also LibSignal\*, s2n/SAW, hax, CompCert, seL4. Concurrent AI-for-machine-code efforts named in the report: MachCSL (xv6/RISC-V), RISC-V fuzz targets and a Zellic glibc start-up verification. The report also cites AI-formalisation milestones (a 25,000-line strong Prime Number Theorem formalisation and an AI Fermat's Last Theorem formalisation of ~13 M lines, ref. [9]) that we **could not verify**.

**Reading [Inference]:** the report's "first" is a claim of *combination*. The report itself acknowledges earlier verification work on protocol *models*, implementations *modified to ease verification*, and implementations with *narrower* properties. Contrast the vendor blog's wording in §12.

---

## 9. §9 Discussion — the authors' own limits and futures

[Report] Three directions: (1) *strengthen the theorems* (computational theorem is classical; "our ratchet theorems let the attacker choose SPQR's keys, so neither proves the post-quantum healing that SPQR is designed to provide"); (2) *reduce the trusted base* (18 panic overrides; pinned `AT_HWCAP`; the Kyber assumptions `Pr[pk = t] ≤ 2⁻²⁵⁵`, `KyberNoiseGap`, and `KeyIndRoGap`); (3) *widen the scope* (group messaging, sealed sender, server-side). Also: machine-code verification means "one needs to trust less — there is no need to model the semantics of high-level languages like Rust and C++ or assume that the compiler is correct", but "proofs at this level are long"; source-level verification "remains a worthwhile way to reduce the compute cost of proof" at the price of trusting the compiler/language semantics.

The closing lesson: "while proofs are now much cheaper, specifications remain hard. The specification of a nontrivial software artifact is itself a nontrivial software artifact." **[Report]**, the authors' conclusion; their evidence is a single case study.

---

## 10. The appendices (map only; we read them selectively)

| Appendix | Content | What we verified |
|---|---|---|
| A. The Signal Protocol in Detail | Notation, key schedule, Figure 8 | Existence and role; not read line by line |
| B. Symbolic Proofs | DyLean model, event layer, refinement, ten theorems | Existence; the §5.1 summary above |
| C. Computational Proofs | Games, cost semantics (§C.2), main theorem (§C.4), assumptions (§C.5), **restrictions (§C.6)** | C.6 read: restrictions include "Prekey messages are covered only in canonical protobuf encoding", fixed message lengths, TOFU, corruption refused until epoch 10 (read earlier), the pinned build facts quoted in §4 |

**Tip:** App. C.6 is the most candid "what's missing" list; read it after §5.2.5.

---

## 11. What is and is not proven — one table

| Question | Answer | Evidence |
|---|---|---|
| Are the theorems about the actual compiled code? | Yes, about one pinned AArch64 executable built from unmodified libsignal v0.105.4 + SPQR v1.6.0 via a CLI harness | **[Report]** §4, §4.1, C.6 |
| Is it the Signal app? | No. Android/iOS apps run the same Rust code, but carry-over is argued, not proved | **[Report]** §4 |
| Is `keygen` verified? | No — keys are setup | **[Report]** §4 |
| Group chats, sealed sender, servers, multi-device? | Not covered | **[Report]** §3 Table 1, §9 |
| Post-quantum security of the computational proof? | No — classical adversaries only | **[Report]** §5.2.5 |
| Post-quantum healing of SPQR? | Not proved (attacker may choose SPQR keys) | **[Report]** §9 |
| Symbolic: later DH break? | Handshake secrecy against a later DH break is covered | **[Report]** §1, §5 |
| Side channels (timing, cache)? | Out of scope | **[Report]** §5.1.6 ("side channels and other secrets in memory are out of scope") |
| Replay of a prekey message? | The symbolic FS/PCS theorems "do not rule out" the replay-based loss of forward secrecy described by Cheval et al., because the model counts an exact replay as the same session | **[Report]** §5.1.6 |
| Compiler trusted? | No | **[Report]** §5.3 |
| Is the Lean kernel/semantics/specification trusted? | Yes: kernel, AArch64 semantics, specs/statements, symbol-table addresses, build scripts | **[Report]** §5.3 |
| Any `sorry` in headline theorems? | The authors state none: only 17 non-default mutant stubs | **[Repo]** PAPER_MAP.md (not independently checked by us) |
| Independent replication? | None found; the report is not peer-reviewed | Our search; see [00 §Not verified](00-index.md) |

---

## 12. Hooks, panics, `sorry`: a caveat register

| Caveat | Meaning (jargon explained) | Where | Why it matters |
|---|---|---|---|
| **18 panic overrides** | A *panic* is Rust's fatal-error path (like an uncaught exception that unwinds the stack). The semantics replaces those 18 entry points by "terminate with SIGABRT" instead of running the linked unwinding code. The build uses `panic=abort`. | **[Report]** §4, §4.1, C.6 | The real panic-unwinding code is **not** verified: "executing the linked Rust panic-unwinding chain is deferred" |
| **5 SampleNTT addresses** | Entry points of an ML-KEM sampling loop whose termination depends on a seed property; excused from termination | **[Report]** §4.1 | Termination/flag-probability term not bounded in Lean |
| **Hooks, version history** | Earlier article about an earlier version counted "39 hooked routines"; a repo PR described "37 → 27"; the live report/README now say "zero non-panic external hooks" and only the 18 panic overrides | **[Secondary]** [Frontier Wire](https://thefrontierwire.com/articles/alphaproof-code-signal-verification/) (HTTP 200; not rerunning proofs, as it states); **[Report]**/**[Repo]** for the current claim | Cite the *version* you read; counts changed. The article explicitly says it "has not rerun the proofs" |
| **36-hook variant** | The older helper used for the two historical-bug full-binary refutations | **[Report]** §6 | Those refutations aren't retargeted to the current trusted statement |
| **`sorry`** | Lean's "proof omitted" placeholder; compiles with a warning; depends on axiom `sorryAx` ([02 §2.3](02-lean-and-formal-statements.md); [09](09-lean-run-log.md) shows the literal output) | **[Report]** §6, §7; **[Repo]** PAPER_MAP.md | Authors say only the 17 non-default mutant disproof stubs use it; gatekeeper rejects it for the default theorems |
| **`native_decide`** | A Lean command that evaluates a proposition by compiled code, adding trust beyond the kernel | **[Report]** §7 ("rejected") | An agent could otherwise "prove" via unchecked computation |
| **Vacuous proofs** | Proving something empty (hypothesis impossible) | **[Report]** §2.1, §7 | Mitigated by "witnesses that it holds on some reachable state" for every new invariant |

PAPER_MAP.md's exact definitions (**[Repo]**, same file as above): *proved* = "a theorem on `main` whose transitive axioms are only Lean's three standard axioms (`propext`, `Classical.choice`, `Quot.sound`), fail-closed enforced end-to-end by `comparator/run.sh`"; *conditional* = "proved under an explicit named hypothesis that is not discharged (specifically, Clause 2 of Theorem 2 ...)"; *trusted* = "a definition or specification in the trusted computing base".

---

## 13. Vendor blog vs the report — claims that differ

Vendor blog: <https://deepmind.google/blog/introducing-alphaproof-code/> (dated 2026-11-10; Kohli & Chaudhuri; read earlier in this task, HTTP 200).

| Blog claim (**[Vendor]**) | What the report says | Our reading |
|---|---|---|
| "just one percent of the codebase" flagged for human second look | We searched the report HTML text for "one percent" and "1%": **0 matches** | Not verifiable from the report; treat as an unreviewed project statement |
| "the first time the implementation of a widely deployed protocol like this has been formally verified by any method, with or without AI" | The report's claim is narrower: first *protocol-level security proofs for an unmodified widely deployed implementation*; §8 lists earlier verified implementations of other kinds | The blog's wording is stronger than the report's **[Inference]** |
| "over six million lines", "four weeks", two reintroduced bugs | Consistent with §7 and §6 | Consistent |

## 14. Reproducibility facts from the repository README (authors' instructions)

**[Repo]**, README (read via `gh api repos/google-deepmind/code-verification/readme`, 2026-11-28):

* Requires Lean 4 via `elan` — `lean-toolchain` pins `leanprover/lean4:v4.35.0` (we confirmed the file content); Rust `1.98.1`; `protoc`; LLVM `ld.lld` `22.1.8`; Zig `0.16.0`.
* "check all default Lean proofs (several hours, ~15–34 GiB peak RAM)".
* Binary builds: `./scripts/cli-elf-stock --stdbin --build` then `--verify-pin` then `lake build CliElfLib`.
* Comparator: runs "only [on] Linux" because it sandboxes with `landrun` (Linux Landlock).
* Axiom audit scripts: `scripts/trusted-closure.sh` lists per-theorem transitive trusted definitions and "kernel axioms".
* Licence: the README says code is under Apache-2.0 while GitHub's API reports `NOASSERTION`; check the actual files before reuse (**[Inference]**: mixed/unrecognised licence headers).
* **Not done by us:** none of these commands were run. Maintenance: not archived; last push 2026-11-20 (`gh api`).

---

## 15. Gaps and unverified items (specific to this report)

* No independent replay of the proofs exists in what we found; the Frontier Wire article says it did not rerun them either (**[Secondary]**).
* We did not open the PDF version at <https://deepmind.google/documents/36/Formal_Verification_of_Signal_4.pdf> (HTTP 200, not read) and did not compare it with the HTML.
* The report's external references (e.g. [7], [28], [40], [78], [107], and the FLT/PNT formalisation claims) were not opened.
* Whether the AArch64 semantics pre-existed the four-week project: unknown.
* Total compute cost of the agent campaigns: not disclosed in the text we read ("unknown").
* Whether Signal Messenger's team audited the 27,000-line trusted base: not stated in the report. (The blog quotes Signal's CTO positively; that is a **[Vendor]** statement, not an audit.)

## 16. Corrections to the existing collection discovered here

* [04-evidence-and-interpretation.md](../04-evidence-and-interpretation.md) said four weeks "is the five-person proof phase after specifications and tooling existed (the semantics and workflow predate it)". The report's §7 says the same four weeks were spent "directing specification work and launching proof campaigns", and that semantics infrastructure improved during the project. That sentence has been corrected (see [00-index.md](00-index.md) §Corrections).

## 17. Self-check

1. Name three things you must trust for the theorems to mean what they say. (Specification statements/definitions; AArch64 + Linux-process semantics; Lean kernel; the 23 symbol addresses; build scripts.)
2. Why is the compiler not trusted, and what does that buy? (The theorem is about the compiled output; compiler bugs cannot silently invalidate it.)
3. What does "16 of 17 mutants" actually measure? (Specification-half witnesses that a given bad trace is unexplained — not end-to-end binary disproofs.)
4. Which bug-test refutations remain open? (The retargeting of the two historical-bug full-binary refutations, and 17 mutant full-binary disproof stubs.)

Next: [07 — comparison table](07-comparison-table.md).
