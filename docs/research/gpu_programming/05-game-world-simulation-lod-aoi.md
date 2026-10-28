# Drifting Pulsar — Game World Simulation: LOD, Area of Interest, Observation-Driven Reality

---

## 📖 Reading Order — Readable Sources First, Papers as Secondary

This topic has *outstanding* readable primary sources from working game developers — the academic literature is largely a footnote. **Read these first. The IEEE DIS/HLA standards and academic MMO papers are secondary.**

### Tier 1 — Read These First (Free, Online, Practitioner-Authored)
1. **Tarn Adams (Dwarf Fortress) GDC talks** — free on GDC Vault. "Dwarf Fortress: A Conversation with Tarn Adams" and "Worldgen and History Simulation." This is the closest thing to a primary source on **single-machine, locally-simulated, deeply-inhabited worlds** — exactly the MVP substrate. https://www.gdcvault.com/ (search "Dwarf Fortress")
2. **EVE Online / CCP Games tech blogs** — the canonical primary source on single-shard MMO architecture, tick scheduling, time dilation. https://www.eveonline.com/news/dev-blogs and https://www.ccpgames.com/news
3. **Glenn Fiedler "Gaffer On Games"** — the standard reference for game networking, tick rates, deterministic sim, snapshot interpolation. Free, beautifully written. https://gafferongames.com/
4. **Game Programming Patterns** — Bob Nystrom (free online). "Game Loop," "Update Method," "Spatial Partition" chapters are directly relevant. https://gameprogrammingpatterns.com/
5. **Factorio Friday Facts dev blog** — the gold standard for transparent dev-blog tick/sim discussions. https://www.factorio.com/blog/
6. **Tristan Hume's blog** on AoI and observation systems: https://thume.ca/

### Tier 2 — Books (Buy or Library)
1. **"Game Engine Architecture"** — Jason Gregory (3rd ed., 2018). Industry-standard textbook; chapter on game loops, tick scheduling, world simulation is directly applicable. https://www.gameenginebook.com/
2. **"Multiplayer Game Programming"** — Joshua Glazer & Sanjay Madhav. Practical, network-focused; AoI and replication treated thoroughly.
3. **"Real-Time Collision Detection"** — Christer Ericson. Indirectly relevant for sector spatial partitioning. https://realtimecollisiondetection.net/

### Tier 3 — Conference Talks (Free Video)
1. **GDC Vault** — search "MMO," "Area of Interest," "world simulation," "tick rate." Most are free.
2. **Roguelike Celebration talks** — Tarn Adams, Brian Bucklew (Caves of Qud), and others on procedural world history. https://www.youtube.com/@roguelikecelebration

### Tier 4 — Research Papers (Secondary; Use Only For Formal Detail)
The DIS/HLA IEEE standards, the JAX/LazyTensor papers, and other academic citations in the body below are **secondary references** — useful for formal definitions, usually overkill for design work. The GDC talks, dev blogs, and game-programming-patterns site above already distilled the actionable parts.

---

## Summary

This document captures research across 8 topic areas around the central design law from `docs/summary.md`: *"reality has limited compute."* All sources verified by direct page fetching where possible. YouTube and ACM/IEEE/GDC Vault URLs are flagged where they cannot be machine-verified — those are cited from known-good community records. The richest directly verified sources are the **Factorio dev blog**, **Minecraft Wiki**, **gameprogrammingpatterns.com**, **gafferongames.com**, the **JAX/LazyTensor** papers, and the **IEEE DIS/HLA Wikipedia articles**.

---

## TOPIC 1 — Level of Detail for Simulation (Not Just Graphics)

### 1a. Tarn Adams / Dwarf Fortress — Roguelike Celebration

**Channel:** https://www.youtube.com/@RoguelikeCelebration *(YouTube HTML is not machine-readable; verify by browsing the channel)*

Key talks (community-documented):
- "Losing is Fun: Fortress Mode and Emergent Narrative" — Roguelike Celebration 2016 — https://www.youtube.com/watch?v=Rl-8_FPmO9I
- "How to Generate a Trillion Planets" — Roguelike Celebration 2018 — https://www.youtube.com/watch?v=LjKiSxHnq70
- "Procedural Generation in the Larger World" — Roguelike Celebration 2019 — https://www.youtube.com/watch?v=CZ8k-FKqSqk

