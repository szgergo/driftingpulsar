# Proto-Language — Observed Scripts & Glyph Legend

> Source: in-world reference sheet (concept image). Captures two field-observed
> scripts, a partial glyph legend, and a temporal-variation study of the same
> script during a Radiant Ripple event. All interpretations below are
> **probabilistic** — meaning is operational and context-dependent (see
> [drifting-pulsar-proto-lang.md](../gpu_programming/drifting-pulsar-proto-lang.md)).

---

## Example Script 1 — Surface Inscription

- **Provenance:** observed in region `ORIONIS-7`.
- **Form:** linear left-to-right sequence, single lane, color-graded warm → cool
  (amber → magenta → cyan → green → cyan terminator).
- **Phase markers:** five numbered phases along the inscription:

  | # | Phase                  | Operational gloss                          |
  |---|------------------------|--------------------------------------------|
  | 1 | DISPATCH               | spawn execution from source                |
  | 2 | LOAD COHERENT STATE    | from local field                           |
  | 3 | PARALLEL TRANSFORM     | apply operation across lanes               |
  | 3 | *(sync / barrier glyph)* | (second "3" marker — barrier inside phase) |
  | 4 | REDUCE                 | merge results with associativity           |
  | 5 | COMMIT                 | write to global timeline                   |

  Note the duplicated "3": the sync barrier sits *inside* the parallel-transform
  phase rather than as a separate numbered step. The numbering counts logical
  phases, not glyphs.

### Interpretation (probabilistic)

> "From this origin, dispatch work.
>  Load the coherent state.
>  Transform in parallel.
>  Reduce the results.
>  Commit to the timeline."

- **Confidence:** `0.78`
- **Variance across regions:** `HIGH`

The shape `dispatch → load → parallel transform → reduce → commit` mirrors a
canonical GPU kernel lifecycle (launch → load tile → SIMT op → warp/block
reduction → global store). This is the "clean" archetype against which other
scripts are compared.

---

## Glyph Legend (Partial)

The legend is explicitly partial — additional glyphs exist in the wild and
several elements in observed scripts remain unresolved.

| Glyph                  | Name              | Operational role                          |
|------------------------|-------------------|-------------------------------------------|
| ◇ (amber diamond)      | THREAD / AGENT    | a unit of execution                       |
| ◇⤳ branching arrow     | FORK / SPAWN      | divergent issue of new threads            |
| ‖ (double vertical)    | SYNC BARRIER      | wait/align across lanes                   |
| ─○→ (circle on line)   | LOAD / SAMPLE     | read from a field / fetch state           |
| ⋮⋮ (dot cluster)        | BROADCAST / SHARE | distribute a value across participants    |
| ▷ (filled triangle)    | EXECUTE / TRANSFORM | apply an operation                      |
| ◇ (magenta diamond)    | CONDITION / MASK  | predicated / conditional execution        |
| ◯ (open circle)        | REDUCE / AGGREGATE | combine values across lanes              |
| ⤳⤳ (green converging)  | MERGE / JOIN      | rejoin divergent lanes                    |
| ⋮ (vertical dots)      | DEFER / PENDING   | suspended / lazy / not-yet-resolved       |
| ⊙ (circle with dot)    | COMMIT / OBSERVE  | write to timeline / collapse to observed  |

### Notes on the legend

- Glyphs are **color-coded by phase family** (warm = dispatch/control, magenta =
  predication/condition, cyan = data load/transform, green = reduction/merge).
  Color is part of the glyph's identity, not decoration.
- DEFER and COMMIT are dual: DEFER suspends resolution; COMMIT forces it. Most
  scripts terminate in COMMIT but a tail of DEFERs may follow if the script is
  speculative.
- THREAD and CONDITION share a diamond shape; they are distinguished by color
  and by neighboring glyphs (THREAD originates a lane, CONDITION gates one).

---

## Example Script 2 — Data Fragment

- **Provenance:** found in deep cache layer, region `HELIOS-3`.
- **Form:** multi-lane (≥4 horizontal lanes) braided structure, with a boxed
  origin terminal on the left and a boxed reduction sink on the right feeding a
  large aggregation circle and a small auxiliary node.
