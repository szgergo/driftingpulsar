# Drifting Pulsar — Language Design: Ownership, Region Types, Coherence

## Summary

Research across nine clusters covering the foundations needed for the **coherence ownership** language sketched in `docs/summary.md`: PLT foundations (Rust borrow checker formalism, region types, linear logic), concurrent protocol theory (session types, separation logic), capability security, algebraic effects, DSL engineering, and game language design precedents. Every cluster maps directly to one or more lore constraints in the planetary language model.

---

## 1. Rust Borrow Checker Theory

The core idea — *bounded resources that expire after use, exclusive vs. shared access rights, locality-scoped validity* — is precisely what Rust's borrow checker encodes for memory.

### 1a. RFC 2094 — Non-Lexical Lifetimes (Niko Matsakis, 2017)

**URL:** https://github.com/rust-lang/rfcs/blob/master/text/2094-nll.md

The normative engineering document that extended lifetimes from lexical scopes to control-flow graphs. The "What is a Lifetime?" section distinguishes *lifetime of a reference* (span of use) from *scope of a value* (span before drop). Critically: the borrow checker rejects mutation while a borrow is live — **the direct theoretical ancestor of "a region cannot be mutated while observer nodes hold coherence tokens."** The RFC also introduces the grammar of how regions *nest*, mapping to sector/locality scoping.

## 📖 Reading Order — Readable Sources First, Papers as Secondary

This is the file where "research papers as primary" hurts the most — PLT papers (Tofte-Talpin, Wadler, RustBelt, Iris) are dense formal logic that takes weeks to absorb. The **readable** primary sources below cover the same design space and are sufficient for building the language. Papers are reserved for the rare moments you genuinely need a formal proof.

### Tier 1 — Read These First (Free, Online, Engineer-Targeted)
1. **"Crafting Interpreters"** — Bob Nystrom. *The* book on building a small language from scratch. Free online, beautifully written, covers lexer → parser → tree-walking interpreter → bytecode VM. This is the engineering backbone of the project. https://craftinginterpreters.com/
2. **"The Rust Programming Language" (the Book)** — official, free. Read chapters 4 (Ownership) and 10 (Lifetimes) — they are the most accessible explanation of borrow-checker semantics anywhere. https://doc.rust-lang.org/book/
3. **"Rust for Rustaceans"** — Jon Gjengset. The deeper-dive Rust book once you've read the Book. https://nostarch.com/rust-rustaceans
4. **Niko Matsakis's blog "Baby Steps"** — the architect of NLL and Polonius writes design rationales in plain English. https://smallcultfollowing.com/babysteps/
5. **Rust Reference** — formal but readable spec of Rust. https://doc.rust-lang.org/reference/
6. **Inside Rust Blog** — `rustc` development; Polonius and a-mir-formality status posts. https://blog.rust-lang.org/inside-rust/
7. **Koka Language Documentation** — Daan Leijen's effect-system language has the cleanest, most engineer-targeted docs of any effect-typed language. https://koka-lang.github.io/koka/doc/index.html

### Tier 2 — Game-DSL Design (Critical for the Player-Facing Language)
1. **"ZACH-LIKE"** — Zach Barth's free design book on the design philosophy behind TIS-100, SHENZHEN I/O, EXAPUNKS. Free PDF on Steam. **Read this before designing player-facing constraint mechanics.** https://store.steampowered.com/app/667360/ZACHLIKE/
2. **TIS-100 Reference Manual** — in-game manual, also a real document. The *aesthetic* and constraint-feedback design template. https://www.zachtronics.com/tis-100/
3. **EXAPUNKS Manual** — same lineage; the "too many EXAs degrades the system" mechanic is the closest existing analog to coherence-ownership.