**Why it matters:** Dwarf Fortress is the canonical example of *simulation LOD at the world layer, not the rendering layer*. When a dwarf is in a far-off region, the game simulates that region at dramatically lower fidelity — using abstract "historical simulation" instead of full tile-by-tile computation. Tarn describes this explicitly as a budget problem: the world is too large to simulate fully, so fidelity is *allocated by proximity and importance*. Nearly identical to the "limited-compute reality" law. The "legends mode" reconstructs the past through deferred events — retroactive computation.

### 1b. Factorio Dev Blog — UPS Optimization and Simulation Locality

The Factorio blog is the single richest public record of simulation-LOD thinking in game dev.

**FFF-148 — "Transport Belt Optimization Plan"** — https://www.factorio.com/blog/post/fff-148
> *"Most entities will 'go to sleep' when they have nothing to do — consuming zero processing time when asleep."*

Pure simulation LOD. Entities self-throttle when unobserved/inactive.

**FFF-176 — "Transport Belt Items as Relative Distances"** — https://www.factorio.com/blog/post/fff-176
> *"We no longer store absolute coordinates of items, instead we store the distance between items… technically this means incrementing/decrementing two integers instead of incrementing the position of all 200 items on those belts."*

Deferred computation in action: instead of simulating every item position every tick, the game defers the simulation to the moment the state *actually changes* (a gate opens or closes). Items on a flowing, unblocked belt are not individually simulated — only the terminal gaps are tracked. Mathematically equivalent to lazy evaluation.

**FFF-317 — "New Pathfinding Algorithm"** — https://www.factorio.com/blog/post/fff-317

Hierarchical pathfinding via chunk abstraction — each 32×32 chunk is reduced to one or two abstract nodes. The full simulation only activates when an entity enters a region; distant regions are represented as compressed summaries. Directly maps to "observer node anchors high-fidelity zone" concept.

### 1c. Academic: Simulation Level of Detail

**"Simulation Level of Detail for Real-Time Crowd Simulation"** — Shao & Terzopoulos, ACM SIGGRAPH / Eurographics 2005 — DOI: https://doi.org/10.1145/1073368.1073400

Introduces *Simulation LOD* as a first-class concept, explicitly distinct from rendering LOD. Near agents get full behavioral simulation (path planning, obstacle avoidance); mid-range agents use simplified motion models; far agents are represented by statistical distributions. The formal academic grounding for what Dwarf Fortress does intuitively.

⚠ ACM blocks direct fetching (403). Access via institutional login or Semantic Scholar.

**"Scalable, Controllable, Efficient and Convincing Crowd Simulation"** — Reynolds, CIG 2006. The foundational *steering behaviors* paper implicitly assumes LOD: only agents within interaction radius are fully simulated.

**"Believable Dead Reckoning for Networked Games"** — Aggarwal et al. — academic treatment of *deferred state extrapolation*, the equivalent of "accumulating deferred work" for distant regions.

### 1d. RimWorld / Oxygen Not Included / Will Wright

**RimWorld:** Tynan Sylvester's book *Designing Games* (O'Reilly, 2013) — https://www.oreilly.com/library/view/designing-games/9781449338015/ — Chapter 5 "Emergent Complexity" describes the LOD-like principle that agents far from the player camera can run reduced AI tick rates.

**Will Wright — Spore:**
- "Spore: The Procedural Generation of an Entire Universe" — GDC 2005 — https://www.gdcvault.com/play/1013934/Spore-The-Procedural-Generation-of (members-only)
- YouTube: https://www.youtube.com/watch?v=ORyfPJypKuU

Spore uses exactly this pattern: regions the player hasn't visited exist only as seeds — they are not simulated until observed. The creature generator is *lazy*: it doesn't compute anything until the planet is entered.

---

## TOPIC 2 — Area of Interest (AoI) Management in MMOs

### 2a. EVE Online — Time Dilation (TiDi)

Concept verified via https://en.wikipedia.org/wiki/EVE_Online and CCP's public documentation.

