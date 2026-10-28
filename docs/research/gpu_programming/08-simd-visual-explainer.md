# 08 — SIMD: A Visual Explainer

> **Why this file exists.** You asked for a deep, visual-first explanation of SIMD. This complements file 03 (GPU/CUDA) — SIMD is the CPU sibling of CUDA's SIMT, and many of the same mental models (lanes, masks, divergence, memory layout) carry over. The Drifting Pulsar MVP is local-Rust-CLI, so SIMD is the parallelism model your code can *actually* use without a GPU.
>
> **Style.** ASCII diagrams + Mermaid. No code spoilers. Lots of links you can click through.

---

## 📖 Reading Order — Readable Sources First, Papers as Secondary

This file follows the project's source-tiering rule: human-friendly material first, papers only when nothing else covers the ground.

### Tier 1 — Read these first (encyclopedic + visual)

1. **Wikipedia: SIMD** — the canonical overview, with two CC-licensed SVG diagrams (SISD vs SIMD) you can just *look at*. <https://en.wikipedia.org/wiki/Single_instruction,_multiple_data>
2. **Wikipedia: Flynn's Taxonomy** — where SIMD sits among SISD/MISD/MIMD. Has the cleanest "1 control unit → N processing elements" picture on the public web. <https://en.wikipedia.org/wiki/Flynn%27s_taxonomy>
3. **officedaytime.com SIMD reference** — the single richest visual catalogue of x86 SIMD instructions. Every SSE/AVX/AVX-512 instruction has a per-lane PNG diagram. If you ever wonder "what does `PSHUFB` actually do to my bytes?", this site has the answer in pictures. <https://www.officedaytime.com/simd512e/>
4. **Intel Intrinsics Guide** (interactive, browser-only, JS-heavy) — every intrinsic with an animated lane diagram, latency/throughput, hardware availability. <https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html>

### Tier 2 — Hands-on tutorials & friendly explainers

5. **UVA CS3330 SIMD reference** (Charles Reiss) — beginner-friendly intrinsics walkthrough. <https://www.cs.virginia.edu/~cr4bd/3330/S2018/simdref.html>
6. **JohnnySW: "Crash Course Introduction to Parallelism — SIMD"** — concise, concrete. <https://johnnysswlab.com/crash-course-introduction-to-parallelism-simd-parallelism/>
7. **Daniel Lemire's blog** — practitioner-grade posts on real-world SIMD performance (the AVX-512 throttling post is mandatory reading). <https://lemire.me/blog/>
8. **Agner Fog's optimization manuals** — the *de facto* reference for x86 SIMD performance. PDFs, very readable. <https://agner.org/optimize/>

### Tier 3 — Vendor docs (heavier but authoritative)

9. **Intel® 64 and IA-32 Architectures Software Developer Manuals** — Volume 1 §14 (general SIMD), Volume 2 (instruction encyclopedia). <https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html>
10. **Arm Architecture Reference Manual** (NEON, SVE, SVE2) — <https://developer.arm.com/architectures/instruction-sets/intrinsics/>
11. **NVIDIA CUDA C++ Programming Guide** — for SIMT context. <https://docs.nvidia.com/cuda/cuda-c-programming-guide/>
12. **RISC-V "V" Vector Extension spec** — <https://github.com/riscv/riscv-v-spec>

### Tier 4 — Talks & long-form essays

13. **Matt Pharr — "The story of ISPC"** (multi-part blog) — the best long-form essay on what SPMD-on-SIMD really means and why it works. <https://pharr.org/matt/blog/2018/04/30/ispc-all>
14. **Wojciech Muła's blog (`0x80.pl`)** — practitioner SIMD recipes; superb for learning by example. <http://0x80.pl/>
15. **Branch Free / Dan Lemire / Geoff Langdale** talks on simdjson — search YouTube for "simdjson Daniel Lemire". 4× faster JSON parsing from SIMD alone is a great motivator.

### Tier 5 — Research papers (secondary, only if you want the deep theory)

16. Flynn, Michael J. *"Some Computer Organizations and Their Effectiveness."* IEEE Transactions on Computers, 1972. — The original taxonomy. (DOI 10.1109/TC.1972.5009071)
17. Lin, Y. & Mahlke, S. *"GPGPU SIMT Reverse Engineering"* — useful only after you've read the readable sources.

---

## 🔄 2026 Update Notes