### Tier 3 — Conference Talks (Free Video)
1. **RustConf talks** — Niko Matsakis, Aaron Turon, Felix Klock on borrow-checker design. https://www.youtube.com/@rustvideos
2. **Strange Loop talks** — language design talks; search "type system," "ownership," "effects." https://www.youtube.com/@strangeloopconf
3. **POPL/PLDI invited talks** (the *talks*, not the papers) on YouTube — typically 40-min digestible summaries of decade-long research programs.

### Tier 4 — Books on Type Systems (Buy or Library)
1. **"Types and Programming Languages" (TAPL)** — Benjamin Pierce. The standard textbook; readable for engineers willing to invest. https://www.cis.upenn.edu/~bcpierce/tapl/
2. **"Programming Rust"** — Blandy, Orendorff, Tindall (O'Reilly). Strong on the *why* of the borrow checker. https://www.oreilly.com/library/view/programming-rust-2nd/9781492052586/

### Tier 5 — Research Papers (Secondary; Use Only For Formal Models)
The body below cites Tofte-Talpin (region types), Wadler (linear types), Honda et al. (session types), RustBelt, Iris, Stacked Borrows, Polonius, ATTAPL chapters, and effect-system papers (Eff, Frank). These are **secondary references**. Read them only when:
- A Tier 1–4 source uses a term you need the formal definition for, or
- You are about to make a soundness claim and want to cite a proof.

The Stacked Borrows blog series and the RustBelt project page are *near*-Tier-1 because they're written more accessibly than the paper proper:
- Stacked Borrows blog series (Ralf Jung): https://www.ralfj.de/blog/2018/11/16/stacked-borrows-implementation.html
- RustBelt project page: https://plv.mpi-sws.org/rustbelt/

---

### 1b. Polonius — Alias-Based Borrow Checker (Matsakis, 2018) — **2026 status note**

**2026 status:** Polonius is **still under active development and not yet the default** in `rustc` as of May 2026. The original Datalog prototype was not performant enough; the working group is reimplementing the lessons-learned model directly inside `rustc` with a formal model in `a-mir-formality`. Stabilization milestones (formal model, test coverage, performance parity) are tracked publicly. **The 2024 Edition stabilized async closures and precise lifetime capturing for `impl Trait`** — both relevant to coherence-token-style ergonomics — but did not ship Polonius itself. Watch:
- Inside Rust Blog: https://blog.rust-lang.org/inside-rust/
- Polonius working group updates: https://hackmd.io/@lqd/Sk4hXb5y6
- QCon London 2026 Polonius talk summary: https://www.infoq.com/news/2026/03/rust-lifetimes-loans-polonius/

**For game design:** the *theory* of loan-set semantics remains the strongest model for "observer tokens whose validity depends on which loans remain unrevoked." You can build on Polonius's mental model today; you just shouldn't assume `rustc` itself will check it for you yet.



- GitHub: https://github.com/nikomatsakis/polonius
- Foundational blog: https://smallcultfollowing.com/babysteps/blog/2018/04/27/an-alias-based-formulation-of-the-borrow-checker/

Polonius recasts NLL regions as *sets of loans* rather than program points: *"if a reference `r` has type `&'a i32` then invalidating the terms of any of the loans in `'a` would invalidate `r`."* Shift from time-intervals to loan-sets is directly applicable to coherence ownership: an "observer token" for a sector is valid as long as none of the underlying observation-loans have been invalidated (by sync barriers, remote writes, or observer count overflow). Implementation uses **Datalog**, a natural fit for writing the coherence constraint checker as a DSL compiler backend.

### 1c. Niko Matsakis — "Babysteps" Blog

**URL:** https://smallcultfollowing.com/babysteps/

The living design notebook of Rust's ownership model since ~2012. Especially relevant:
- *"View Types"* (2021/2026) — partial borrows on structs, i.e. borrowing a *field projection* rather than the whole struct. Translates directly to "borrowing a sub-sector's coherence field."
- *"Dada: Sharing and Internal References"* (2026) — Matsakis's experimental Rust successor with *place-based permissions* exceeding Rust's expressiveness. Dada's permission lattice (shared/leased/owned) is essentially what's needed for observation/read-snapshot/exclusive modes.

### 1d. "Oxide: The Essence of Rust" (Weiss, Patterson, Ahmed, Matsakis, 2021)

**arXiv:** https://arxiv.org/abs/1903.00982

The first syntactic proof of type safety for borrow checking via progress and preservation. From the abstract: *"we set out to capture the essence of this model of ownership by developing a type systems account of Rust's borrow checker… lifetimes as an approximation of the provenances of references."* Provides a clean, minimal formal grammar to adapt: replace "memory location provenance" with "sector coherence token provenance" and lifetime validity becomes "coherence window validity." Read v4 (October 2021); §3–5 on the type system and substructural judgment are the core.

### 1e. RustBelt (Jung, Jourdan, Krebbers, Dreyer, POPL 2018)

- Project: https://plv.mpi-sws.org/rustbelt/
- POPL 2018 PDF: https://plv.mpi-sws.org/rustbelt/popl18/paper.pdf

RustBelt builds semantic models of Rust types using **Iris** (concurrent separation logic). Proves that Rust's type system is *sound* even when unsafe code is present, provided unsafe code upholds certain invariants. Key insight: the *semantic type model* assigns each type a set of allowed behaviors; ownership types express invariants about who can access what and when. **The exact machinery needed to model coherence invariants:** "a sector with 4 active observers and no sync barriers holds coherence_level ≥ threshold." The paper's notion of *lifetime tokens* (physical resources that track borrow validity) maps directly to coherence tokens as first-class resources.

**Iris project:** https://iris-project.org/

### 1f. Stacked Borrows (Jung, Dang, Kang, Dreyer, POPL 2020)

- Paper DOI: 10.1145/3371102 (POPL/PACMPL 4)
- Blog v0.1: https://www.ralfj.de/blog/2018/08/07/stacked-borrows.html
- Blog v2.1: https://www.ralfj.de/blog/2019/05/21/stacked-borrows-2.1.html
- Author: https://people.mpi-sws.org/~jung/

Defines a *per-location borrow stack* tracking which pointers may access a memory location and in what order. Mutable borrows push `Unique(tag)`; shared borrows push `SharedReadOnly`. Stack discipline: writing through a `Unique` pointer invalidates everything above it. **Exact operational model for "too many simultaneous observers degrade coherence"** — replace per-location stack with per-sector coherence stack, and "invalidation" with "coherence degradation."

Implemented in **Miri** (https://github.com/rust-lang/miri), Rust's interpreter/UB checker — useful reference implementation model for a DSL interpreter that enforces coherence constraints at runtime.

---

## 2. Region-Based Memory Management & Ownership/Linear Types

### 2a. "Region-Based Memory Management" (Tofte & Talpin, 1997)

DOI: 10.1006/inco.1996.2628 — *Information and Computation*, 132(2):109–176.

Introduces regions as *lexically scoped* arenas: allocate into a region; the entire region is freed when its scope exits. The type system *rejects programs where a reference escapes its region*. **The "distant sectors are stale snapshots" constraint in theoretical form:** a reference's validity is bounded by its region's scope. Develops a type-and-effect system where the *latent effect* of a function includes which regions it accesses — exactly the effect system hook for "this task accesses sector Γ-7 (stale) without synchronizing." Directly influenced Cyclone, Rust, and modern ownership.

### 2b. Cyclone: A Safe Dialect of C (Jim, Morrisett, Grossman et al., USENIX 2002)

- Papers: https://cyclone.thelanguage.org/wiki/Papers/
- Cyclone safety paper: http://www.cs.umd.edu/projects/cyclone/papers/cyclone-safety.pdf
- Cyclone regions paper: http://www.cs.umd.edu/projects/cyclone/papers/cyclone-regions.pdf
- Language: https://cyclone.thelanguage.org/

Operationalizes Tofte-Talpin regions in a practical systems language. Region-qualified references (`&r T` meaning "pointer into region `r`") are a close syntactic model for "coherence-region-qualified references" (`&sector<Γ> T`). Unique pointers map to exclusive observation rights.

**"Linear Regions Are All You Need"** (Fluet, Ahmed, Morrisett, ESOP 2006) — https://www.cs.cornell.edu/people/fluet/research/substruct-regions/ESOP06/esop06.pdf — unifies regions with unique pointers using linear types.

### 2c. "Linear Types Can Change the World!" (Wadler, 1990)

In Broy & Jones (eds.), *Programming Concepts and Methods*, North-Holland, 1990. Linked work: https://homepages.inf.ed.ac.uk/wadler/topics/linear-logic.html

Foundational paper introducing *linear types*: a linear value must be used *exactly once* — cannot be duplicated or discarded. **For Drifting Pulsar:** coherence tokens that expire after use, sync barriers crossable only once per coherence window, observation rights consumed by the act of observation, are all linear types. Wadler shows linearity allows a purely functional language to reason about *state change* without monads: a linear state token threaded through a computation allows controlled mutation. **The "exclusive observation right" formalism.**

### 2d. "Substructural Type Systems" — Walker in ATTAPL (Pierce ed., MIT Press 2005)

**Book:** https://www.cis.upenn.edu/~bcpierce/attapl/

Canonical graduate textbook chapter on linear, affine, and ordered type systems — the three variants of *substructural* types:
- **Linear** (no weakening, no contraction): used exactly once
- **Affine** (weakening but no contraction): used at most once — what Rust's `move` semantics implements
- **Relevant** (contraction but no weakening): used at least once
- **Ordered** (no exchange either): sequencing constraints

For Drifting Pulsar: coherence tokens are *affine* (consumed on use, not duplicable). Sync barriers may be *linear* (must be crossed exactly once). Multiple-reader coherence is a relaxation of linearity.

---

## 3. Session Types & Protocol Types

Session types encode communication protocols as types — the type system rejects programs that deviate from the protocol. **The "ancient planet protocol" formalization.**

### 3a. "Types for Dyadic Interaction" (Honda, CONCUR 1993)

LNCS Vol. 715, pp. 509–523, Springer.

Original session types paper. Session types for channels: `?T.S` (receive T, then continue with S), `!T.S` (send T, then continue). Each session has two participants whose types are *duals*. **For Drifting Pulsar:** the planet's ancient protocol can be expressed as a session type where the player's code must follow the precise observation→sync→mutate→release sequence. Violating the sequence is a type error.

### 3b. "Multiparty Asynchronous Session Types" (Honda, Yoshida, Carbone, POPL 2008)

DOI: 10.1145/1328897.1328472. Expanded in JACM 2016.

Extends binary session types to *N-participant* sessions — a *global type* describes the entire protocol; *projection* onto each participant gives their local type. **For Drifting Pulsar:** a multi-observer coherence protocol involving 3+ nodes can be expressed as a global session type. The type system ensures each node plays its assigned role (observer, mutator, sync initiator) in the correct sequence and that the protocol is consistent. "Too many simultaneous observers" is a global session type that explicitly specifies the observer count bound.

**ABCD Research Group** (Yoshida, Edinburgh): https://groups.inf.ed.ac.uk/abcd/ — primary research group for session types in Go, Rust, OCaml, and distributed systems. Essential for implementation examples.

### 3c. Practical Session Types in Rust

- **Ferrite library:** https://crates.io/crates/ferrite-session — session types in Rust using linear types
- **sesh crate:** session-typed channels in Rust
- Wen Kokke, *"Rusty Variation: Deadlock-free Sessions with Failure in Rust"* (ICE 2019) — ABCD group, on implementing session types in Rust

These confirm that the "ancient protocol" type system is implementable in a real language.

---

## 4. Capability-Based Security & Object Capabilities

"Exclusive observation rights" is a capability.

### 4a. "Robust Composition" (Mark S. Miller, 2006)

Ph.D. thesis, Johns Hopkins.

- Original (intermittent): http://www.erights.org/talks/thesis/markm-thesis.pdf
- Wayback: https://web.archive.org/web/2023/https://www.erights.org/talks/thesis/markm-thesis.pdf

Establishes the **object-capability model (OCap):** security via *only possessing references to objects you're allowed to use*, with no ambient authority. A capability is an unforgeable reference. **For Drifting Pulsar:** "exclusive observation rights" are capabilities — code holding `ExclusiveObserver<Sector<Γ-7>>` is the only code allowed to observe that sector. Capabilities can be:
- *Attenuated* (give someone read-only view of your exclusive capability)
- *Revoked* (token expires)
- *Amplified* (combining two capabilities yields a third)

All map to coherence ownership operations. Miller also establishes *why* capabilities compose safely in concurrent systems.

### 4b. E Language and erights.org

Miller's project site with papers, presentations, E language spec. Access intermittent; Google Cache and Wayback Machine have most content. Relevant: "Concurrency in E," "Towards a Unified Theory of Capabilities."

### 4c. Modern OCap Formalism

- **Deepak Garg**, MPI-SWS — collaborator on RustBelt; work on information flow and capabilities
- **"Capability Machines: A Safe and Versatile Hardware Architecture"** — recent work on hardware-enforced capabilities with formal type systems

---

## 5. Effect Systems

`observe`, `mutate`, `sync`, `barrier` are effects. The type of a task can specify which effects it's allowed to have.

### 5a. Koka Language & Row-Polymorphic Effect Types (Leijen, 2013–present)

- Homepage: https://koka-lang.github.io/koka/doc/index.html
- "Koka: Programming with Row Polymorphic Effect Types" (MSR-TR): https://www.microsoft.com/en-us/research/publication/koka-programming-with-row-polymorphic-effect-types/
- "Algebraic Effects for Functional Programming": https://www.microsoft.com/en-us/research/publication/algebraic-effects-for-functional-programming/

Koka assigns every function a *row of effects*: `observe<Sector> -> sync<Barrier> -> ()` says "this computation observes a sector and crosses a sync barrier." Effect rows are composable via row polymorphism — generic handlers handle any effect row containing `observe`. **The formalism for the coherence effect system:** every function in the planetary language is annotated with which coherence effects it has, and the type system ensures you don't `mutate` a sector without first having `sync`d, and that you haven't exceeded your observer budget.

The 2013 MSR report gives the formal type inference algorithm. The 2017 paper gives the compilation strategy (CPS translation for efficient runtime dispatch).

### 5b. Algebraic Effects and Handlers (Plotkin & Pretnar, 2009–2013)

*"Handlers of Algebraic Effects"* — ESOP 2009, LNCS 5502. PDF: https://homepages.inf.ed.ac.uk/gdp/publications/handling-algebraic-effects.pdf

- **Eff language:** https://www.eff-lang.org/
- **Handlers tutorial:** https://www.eff-lang.org/handlers-tutorial.pdf

Key insight: *effects are algebraic operations* (`throw`, `get`, `put`) and *handlers* interpret them (`try-catch`, state transformer). **For Drifting Pulsar:**
- `observe :: Sector -> ObservationToken`
- `sync :: [ObservationToken] -> SyncBarrier`
- `mutate :: ExclusiveToken -> Delta -> ()`

are algebraic effects. Handlers provide coherence semantics — a `CoherenceHandler` counts active observers and rejects `mutate` if count exceeds threshold. Clean separation of *what* effects (tracked statically) from *how* they're interpreted (provided by handlers).

### 5c. "Do Be Do Be Do" (Lindley, McBride, McLaughlin — Frank, 2017)

**arXiv:** https://arxiv.org/abs/1611.09259

Frank unifies effects and handlers with function application — no separate handler construct. Elegant design point: every function is implicitly an effect handler, weaving the coherence model into function calls.

---

## 6. Concurrent Separation Logic & Resource Reasoning

Concurrent separation logic (CSL) is the formal framework for reasoning about programs that share resources concurrently. "Ownership of a resource" is its core concept.

### 6a. "Resources, Concurrency, and Local Reasoning" (O'Hearn, 2007)

*TCS* 375(1–3):271–307. DOI: 10.1007/s00236-007-0045-2. (Earlier: CONCUR 2004.)

- Author page: https://www.cs.ucl.ac.uk/staff/p.ohearn/

*Ownership* of a memory resource is part of its type; resources can be *split* (shared) or *exclusively owned* (mutable). The separating conjunction `P * Q` means "P holds in one part of the heap, Q in a disjoint part." **For Drifting Pulsar:** `Observed(Γ-7) * Coherent(Γ-7)` means "node A observes sector Γ-7 *and* sector Γ-7 is coherent, in the separated sense that A's observation and the coherence invariant occupy disjoint resources." When too many observers exist, the separating conjunction can no longer hold for the coherence invariant — **the formal statement of "too many simultaneous observers degrade coherence."**

### 6b. Iris (Jung et al., POPL 2015–2021)

**URL:** https://iris-project.org/

The modern, verified-in-Coq framework underlying RustBelt and dozens of verification projects. Generalizes O'Hearn's CSL with *invariants* (persistent facts about shared state) and *ghost state* (proof-only resources). **Iris's ghost state mechanism is directly how to model "coherence level"** as a resource that tasks fight over — the ghost coherence token is consumed when a task observes a sector and restored when it releases.

### 6c. Iris publications

- *"A Relational Separation Logic for Effect Handlers"* (POPL 2026, de Vilhena et al.) — combines effect handlers with separation logic, precisely the hybrid needed
- *"TypeDis: A Type System for Disentanglement"* (POPL 2026, Moine et al.) — separation logic for disentangled heaps, relevant if sectors are "entangled" vs. "disentangled" coherence regions

---

## 7. DSL Design References

### 7a. "Domain-Specific Languages" — Martin Fowler (2010)

**Book:** https://martinfowler.com/books/dsl.html

Fowler's taxonomy (external DSL vs. internal DSL/fluent interface) is the starting framework. Covers semantic models, parser combinators, macro-expansion for internal DSLs, grammar-based parsing for external. Narrative section (~142 pages) covers essential design principles; rest is pattern reference.

### 7b. "DSLs in Action" — Debasish Ghosh (Manning, 2010)

https://www.manning.com/books/dsls-in-action — Practical companion to Fowler with Scala/Haskell/Groovy embedded DSLs. Covers combinator libraries, EDSL design, and host-language type systems for enforcing DSL constraints. Particularly useful: Ghosh shows how to design DSL APIs where invalid programs are type errors.

### 7c. "Crafting Interpreters" — Robert Nystrom

**URL:** https://craftinginterpreters.com/

The best free book on implementing a complete language from scratch — lexer → parser → semantic analysis → bytecode compiler → VM. The incremental language growth approach (start with expressions, add statements, types, linear types) is exactly the right engineering strategy. The tree-walking interpreter in Part I can serve as a proof-of-concept coherence evaluator before committing to a bytecode VM.

Key chapters for coherence ownership: 25 (Closures — capturing coherence contexts), 26 (GC — tracking live observer tokens).

### 7d. "Engineering a Compiler" — Cooper & Torczon (2nd ed., 2011)

Standard graduate compiler textbook. Relevant for: SSA form (dataflow analysis of coherence token lifetimes), type checking algorithms, code generation. Part III (Chapters 8–10 on dataflow) is the primary reference if implementing coherence checking as a CFG dataflow analysis.

### 7e. "Programming Languages: Application and Interpretation" (PLAI) — Krishnamurthi

**URL:** https://cs.brown.edu/courses/cs173/2012/book/index.html

A complete PL theory textbook structured around building interpreters. Chapter 8 ("Mutation: Structures and Variables") on stores and heaps is directly relevant to modeling coherence state in the interpreter.

---

## 8. Custom Programming Languages in Games

### 8a. Zachtronics Game Series & ZACH-LIKE

- Studio: https://www.zachtronics.com/
- ZACH-LIKE design book (free PDF on Steam): https://www.zachtronics.com/zach-like/

**TIS-100** (2015) — assembly puzzle game. The "manual" is itself a design document: a fake 1980s computing manual teaching a parallel, node-based assembly. **Nodes communicate via explicit send/receive registers, and the limit of 1 register per channel directly encodes message passing as a scarce resource.** https://www.zachtronics.com/tis-100/

**SHENZHEN I/O** (2016) — 8-bit microcontroller programming with circuit construction. Constraint-as-mechanic at the hardware level. https://www.zachtronics.com/shenzhen-io/

**EXAPUNKS** (2018) — EXA viruses traverse networks and manipulate files. Each EXA has a register file and can only send/receive one message at a time. **Limited simultaneous EXAs in a network node (you get a runtime error if too many EXAs occupy the same space) is strikingly close to "too many simultaneous observers degrade coherence."** https://www.zachtronics.com/exapunks/

The **ZACH-LIKE book** is 200+ pages of internal design documents — early prototypes, cut mechanics, postmortems. **Closest thing to a primary source for Zachtronics language design decisions.**

**GDC Talk** — "Zachtronics: Ten Years of Terrible Games" — Zach Barth, GDC 2016. He discusses why constraint-based programming mechanics work and how to calibrate constraint tightness.

### 8b. Screeps — JavaScript MMO Programming Game

**URL:** https://screeps.com/

Players write real JavaScript controlling persistent "creeps" in an MMO world. The *host language is unrestricted*, but the *game API* imposes resource constraints (CPU budget per tick, global memory limits). **Example of layering a constraint system over an existing language via a restricted API rather than a custom type system.** Instructive contrast: the planetary language's static type-system enforcement is stricter but more interesting from a PL perspective.

API docs: https://docs.screeps.com/

### 8c. Hackmud — Cyberpunk Hacking MMO

**URL:** https://www.hackmud.com/

JavaScript scripting with game-world constraint enforcement. Sandboxed JS execution (each script has a function budget) is a practical example of resource-bounded computation. Relevant for: how to design a "coherence budget" that degrades as observers accumulate, as a runtime enforcement model.

### 8d. CodinGame, Code Combat

- **CodinGame** (https://www.codingame.com/) — bot programming contests with strict I/O constraints functioning as a lightweight DSL
- **Code Combat** (https://codecombat.com/) — typed method calls replacing free-form code in a game context

---

## 9. "Constraint as Core Mechanic" Language Design

### 9a. Roc — Safe, Fast, Functional Language

**Homepage:** https://www.roc-lang.org/ — Tutorial: https://www.roc-lang.org/tutorial

Compiled, strongly typed functional language designed around effect isolation. Key constraint: *all effects must be explicitly routed through "platforms"* (host environment). A Roc program cannot perform I/O, access state, or communicate over a network except through a declared platform interface. **The "coherence effect routing" design:** every operation that affects coherence must go through a declared coherence interface. Roc's `!` sigil on effectful functions is a lightweight syntax marker that could inspire the coherence-effecting operation syntax.

### 9b. Koka — Effects as Types (see also §5a)

Koka v3.x includes:
- *FP2: Fully-in-Place Functional Programming* (`fip` keyword) — algorithms running in-place with no heap allocation, guaranteed by the type system
- *Lazy constructors* (ICFP 2025)
- *Implicit parameters with static overloading*

Shows how constraint systems (in-place mutation, effect tracking, overloading) can be integrated into a single coherent language design without overwhelming complexity. ~15k lines of Haskell compiler — small enough to study as implementation reference.

### 9c. Unison — Content-Addressed Code with Structural Hashing

- The Big Idea: https://www.unison-lang.org/learn/the-big-idea/
- Unison Cloud: https://www.unison.cloud/

**Core idea:** every definition is identified by a hash of its syntax tree, not by name. Definitions are immutable; dependency conflicts are impossible; *distributed deployment is trivially safe* because a hash uniquely identifies code and all transitive dependencies. **For Drifting Pulsar:** addresses "distant sectors are stale snapshots unless synchronized." If coherence tokens are content-addressed (token hash encodes the exact version of sector state it was issued for), the type system can statically detect "stale snapshot" bugs: a token hash that doesn't match the current sector hash is a type error.

### 9d. Unison "Abilities"

Abilities are named sets of operations (`Remote`, `Storage`, `Exception`). A function's type includes its abilities; a handler provides the implementation. **Production-quality implementation of the Plotkin-Pretnar algebraic effects model**, running real distributed code on Unison Cloud. Study Unison docs for design patterns making effects ergonomic.

---

## Cross-Cutting: Direct Mapping to Drifting Pulsar's Lore Constraints

| Lore Constraint | Theoretical Mechanism | Primary Source |
|---|---|---|
| "A region cannot be safely mutated by too many observer nodes at once" | Rust's uniqueness constraint; CSL's separating conjunction | Oxide §4, O'Hearn 2007, NLL RFC 2094 |
| "Distant sectors are stale snapshots unless synchronized" | Region types: references must not escape their region scope | Tofte-Talpin 1997, Cyclone regions |
| "Tasks may need exclusive observation rights" | Linear/affine types: capability token used at most once; object capabilities | Walker in ATTAPL, Miller 2006, Wadler 1990 |
| "Too many simultaneous observers/remote writes/sync barriers degrade coherence" | Stacked Borrows: borrow stack overflow invalidates entries; counting semaphores as ghost state | Stacked Borrows blog series, Iris, RustBelt POPL 2018 |
| "Ancient planet protocol" as statically enforced sequence | Session types: dual session types enforce protocol adherence | Honda 1993, Honda-Yoshida-Carbone 2008 |
| Side effects of `observe`, `sync`, `mutate` as typed operations | Effect systems: function types include effect rows | Koka MSR 2013, Plotkin-Pretnar 2009 |

---

## Gaps and Uncertainties

1. **Stacked Borrows POPL 2020 PDF** — ACM DOI returns 403 in automated fetches; freely accessible with institutional ACM DL access. The Ralf Jung blog series at https://www.ralfj.de/blog/ covers all the key ideas.
2. **Tofte-Talpin 1997** — ScienceDirect blocks automated fetches. DOI 10.1006/inco.1996.2628 confirmed. Available through university library proxies.
3. **Honda 1993** — Original CONCUR '93 paper paywalled. Content fully accessible via the 2008 survey and the ABCD group at https://groups.inf.ed.ac.uk/abcd/.
4. **Wadler 1990** — IFIP proceedings not freely digitized; reproduced in lecture compilations; ideas covered in Walker's ATTAPL chapter.
5. **Mark Miller's thesis** — erights.org intermittently unreachable; Wayback has the PDF; also via ProQuest Dissertations (Johns Hopkins 2006).
6. **O'Hearn CSL paper** — Available on UCL page, Springer, and via semantic scholar.
7. **Zachtronics GDC talk** — Paywalled at GDC Vault; on YouTube. ZACH-LIKE book (free PDF on Steam) is the better primary source for written design rationale.
8. **"DSLs in Action"** — Manning publication; widely available through O'Reilly Safari and university libraries.
9. **"Engineering a Compiler"** — Elsevier/Morgan Kaufmann, library access needed.