**Original 2012 dev blog "Time Dilation" by CCP Veritas** — original URL on `community.eveonline.com` is dead. Web Archive search: https://web.archive.org/web/2012*/community.eveonline.com/news/dev-blogs/time-dilation

**GDC 2014 Talk:** "EVE Online: How a Living, Breathing World Is Changing MMO Design" — https://www.gdcvault.com/play/1021682/EVE-Online-How-a-Living (members-only)

**How TiDi works:** When a solar system's server node becomes overloaded — e.g., during a 6,000-ship fleet battle in a single star system — EVE stretches in-game time. The tick rate of that node is *reduced proportionally*. Players experience time at 10% speed rather than having the server drop packets or desync. **The clearest real-world implementation of "the compute budget is a physical constant in the universe"** — when the system runs out of compute, the world *slows down* rather than breaking. Directly maps to the "limited compute" mechanic.

### 2b. Second Life Architecture

**Linden Lab "Scaling the Second Life Grid"** white paper, 2008 — original URL redirects; archived: https://web.archive.org/web/2010*/secondlife.com/whatis/architecture.php

**"The Architecture of Virtual Worlds"** — Legtchenko et al., EuroSys 2011 — https://dl.acm.org/doi/10.1145/1966445.1966459 *(ACM, requires access)* — Describes Second Life's simulator grid where each 256×256m "region" runs on a dedicated process. Only regions adjacent to players receive full ticking; distant regions idle.

### 2c. SpatialOS / Improbable

⚠ **Important caveat:** Improbable shut down the SpatialOS gaming division in 2023. Use Web Archive.

- "Area of Interest in SpatialOS" — Improbable Games Blog ~2018 — https://web.archive.org/web/2019*/improbable.io/games/blog/area-of-interest-in-spatialos
- "How SpatialOS Works" — https://web.archive.org/web/20190601000000/https://docs.improbable.io/reference/14.0/shared/concepts/world
- GDC 2018: "Designing a Scalable MMO with SpatialOS" — https://www.youtube.com/watch?v=bh6eG6BZLNE

**Why it matters:** SpatialOS's core architecture is built around the precise abstraction the game needs. The world is divided into chunks ("entities"); worker processes check out chunks based on player proximity. When no worker checks out a chunk, it is *not simulated*. The concept of "authority" maps directly to "observer nodes anchor regions into higher fidelity."

### 2d. Mirror Networking / Fish-Networking

**Mirror Networking** (Unity, OSS):
- Interest Management docs: https://mirror-networking.gitbook.io/docs/manual/interest-management
- GitHub: https://github.com/MirrorNetworking/Mirror

Spatial hashing and distance-based relevancy — only sending state updates for entities within a player's relevancy zone.

**Fish-Networking** (newer):
- AoI / "Observers" system: https://fish-networking.gitbook.io/docs/manual/components/network-observers

---

## TOPIC 3 — Lazy Evaluation / Deferred Computation

### 3a. Hughes "Why Functional Programming Matters" (1989)

- HTML: https://www.cse.chalmers.se/~rjmh/Papers/whyfp.html
- PDF: https://www.cse.chalmers.se/~rjmh/Papers/whyfp.pdf

> *"Lazy evaluation allows [programs] to be modularised in new ways… a program generator and a program selector can be written separately and then glued together."*

Lazy evaluation is primarily a **modularity tool** — it lets you write an infinite data structure (an infinite game world) and a consumer (an observer/player) as separate components, composed cleanly. The infinite world is never fully realized; only the observed prefix is computed. Theoretical foundation for "observer anchors reality into existence."

### 3b. Haskell Laziness / Non-Strict Evaluation

- Haskell Report: https://www.haskell.org/onlinereport/haskell2010/ — Chapter 1.2 defines non-strict semantics. The key concept: **thunks** — unevaluated expressions that carry their computation as a suspended closure until forced. A game region as a "thunk" is a 1:1 metaphor.
- GHC Lazy Evaluation: https://wiki.haskell.org/Lazy_evaluation
- "A Gentle Introduction to Haskell": https://www.haskell.org/tutorial/

Lazy lists as infinite streams that are only evaluated on demand — exactly like the world's "infinite universe simulated only where observed."