- **Density:** much higher glyph density than Script 1; multiple SYNC barriers,
  interleaved CONDITION/MASK glyphs, several FORK/SPAWN points, and a long
  parallel transform region before final REDUCE/COMMIT.

### Tentative interpretation

> If condition A and resource B available:
>
> - Prefetch tile set.
> - Process in parallel across lanes.
> - If error variance < threshold, write compressed result.
>
> Else: defer and re-evaluate on next cycle.

- **Confidence:** `0.62`
- **Notes:** "meaning depends on temporal order and hidden lanes. Several
  elements unresolved."

### Why confidence is lower than Script 1

- Multi-lane braid implies hidden cross-lane dependencies not visible in the
  surface form.
- The presence of both CONDITION masks and DEFER glyphs in the tail suggests
  speculative execution with rollback — interpretation depends on which branch
  the planet actually took at observation time.
- The deep-cache provenance means the script may have been partially
  evicted/compressed; some glyphs may be artifacts of re-materialization.

---

## Temporal Variation — Ripple Event

The same script observed across three phases of a **Radiant Ripple**:

### Before ripple — *normal state*

Clean linear inscription matching the Script 1 archetype. All glyphs at full
saturation, single visible lane, deterministic ordering.

### During ripple — *leak / overlay*

The inscription **gains apparent glyphs**: faint cyan/red overlays appear
between the original glyphs, suggesting hidden lanes that are normally
invisible become observable. New glyphs include extra FORK markers, additional
CONDITION masks, and red (previously unseen) glyphs that do not appear in the
partial legend.

Interpretation: the ripple exposes computation that was always present but
normally below the observation floor.

### After ripple — *stabilizing*

The script returns toward its baseline form, but **not identically**: some
glyphs remain shifted in position or have changed color-family (e.g. a node
that read as REDUCE before now reads as MERGE). The system has re-synchronized
but with altered state.

### Summary of ripple effects

> Ripple exposes hidden lanes, cross-region leakage and timing uncertainty.
> Some glyphs change meaning or layer.

Implications for interpretation:
- A glyph's identity is **not stable across ripple events** — the same shape
  may belong to a different operational family before vs. after a ripple.
- Cross-region leakage means a script observed locally may briefly encode
  fragments of a script executing in a neighboring region.
- Any confidence score attached to a script interpretation must be timestamped
  relative to the nearest ripple; pre-ripple and post-ripple confidences are
  not comparable.

---

## Cross-cutting observations

1. **Scripts are layered, not flat.** Surface inscriptions (Script 1) show only
   the dominant lane; deep-cache fragments (Script 2) and ripple overlays reveal
   that every script has hidden parallel lanes.
2. **The legend is partial by design.** New glyphs appear during ripples and in
   deep-cache fragments. The canonical glyph set is an observer-side
   approximation, not a closed alphabet.
3. **Color encodes phase family, not decoration.** Warm = control/dispatch,
   magenta = predication, cyan = data movement/transform, green =
   reduction/merge. A glyph changing color across a ripple is a *semantic*
   change, not a rendering artifact.
4. **Confidence is always probabilistic and regionally variant.** Script 1's
   `0.78` and Script 2's `0.62` are upper bounds for *that* observer at *that*
   time; "variance across regions: HIGH" is a permanent caveat.

---

## Open questions for further research

- What is the full glyph inventory? The legend is marked PARTIAL; ripple-only
  glyphs (notably the red ones) are uncatalogued.
- Is the duplicate "3" phase numbering in Script 1 a transcription error or a
  genuine convention (barrier-inside-phase)?
- How do multi-lane braided scripts (Script 2) compose? Are lanes independent
  programs, SIMT lanes of one program, or speculative branches of one program?
- What governs which glyphs become visible during a ripple? Is the leak
  symmetric (every hidden glyph appears) or selective?

These questions should be tracked against the operational/semantic framing in
[drifting-pulsar-proto-lang.md](../gpu_programming/drifting-pulsar-proto-lang.md) and resolved
only with verifiable in-world observations, never invented.
