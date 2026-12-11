Drifting Pulsar is a seasonal, open-source, developer-focused coding game set in a sci-fi horror universe. It is designed to feel like a living computational world rather than a traditional educational platform. The player uses their own local machine, their own IDE, and normal developer workflows. The game must work on any major OS, with any IDE, with extremely low friction. The ideal onboarding is something like cloning a GitHub repo, installing or running a tiny CLI, and immediately editing local challenge files while a local watcher/daemon keeps a live connection to the game world.
The core premise is that a drifting spaceship can only connect to a distant artificial planet during a narrow synchronization window once per year. This one-month period is when the ship is close enough, or aligned well enough with a pulsar timing signal, to establish a coherent connection to the planet. Outside that window, the planet becomes mostly unreachable, dormant, or only accessible through archived logs and preparation material. This seasonal structure is not framed as a live-service “season” or battle pass. It is a physical astronomical event in the fiction: the ship enters a rare pulsar-aligned communication window, and during that month the game world becomes active.
The planet itself is not a normal planet. It is a massive computational environment built on GPU-like principles. Reality on the planet is not fully simulated everywhere at equal fidelity. Only regions near active observers, probes, relays, or players’ local observer nodes are fully “drawn” or simulated at high resolution. Distant, unobserved, or low-priority regions tick more slowly, accumulate deferred work, or resolve only when observed again. This is the main world law: reality has limited compute, and the planet allocates simulation fidelity according to observation, locality, priority, and available compute.
The player is not just solving isolated puzzles. They are acting as an engineer maintaining a local observer node that anchors a small region of the planet into higher-fidelity simulation. A local background process, watcher, or daemon can be framed in the lore as an “observer node,” “reality anchor,” or “synchronization relay.” It watches the player’s local files, submits tasks, receives world events, and keeps the player’s connection to the planet alive. The player should not feel like they are running a random technical daemon. They should feel like their machine is participating in the planetary compute fabric.
The game should be fun first and educational second. It should teach real systems concepts indirectly, through mechanics and consequences, not lectures. The goal is not to tell players “this is GPU occupancy” or “this is memory locality.” Instead, the world should naturally reward GPU-like and distributed-systems-like thinking. Players should learn because the world behaves according to consistent computational rules.
The main learning targets are transferable intuitions from GPU programming, distributed systems, async execution, schedulers, lazy computation, graph execution, and performance engineering. The game should help players internalize ideas like locality matters, synchronization is expensive, coherent grouped work is efficient, scattered work is costly, batching improves throughput, deferred execution enables optimization, too much contention causes instability, and large systems are resource-constrained.
The game should not require players to have CUDA, Apple MLX, a GPU, a custom IDE, or heavy tooling installed. The actual gameplay should run locally on normal machines. The engine can be written in Rust, with a small CLI and optional terminal UI. The technical architecture should be simple enough for zero-friction onboarding: open-source challenge repos on GitHub, local files, fast feedback, local testing, and optional live world sync.
The player writes code or scripts locally. These challenge files are open-sourced on GitHub so they are easy to inspect, fork, modify, and learn from. GitHub is part of the player experience. Branches, forks, pull requests, diffs, and history can fit naturally into the lore as alternate realities, timeline branches, corrupted histories, or recovered engineering records. The repository itself can feel archaeological: players inspect logs, old attempts, failed experiments, and challenge definitions as if they are digging through the remains of an ancient computational civilization.
The game may include a custom tiny language, but it should not start as a full compiler project or fake ISA. Instead, the player interacts with a simple “ancient protocol” or “planetary command language” that slowly becomes more expressive. Early commands might look like high-level stabilization directives rather than normal programming:
observe reactor_alpha
maintain pressure below 40
report every pulse
stabilize coolant_grid
Over time, the language can grow features like variables, conditions, loops, retries, procedures, constraints, async task submission, resource annotations, coherence rules, and synchronization directives. The emotional arc is not “write a compiler.” It is “the ancient system is finally starting to respond.” The player feels like they are teaching the ship how to speak to the planet.
The language should eventually have its own unique constraint system inspired by Rust’s borrow checker, but not copied directly. Rust’s borrow checker encodes memory safety as a fundamental rule. Drifting Pulsar should encode the planet’s own fundamental rule: coherence, observation, locality, and synchronization are limited resources. For example, a region cannot be safely mutated by too many observer nodes at once. A distant sector may only be read as a stale or low-fidelity snapshot unless explicitly synchronized. A task may require exclusive observation rights over a sector to perform high-fidelity mutation. Too many simultaneous observers, remote writes, or sync barriers can degrade coherence. This could become the backbone of the custom language: not memory ownership, but “coherence ownership.”
The player’s tasks can be asynchronous. Instead of always “running a script,” players submit workloads into the planetary scheduler. The scheduler accepts, queues, batches, defers, prioritizes, and eventually returns results. This creates the feeling of a living computational planet. However, waiting must never feel like pay-to-win or mobile-game timers. Waiting should not block learning or progression. Local simulation and local testing must be fast and immediate. Async planetary execution should add atmosphere, shared-world persistence, and larger-scale consequences, but players should always have something meaningful to do while tasks are pending.
A good model is dual-layer execution. Local execution is instant, deterministic, and useful for debugging. Planetary execution is shared, persistent, resource-constrained, and asynchronous. The player can test locally, improve their solution, inspect logs, run simulations, and optimize while larger planetary tasks execute in the background.
The shared-world element should be subtle and systemic rather than MMO-like. Players should not necessarily directly meet each other in real time. Instead, their actions propagate through the planet as echoes, logs, artifacts, sector changes, scheduler pressure, and global state shifts. One player’s stabilization task might improve coherence in a region for others. Many players active in the same region might increase observation density and simulation fidelity. Failed tasks might leave corrupted traces or warning logs that other players later discover. This creates the feeling that the planet is inhabited by other engineers without needing chat, avatars, or real-time multiplayer complexity.
The world can behave like a distributed lazy execution runtime. Distant or low-priority regions do not fully execute every state transition immediately. They accumulate deferred work, pending updates, unresolved dependencies, and low-fidelity approximations. When observed again, the scheduler resolves accumulated computation. This connects to lazy computation in tensor frameworks: computations can be described first, optimized globally, and materialized only when needed. In the fiction, the planet avoids committing expensive reality updates until observation, dependency, or synchronization requires it.
The technical inspiration includes CUDA and GPU programming concepts, especially from “Programming Massively Parallel Processors.” CUDA should be the main deep-learning foundation for the creator because it has mature documentation, books, concepts, and tooling. Apple MLX can be explored in parallel as a new opportunity track, especially for understanding lazy arrays, graph execution, unified memory, and local Apple Silicon ML workflows. However, the game itself should not depend on MLX or CUDA to run.
The strongest mapping between GPU concepts and game mechanics is:
Locality becomes physical distance and observation zones. Nearby regions are cheap and stable; distant regions are slow, stale, or expensive.
Synchronization becomes a costly reality lock or pulsar alignment phase. It guarantees consistency but freezes or slows parts of the world.
Warp divergence becomes group incoherence. If many entities or tasks in a wave take different branches, the wave slows down or destabilizes.
Occupancy becomes regional compute pressure. Too many heavy tasks reduce fidelity or delay execution.
Memory hierarchy becomes local versus planetary state. Local region state is fast and coherent; global state is slow, expensive, and possibly stale.
Latency hiding becomes the need to schedule other useful work while waiting for long-running planetary tasks.
Batching becomes the preferred way to submit coherent work to the planetary scheduler.
Lazy execution becomes deferred reality materialization.
Speculative execution becomes the planet predicting likely outcomes and starting dependent work early, sometimes causing rollback, ghost states, or branch conflicts when verification fails.
The tone should be cold, technical, mysterious, and atmospheric. The system should not be chatty or overly dramatic. Logs should feel like machine output from an ancient computational environment:
[relay] pulse drift increasing
[anchor] observer node stable
[scheduler] task accepted
[sector] coherence degraded
[branch] adjacent reality detected
[task] execution deferred until next synchronization window
The horror should come from computational instability, not monsters alone. Unobserved regions may return slightly changed. Dormant facilities may wake up and resolve years of deferred work at once. Logs may disagree because different branches resolved differently. Entities or systems may behave strangely because simulation fidelity changed, not because of supernatural magic.
The player’s emotional journey should be:
At first, the planet feels dead, fragmented, and barely responsive.
Then simple directives start working.
Then the player realizes their local observer node affects reality fidelity.
Then they begin submitting tasks to the planetary scheduler.
Then they discover that efficient, coherent, locality-aware programs stabilize the world better.
Then they learn that other players’ actions are leaking into their reality.
Finally, they understand that the planet is a gigantic GPU-like computational system and that the language they are building is a way to negotiate with its scheduler.
The game should avoid excessive technical exposition. It should not say: “This mission teaches GPU memory coalescing.” Instead, the player sees that scattered remote operations are slow and unstable, while clustered local operations work better. The learning should be embodied through play.
The project’s core product shape should be:
open-source GitHub challenge repositories
a small Rust CLI
local watcher / observer node
plain text or custom .dp files
fast local validation
optional live world sync
terminal/TUI immersion
seasonal one-month live connection window
community-shared echoes and artifacts
The CLI experience might look like:
dp init
dp anchor
dp watch
dp test missions/reactor.dp
dp submit missions/reactor.dp
dp status
dp logs
But the commands can be renamed to preserve lore. For example, dp anchor establishes the observer node, dp watch maintains the live relay, dp submit sends work to the planetary scheduler, and dp logs reads recovered execution traces.
The most important product constraints are:
It must work locally on players’ own machines.
It must support any IDE.
It must work across operating systems.
It must be extremely easy to start.
The first 10 minutes must be smooth and fun.
No heavy SDKs or GPU requirements.
No mandatory custom editor.
No complicated setup.
No long waits that feel artificial.
Fun comes first; learning is the consequence.
All real learning should map to real-world systems intuitions.
The long-term vision is not just an educational coding platform. It is a fictional distributed computational ecosystem implemented through real developer workflows. Players are not merely solving puzzles. They are participating in the temporary reactivation of a distant planetary runtime during a rare pulsar synchronization window.