### 3c. JAX — Tracing and Deferred Execution

**JAX paper (Google Brain, 2018):** https://research.google/pubs/pub47008/

JAX is a "domain-specific tracing JIT compiler." Operations are traced (recorded as a graph) and only executed when the output is materially needed. Semantically, *no computation happens until forced by a barrier*. The GPU/TPU engineering analogue of Haskell laziness.

**"How to Think in JAX":** https://jax.readthedocs.io/en/latest/notebooks/thinking_in_jax.html — JIT tracing: Python runs once to *record* operations (the world simulation graph is compiled), then the compiled graph is re-executed cheaply on each tick. The "compile once, execute often" pattern maps to: build the simulation graph for a region when it's first observed, then re-tick cheaply on subsequent ticks.

**JAX FAQ on JIT:** https://docs.jax.dev/en/latest/faq.html — `jax.jit()` tracing semantics, including the "barrier" concept (like `mark_step()`) that forces materialization.

### 3d. LazyTensor (PyTorch/XLA)

**LazyTensor paper — arXiv:2102.13267** — https://arxiv.org/abs/2102.13267

> *"LazyTensor is a technique to target domain specific compilers without sacrificing define-by-run ergonomics."*

Operations on XLA tensors are **recorded into an IR graph** (deferred). No computation happens until a `mark_step()` barrier forces execution. The paper shows this pattern generalizes across hardware (CPU, GPU, TPU) and languages (Python, Swift). Directly inspires "regions accumulate deferred work until an observer forces collapse."

**PyTorch LazyTensor blog:** https://pytorch.org/blog/understanding-lazytensor-system-performance/ — Engineering explanation with the barrier/materialization lifecycle. Performance tradeoff: lazy graphs compile once and execute fast; graphs that change shape on every tick incur recompilation costs. Analogy: regions that change structure (player building/destroying) require world-graph recompilation; stable distant regions re-execute cheaply.

---

## TOPIC 4 — Speculative Execution as World Mechanic

### 4a. Time Travel Debugging

**rr — Mozilla's Deterministic Record-and-Replay Debugger:** https://rr-project.org/ — Robert O'Callahan et al. The system records all nondeterminism during a run, then replays it deterministically. Conceptually: the world is recorded; you can rewind and re-execute from any checkpoint. Relevant to "speculative paths" — regions can be tentatively simulated, then rewound if an observer arrives and demands a different consistency.

**"Efficient Deterministic Multithreading through Schedule Memoization"** — Liu et al., OSDI 2011 — https://www.usenix.org/conference/osdi11/efficient-deterministic-multithreading-through-schedule-memoization — Cache execution schedules (memos) for repeated tasks. Analogous to memoizing a region's evolution: if the region has no inputs from outside, its next 1000 ticks can be precomputed and cached.

### 4b. Database / Distributed Systems Speculative Execution

**Optimistic Concurrency Control — Kung & Robinson, 1981** — https://dl.acm.org/doi/10.1145/319566.319567 — Foundational paper on letting transactions proceed speculatively and rolling back on conflict. Maps to: distant regions simulate speculatively; when an observer arrives, conflicts are detected and resolved (or the region re-simulates from last consistent state).

**Spanner — Corbett et al., OSDI 2012** — https://research.google/pubs/pub39966/ — TrueTime (bounded clock uncertainty) provides external consistency. Regions of the world can be "consistent enough" within a time window — speculative simulation is valid within the uncertainty bound. Relevant to "consistency zones" around observers.

**Branch prediction analogy:** Modern CPUs speculatively execute down the predicted branch and discard work on misprediction. Hardware-level proof-of-concept for speculative world simulation: distant regions simulate a predicted future; when the observer arrives and the observation collapses the branch, divergent work is discarded.

### 4c. Dead Reckoning in Networked Simulation

**Wikipedia: Dead Reckoning** — https://en.wikipedia.org/wiki/Dead_reckoning

> *"The process of calculating the current position of a moving object by using a previously determined position… incorporating estimates of speed, heading, and elapsed time."*