- **AVX10** (Intel's "converged" successor to AVX-512) was first announced 2023 and arrives in mainstream Intel silicon from Granite Rapids onward. By 2026, treat **AVX-512 + AVX10** as one continuum. Spec rev 3.0 mandates 512-bit support. <https://en.wikipedia.org/wiki/AVX-512>
- **`std::simd`** has been formally adopted into **C++26** (was `std::experimental::simd` in Parallelism TS v2). GCC has shipped it since GCC 11. <https://en.cppreference.com/w/cpp/experimental/simd/simd>
- **Rust `std::simd`** is still nightly-only as of 2026 (tracking issue rust-lang/rust#86656). For stable code, use the `wide` crate or `core::arch::*` intrinsics. The `packed_simd` crate is **deprecated** — do not start new projects with it.
- **Rust `#[target_feature]`** can be *safe* to call (Rust 1.87, 2025) when both caller and callee enable the same feature set.
- **AMD Zen 4 (2022) and Zen 5 (2024)** ship full-width AVX-512. Consumer-AMD AVX-512 is now a real assumption, no longer a rarity.
- **Apple Silicon** uses ARM NEON (128-bit) plus SME/SVE-style matrix extensions on M4. No AVX. Highway and `std::simd` abstract this away.

---

## 1. What Is SIMD? (Mental Model)

### Flynn's Taxonomy in one diagram

```
                  Single Instruction          Multiple Instructions
                +----------------------+----------------------------+
Single Data     |   SISD               |   MISD                     |
                |   (your 1980s PC)    |   (rare; fault-tolerant)   |
                +----------------------+----------------------------+
Multiple Data   |   SIMD               |   MIMD                     |
                |   (SSE/AVX/NEON)     |   (multi-core, clusters)   |
                +----------------------+----------------------------+
```

> *"SIMD describes computers with multiple processing elements that perform the same operation on multiple data points simultaneously … each unit performs exactly the same instruction at any given moment, just with different data."* — Wikipedia: SIMD [^1]

### SISD vs SIMD: tripling 4 numbers

```
SISD (scalar) — 4 instructions, 4 cycles minimum:

  cycle 1:  R1 = mem[0];  R3 = R1 * 3;  mem[0] = R3
  cycle 2:  R1 = mem[1];  R3 = R1 * 3;  mem[1] = R3
  cycle 3:  R1 = mem[2];  R3 = R1 * 3;  mem[2] = R3
  cycle 4:  R1 = mem[3];  R3 = R1 * 3;  mem[3] = R3


SIMD (vector) — 1 instruction, ~1 cycle:

         ┌────┬────┬────┬────┐
  load   │ a0 │ a1 │ a2 │ a3 │  ← one aligned 128-bit load
         └─┬──┴─┬──┴─┬──┴─┬──┘
           │    │    │    │
          ×3   ×3   ×3   ×3      ← one packed-multiply, 4 ALUs in parallel
           │    │    │    │
         ┌─v──┬─v──┬─v──┬─v──┐
  store  │3a0 │3a1 │3a2 │3a3 │  ← one aligned 128-bit store
         └────┴────┴────┴────┘
```

This is the entire idea. Everything else is engineering.

---

## 2. Lanes, Vector Registers, Vector Width

A **vector register** is a wide register the CPU treats as N **lanes** of T-bit elements. `N × T = register width`. The same physical register can be reinterpreted as different lane configurations.

### x86 register family (nested)

```
 ┌─────────────────────────── ZMM0  (512 bits, AVX-512) ─────────────────────────┐
 │   ┌───────────────────── YMM0  (256 bits, AVX) ─────────────────────┐         │
 │   │   ┌──────────────── XMM0  (128 bits, SSE) ─────────┐            │         │
 │   │   │ lane3 │ lane2 │ lane1 │ lane0 │                │            │         │
 │   │   └─────────────────────────────────────────────────┘            │         │
 │   └─────────────────────────────────────────────────────────────────┘         │
 └────────────────────────────────────────────────────────────────────────────────┘
```

Writing `XMM0` leaves the upper bits of `YMM0`/`ZMM0` *implementation-defined* — this is the source of the famous **AVX/SSE transition penalty** (you must `VZEROUPPER` when mixing). [^2]

### How many lanes fit?

|                     | int8 | int16 | int32 | int64 | f32 | f64 |
|---------------------|-----:|------:|------:|------:|----:|----:|
| **128-bit** (XMM, NEON)   |   16 |     8 |     4 |     2 |   4 |   2 |
| **256-bit** (YMM)         |   32 |    16 |     8 |     4 |   8 |   4 |
| **512-bit** (ZMM)         |   64 |    32 |    16 |     8 |  16 |   8 |
| **2048-bit** (SVE max)    |  256 |   128 |    64 |    32 |  64 |  32 |

```
A single 256-bit YMM register, drawn as 8 × f32 lanes:

bit 255                                                              bit 0
 │                                                                       │
 ▼                                                                       ▼
┌────────┬────────┬────────┬────────┬────────┬────────┬────────┬────────┐
│ lane 7 │ lane 6 │ lane 5 │ lane 4 │ lane 3 │ lane 2 │ lane 1 │ lane 0 │
│  f32   │  f32   │  f32   │  f32   │  f32   │  f32   │  f32   │  f32   │
└────────┴────────┴────────┴────────┴────────┴────────┴────────┴────────┘
   <─── upper 128 bits ───>            <─── lower 128 bits (= XMM) ───>
```

### Register *file* sizes (how many of these registers exist)

| ISA               | Register names      | Count | Width (bits)              |
|-------------------|--------------------|-------|---------------------------|
| SSE (x86)         | XMM0–XMM15         | 16    | 128                       |
| AVX/AVX2 (x86)    | YMM0–YMM15         | 16    | 256                       |
| AVX-512 (x86)     | ZMM0–ZMM31         | **32**| 512                       |
| AVX-512 mask regs | k0–k7              | 8     | 16–64 (1 bit per lane)    |
| ARM NEON (AArch64)| V0–V31             | 32    | 128                       |
| ARM SVE / SVE2    | Z0–Z31, P0–P15     | 32+16 | 128–2048 *scalable*       |
| PowerPC AltiVec   | VR0–VR31           | 32    | 128                       |
| RISC-V "V"        | v0–v31, vector mask v0 | 32 | implementation-defined (VLEN) |

---

## 3. History Timeline

```mermaid
timeline
    title SIMD on Mainstream CPUs
    1972 : Flynn's taxonomy paper
    1994 : HP MAX (PA-RISC) — early desktop SIMD
    1996 : Intel MMX announced (64-bit, integer only)
    1997 : PowerPC AltiVec ("Velocity Engine") — 128-bit
    1999 : Intel SSE — 128-bit, float32 only
    2001 : SSE2 — float64 + integer in XMM (MMX retired)
    2007 : SSSE3 — PSHUFB byte shuffle
    2011 : AVX — 256-bit, 3-operand VEX encoding
         : ARM NEON mandatory in ARMv8-A
    2013 : AVX2 — 256-bit integer + gather
    2016 : AVX-512 (Knights Landing) — 512-bit + opmask registers
    2017 : ARM SVE announced (scalable vectors)
    2021 : RISC-V "V" extension ratified 1.0
    2022 : AMD Zen 4 ships full-width AVX-512
    2023 : Intel AVX10 announced (AVX-512 continuation)
    2024 : ARM SVE2 mandatory in Cortex-X3+
```

Two trends to notice:

1. **Width has roughly doubled every ~7 years**: 64 → 128 → 256 → 512.
2. **Predication via mask registers** is now standard (AVX-512, SVE, RVV). The old SSE-style "compare produces all-1s/all-0s vector mask" is being replaced with dedicated 1-bit-per-lane mask registers. Better for divergent control flow.

---

## 4. Worked Examples — With Drawings

### 4a. Vector add: `c[i] = a[i] + b[i]` for 8 floats

```
     a:  ┌──────┬──────┬──────┬──────┬──────┬──────┬──────┬──────┐
         │ 1.0  │ 2.0  │ 3.0  │ 4.0  │ 5.0  │ 6.0  │ 7.0  │ 8.0  │
         └──────┴──────┴──────┴──────┴──────┴──────┴──────┴──────┘
                            VADDPS ymm_c, ymm_a, ymm_b
     b:  ┌──────┬──────┬──────┬──────┬──────┬──────┬──────┬──────┐
         │ 0.5  │ 0.5  │ 0.5  │ 0.5  │ 0.5  │ 0.5  │ 0.5  │ 0.5  │
         └──┬───┴──┬───┴──┬───┴──┬───┴──┬───┴──┬───┴──┬───┴──┬───┘
            +      +      +      +      +      +      +      +
        ┌───v──┬───v──┬───v──┬───v──┬───v──┬───v──┬───v──┬───v──┐
     c: │ 1.5  │ 2.5  │ 3.5  │ 4.5  │ 5.5  │ 6.5  │ 7.5  │ 8.5  │
        └──────┴──────┴──────┴──────┴──────┴──────┴──────┴──────┘

8 adds, 1 instruction (VADDPS ymm0, ymm1, ymm2).
On Sandy Bridge+: latency 3 cycles, throughput 1/cycle → 8 results/cycle.
```

### 4b. Dot product (the canonical reduction)

The trick: **vertical multiply-add in a loop, then horizontal sum at the end.** Never `HADDPS` inside the loop. [^3]

```
Step 1 — vertical (loop body):

     a:  │a0│a1│a2│a3│a4│a5│a6│a7│
                  *  (8 parallel multiplies — VFMADD231PS)
     b:  │b0│b1│b2│b3│b4│b5│b6│b7│
                  +  (accumulated into 8-lane running sum)
   acc:  │s0│s1│s2│s3│s4│s5│s6│s7│   ← 8 partial sums, one per lane

Step 2 — horizontal reduction (once, at end):

   start:       │s0│s1│s2│s3│s4│s5│s6│s7│
   extract hi:                          │s4│s5│s6│s7│
   add:                                 │s0+s4│s1+s5│s2+s6│s3+s7│   ← now 4 lanes
   shuffle hi:                                       │s2+s6│s3+s7│
   add:                                              │..a..│..b..│   ← now 2 lanes
   shuffle hi:                                              │..b..│
   add:                                                     │ TOTAL │   ← scalar
```

The pattern is "fold in half, add, repeat". `log₂(N)` shuffles + adds for N lanes.

### 4c. Brightness adjustment (image processing — the "Hello World" of SIMD)

You have a row of RGBA pixels, each channel is a `uint8`. You want `pixel = saturate(pixel + delta)`.

```
Memory layout (one row of 4 RGBA pixels = 16 bytes — fits one XMM register):

  byte:     0   1   2   3   4   5   6   7   8   9  10  11  12  13  14  15
  XMM:    [R0][G0][B0][A0][R1][G1][B1][A1][R2][G2][B2][A2][R3][G3][B3][A3]

  delta:  [+d][+d][+d][+0][+d][+d][+d][+0][+d][+d][+d][+0][+d][+d][+d][+0]
                              (alpha channel: don't touch)

  PADDUSB xmm_pixel, xmm_delta   ← packed *unsigned saturating* byte add
                                    (255 + 1 → 255, no wraparound)

  result: [R0+d][G0+d][B0+d][A0]…   ← 16 bytes brightened in one instruction
```

The **saturating** variant (`PADDUSB`) is what makes SIMD shine in image work — it prevents overflow wraparound that would break visuals, all in hardware. [^2]

---

## 5. Memory Layout: AoS vs SoA vs AoSoA

This is the single most important *code-design* decision when planning for SIMD.

```
Suppose you have 8 particles each with (x, y, z) floats.

──────────────────────────────────────────────────────────────────
AoS — Array of Structs   (the "natural" OOP layout)
──────────────────────────────────────────────────────────────────

  memory:  [x0 y0 z0] [x1 y1 z1] [x2 y2 z2] [x3 y3 z3] ...

To get 8 x-values into a YMM register, you must GATHER (slow!) or
manually deinterleave with UNPCK shuffles. Auto-vectorization
usually fails on AoS.

──────────────────────────────────────────────────────────────────
SoA — Struct of Arrays   (the SIMD-native layout)
──────────────────────────────────────────────────────────────────

  memory:  [x0 x1 x2 x3 x4 x5 x6 x7] [y0 y1 ...] [z0 z1 ...]

Single 256-bit aligned load fills a YMM with all 8 x-values.
Auto-vectorizers love this. This is what you want for hot loops.

──────────────────────────────────────────────────────────────────
AoSoA — "Array of SoA-tiles"   (cache- AND SIMD-friendly)
──────────────────────────────────────────────────────────────────

  memory:  [x0..x7][y0..y7][z0..z7]  [x8..x15][y8..y15][z8..z15] ...
            └─ one tile = 1 YMM each ─┘

Tile width matches your SIMD width (here: 8 floats = 256 bits).
Each tile fits in cache; you process tile-by-tile.
Used by particle systems, ray tracers, ECS games (Unity DOTS).
```

The official wisdom: **start with SoA for new SIMD code; convert AoS only if measurement says you must.** [^4]

---

## 6. Shuffles, Permutes, and Masks

These three operations are the difference between "SIMD is easy" and "SIMD is real engineering." They reorganize lanes without doing arithmetic.

### Shuffle / Permute

```
PSHUFD xmm0, xmm1, 0b11_01_10_00  — shuffle 32-bit dwords by an immediate

  src:    │ d3 │ d2 │ d1 │ d0 │
            ↑    ↑    ↑    ↑
            │    │    │    └─── imm[1:0] = 00 → pick d0
            │    │    └──────── imm[3:2] = 10 → pick d2
            │    └───────────── imm[5:4] = 01 → pick d1
            └────────────────── imm[7:6] = 11 → pick d3

  dst:    │ d3 │ d1 │ d2 │ d0 │   ← same lanes, different order
```

`PSHUFB` (introduced in SSSE3) is the swiss-army knife: each *byte* of the control register independently selects which source byte to route. Bit 7 set → that lane is zeroed. This single instruction lets you implement table lookups, byte-level base64 encoding, UTF-8 validation, and dozens of other tricks. See officedaytime.com for the diagram. [^5]

### Mask (AVX-512 / SVE / RVV)

Predication via dedicated mask registers. Lane is "active" iff its mask bit is 1.

```
Merge masking:  VADDPS zmm0 {k1}, zmm1, zmm2

  k1:           1   0   1   1   0   0   1   1   ...   (1 bit per lane)

  zmm1:       │a7 │a6 │a5 │a4 │a3 │a2 │a1 │a0 │
                +  (skip)+   +  (skip)(skip) +   +
  zmm2:       │b7 │b6 │b5 │b4 │b3 │b2 │b1 │b0 │
                ↓          ↓   ↓             ↓   ↓
  zmm0(in):   │d7 │d6 │d5 │d4 │d3 │d2 │d1 │d0 │   (old values kept where k1=0)
  zmm0(out):  │a7+│ d6│a5+│a4+│ d3│ d2│a1+│a0+│
              │ b7│   │ b5│ b4│   │   │ b1│ b0│
```

Two flavours:
- `{k1}` — **merge**: inactive lanes keep their old value.
- `{k1}{z}` — **zero**: inactive lanes become 0.

**Why this matters:** divergent branches in your code can be turned into branchless predicated SIMD. Same idea as GPU warp divergence in CUDA — different hardware, identical mental model. [^6]

---

## 7. Instruction Set Tour

### x86 family

```
   1996 ┌─MMX────── 64-bit, integer-only, aliased x87 (BAD)
        │   │
   1999 │   └─→ SSE──────── 128-bit, f32
   2001 │       └─→ SSE2─── 128-bit, all types (MMX retired)
   2004 │           └─→ SSE3 ─── horizontal ops
   2007 │               └─→ SSSE3 ─── PSHUFB
   2007 │                   └─→ SSE4.1 ── blend/dot/insert
   2008 │                       └─→ SSE4.2 ── string ops, CRC32
   2011 │                           └─→ AVX ────── 256-bit f32/f64, VEX prefix
   2013 │                               └─→ AVX2 ── 256-bit integer, gather
   2016 │                                   └─→ AVX-512 ── 512-bit, k-masks, EVEX
   2023 │                                       └─→ AVX10 ── unifies AVX-512 family
        │
   FMA3 ────────────────────────────── fused multiply-add (Haswell 2013+)
   AES-NI / VAES ────────────────────── crypto SIMD
   SHA / VPCLMULQDQ ───────────────────── hash + carry-less multiply
```

Highlights worth knowing:

- **`PSHUFB`** (SSSE3, 2007): single byte-level shuffle. Used everywhere in modern SIMD code.
- **3-operand VEX** (AVX, 2011): `c = a OP b` instead of `a = a OP b`. Stop clobbering inputs.
- **FMA3** (Haswell, 2013): `a = a*b + c` in one instruction at higher precision (no rounding between mul and add). Doubles peak FLOPS for matrix kernels.
- **Gather/scatter** (AVX2/AVX-512): SIMD load from non-contiguous indices `base + idx[i]*scale`. Slow (often serialized internally) but enables vectorizing AoS code.
- **k-mask registers** (AVX-512): proper 1-bit-per-lane predication; the foundation modern SIMD code is built on.
- **AVX-512 throttling**: heavy AVX-512 use on older Skylake/Cascade-Lake server chips would *down-clock* the whole core. Largely fixed on Ice Lake / Sapphire Rapids / AMD Zen 4. See Lemire's post for the full story. [^3]

### ARM NEON & SVE

NEON is the ARM equivalent of SSE/AVX2: **fixed 128-bit, 32 registers (V0–V31), mandatory in AArch64.** Apple Silicon, all modern Android phones, and AWS Graviton all use NEON. Instruction names look like:

```
  ADD    v0.4s, v1.4s, v2.4s     ; 4 × s32 (= int32) add
  FMLA   v0.4s, v1.4s, v2.4s     ; fused multiply-add, 4 × f32
  TBL    v0.16b, {v1.16b}, v2.16b ; byte-table lookup (NEON's PSHUFB)
```

**SVE / SVE2** is the future direction: **scalable vectors**. Same code runs on 128-bit silicon, 256-bit silicon, or 2048-bit silicon — the program never names the width. Instead you use `whilelt` instructions to generate a predicate that masks off the tail of the array. The Fugaku supercomputer (#1 Top500 for 2 years) used SVE at 512-bit width per core. [^7]

```
ARM SVE: same loop, any width
─────────────────────────────────

   while pred = whilelt(i, n)        ; pred has 1s for valid lanes, 0s past end
       ld1w    z0.s, pred, [a + i*4] ; masked load
       ld1w    z1.s, pred, [b + i*4]
       fadd    z2.s, z0.s, z1.s
       st1w    z2.s, pred, [c + i*4] ; masked store
       i += elements_per_vector       ; portable; works at any width
   end
```

This is also the model RISC-V "V" uses, and arguably the future of SIMD on all platforms. The fixed-width AVX-512-style approach is increasingly seen as legacy.

### RISC-V "V" Extension

128–65,536-bit `VLEN`. Programmer sets per-instruction `vsetvli` to declare lane type (`e8`/`e16`/`e32`/`e64`) and a *length multiplier* (`m1`/`m2`/`m4`/`m8`). Spec ratified 2021 — still maturing in silicon, but a clean modern design that learned from x86 and ARM mistakes.

### PowerPC AltiVec / VSX

128-bit, 32 registers, mandatory since POWER8. Mostly relevant for IBM Power servers and some older Macs. Apple deprecated it when they moved to Intel in 2006.

---

## 8. SIMD vs SIMT — Bridge to the GPU file (03)

Both are "single instruction, multiple data" — but they package the abstraction differently.

|                          | **SIMD (CPU)**                   | **SIMT (GPU, e.g. CUDA warp)**  |
|--------------------------|----------------------------------|---------------------------------|
| Width                    | 4–16 lanes per instruction       | 32 threads per warp (NVIDIA)    |
| Programmer sees          | Vector types (`__m256`, `f32x8`) | Scalar threads                  |
| Lane id                  | Implicit (you index by lane)     | `threadIdx.x` is your "lane"    |
| Divergence               | Mask via k-registers             | Mask via warp execution mask    |
| Memory                   | One register file, shared L1     | Per-thread regs + shared mem    |
| Latency hiding           | OoO execution, prefetch          | Warp scheduler swaps warps      |
| Sweet spot               | 10²–10⁴ items                    | 10⁵–10⁹ items                   |

**Same fundamentals — different ergonomics.** On the CPU you write vector code. On the GPU you write scalar code and the *hardware* groups it into vectors (warps). The math is identical:

```
CUDA warp (32 threads):                AVX-512 (16 × f32 lanes):
┌──┬──┬──┬─...─┬──┐                    ┌──┬──┬──┬─...─┬──┐
│t0│t1│t2│ ... │t31│  ← lockstep        │l0│l1│l2│ ... │l15│  ← lockstep
└──┴──┴──┴─...─┴──┘                    └──┴──┴──┴─...─┴──┘
   if (cond):                             VCMPPS k1, ...
       a = b + c;                         VADDPS zmm0 {k1}, zmm1, zmm2
   else:                                  VSUBPS zmm0 {~k1}, zmm1, zmm2
       a = b - c;                         (both branches run; mask selects winner)
```

For Drifting Pulsar's lore: **the world the player explores is a CPU's vector unit, with all the divergence/masking/AoS-vs-SoA hazards**. Players who dip into file 03 (CUDA/SIMT) will see "the same place from the other side."

---

## 9. Programming Models: How You Actually Write SIMD Code

Seven distinct strata, from "let the compiler do it" to "hand-coded asm". You almost always want one of the middle three.

### Tier comparison

| Model                           | Effort | Portability | Performance ceiling | When to use                |
|---------------------------------|:------:|:-----------:|:-------------------:|----------------------------|
| **Auto-vectorization**          |   ★    |   ★★★★★    |     ★★              | Simple loops, prototype    |
| `#pragma omp simd`              |   ★★   |   ★★★★      |     ★★★             | Annotate stubborn loops    |
| **Portable lib** (Highway, xsimd, `std::simd`) | ★★★ | ★★★★★ | ★★★★ | Most production hot paths  |
| **ISPC** (SPMD compiler)        |   ★★★  |   ★★★★      |     ★★★★★          | Renderers, decoders        |
| **Intrinsics** (`<immintrin.h>`)| ★★★★   |   ★★         |     ★★★★★          | Library hot kernels        |
| Inline asm                      | ★★★★★ |   ★          |     ★★★★★          | Almost never — last resort |

### Auto-vectorization — friction-free, fragile

Compilers (GCC `-O3`, Clang `-O2`, MSVC by default) try to widen scalar loops automatically. **Two distinct vectorizers** in LLVM:

- **Loop Vectorizer** — widens whole iterations across lanes.
- **SLP Vectorizer** — fuses adjacent scalar ops in straight-line code.

Inspect what actually happens with vectorization reports:

| Compiler | Flag                                        |
|----------|---------------------------------------------|
| GCC      | `-fopt-info-vec`, `-fopt-info-vec-missed`   |
| Clang    | `-Rpass=loop-vectorize`, `-Rpass-missed=…`  |
| MSVC     | `/Qvec-report:2`                            |
| All      | <https://godbolt.org> — compare side by side|

**Why auto-vec frequently fails** (the canonical foot-guns):

1. **Pointer aliasing** — compiler can't prove `a` and `b` don't overlap. Fix: `restrict` (C) or `__restrict__` (MSVC); in Rust, `&mut`/`&` is automatic non-aliasing.
2. **Loop-carried dependencies** — the iteration depends on the previous one (`a[i] = a[i-1] + x`).
3. **Non-uniform control flow** — early `break`, `goto`, function calls inside the loop.
4. **Strided / gather access** — auto-vec usually gives up on `a[2*i+1]` patterns.
5. **Wrong types** — small or non-trivial structs inside the loop body.
6. **Cost model says no** — even when legal, the compiler might decide vectorizing isn't worth it (especially for short loops with unknown trip counts).

[^8]: <https://llvm.org/docs/Vectorizers.html>; <https://gcc.gnu.org/projects/tree-ssa/vectorization.html> (25 worked examples).

### Compiler intrinsics

C/C++ functions that map 1:1 to machine instructions. The "I want exact control" tier.

- x86: `<immintrin.h>` (umbrella) — Intel Intrinsics Guide is the reference.
- ARM: `<arm_neon.h>`.
- Rust: `core::arch::x86_64::*`, `core::arch::aarch64::*` — all `unsafe`.

**Pros**: predictable, can use any instruction. **Cons**: per-architecture port, verbose, type system is shallow (`__m256i` could mean `i8×32` or `i32×8` — wrong width = silent wrong answer).

### Portable libraries — the productive middle

These are what you should use for real Rust/C++ projects:

| Library         | Lang     | Coverage                                                | License | Notable users                  |
|-----------------|----------|--------------------------------------------------------|---------|--------------------------------|
| **Google Highway** | C++17 | x86 SSE2–AVX-512, NEON, SVE/SVE2, RVV, WASM, VSX        | Apache  | Firefox, Chromium, libjxl     |
| **xsimd**       | C++14    | x86, NEON, SVE, RVV, WASM, IBM-z                       | BSD-3   | Mozilla, Apache Arrow, Krita  |
| **VCL2** (Agner Fog) | C++ | x86 only (SSE2–AVX-512)                                | Apache  | Many high-perf libraries      |
| **`std::simd`** (C++26) | C++26 | What the compiler ships                          | std     | Becoming the default          |
| **`wide`**      | Rust stable | x86 SSE2–AVX2, NEON, WASM SIMD                     | Zlib    | Many Rust game/graphics crates|
| **`std::simd`** (Rust) | Rust nightly | All Rust targets (`portable_simd` feature)   | std     | Future default                |
| **`packed_simd`** | Rust  | **DEPRECATED — do not use**                            | —       | —                              |

Highway's selling point: **runtime dispatch**. You write code once; Highway compiles it for every ISA your binary supports and picks the best at runtime via `HWY_DYNAMIC_DISPATCH`. Same source compiled into separate translation units per ISA. Used by libjxl, Chromium. [^9]

### ISPC — the secret weapon

[Intel SPMD Program Compiler](https://ispc.github.io/) is a *separate* compiler (not GCC/Clang) that takes a C-like language and produces SIMD object code via the GPU-style SPMD model: **you write what looks like one scalar program; it runs across N lanes in parallel**. Same mental model as CUDA, but targeting your CPU.

```
// pseudocode (NOT real ISPC syntax — for explanation)
export void brighten(uniform uint8 px[], uniform int n, uniform int delta) {
    foreach (i = 0 ... n) {
        px[i] = min(px[i] + delta, 255);
    }
}
// "foreach" runs across lanes; `i` is the lane's index;
// `programIndex` would be the lane id within a SIMD group.
```

Matt Pharr's "Story of ISPC" multi-part essay is the canonical motivation for why this model works so well. [^10]

### Rust ecosystem in practice (2026)

```
Stable Rust today (no nightly):
  ┌─────────────────────────────────────────────────┐
  │ 1.  wide crate                — easy, portable  │
  │ 2.  Highway (C++) via FFI     — for Big Hot     │
  │ 3.  core::arch::*  intrinsics — last resort     │
  └─────────────────────────────────────────────────┘

Nightly Rust:
  ┌─────────────────────────────────────────────────┐
  │ 1.  std::simd (#![feature(portable_simd)])      │
  │ 2.  everything above                            │
  └─────────────────────────────────────────────────┘

Avoid:
  • packed_simd / packed_simd_2  (DEPRECATED)
  • inline asm                  (unless you're writing a kernel)
```

Rust-specific gotcha: every `core::arch::*` intrinsic is `unsafe`. You must wrap calls in `#[target_feature(enable = "avx2")]` *and* runtime-detect the feature with `is_x86_feature_detected!("avx2")` before dispatching, or Bad Things™ happen on older CPUs.

---

## 10. Pitfalls & Gotchas (the real-world part)

A short field guide to the surprises that bite practitioners:

1. **Tail elements.** Your array has 100 elements; AVX2 processes 8 at a time. The last 4 require a scalar tail, a masked load (AVX-512), or `whilelt`-style predication (SVE/RVV).
2. **Alignment.** Aligned loads (`MOVAPS`/`VMOVDQA`) are faster on old hardware and SIGSEGV on misaligned data; unaligned loads (`MOVUPS`/`VMOVDQU`) are equivalent speed on Sandy Bridge+ and never crash. Default to unaligned in portable code.
3. **AVX/SSE transition penalty.** Mixing 128-bit legacy SSE and 256-bit AVX in the same hot path costs ~70 cycles per transition on Intel. `VZEROUPPER` between them. Compilers handle this for intrinsics; bare-asm authors must remember.
4. **AVX-512 down-clocking.** On Skylake-server / Cascade-Lake, sustained heavy AVX-512 throttles the core's clock. Mostly fixed on Ice Lake (2020+) and AMD Zen 4. Still: measure, don't assume. [^3]
5. **Gather is slow.** AVX2 `VPGATHERDD` is often barely faster than scalar loads — internally serialized in early implementations. Plan for SoA layouts; treat gather as the escape hatch.
6. **Denormals destroy performance.** Floating-point denormals can drop you from 8 ops/cycle to 0.01 ops/cycle. Set `MXCSR.FTZ` and `MXCSR.DAZ` ("flush to zero", "denormals are zero") in audio/graphics code.
7. **Horizontal ops are expensive.** `HADDPS` and friends are 2-cycle micro-coded ops. Reductions should *vertically* accumulate in the loop and *horizontally* fold once at the end.
8. **`__m256i` doesn't tell you the lane width.** It's a 256-bit blob. Pick the wrong intrinsic (`_mm256_add_epi32` vs `_mm256_add_epi16`) and you get silently wrong answers.
9. **Cross-lane vs in-lane shuffles.** AVX/AVX2 mostly operates within 128-bit "lanes" of the 256-bit register. `VPSHUFB` shuffles within each 128-bit half independently. Crossing lanes requires `VPERMD`/`VPERMQ`. AVX-512 fixes this.
10. **Don't optimize what you didn't measure.** A 4× SIMD speedup on a function that's 1% of runtime is a 0.75% improvement. Profile first. Always.

---

## 11. Confidence Assessment

| Topic                        | Confidence | Notes                                              |
|------------------------------|:----------:|----------------------------------------------------|
| Core SIMD model              | Very high  | Wikipedia + Flynn + UVA + JohnnySW all converge    |
| x86 timeline & instruction sets | Very high | Wikipedia dates cross-check Intel SDMs            |
| ARM NEON / SVE basics        | High       | Cross-checked Wikipedia + Arm dev docs             |
| AVX-512 throttling claim     | High       | Lemire's blog post is widely-cited primary source  |
| Rust ecosystem state (2026)  | Medium-high| `std::simd` on nightly, `packed_simd` deprecated; verify with `crates.io` for latest versions |
| ISPC speedups                | Medium     | Numbers from ISPC docs; vary by workload           |
| AVX10 details                | Medium     | Spec is still evolving; Intel docs are authoritative |

---

## Footnotes

[^1]: Wikipedia, *Single instruction, multiple data*. <https://en.wikipedia.org/wiki/Single_instruction,_multiple_data>. CC BY-SA — figures `SIMD2.svg`, `Non-SIMD_cpu_diagram1.svg`, `SIMD_cpu_diagram1.svg` are freely adaptable.
[^2]: Wikipedia, *Streaming SIMD Extensions*. <https://en.wikipedia.org/wiki/Streaming_SIMD_Extensions>; Wikipedia, *Advanced Vector Extensions*. <https://en.wikipedia.org/wiki/Advanced_Vector_Extensions>.
[^3]: Daniel Lemire, *"AVX-512: when and how to use these new instructions"* (blog post). <https://lemire.me/blog/2018/09/07/avx-512-when-and-how-to-use-these-new-instructions/>; Stack Overflow, *Fastest way to do horizontal SSE vector sum* (Peter Cordes). <https://stackoverflow.com/questions/6996764/>.
[^4]: Wikipedia, *AoS and SoA*. <https://en.wikipedia.org/wiki/AoS_and_SoA>. Unity DOTS / ECS uses AoSoA tile layouts in production.
[^5]: officedaytime SIMD reference (per-instruction lane diagrams; the single best visual catalogue). <https://www.officedaytime.com/simd512e/>. PSHUFB page: <https://www.officedaytime.com/simd512e/simdimg/si.php?f=pshufb>.
[^6]: Wikipedia, *AVX-512*. <https://en.wikipedia.org/wiki/AVX-512>; Intel Intrinsics Guide. <https://www.intel.com/content/www/us/en/docs/intrinsics-guide/index.html>.
[^7]: Arm Developer, *Scalable Vector Extension (SVE) and SVE2*. <https://developer.arm.com/Architectures/Scalable%20Vector%20Extensions>. RIKEN's Fugaku used SVE at 512-bit per core.
[^8]: LLVM Vectorizers documentation. <https://llvm.org/docs/Vectorizers.html>; GCC tree-ssa vectorization examples (25 canonical loops). <https://gcc.gnu.org/projects/tree-ssa/vectorization.html>; MSVC auto-vectorizer. <https://learn.microsoft.com/en-us/cpp/parallel/auto-parallelization-and-auto-vectorization>.
[^9]: Google Highway. <https://github.com/google/highway>; xsimd. <https://github.com/xtensor-stack/xsimd>; Agner Fog's VCL2. <https://github.com/vectorclass/version2>; simdjson. <https://github.com/simdjson/simdjson>.
[^10]: Matt Pharr, *"The story of ISPC"*, multi-part series. <https://pharr.org/matt/blog/2018/04/30/ispc-all>; ISPC homepage. <https://ispc.github.io/>.

### Additional reading (uncited but worth opening)

- Rust `core::arch` docs. <https://doc.rust-lang.org/core/arch/index.html>
- `std::simd` tracking issue (rust-lang/rust#86656). <https://github.com/rust-lang/rust/issues/86656>
- `wide` crate. <https://docs.rs/wide/>
- C++26 `std::simd`. <https://en.cppreference.com/w/cpp/experimental/simd/simd>
- Wojciech Muła's SIMD recipes. <http://0x80.pl/>
- Agner Fog's optimization manuals. <https://agner.org/optimize/>
- RISC-V "V" extension spec. <https://github.com/riscv/riscv-v-spec>
- OpenMP 5.0 `simd` directive. <https://www.openmp.org/spec-html/5.0/openmpsu42.html>
