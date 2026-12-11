# 02 — Prerequisites A: formal statements, Lean 4, Mathlib, tactics, and what the kernel really checks

> **Reader:** Java architect, minimal AI background, mid-level maths. **Goal:** after this file you can read the Lean-related parts of both works without guessing.
> **Label legend:** **[Paper]** = Nature paper's own claim · **[Report]** = AlphaProof Code report's own claim · **[Independent]** = not written by the builders · **[Vendor]** = company blog · **[Inference]** = our reasoning · **[Run]** = we executed it (see [09-lean-run-log.md](09-lean-run-log.md)).
> **Sources opened for this file:** the Nature paper ([PMC12999475](https://pmc.ncbi.nlm.nih.gov/articles/PMC12999475/), DOI [10.1038/s41586-025-09833-y](https://doi.org/10.1038/s41586-025-09833-y)); the Code report ([google-deepmind.github.io/code-verification](https://google-deepmind.github.io/code-verification/)); the Lean community page [Did you prove it?](https://leanprover-community.github.io/did_you_prove_it.html); the [Mathlib statistics page](https://mathlib.org/mathlib_stats.html); the [Mathlib paper abstract](https://arxiv.org/abs/1910.09336); our own Lean run.

---

## 1. Informal vs formal statement

**Informal statement** = a claim written for humans, in natural language plus conventional notation. Example: "The sum of two even numbers is even." Its meaning relies on the reader's shared understanding (what is a "number"? what is "even"?).

**Formal statement** = the same claim written in a language with a precise, machine-checkable grammar and meaning, where *every* term (number, even, sum) is defined from the language's foundations or library.

| | Informal | Formal |
|---|---|---|
| Java analogy | Javadoc / a Jira ticket: "the method must return the total price" | The method signature + an executable contract (types, invariants, a property-based test) |
| Who checks it | A human reader (error-prone, ambiguous) | A program (Lean's kernel) |
| Typical failure | Ambiguity, hidden assumptions | **Mis-formalisation**: the formal text is precise but says something *different* |

**Why this distinction is the centre of both works.**

* In the Nature paper, AlphaProof only works on *formal* statements; humans had to translate the five non-geometry 2024 IMO problems into Lean by hand before the system could start (**[Paper]**, "Performance at the 2024 IMO"). The paper also reports that it *corrected* mis-formalisations in the miniF2F benchmark (Table 1's note says miniF2F-test results use "a corrected version of the dataset"), and that mis-formalisations in PutnamBench were corrected upstream (**[Paper]**, Table 1 note and Methods — [PMC12999475](https://pmc.ncbi.nlm.nih.gov/articles/PMC12999475/)).
* In AlphaProof Code, the *specification* — the formal statement of "what Signal's security means" — is the one part humans must trust and review; the proofs are untrusted because Lean checks them (**[Report]** §2, §5.3; [report](https://google-deepmind.github.io/code-verification/)).

**Worked example (ours, [Run]-verified in core Lean).** Informal: "If n is even then n+2 is even." Formal (from `Demo.lean`, [09 §3](09-lean-run-log.md)):

```lean
def MyEven (n : Nat) : Prop := ∃ k, n = 2 * k          -- "even" defined by us
theorem my_even_add_two (n : Nat) (h : MyEven n) : MyEven (n + 2)
```

Note how many choices hide in the formal version: we picked `Nat` (non-negative whole numbers), not integers; we defined "even" as "equals 2·k for some k". A reader must check these choices — **that review burden is what "specification" means**.

**A deliberately bad statement (the vacuity trap)**, also [Run]: `theorem vacuous (n : Nat) (h : n % 2 = 0 ∧ n % 2 = 1) : n + 2 = 7`. The hypothesis is impossible (a number cannot have remainder 0 and 1 modulo 2), so *anything* follows, and Lean accepted the proof. Java analogy: a unit test whose `@BeforeEach` always throws — every test "passes" vacuously. This is the reason the Code report insists on "non-vacuity witnesses" (**[Report]** §6, as recorded in our reading of the report).

---

## 2. Lean 4 in one page

**Lean 4** is two things at once: a **programming language** (you can write programs, a bit like a functional language) and a **proof assistant** (a program that checks mathematical proofs). In these papers it is used almost entirely in the second role. Lean's own docs: [Theorem Proving in Lean 4](https://lean-lang.org/theorem_proving_in_lean4/) (checked HTTP 200 on 2026-11-28) and [Functional Programming in Lean](https://lean-lang.org/functional_programming_in_lean/) (HTTP 200; note: its source repository `leanprover/functional_programming_in_lean` shows a last push of 2024-02-06 via `gh api` on 2026-11-28, so treat the book as possibly out of date relative to Lean v4.36.0; *Theorem Proving in Lean 4* was last pushed 2026-11-23).

### 2.1 The central trick: statements are types, proofs are values

In Lean a *proposition* (a claim that is true or false) is a *type*, and a *proof* of it is a *value of that type*. The Nature paper states this in its introduction: a formal proof is "a specific data structure called a 'proof term' that encodes the entire logical argument from axioms to conclusion" (**[Paper]**, Main intro).

Java analogy you can run (**[Run]** with `jshell` on JDK 25.0.3 on 2026-11-28 — printed `Pair[first=7, second=x]`):

```java
record Pair<A,B>(A first, B second) {}
Function<Pair<String,Integer>, Pair<Integer,String>> swap =
    p -> new Pair<>(p.second(), p.first());
```

The Lean statement `P ∧ Q → Q ∧ P` ("if P and Q both hold, then Q and P both hold") is the *type* `Pair<P,Q> → Pair<Q,P>`. The proof is the *function* that builds the output pair. The Lean proof term from `Demo.lean` is literally that function:

```lean
theorem and_swap (P Q : Prop) : P ∧ Q → Q ∧ P :=
  fun ⟨hp, hq⟩ => ⟨hq, hp⟩
```

(`P ∧ Q` = "P and Q"; `→` = "implies"; `fun ⟨hp, hq⟩ => ⟨hq, hp⟩` = "take a pair of evidence, return it swapped".) Lean accepted this and reported **no axioms** used ([09 §4](09-lean-run-log.md), **[Run]**).

**What "true" and "false" mean here:** if you can build a value of the type, the claim is proved. If the claim is false (e.g. `n + 1 = n`), there is no such value; `omega` failed with a counterexample hint in our run.

### 2.2 The kernel: the small trusted program that re-checks everything

Proofs are rarely written by hand as raw terms. Instead you (or an AI) use **tactics** (§3), which are programs that *construct* the proof term. Then the **kernel** — a small, separate checking program inside Lean — re-validates the finished term. The Nature paper puts it this way: "The soundness of this process is guaranteed by Lean's kernel, which verifies that the generated proof term is a valid construction" (**[Paper]**, Main intro).

Java analogy: tactics are like an IDE's code generators and refactorings (complex, can be buggy); the kernel is like the **JVM bytecode verifier** — you do not need to trust the generator, only the verifier. This "untrusted producer, trusted small checker" pattern is the key design idea in both works:

* AlphaProof is free to guess; Lean's kernel decides (**[Paper]**).
* The Code report's agents write ~6.3M lines of proof; only the statements and definitions need human trust, because the Lean kernel checks the proofs (**[Report]** abstract, §5.3 — our paraphrase, not a verbatim quote). The report also notes that the Lean community built "a small, carefully audited kernel, as well as independent kernels and consistency proofs" (**[Report]** §5.3), and the `comparator` README mentions optionally checking with a second kernel, `nanoda` ([leanprover/comparator](https://github.com/leanprover/comparator)).

### 2.3 What the kernel does *not* check — four holes you must know

The Lean community's own checklist ([Did you prove it?](https://leanprover-community.github.io/did_you_prove_it.html), **[Independent]** of both works) lists them. Our table maps each to the two works:

| # | Hole | Plain-language meaning | Java analogy | Where the two works address it |
|---|---|---|---|---|
| 1 | **`sorry`** | A placeholder for "proof omitted"; Lean still accepts the file with a warning | `throw new UnsupportedOperationException()` that still compiles | [Run]: `'unfinished' depends on axioms: [sorryAx]`. **[Paper]**: final proofs must not contain `sorry`. **[Report]**: gatekeeper rejects non-standard axioms (§2.4) |
| 2 | **Extra axioms** | You can declare new unproved assumptions with the `axiom` command, even false ones | A `native` method or `@SuppressWarnings` — the checker takes your word | Both: only `propext`, `Classical.choice`, `Quot.sound` allowed (**[Paper]** Methods; **[Report]** §2.4; community checklist) |
| 3 | **Wrong statement** | The proof is valid, but proves something other than what you claimed | A passing test suite that tests the wrong behaviour | **[Paper]**: human-made formalisations & experts check them; **[Report]**: specs are human-reviewed and mutation-tested (§2.1, §6) |
| 4 | **Redefined basics** | Lean's syntax is flexible enough to override standard definitions, making a look-alike statement | Shadowing `java.lang.String` in your own classpath | Community checklist; the Code report's TCB lists the statements *and every definition they use* (**[Report]** §5.3) |

**Key sentence from the community page** (paraphrase, **[Independent]**): defining a statement called `TheRiemannHypothesis` does not make it the real Riemann Hypothesis; proving it proves only what it literally says.

### 2.4 The standard check recipe (and the 2026 tooling note)

For any Lean claim: (1) is the code in a proper project that `lake build`s (Lake is Lean's build tool, like Maven/Gradle); (2) is the file with the proof actually compiled; (3) does `#print axioms` list only the three standard axioms; (4) does the statement mean what is claimed ([Did you prove it?](https://leanprover-community.github.io/did_you_prove_it.html)).

**Tooling update relevant to the Code report (checked 2026-11-28):** the report names an external tool `comparator` as the final gatekeeper (**[Report]** §2.4). The `comparator` GitHub repository is now **archived**, with a README stating it was merged into core Lean as `lake comparator` / `lake check` from Lean v4.35.0; the `lean4checker` repository is likewise archived in favour of the built-in `leanchecker` since v4.28.0 ([comparator README](https://github.com/leanprover/comparator), [lean4checker README](https://github.com/leanprover/lean4checker); details in [09 §6](09-lean-run-log.md)). We did not run these.

---

## 3. Tactics: how humans (and AlphaProof) build proofs step by step

A **tactic** is a small command that transforms the **tactic state** (the set of *hypotheses* — facts you may use — and *goals* — things still to prove) one step at a time. The Nature paper defines them as "small programs that manipulate the current proof state — the set of hypotheses and goals — to advance the proof one logical step at a time" (**[Paper]**, Main intro).

Tactics used in our verified file `Demo.lean` ([09 §3](09-lean-run-log.md)):

| Tactic | What it does | Java analogy |
|---|---|---|
| `intro h` | Assume the left side of an implication, naming the assumption `h` | Declaring a method parameter |
| `obtain ⟨hp, hq⟩ := h` | Split a conjunction (`P ∧ Q`) into two facts | Destructuring a record: `var (hp, hq) = h` |
| `exact ⟨hq, hp⟩` | Provide the exact final term | `return new Pair<>(hq, hp);` |
| `induction n with …` | Prove for 0, then prove "if true for k then true for k+1" | Structural recursion/base-case + step; a loop invariant proof |
| `rfl` | The two sides are identical by definition (reflexivity) | `assertEquals(x, x)` that the compiler can discharge |
| `rw [Nat.add_succ, ih]` | Rewrite a sub-expression using an equation | Search-and-replace guided by an identity |
| `omega` | A decision procedure for linear arithmetic over integers/naturals | A built-in solver (like an SMT solver call), fails with a counterexample if the claim is false |
| `simp`, `linarith`, `ring` (not in our file) | Mathlib's simplifier and arithmetic/algebra solvers | Larger macros; the paper compiles some of them (e.g. `linarith`) to C to run ~6× faster (**[Paper]** Methods, Lean environment) |

**Schematic (hand-written, not tool output)** of the goal state for `my_zero_add` before the `induction` step:

```text
n : Nat
⊢ 0 + n = n          -- the line below ⊢ is the goal; lines above are hypotheses
```

After `induction n`, Lean produces two goals — the case `n = 0` and the case "assume it for `k`, prove it for `k+1`" — and the `| zero => …` / `| succ k ih => …` branches are the two sub-proofs ([Run]: accepted, no axioms).

**Why tactics matter for AI:** in the Nature paper's formulation, the AI's *action* is "a Lean tactic, as a text string" and the *state* is the Lean tactic state; each applied tactic costs reward −1 (**[Paper]**, "The Lean RL environment"). So proving a theorem = a game where you choose tactics until no goals remain. The prover is like a program-synthesis loop with a perfect compiler as referee.

---

## 4. Mathlib: the standard library of formalised mathematics

**Mathlib** is a community-built library of formalised mathematics in Lean. Its authors describe it as "a community-driven effort to build a unified library of mathematics formalized in the Lean proof assistant" ([Mathlib paper abstract](https://arxiv.org/abs/1910.09336); published in CPP 2020, DOI 10.1145/3372885.3373824, checked via Crossref). Size on 2026-11-28 per its [statistics page](https://mathlib.org/mathlib_stats.html): 142,346 definitions, 297,154 theorems, 772 contributors (**[Independent]**; the page is a live counter, so numbers will drift).

Java analogy: Mathlib is to Lean what the JDK standard library plus Maven Central's most-used libraries are to Java — shared, versioned, reviewed code you build on instead of re-implementing. Differences: its "classes" are definitions and theorems; changes are reviewed by a large community; and Lean projects pin an exact Lean + Mathlib version because the ecosystem is in a "move fast" phase ([Did you prove it?](https://leanprover-community.github.io/did_you_prove_it.html)).

**Why Mathlib matters to AlphaProof (**[Paper]**):**

* The training data for the first supervised stage are ~300k state–tactic pairs from Mathlib (Methods, Training).
* The benchmarks are stated in Mathlib's vocabulary; **geometry is excluded from `formal-imo` because of gaps in Mathlib** (Benchmarks section/Methods — [PMC12999475](https://pmc.ncbi.nlm.nih.gov/articles/PMC12999475/); exact subsection not re-verified when writing this line). That is why AlphaGeometry 2 had to handle the geometry problem at IMO 2024 (**[Paper]**, "Performance at the 2024 IMO").
* The team added ~100 elementary theorems and several tactics; many were upstreamed to Mathlib (**[Paper]**, Methods, Lean environment).
* The paper's own limitation: the domain is competition maths with a "known fixed library"; building new theories is the next step (**[Paper]**, Discussion).

**Maintenance evidence (checked 2026-11-28):** Mathlib's `mathlib4` repo is not archived, latest commit 2026-11-28, Apache-2.0 licence ([09 §6](09-lean-run-log.md)). Lean 4 `v4.36.0` released 2026-11-16. Both are safe to recommend as learning tools; for production-like use, pin versions.

**What we did *not* do:** we did not run any Mathlib-dependent proof ([09 §1](09-lean-run-log.md)). If you read a Lean snippet elsewhere that uses `Nat.Prime`, `Finset`, `ring`, or `linarith` — those are Mathlib; we have not verified such snippets.

---

## 5. Reading checklist before moving on

1. Can you say, in one sentence each, what a *formal statement*, a *proof term*, a *tactic*, the *kernel* and *Mathlib* are? (If not, re-read §1–§4.)
2. Can you name the four things the kernel does **not** guarantee (§2.3)?
3. Do you see why "AI proposes, kernel decides" makes the AI's reliability irrelevant to *correctness* but not to *meaning* — the statement still needs human review? (**[Inference]**, consistent with both works.)

Next: [03 — search, learning and metrics](03-search-learning-and-metrics.md).