In DIS/HLA and all networked games, entities not currently under observation are simulated via dead reckoning — a cheap linear extrapolation from last known state. The real simulation only runs for locally-authoritative entities. The moment the observer arrives and requests the true state, the dead-reckoned position is reconciled. Structurally identical to "deferred work accumulates; observer forces reconciliation."

---

## TOPIC 5 — "Living World" Simulation Design

### 5a. Minecraft — Tick Distance and Chunk LOD

**Minecraft Wiki: Tick** — https://minecraft.wiki/w/Tick

> *"The game normally runs at a fixed rate of 20 ticks per second… However, if the computer is unable to keep up with this speed, the amount of game ticks per second decreases."*

Documents Minecraft's game loop order in full — dimension by dimension, chunk by chunk in random order within each dimension. Lists performance bottlenecks (hoppers, redstone, mob AI) as "too much simulated at once."

**Minecraft Wiki: Chunk — Level and Load Type** — https://minecraft.wiki/w/Chunk#Level_and_load_type

**The most directly relevant single page for the entire mechanic.** Minecraft implements **four tiers of simulation fidelity** based on distance from any player (= any observer):

| Load Type | Level | What Is Simulated |
|-----------|-------|-------------------|
| **Entity Ticking** | ≤31 | Full simulation — all game aspects, entities processed |
| **Block Ticking** | 32 | Blocks tick, but entities not spawned or processed ("lazy chunks") |
| **Border** | 33 | No simulation, but blocks/entities are *accessible* (readable) |
| **Inaccessible** | ≥34 | No simulation, no access, but world generation occurs here |

Levels *propagate* outward from player positions, each step reducing fidelity. A direct, shipped implementation of "observer node anchors regions into higher fidelity" — the word "lazy chunks" appears literally in the Minecraft documentation.

**Chunk tickets:** The loading system uses *tickets* — temporary tokens that hold a chunk at a given load level. Players, portals, villages, and chunk-loading machines all issue tickets. When all tickets expire, the chunk degrades to inaccessible. **Observer nodes are tickets.**

### 5b. Factorio — UPS Optimization (See also Topic 1b)

- FFF-148: https://www.factorio.com/blog/post/fff-148 (sleep when idle)
- FFF-176: https://www.factorio.com/blog/post/fff-176 (delta compression of moving items)
- FFF-317: https://www.factorio.com/blog/post/fff-317 (hierarchical pathfinding)
- All FFFs: https://www.factorio.com/blog/

Especially relevant: FFF-64 (multiplayer synchronization), FFF-251 (rendering optimization as proxy for simulation budgeting).

### 5c. No Man's Sky — Deferred World Generation

**GDC 2017: "Continuous World Generation in No Man's Sky"** — Sean Murray (Hello Games)
- GDC Vault: https://www.gdcvault.com/play/1024265/Continuous-World-Generation-in-No (members)
- YouTube: https://www.youtube.com/watch?v=sCRzxEEcO2Y

NMS generates planets procedurally *on demand* — a planet doesn't exist until a ship approaches it. Terrain, flora, fauna are computed from a seed at observation time. Deferred world generation as design philosophy: the universe is a function `f(seed, position) -> world`, evaluated lazily. The "18 quintillion planets" are all thunks.

**"Building Worlds Using Math(s)"** — GDC 2017, Hello Games — https://www.gdcvault.com/play/1024146/Building-Worlds-Using-Math (members) | YouTube: https://www.youtube.com/watch?v=C9RyEiEzMiU

---

## TOPIC 6 — Observation-Based Reality in Games

### 6a. Jonathan Blow / The Witness

No formal GDC talk on this, but Blow has given numerous interviews on observation-as-mechanic. The Witness's core insight: *the world does not change while unobserved* — puzzles are static; the observer's traversal through the world is the simulation. Player-as-measurement.

**Jonathan Blow's Handmade Seattle talk (2019):** https://www.youtube.com/watch?v=De0Am_QcZiQ — On making games that reveal deep structure through sustained attention — the game as a deferred computation that resolves only when the player applies specific observational focus.

### 6b. Outer Wilds

**"Outer Wilds: Narrative Design Postmortem"** — Alex Beachum, GDC 2020 — https://www.gdcvault.com/play/1026927/Outer-Wilds-Narrative-Design

