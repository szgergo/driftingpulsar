# 09 — Lean run log: what we actually executed (2026-11-28)

> **Purpose:** the other files show small Lean 4 (a proof assistant, i.e. a program that checks mathematical proofs) snippets. This file records exactly which of them were really run, with what tool versions, and what Lean answered. Nothing in §4 is copied from a website: it is the literal output of our run.
>
> **Labels used in this collection:** **[Paper]** = the Nature paper's own claim; **[Report]** = the AlphaProof Code technical report's own claim; **[Independent]** = evidence from a source not written by the system's builders; **[Vendor]** = company announcement/blog; **[Inference]** = our own reasoning; **[Projection]** = a forecast; **[Run]** = something we executed ourselves.

## 1. What was and was not run

| Item | Status |
|---|---|
| Core Lean 4 (no Mathlib) proofs in `Demo.lean` and a deliberately failing `Bad.lean` | **Run** (below) |
| A proof that imports **Mathlib** (Lean's big maths library) | **Not run.** Mathlib's compiled cache is very large; we judged it disproportionate for a reading companion. Every Lean snippet in this collection that is *not* in `Demo.lean` below is **not verified by us**. |
| `lake comparator`, `leanchecker` (the checkers the Code report's pipeline relies on, or that replaced them) | **Not run.** We only read their documentation (see §6). |
| The AlphaProof system itself; the Code repository's Lean proofs (~6.3M lines) | **Not run, not rebuilt.** The report says a clean build takes "several hours" ([report §7](https://google-deepmind.github.io/code-verification/)); we did not try. |

## 2. Environment and exact commands

* Host: macOS (Darwin), Docker 29.9.3 with a running daemon (checked in this session).
* Container image: `mcr.microsoft.com/devcontainers/base:bookworm` (Debian 12, `aarch64`), **already present locally** and used with `--pull=never`, so no new image was pulled.
* Scratch directory: created with `mktemp -d` (under the macOS temp folder), holding only `Demo.lean` and `Bad.lean`. **Deleted afterwards**; we confirmed no `apleancheck*` directory remained. The container was started with `--rm` (auto-removed); no Docker volumes were created.
* Network: the container had default network access, which was **needed** to download the Lean installer and toolchain. (This is the one deviation from "no network unless needed to pull".)
* Tool versions: `elan` (the Lean version manager, analogous to SDKMAN/jenv for JDKs) and Lean `v4.36.0`, the latest release on 2026-11-28 ([release page](https://github.com/leanprover/lean4/releases/tag/v4.36.0); published 2026-11-16 per `gh api`).

Commands (verbatim apart from the temp path, written `$D`):

```bash
# 1) probe the image
docker run --rm --pull=never mcr.microsoft.com/devcontainers/base:bookworm \
  bash -c 'cat /etc/os-release | head -2; which curl git; uname -m'

# 2) install elan + Lean 4.36.0 inside a throw-away container and check two files
docker run --rm --pull=never -v "$D":/work -w /work \
  mcr.microsoft.com/devcontainers/base:bookworm bash -c '
set -e
curl -sSf https://elan.lean-lang.org/elan-init.sh -o /tmp/elan-init.sh
sh /tmp/elan-init.sh -y --default-toolchain leanprover/lean4:v4.36.0 --no-modify-path > /tmp/elan.log 2>&1
export PATH=$HOME/.elan/bin:$PATH
elan --version; lean --version
lean Demo.lean; echo "exit=$?"
lean Bad.lean;  echo "exit=$?"
'
```

**Honest limitation:** the installer script was downloaded over HTTPS and executed without us verifying a signature or checksum. The container was disposable, so the exposure was limited, but this is not a hardened supply-chain procedure. For real work, follow the instructions in the [elan repository](https://github.com/leanprover/elan) and pin versions.

## 3. The file `Demo.lean` (core Lean only)

```lean
/-! Reading-companion demo: core Lean 4 only (no Mathlib). -/

-- 1. A statement is a type; a proof is a term of that type (term mode).
theorem and_swap (P Q : Prop) : P ∧ Q → Q ∧ P :=
  fun ⟨hp, hq⟩ => ⟨hq, hp⟩

-- 2. The same statement proved in tactic mode (a script that builds the term).
theorem and_swap_tac (P Q : Prop) : P ∧ Q → Q ∧ P := by
  intro h
  obtain ⟨hp, hq⟩ := h
  exact ⟨hq, hp⟩

-- 3. A lemma about natural numbers, by induction (the cases mirror Nat's definition).
theorem my_zero_add (n : Nat) : 0 + n = n := by
  induction n with
  | zero => rfl
  | succ k ih => rw [Nat.add_succ, ih]

-- 4. "If n is even then n + 2 is even", with our own definition of even.
def MyEven (n : Nat) : Prop := ∃ k, n = 2 * k

theorem my_even_add_two (n : Nat) (h : MyEven n) : MyEven (n + 2) := by
  obtain ⟨k, hk⟩ := h
  exact ⟨k + 1, by omega⟩

-- 5. A vacuous theorem: the hypothesis is impossible, so the (absurd) conclusion is provable.
theorem vacuous (n : Nat) (h : n % 2 = 0 ∧ n % 2 = 1) : n + 2 = 7 := by
  omega

-- 6. An unfinished proof: `sorry` makes Lean accept it with a warning, but it adds an axiom.
theorem unfinished (n : Nat) : n + 0 = n + 1 := by
  sorry

-- What does the kernel-checked result depend on?
#print axioms and_swap
#print axioms my_zero_add
#print axioms my_even_add_two
#print axioms vacuous
#print axioms unfinished

-- The statement itself, as Lean prints it.
#check @my_zero_add
#check @my_even_add_two
```

And `Bad.lean` (a *false* statement; no honest proof can exist):

```lean
-- A wrong proof attempt: the statement is false, so no honest proof exists.
theorem wrong (n : Nat) : n + 1 = n := by
  omega
```

## 4. Literal output **[Run]**

```text
--- versions
elan 4.4.0 (3cc76985a 2026-11-18)
warning: could not canonicalize path: '/root/.elan/toolchains'
warning: could not canonicalize path: '/root/.elan/toolchains'
info: downloading https://releases.lean-lang.org/lean4/v4.36.0/lean-4.36.0-linux_aarch64.tar.zst
info: installing /root/.elan/toolchains/leanprover--lean4---v4.36.0
Lean (version 4.36.0, aarch64-unknown-linux-gnu, commit 611c117bfaf7b7ae1cfcf246ce6fba31e8f509e9, Release)
--- Demo.lean
Demo.lean:31:8: warning: declaration uses `sorry`
'and_swap' does not depend on any axioms
'my_zero_add' does not depend on any axioms
'my_even_add_two' depends on axioms: [propext, Quot.sound]
'vacuous' depends on axioms: [propext, Quot.sound]
'unfinished' depends on axioms: [sorryAx]
my_zero_add : ∀ (n : Nat), 0 + n = n
my_even_add_two : ∀ (n : Nat), MyEven n → MyEven (n + 2)
exit=0
--- Bad.lean
Bad.lean:3:2: error: omega could not prove the goal:
a possible counterexample may satisfy the constraints
  a ≥ 0
where
 a := ↑n
```

(The two `could not canonicalize path` lines are harmless installer warnings. We did not capture the exit code of the failing `Bad.lean` run: the shell script used `set -e` and stopped at the error, so no `exit=` line was printed for it; the error message itself is the evidence. The proof of `and_swap_tac` printed nothing, which in Lean means "accepted, no warnings".)

## 5. How to read the output (this is the point of the exercise)

| Output line | What it teaches |
|---|---|
| `Demo.lean:31:8: warning: declaration uses sorry` + `exit=0` | A file containing a **hole** (`sorry`) still "compiles". Success of `lean` alone is **not** proof of completeness. Java analogy: a method body that does `throw new UnsupportedOperationException()` compiles; so does a `// TODO`. |
| `'and_swap' does not depend on any axioms` | The proof is built purely from Lean's logic; nothing extra assumed. |
| `'my_even_add_two' depends on axioms: [propext, Quot.sound]` | These are two of the three *standard* axioms (the third is `Classical.choice`). The Lean community's checklist says a finished proof should print a subset of `[propext, Classical.choice, Quot.sound]` ([Did you prove it?](https://leanprover-community.github.io/did_you_prove_it.html)). The Nature paper says its final check enforces exactly these three ([PMC12999475](https://pmc.ncbi.nlm.nih.gov/articles/PMC12999475/), Methods, Lean environment — **[Paper]**). |
| `'unfinished' depends on axioms: [sorryAx]` | The hole shows up as the axiom `sorryAx`. This is why both works insist on an axiom check: AlphaProof's pipeline disallows `sorry` in final proofs (**[Paper]**, Methods) and the AlphaProof Code gatekeeper requires "standard axioms only" (**[Report]** [§2.4](https://google-deepmind.github.io/code-verification/); the standalone `comparator` README lists `permitted_axioms` as `propext`, `Quot.sound`, `Classical.choice`, see [leanprover/comparator](https://github.com/leanprover/comparator)). |
| `'vacuous' depends on axioms: [propext, Quot.sound]` | The kernel happily accepted a theorem whose hypotheses are contradictory. A proof is only as meaningful as its *statement*; the Code report's "vacuity checks" and "non-vacuity witnesses" exist for this reason (**[Report]** [§2 and §6](https://google-deepmind.github.io/code-verification/)). |
| `Bad.lean ... omega could not prove the goal` | A false statement cannot be proved; the tactic `omega` (a decision procedure for linear integer arithmetic) fails with a counterexample sketch rather than silently succeeding. |

## 6. Maintenance evidence for the tools we recommend (checked 2026-11-28 with `gh api`)

| Tool | Evidence | Status |
|---|---|---|
| [`leanprover/lean4`](https://github.com/leanprover/lean4) | Not archived; last push 2026-11-28; release `v4.36.0` published 2026-11-16 | Actively maintained |
| [`leanprover-community/mathlib4`](https://github.com/leanprover-community/mathlib4) | Not archived; latest commit 2026-11-28 17:04 UTC; its `lean-toolchain` file on that commit says `leanprover/lean4:v4.37.0-rc1`; Apache-2.0 | Actively maintained (it tracks Lean release candidates) |
| [`leanprover/elan`](https://github.com/leanprover/elan) | Release `v4.4.0` published 2026-11-18; the installer printed `elan 4.4.0` in our run | Actively maintained |
| [`leanprover/comparator`](https://github.com/leanprover/comparator) | **Archived**; README "Deprecation": merged into core Lean as `lake comparator` / `lake check` as of Lean v4.35.0; users advised to migrate | Standalone repo deprecated; use the built-in commands |
| [`leanprover/lean4checker`](https://github.com/leanprover/lean4checker) | **Archived**; README: now `leanchecker`, shipped with every toolchain since v4.28.0 | Standalone repo deprecated; use `lake env leanchecker` |

**Why the last two rows matter:** the AlphaProof Code report (dated 2026-11-10) names the tool `comparator` as the final gatekeeper (**[Report]** §2.4). The standalone repository has since been archived in favour of built-in commands. **[Inference]** If you want to reproduce their gatekeeping today, expect to use `lake comparator`; we did not test whether the report's artifacts build against that. See [06](06-code-report-walkthrough.md).

## 7. Cleanup record

* `Demo.lean`/`Bad.lean` and their temp directory: removed (`rm -rf`, then verified the count of leftover `apleancheck*` directories was 0).
* Containers: all started with `--rm`; `docker ps -a` afterwards shows only three unrelated, long-exited devcontainer feature containers that pre-date this task (not ours).
* No files were written outside this documentation directory.