## Research Basis: collective communication and GPU queues

The following are optional design directions inferred from source, not existing RCCL or driver features and not a commitment to implement them:

- **Collective coherence:** simulated observer ranks could contribute readings to a shared result, or exchange ordered blocks, following the documented [AllReduce and all-to-all contracts](rocm-rccl/01-collectives.md). Invalid or missing participants could produce explicit local diagnostic events.
- **Routes and resource pressure:** simulated channels could compete for limited link capacity and use different routing shapes, inspired by [RCCL's topology search and cost model](rocm-rccl/02-execution.md). Any world costs would be game-design choices, not claimed hardware measurements.
- **Submission and completion:** an observer could publish work to a bounded local queue, with acceptance distinct from completion, inspired by [ROCr queue publication](rocm-linux-driver/01-submission.md) and [RCCL group semantics](rocm-rccl/01-collectives.md). The world must keep local testing fast rather than impose artificial waits.
- **Mapping versus transfer:** missions could distinguish making a region addressable from moving its contents, inspired by [the driver's separate mapping and copy paths](rocm-linux-driver/02-memory-and-parallelism.md). A simulated scheduler could also track separate work categories and finite queue capacity without claiming real hardware overlap.

All of these are deterministic, local-only simulations; they require neither RCCL, Linux, ROCm, GPU hardware nor actual networking. Their source snapshots and limitations are documented in the linked research.

MVP scope. The first releasable version of Drifting Pulsar runs entirely on the player's local machine. There is no remote backend, no shared planetary server, no real-time multiplayer infrastructure, no live cross-player synchronization, no hosted scheduler, and no networked persistence. Everything — the observer node, the planetary scheduler, the world state, the seasonal window logic, the "shared world" surface — is implemented and runs locally. The shared-world feeling described above (echoes, scheduler pressure from other engineers, sector changes, recovered logs from other players, leaked artifacts from adjacent realities) is simulated locally in the MVP rather than synchronized across real users. The game generates plausible synthetic "other-player" activity — fake echoes, simulated scheduler load, deterministic-but-varied background traffic, scripted artifacts and corrupted traces — so the world still feels inhabited without a backend. This simulation must be convincing enough that the lore and emotional arc still land, but it is explicitly fake under the hood. Real cross-player sync, real distributed state, real backend hosting, and real seasonal multiplayer infrastructure are explicitly post-MVP concerns and should not be designed into the MVP architecture. The MVP must therefore avoid premature investment in distributed-systems engineering (no CRDTs in the runtime, no gossip protocols, no consensus, no shared-state databases) and in production hosting (no Spring Boot service to deploy, no Postgres to provision, no Cloud Run / Fly.io / Hetzner footprint). The MVP is a self-contained local Rust CLI + local file watcher + locally-simulated planetary world, distributed only by being open-source on GitHub.