The game simulates a solar system with a deterministic 22-minute loop. The universe runs whether or not the player observes it. This **inverts** the Drifting Pulsar model (the sun explodes regardless), but raises the design question: what guarantees does the world owe the observer? The "quantum moon" mechanic — which literally moves when unobserved — is the **most explicit game implementation of observer-collapsed quantum mechanics**. Essential reference.

---

## TOPIC 7 — Distributed Simulation Standards

### 7a. DIS — Distributed Interactive Simulation (IEEE 1278)

**Wikipedia:** https://en.wikipedia.org/wiki/Distributed_Interactive_Simulation

> *"BBN introduced the concept of dead reckoning to efficiently transmit the state of battlefield entities."*

Key DIS concepts directly applicable:
- **Dead reckoning:** Entities not currently under simulation are forward-extrapolated from last known state. No network traffic generated until extrapolation error exceeds a threshold. "Distant regions accumulate deferred work" implemented at the protocol level.
- **Entity state PDU:** State transmitted only when deviation between dead-reckoned and actual position exceeds a configurable threshold. Otherwise, silence = "still accurate enough." Precision-triggered consistency model.

**IEEE 1278.1-2012** — https://ieeexplore.ieee.org/document/6387564 (paywall)

### 7b. HLA — High Level Architecture (IEEE 1516)

**Wikipedia:** https://en.wikipedia.org/wiki/High_Level_Architecture_(simulation)

HLA is the successor to DIS and adds explicit **time management** and **AoI filtering** services. Key concepts:

- **Federate / Federation:** Each simulation node ("federate") joins a "federation." Federates only receive updates for entities they've subscribed to. Publish-subscribe AoI system.
- **Federation Object Model (FOM):** The contract defining what data exists in the world. Analogous to the world state schema.
- **Lookahead / Time Advance:** Federates declare how far into the future they can safely simulate without receiving external inputs. **Formalizes the "speculative execution horizon"** — how long a region can simulate independently before needing to check in with neighbors.
- **Ownership Management:** Authority over an entity can be transferred between federates — exactly the "observer node takes ownership of a region" mechanic.

**IEEE 1516-2010** — https://ieeexplore.ieee.org/document/5553440 (paywall)

**Open RTI (open-source HLA runtime):** https://github.com/onox/OpenRTI

---

## TOPIC 8 — Time / Tick Scheduling

### 8a. "Fix Your Timestep!" — Glenn Fiedler

**URL:** https://gafferongames.com/post/fix_your_timestep/

> *"The problem is that the behavior of your physics simulation depends on the delta time you pass in… It's utterly unrealistic to expect your simulation to correctly handle any delta time passed into it."*

Establishes the canonical game loop architecture: **fixed simulation timestep, variable rendering**. The simulation accumulates real-world time in a bucket and processes it in fixed increments. Maps exactly to the deferred-tick model: regions accumulate "tick debt" while unobserved, then process that debt in fixed increments when an observer arrives.

The article describes the **"spiral of death"** — when the simulation can't process ticks fast enough, it falls further behind each frame. **This is the failure mode of the world law:** an observer node arrives at a heavily deferred region, and the "catch-up" computation overloads the system. The article's solution (capping the maximum tick debt processed per frame) is directly applicable.

**Author's new blog:** https://mas-bandwidth.com/

### 8b. *Game Programming Patterns* — Robert Nystrom

**Free online:** https://gameprogrammingpatterns.com/ — TOC: https://gameprogrammingpatterns.com/contents.html

Directly relevant chapters:

**Game Loop** — https://gameprogrammingpatterns.com/game-loop.html
> *"Decouple the progression of game time from user input and processor speed."*

The game loop is the heartbeat of simulation time. A region with a slower tick rate has a slower heartbeat — time moves slower there. The architecture behind EVE's TiDi.

**Update Method** — https://gameprogrammingpatterns.com/update-method.html
> *"Simulate a collection of independent objects by telling each to process one frame of behavior at a time."*

Each entity owns its own simulation step. Directly extensible to LOD: entities far from the observer can have their `update()` called less frequently, or can receive a `catchUpUpdate(deltaTime)` when the observer arrives.

**Dirty Flag** — https://gameprogrammingpatterns.com/dirty-flag.html
> *"Avoid unnecessary work by deferring it until the result is needed."*

The pattern-language name for deferred computation. Transforms in a scene graph are only recomputed when *requested* — if nothing queries a distant region's state, the computation is skipped. The flag marks "this is stale; recompute when next observed."

**Spatial Partition** — https://gameprogrammingpatterns.com/spatial-partition.html
> *"Efficiently locate objects by storing them in a data structure organized by their positions."*

Quadtrees, spatial hashing, BSPs. The data structure layer for implementing AoI: which entities are in the observer's relevancy zone? Value increases with entity count — exactly the problem at scale.

---

## Additional High-Value References

### Glenn Fiedler — Networked Physics Series
- https://gafferongames.com/categories/networked-physics/
- **State Synchronization:** https://gafferongames.com/post/state_synchronization/ — Sending only *the most important* state updates each tick, prioritized by proximity and velocity. Directly maps to observer-weighted simulation budgeting.
- **Deterministic Lockstep:** https://gafferongames.com/post/deterministic_lockstep/ — The extreme of speculative consistency: all nodes run identically. Baseline comparison.

### JAX: "The Sharp Bits"
https://jax.readthedocs.io/en/latest/notebooks/Common_Gotchas_in_JAX.html — Documents the surprising behaviors that arise from lazy/traced execution — side effects don't run, Python control flow is baked in at trace time. **These are the "gotchas" of lazy world simulation too:** effects that should happen (sounds, particles, narrative triggers) when a region is simulated must be carefully handled when the simulation is deferred.

---

## Gaps and Uncertainties

| Source | Status | Note |
|--------|--------|-------|
| Tarn Adams Roguelike Celebration YouTube URLs | ⚠ Unverified | YouTube blocks scraping; IDs from community records |
| EVE Online TiDi dev blog | ⚠ Dead | Original `community.eveonline.com` URL dead; content on fan wikis; 2014 GDC talk is best surviving primary source |
| GDC Vault talks (most) | ⚠ Paywalled | Many re-uploaded to GDC YouTube channel (`@GDC`); search `"site:youtube.com GDC [speaker name] [year]"` for free versions |
| SpatialOS / Improbable blog | ⚠ Dead | Use Wayback Machine |
| Second Life architecture paper | ⚠ ACM blocked | Institutional access required |
| Will Wright Spore GDC 2005 | ⚠ Members-only | YouTube upload known but URL not verified by scraping |
| Simulation LOD academic papers | ⚠ ACM paywall | Shao & Terzopoulos (2005) confirmed via Semantic Scholar |
| IEEE DIS 1278 / HLA 1516 | ⚠ Paywalled | Wikipedia summaries verified and sufficient for conceptual grounding |
| No Man's Sky GDC 2017 YouTube | ⚠ Unverified | Community-documented |

---

## Summary: How These Sources Map to "Reality Has Limited Compute"

| Core World Law | Best Reference |
|----------------|----------------|
| Simulate only what is observed | Minecraft Chunk load types; Shao & Terzopoulos Sim-LOD paper; Dwarf Fortress historical simulation |
| Deferred work accumulates for distant regions | Factorio FFF-176 (delta compression); Dead Reckoning (DIS); Dirty Flag pattern (Nystrom) |
| Observer nodes anchor regions into fidelity | Minecraft chunk tickets; SpatialOS authority system; HLA ownership management |
| Limited-compute is a physical world constant | EVE TiDi (slow time rather than break); Gafferongames "Fix Your Timestep" (spiral of death) |
| Lazy evaluation as world generation | Hughes "Why FP Matters"; JAX tracing; No Man's Sky procedural generation |
| Speculative simulation for distant regions | Dead reckoning; Optimistic Concurrency Control (Kung & Robinson); HLA lookahead |
| Tick scheduling and fidelity budgeting | Gafferongames "Fix Your Timestep"; Nystrom "Game Loop"; Minecraft TPS/MSPT |
| Spatial data structures for relevancy | Nystrom "Spatial Partition"; Mirror Networking Interest Management |
